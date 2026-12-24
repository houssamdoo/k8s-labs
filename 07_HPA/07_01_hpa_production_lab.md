# Lab 07_01 HorizontalPodAutoscaler en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Vérifier la chaîne de mesure](#partie-1-vérifier-la-chaîne-de-mesure)
- [Partie 2. Préparer l'application pour le HPA](#partie-2-préparer-lapplication-pour-le-hpa)
- [Partie 3. Créer le HPA](#partie-3-créer-le-hpa)
  - [3.1 La commande d'examen](#31-la-commande-dexamen)
  - [3.2 Le manifeste de production](#32-le-manifeste-de-production)
- [Partie 4. Incident, un HPA en unknown](#partie-4-incident-un-hpa-en-unknown)
- [Partie 5. Le budget du namespace](#partie-5-le-budget-du-namespace)
- [Partie 6. Montée en charge](#partie-6-montée-en-charge)
  - [6.1 Lancer la charge](#61-lancer-la-charge)
  - [6.2 Le quota freine le HPA](#62-le-quota-freine-le-hpa)
  - [6.3 Le plafond maxReplicas](#63-le-plafond-maxreplicas)
- [Partie 7. Deux maîtres pour spec.replicas](#partie-7-deux-maîtres-pour-specreplicas)
- [Partie 8. Fin de charge et descente](#partie-8-fin-de-charge-et-descente)
- [Partie 9. Opérations courantes](#partie-9-opérations-courantes)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- vérifier la chaîne metrics-server, contrôleur HPA, Deployment ;
- écrire un Deployment prêt pour un HPA : requests sur chaque conteneur, readiness, pas de `replicas` dans le manifeste ;
- créer un HPA `autoscaling/v2` avec un `behavior` explicite ;
- calculer le nombre de réplicas choisi par le HPA et le retrouver dans ses événements ;
- diagnostiquer un HPA en `<unknown>`, un HPA freiné par un quota et un HPA plafonné ;
- éviter le conflit entre `kubectl apply` et le HPA sur `spec.replicas` ;
- préparer un pic prévu et geler la descente.

## Prérequis

| Élément               | Valeur                                                          |
|-----------------------|-----------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                      |
| Kubernetes            | v1.37.4, runtime CRI-O                                          |
| Nœuds                 | 3 control-plane (taint `NoSchedule`) et 2 workers à 2 CPU       |
| metrics-server        | installé dans `kube-system`, résolution 15 s                    |
| Namespace du lab      | `hpa-prod`                                                      |
| Répertoire de travail | `~/hpa-prod`                                                    |
| Images                | `registry.k8s.io/hpa-example:latest` (505 Mo), `busybox:1.36`   |
| Durée                 | 90 minutes environ                                              |

Scénario : le simulateur de crédit de la banque en ligne tourne avec un nombre fixe de réplicas. Les jours de campagne, il sature ; la nuit, il ne sert à rien. L'équipe plateforme confie son dimensionnement à un HPA : au moins 2 réplicas, au plus 10, autour de 50 % de CPU.

L'image `hpa-example` est un serveur PHP qui fait un calcul coûteux en CPU à chaque requête. Elle pèse 505 Mo : faites-la tirer sur les deux workers avant le lab, sinon chaque nouveau Pod attend le téléchargement.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace hpa-prod
# Attendu : namespace/hpa-prod created

kubectl config set-context --current --namespace=hpa-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : hpa-prod

mkdir -p ~/hpa-prod && cd ~/hpa-prod
```

## Partie 1. Vérifier la chaîne de mesure

Le HPA ne mesure rien. Le kubelet mesure chaque conteneur, metrics-server collecte ces mesures toutes les 15 s et les expose par l'API `metrics.k8s.io`, le contrôleur HPA les lit et modifie `spec.replicas` du Deployment.

```bash
kubectl get apiservice v1beta1.metrics.k8s.io
# Attendu :
# NAME                     SERVICE                      AVAILABLE   AGE
# v1beta1.metrics.k8s.io   kube-system/metrics-server   True        ...

kubectl top nodes
# Attendu : une ligne par nœud, avec CPU(cores) et MEMORY(bytes)

kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes/k8s-worker-01 | grep -o '"usage":{[^}]*}'
# Attendu : "usage":{"cpu":"...n","memory":"...Ki"}
```

| Composant         | Rôle                                      | Si absent ou en panne                       |
|-------------------|-------------------------------------------|---------------------------------------------|
| kubelet (cAdvisor) | mesure CPU et mémoire de chaque conteneur | pas de mesure pour les Pods du nœud         |
| metrics-server    | garde la dernière mesure, API `metrics.k8s.io` | `kubectl top` en erreur, tous les HPA figés |
| contrôleur HPA    | calcule toutes les 15 s, écrit `spec.replicas` | aucun autoscaling                       |
| Deployment        | crée et supprime les Pods                 | -                                           |

## Partie 2. Préparer l'application pour le HPA

```bash
cat > simulateur-deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: simulateur-credit
  namespace: hpa-prod
  labels:
    app: simulateur-credit
spec:
  # Pas de champ replicas : le HPA en est le seul propriétaire.
  selector:
    matchLabels:
      app: simulateur-credit
  template:
    metadata:
      labels:
        app: simulateur-credit
    spec:
      containers:
        - name: simulateur
          image: registry.k8s.io/hpa-example:latest
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 200m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
            timeoutSeconds: 2
EOF

cat > simulateur-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: simulateur-credit
  namespace: hpa-prod
spec:
  selector:
    app: simulateur-credit
  ports:
    - name: http
      port: 80
      targetPort: http
EOF

kubectl apply -f simulateur-deploy.yaml -f simulateur-svc.yaml
kubectl rollout status deployment/simulateur-credit --timeout=180s
# Attendu :
# deployment.apps/simulateur-credit created
# service/simulateur-credit created
# deployment "simulateur-credit" successfully rolled out

kubectl get deploy simulateur-credit
# Attendu : READY 1/1, la valeur par défaut quand replicas est absent
```

| Choix du manifeste           | Raison                                                              |
|------------------------------|---------------------------------------------------------------------|
| `requests.cpu: 200m`         | Base du calcul : 50 % de CPU veut dire 100m par Pod en moyenne      |
| `limits.cpu: 500m`           | Un Pod ne dépasse jamais 250 % de sa request                        |
| `readinessProbe`             | Le HPA ignore les Pods pas encore prêts pour décider d'une montée   |
| Pas de `replicas`            | Un `kubectl apply` ne viendra pas écraser le choix du HPA (Partie 7) |
| `imagePullPolicy: IfNotPresent` | Avec le tag `latest`, la valeur par défaut serait `Always` : un téléchargement à chaque Pod créé |

```bash
timeout 120 sh -c 'until kubectl top pods -l app=simulateur-credit >/dev/null 2>&1; do sleep 5; done'
kubectl top pods -l app=simulateur-credit
# Attendu : CPU(cores) de quelques millicores au repos
```

| `kubectl top` | Utilisation vue par le HPA (request 200m) |
|---------------|-------------------------------------------|
| `20m`         | 10 %                                      |
| `100m`        | 50 %, la cible                            |
| `300m`        | 150 %                                     |
| `500m`        | 250 %, la limit, le maximum mesurable      |

## Partie 3. Créer le HPA

### 3.1 La commande d'examen

```bash
kubectl autoscale deployment simulateur-credit --cpu=50% --min=2 --max=10 --dry-run=client -o yaml
# Attendu :
# apiVersion: autoscaling/v2
# kind: HorizontalPodAutoscaler
# ...
# spec:
#   maxReplicas: 10
#   metrics:
#   - resource:
#       name: cpu
#       target:
#         averageUtilization: 50
#         type: Utilization
#     type: Resource
#   minReplicas: 2
#   scaleTargetRef: ...
```

À l'examen, cette ligne sans `--dry-run` suffit. En production, le HPA vit dans Git, avec son `behavior` écrit en clair.

### 3.2 Le manifeste de production

```bash
cat > hpa.yaml <<'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: simulateur-credit
  namespace: hpa-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: simulateur-credit
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      selectPolicy: Max
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 4
          periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 60
      selectPolicy: Max
      policies:
        - type: Pods
          value: 2
          periodSeconds: 15
EOF
kubectl apply -f hpa.yaml
# Attendu : horizontalpodautoscaler.autoscaling/simulateur-credit created

kubectl rollout status deployment/simulateur-credit --timeout=120s
kubectl get deploy simulateur-credit
# Attendu : READY 2/2, le HPA a appliqué minReplicas

timeout 120 sh -c 'until kubectl get hpa simulateur-credit -o jsonpath="{.status.currentMetrics[0].resource.current.averageUtilization}" | grep -q .; do sleep 5; done'
kubectl get hpa simulateur-credit
# Attendu :
# NAME                REFERENCE                      TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
# simulateur-credit   Deployment/simulateur-credit   cpu: 4%/50%   2         10        2          ...
# (quelques % au repos)
```

| Réglage de `behavior`              | Montée                              | Descente                                  |
|------------------------------------|-------------------------------------|-------------------------------------------|
| `stabilizationWindowSeconds`       | 0 : réagit au premier cycle         | 60 s ici, 300 s par défaut : garde la recommandation la plus haute de la fenêtre |
| `policies`                         | au plus x2 ou +4 Pods par 15 s, la plus grande (`Max`) | au plus 2 Pods par 15 s       |

Le `scaleUp` écrit ici reprend les valeurs par défaut de Kubernetes : les écrire rend le comportement lisible dans Git. Le `scaleDown` est raccourci pour le lab ; en production, gardez une fenêtre de 5 à 10 minutes.

## Partie 4. Incident, un HPA en unknown

Scénario : l'équipe API ajoute un sidecar de journalisation à son service de calcul des intérêts, sans bloc `resources`.

```bash
cat > api-interets.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-interets
  namespace: hpa-prod
  labels:
    app: api-interets
spec:
  selector:
    matchLabels:
      app: api-interets
  template:
    metadata:
      labels:
        app: api-interets
    spec:
      containers:
        - name: api
          image: registry.k8s.io/hpa-example:latest
          imagePullPolicy: IfNotPresent
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 300m
              memory: 128Mi
        - name: journal
          image: busybox:1.36
          command: ["sh", "-c", "trap 'exit 0' TERM; while true; do sleep 1; done"]
EOF
kubectl apply -f api-interets.yaml
kubectl autoscale deployment api-interets --cpu=60% --min=2 --max=5
kubectl rollout status deployment/api-interets --timeout=120s

sleep 60; kubectl get hpa api-interets
# Attendu : TARGETS cpu: <unknown>/60%, REPLICAS 2
```

Une minute après, le HPA ne sait toujours rien. Il a quand même appliqué `minReplicas` : 2 réplicas.

```bash
kubectl describe hpa api-interets | sed -n '/^Conditions:/,/^Events:/p'
# Attendu :
#   AbleToScale    True    SucceededGetScale        the HPA controller was able to get the target's current scale
#   ScaledToZero   False   NotScaledToZero          the HPA controller did not scale the workload to zero
#   ScalingActive  False   FailedGetResourceMetric  the HPA was unable to compute the replica count: failed to get cpu utilization: missing request for cpu in container journal of Pod api-interets-...
```

L'utilisation d'un Pod se calcule sur la somme des requests de tous ses conteneurs. Un seul conteneur sans `requests.cpu` rend le calcul impossible pour tout le Pod.

```bash
kubectl set resources deployment api-interets -c journal --requests=cpu=10m,memory=16Mi --limits=cpu=50m,memory=32Mi
kubectl rollout status deployment/api-interets --timeout=120s

timeout 120 sh -c 'until kubectl get hpa api-interets -o jsonpath="{.status.currentMetrics[0].resource.current.averageUtilization}" | grep -q .; do sleep 5; done'
kubectl get hpa api-interets
# Attendu : TARGETS cpu: quelques %/60%, REPLICAS 2

kubectl get hpa api-interets -o jsonpath='{.status.conditions[?(@.type=="ScalingActive")].status} {.status.conditions[?(@.type=="ScalingActive")].reason}{"\n"}'
# Attendu : True ValidMetricFound
```

| Message dans `kubectl describe hpa`                         | Cause                                         |
|-------------------------------------------------------------|-----------------------------------------------|
| `missing request for cpu in container X`                    | Un conteneur sans `requests.cpu`, sidecar compris |
| `unable to get metrics for resource cpu: no metrics returned` | Pods trop récents, ou metrics-server en panne |
| `the HPA controller was unable to get the target's current scale` | `scaleTargetRef` faux (nom, kind)        |

Le service des intérêts n'est pas l'objet de la suite : supprimez-le.

```bash
kubectl delete hpa api-interets
kubectl delete -f api-interets.yaml
```

## Partie 5. Le budget du namespace

L'équipe plateforme pose un quota sur le namespace : 1300m de requests CPU, soit 6 Pods du simulateur et les 3 Pods du générateur de charge.

```bash
cat > quota.yaml <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: budget-credit
  namespace: hpa-prod
spec:
  hard:
    requests.cpu: 1300m
    pods: "20"
EOF
kubectl wait --for=delete pod -l app=api-interets --timeout=60s
kubectl apply -f quota.yaml
# Attendu : resourcequota/budget-credit created

sleep 5; kubectl describe resourcequota budget-credit
# Attendu :
# Resource      Used  Hard
# --------      ----  ----
# pods          2     20
# requests.cpu  400m  1300m
```

| Pods         | Request CPU par Pod | Total     |
|--------------|---------------------|-----------|
| simulateur   | 200m                | 200m x N  |
| charge       | 20m                 | 20m x 3   |

Avec 1300m, le simulateur ne dépasse pas 6 Pods : 6 x 200m + 3 x 20m = 1260m, un septième dépasserait. Le HPA, lui, autorise jusqu'à 10.

## Partie 6. Montée en charge

### 6.1 Lancer la charge

Terminal 2 :

```bash
kubectl get hpa simulateur-credit -w
```

Terminal 1 : trois clients qui enchaînent les requêtes sans pause.

```bash
cat > charge.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: charge
  namespace: hpa-prod
  labels:
    app: charge
spec:
  replicas: 3
  selector:
    matchLabels:
      app: charge
  template:
    metadata:
      labels:
        app: charge
    spec:
      containers:
        - name: client
          image: busybox:1.36
          command: ["sh", "-c", "trap 'exit 0' TERM; while true; do wget -q -O- http://simulateur-credit > /dev/null; done"]
          resources:
            requests:
              cpu: 20m
              memory: 16Mi
            limits:
              cpu: 100m
              memory: 32Mi
EOF
kubectl apply -f charge.yaml
kubectl rollout status deployment/charge --timeout=60s
# Attendu : deployment "charge" successfully rolled out
```

### 6.2 Le quota freine le HPA

```bash
timeout 240 sh -c 'until [ "$(kubectl get deploy simulateur-credit -o jsonpath="{.spec.replicas}")" -ge 7 ]; do sleep 5; done'
sleep 20
kubectl get hpa simulateur-credit
# Attendu : TARGETS cpu: au-dessus de 50 %, REPLICAS N entre 7 et 10

kubectl get deploy simulateur-credit
# Attendu : READY 6/N, le même N

kubectl get events --field-selector reason=FailedCreate --sort-by=.lastTimestamp -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | tail -1
# Attendu : (combined from similar events): Error creating: pods "simulateur-credit-..." is forbidden: exceeded quota: budget-credit, requested: requests.cpu=200m, used: requests.cpu=1260m, limited: requests.cpu=1300m

kubectl describe hpa simulateur-credit | sed -n '/^Events:/,$p' | grep SuccessfulRescale
# Attendu :
# Normal  SuccessfulRescale  ...  New size: 2; reason: Current number of replicas below Spec.MinReplicas
# Normal  SuccessfulRescale  ...  New size: N; reason: cpu resource utilization (percentage of request) above target
```

Le HPA a fait son travail : il a écrit un nombre de réplicas supérieur à 6 dans le Deployment. Le ReplicaSet ne peut pas créer les Pods en plus, le quota les refuse. Le HPA n'affiche aucune erreur : sa colonne `REPLICAS` montre le `spec.replicas` du Deployment lu au dernier cycle, pas les Pods qui existent. Seul le Deployment montre l'écart, avec `READY 6/N`.

Calcul du HPA : `réplicas voulus = ceil(Pods mesurés x utilisation mesurée / cible)`. Par exemple, 6 Pods à 110 % donnent `ceil(6 x 110 / 50) = 14`, ramené à `maxReplicas` 10. La valeur écrite est souvent plus basse que ce calcul : les politiques `behavior.scaleUp` limitent le pas de chaque montée, et les Pods pas encore prêts comptent pour 0 %. Le HPA ne bouge pas tant que le rapport mesure / cible reste entre 0,9 et 1,1.

### 6.3 Le plafond maxReplicas

L'équipe plateforme relève le budget à 2100m.

```bash
sed -i 's|requests.cpu: 1300m|requests.cpu: 2100m|' quota.yaml
kubectl apply -f quota.yaml
# Attendu : resourcequota/budget-credit configured

timeout 240 sh -c 'until [ "$(kubectl get hpa simulateur-credit -o jsonpath="{.status.currentReplicas}")" -ge 10 ]; do sleep 5; done'
kubectl rollout status deployment/simulateur-credit --timeout=180s
# Attendu : deployment "simulateur-credit" successfully rolled out

kubectl wait --for=condition=ScalingLimited hpa/simulateur-credit --timeout=180s
# Attendu : horizontalpodautoscaler.autoscaling/simulateur-credit condition met

kubectl get hpa simulateur-credit
# Attendu : TARGETS cpu: au-dessus de 55 %, REPLICAS 10

kubectl describe hpa simulateur-credit | sed -n '/^Conditions:/,/^Events:/p'
# Attendu :
#   AbleToScale     True    ...
#   ScaledToZero    False   NotScaledToZero   the HPA controller did not scale the workload to zero
#   ScalingActive   True    ValidMetricFound  the HPA was able to successfully calculate a replica count from cpu resource utilization (percentage of request)
#   ScalingLimited  True    TooManyReplicas   the desired replica count is more than the maximum replica count
```

La boucle `until` attend que le HPA ait relu 10 réplicas à un cycle suivant. Lancées trop tôt, les commandes de lecture peuvent encore montrer `REPLICAS 9` et `AbleToScale` avec la raison `SucceededRescale` : le HPA vient d'écrire 10 et ne l'a pas encore constaté.

`kubectl wait` attend n'importe quelle condition d'un objet, pas seulement celles des Pods. Juste après la montée, `ScalingLimited` peut rester un moment à `False DesiredWithinRange` : les nouveaux Pods ne sont pas encore mesurés, et le HPA les compte à 0 % pour décider d'une montée.

`ScalingLimited True` avec `TooManyReplicas` : le HPA voudrait plus de 10 Pods. En production, cette condition qui dure est une alerte de sous-dimensionnement : relever `maxReplicas`, le quota et la capacité des nœuds ensemble.

| Ce qui limite le HPA | Où le voir                                       |
|----------------------|--------------------------------------------------|
| `maxReplicas`        | `ScalingLimited True`, raison `TooManyReplicas`  |
| ResourceQuota        | Deployment `READY` inférieur à `spec.replicas`, événements `FailedCreate` |
| Capacité des nœuds   | Pods en `Pending`, `FailedScheduling ... Insufficient cpu` |

## Partie 7. Deux maîtres pour spec.replicas

Scénario : pendant le pic, un collègue réapplique l'ancien manifeste du dépôt Git, qui contient `replicas: 2`.

```bash
sed 's|^spec:|spec:\n  replicas: 2|' simulateur-deploy.yaml > ancien-manifeste.yaml
grep -A1 '^spec:' ancien-manifeste.yaml
# Attendu :
# spec:
#   replicas: 2

kubectl apply -f ancien-manifeste.yaml
kubectl get deploy simulateur-credit -o jsonpath='{.spec.replicas}{"\n"}'
# Attendu : 2

timeout 120 sh -c 'until [ "$(kubectl get deploy simulateur-credit -o jsonpath="{.spec.replicas}")" -ge 10 ]; do sleep 5; done'
kubectl get deploy simulateur-credit -o jsonpath='{.spec.replicas}{"\n"}'
# Attendu : 10, en moins de deux minutes

kubectl describe hpa simulateur-credit | sed -n '/^Events:/,$p' | grep SuccessfulRescale | tail -1
# Attendu : New size: 10; reason: cpu resource utilization (percentage of request) above target
```

Le `apply` a supprimé 8 Pods en plein pic. Le HPA a réagi au cycle suivant, mais il remonte par paliers, en attendant que les nouveaux Pods soient prêts et mesurés : pendant plus d'une minute, le service a tourné avec une fraction de sa capacité.

La dernière configuration appliquée contient maintenant `replicas: 2`. Si vous appliquez directement le bon manifeste, sans `replicas`, `kubectl apply` considère que le champ a été retiré et le supprime : le Deployment repasse à 1 réplica, la valeur par défaut. Remettez d'abord l'annotation en accord avec le fichier :

```bash
kubectl apply set-last-applied -f simulateur-deploy.yaml
kubectl apply -f simulateur-deploy.yaml
# Attendu : deployment.apps/simulateur-credit unchanged ou configured

kubectl get deploy simulateur-credit -o jsonpath='{.spec.replicas}{"\n"}'
# Attendu : 10
```

> **Bonne pratique.** Retirez `replicas` du manifeste de tout Deployment piloté par un HPA. Pour le retirer d'un objet déjà géré par `kubectl apply`, passez par `kubectl apply set-last-applied` (ou `edit-last-applied`) avant le premier `apply` sans le champ.

## Partie 8. Fin de charge et descente

```bash
kubectl delete -f charge.yaml
# Attendu : deployment.apps "charge" deleted from hpa-prod namespace

date +%T
timeout 300 sh -c 'until [ "$(kubectl get hpa simulateur-credit -o jsonpath="{.status.currentReplicas}")" -le 2 ]; do sleep 10; done'
date +%T
# Attendu : 2 à 3 minutes entre les deux heures

kubectl describe hpa simulateur-credit | sed -n '/^Events:/,$p' | grep 'below target'
# Attendu : des lignes New size: 8, puis 6, 4 et 2; reason: All metrics below target
# Les dernières peuvent être regroupées en une ligne (combined from similar events).
```

La descente commence après la fenêtre de 60 s, puis retire au plus 2 Pods toutes les 15 s. Le délai de mesure de metrics-server s'ajoute : la charge disparaît des métriques 15 à 30 s après l'arrêt des clients.

Sans `behavior`, la fenêtre de descente est de 300 s, puis le HPA peut retirer tous les Pods excédentaires d'un coup.

## Partie 9. Opérations courantes

Scénario : une campagne est annoncée pour demain 14 h. L'équipe veut 4 Pods chauds avant l'arrivée du trafic.

```bash
kubectl patch hpa simulateur-credit --type=merge -p '{"spec":{"minReplicas":4}}'
timeout 120 sh -c 'until [ "$(kubectl get hpa simulateur-credit -o jsonpath="{.status.currentReplicas}")" -ge 4 ]; do sleep 5; done'
kubectl get hpa simulateur-credit
# Attendu : MINPODS 4, REPLICAS 4

kubectl describe hpa simulateur-credit | sed -n '/^Events:/,$p' | grep SuccessfulRescale | tail -1
# Attendu : ... New size: 4; reason: Current number of replicas below Spec.MinReplicas
```

Pendant la clôture comptable, la descente doit être gelée :

```bash
kubectl patch hpa simulateur-credit --type=merge -p '{"spec":{"behavior":{"scaleDown":{"selectPolicy":"Disabled"}}}}'
kubectl get hpa simulateur-credit -o jsonpath='{.spec.behavior.scaleDown.selectPolicy}{"\n"}'
# Attendu : Disabled
```

Après l'événement, revenez au manifeste du dépôt :

```bash
kubectl apply -f hpa.yaml
kubectl get hpa simulateur-credit -o jsonpath='{.spec.minReplicas} {.spec.behavior.scaleDown.selectPolicy}{"\n"}'
# Attendu : 2 Max
```

| Besoin                       | À faire                                        | À éviter                                   |
|------------------------------|------------------------------------------------|--------------------------------------------|
| Plus de Pods pour un pic prévu | `patch hpa` sur `minReplicas`                | `kubectl scale` : le HPA annule au cycle suivant |
| Geler la descente            | `scaleDown.selectPolicy: Disabled`             | Supprimer le HPA                           |
| Arrêter l'application        | Supprimer le HPA, puis `kubectl scale --replicas=0` | `scale --replicas=0` seul : le HPA se met en pause sans le dire |

## Vérification finale

```bash
kubectl get hpa simulateur-credit -o jsonpath='{.spec.minReplicas} {.spec.maxReplicas} {.spec.metrics[0].resource.target.averageUtilization} {.spec.behavior.scaleDown.stabilizationWindowSeconds}{"\n"}'
# Attendu : 2 10 50 60

kubectl get hpa simulateur-credit -o jsonpath='{.status.conditions[?(@.type=="ScalingActive")].status}{"\n"}'
# Attendu : True

kubectl get deploy simulateur-credit -o jsonpath='{.spec.template.spec.containers[0].resources.requests.cpu}{"\n"}'
# Attendu : 200m

kubectl get resourcequota budget-credit -o jsonpath='{.spec.hard.requests\.cpu}{"\n"}'
# Attendu : 2100m

kubectl apply view-last-applied deployment simulateur-credit | grep -c replicas
# Attendu : 0
```

## Nettoyage

```bash
kubectl delete namespace hpa-prod
# Attendu : namespace "hpa-prod" deleted

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/hpa-prod

kubectl get ns hpa-prod
# Attendu : Error from server (NotFound): namespaces "hpa-prod" not found
```
