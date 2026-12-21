# Lab 04_05 Rolling update, canary et blue-green en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Les sondes](#partie-1-les-sondes)
  - [1.1 Écrire le manifeste](#11-écrire-le-manifeste)
  - [1.2 Livrer sans startupProbe](#12-livrer-sans-startupprobe)
  - [1.3 Diagnostiquer les redémarrages](#13-diagnostiquer-les-redémarrages)
  - [1.4 Ajouter la startupProbe](#14-ajouter-la-startupprobe)
- [Partie 2. Exposer et mesurer le trafic](#partie-2-exposer-et-mesurer-le-trafic)
- [Partie 3. Piloter un rollout](#partie-3-piloter-un-rollout)
  - [3.1 Lancer la livraison puis la suspendre](#31-lancer-la-livraison-puis-la-suspendre)
  - [3.2 Observer minReadySeconds](#32-observer-minreadyseconds)
  - [3.3 Contrôler le Deployment suspendu](#33-contrôler-le-deployment-suspendu)
  - [3.4 Reprendre et terminer](#34-reprendre-et-terminer)
- [Partie 4. progressDeadlineSeconds](#partie-4-progressdeadlineseconds)
  - [4.1 Livrer une version jamais prête](#41-livrer-une-version-jamais-prête)
  - [4.2 Délai client et délai serveur](#42-délai-client-et-délai-serveur)
  - [4.3 Diagnostiquer et revenir en arrière](#43-diagnostiquer-et-revenir-en-arrière)
- [Partie 5. Canary deployment](#partie-5-canary-deployment)
  - [5.1 Déployer le canary](#51-déployer-le-canary)
  - [5.2 Mesurer et ajuster la part du canary](#52-mesurer-et-ajuster-la-part-du-canary)
  - [5.3 Promouvoir le canary](#53-promouvoir-le-canary)
- [Partie 6. Blue-green deployment](#partie-6-blue-green-deployment)
  - [6.1 Déployer la version blue](#61-déployer-la-version-blue)
  - [6.2 Déployer et tester la version green](#62-déployer-et-tester-la-version-green)
  - [6.3 Basculer le trafic](#63-basculer-le-trafic)
  - [6.4 Revenir en arrière puis finaliser](#64-revenir-en-arrière-puis-finaliser)
- [Partie 7. PodDisruptionBudget](#partie-7-poddisruptionbudget)
  - [7.1 Créer le PDB](#71-créer-le-pdb)
  - [7.2 Simuler les évictions faites par un drain](#72-simuler-les-évictions-faites-par-un-drain)
  - [7.3 Ce que le PDB ne protège pas](#73-ce-que-le-pdb-ne-protège-pas)
- [Partie 8. Choisir une stratégie](#partie-8-choisir-une-stratégie)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- régler `startupProbe`, `readinessProbe` et `livenessProbe` pour une application qui démarre lentement ;
- piloter un rollout : `pause`, `resume`, `status` avec `--timeout`, lecture des conditions `Progressing` et `Available` ;
- expliquer et observer `minReadySeconds` et `progressDeadlineSeconds` ;
- mener un canary deployment avec deux Deployments derrière un même Service, puis le promouvoir ;
- mener un blue-green deployment : préparer la nouvelle version à côté, la tester, basculer le trafic, revenir en arrière en une commande ;
- protéger une application des évictions (drain de nœud) avec un PodDisruptionBudget, et connaître ses limites.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                              |
| Kubernetes            | v1.37.4, runtime CRI-O                                                  |
| Nœuds                 | 3 control-plane (taint `NoSchedule`) et 2 workers                       |
| Namespace du lab      | `rollout-prod`                                                          |
| Répertoire de travail | `~/rollout-prod`                                                        |
| Images pré-tirées     | `ghcr.io/stefanprodan/podinfo:6.7.0`, `6.7.1`, `6.8.0`, `busybox:1.36`  |
| Labs précédents       | 03_03 (manifeste de production, `rollout undo`) et 04_03 (zero downtime) |
| Durée                 | 90 minutes environ                                                      |

Deux applications podinfo sont utilisées : `paiement` (rolling update, canary, PDB) et `facture` (blue-green). podinfo expose `/version`, `/readyz` et `/healthz`. Dans ce lab, son démarrage est ralenti de 10 secondes pour simuler une application qui charge un cache.

Ouvrez deux terminaux sur `k8s-master-01`. Le terminal 1 lance les commandes, le terminal 2 sert à observer avec `-w`.

> Le cluster est partagé. Ne lancez ni `kubectl drain` ni `kubectl cordon` : la Partie 7 simule un drain sans toucher aux nœuds.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace rollout-prod
# Attendu : namespace/rollout-prod created

kubectl config set-context --current --namespace=rollout-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : rollout-prod

mkdir -p ~/rollout-prod && cd ~/rollout-prod
```

Dans le terminal 2, faites aussi `cd ~/rollout-prod`.

## Partie 1. Les sondes

Scénario : le service `paiement` met 10 secondes à démarrer. L'équipe a copié les probes d'un service qui démarre en une seconde.

### 1.1 Écrire le manifeste

```bash
cat > paiement-deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: paiement
  namespace: rollout-prod
  labels:
    app: paiement
  annotations:
    kubernetes.io/change-cause: "v1.1 : podinfo 6.7.0, startupProbe"
spec:
  replicas: 4
  revisionHistoryLimit: 5
  minReadySeconds: 5
  progressDeadlineSeconds: 60
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: paiement
      track: stable
  template:
    metadata:
      labels:
        app: paiement
        track: stable
    spec:
      containers:
        - name: web
          image: ghcr.io/stefanprodan/podinfo:6.7.0
          command: ["sh", "-c", "trap 'exit 143' TERM; echo 'chargement du cache (10 s)'; sleep 10 & wait; exec ./podinfo --port=9898"]
          ports:
            - name: http
              containerPort: 9898
          env:
            - name: PODINFO_UI_MESSAGE
              value: "paiement"
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 2
            failureThreshold: 15
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 2
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 3
            failureThreshold: 2
          lifecycle:
            preStop:
              sleep:
                seconds: 5
EOF
```

| Sonde            | Question posée                        | En cas d'échec                                         | Active                          |
|------------------|---------------------------------------|--------------------------------------------------------|---------------------------------|
| `startupProbe`   | L'application a-t-elle fini de démarrer ? | Redémarrage après `failureThreshold` échecs (ici 15 x 2 s = 30 s) | Au démarrage, puis s'arrête |
| `readinessProbe` | Peut-elle recevoir du trafic ?        | Pod retiré des endpoints du Service, pas de redémarrage | Après la startupProbe, en continu |
| `livenessProbe`  | Est-elle bloquée ?                    | Redémarrage du conteneur                               | Après la startupProbe, en continu |

La commande `trap ... sleep 10 & wait` n'existe que pour le lab : elle simule les 10 s de démarrage et rend la main immédiatement si le conteneur reçoit un SIGTERM. Une vraie application n'a pas besoin de ce wrapper.

Le `selector` contient `track: stable` : un second Deployment `track: canary` pourra partager le même Service sans que les deux Deployments se disputent les Pods (Partie 5).

### 1.2 Livrer sans startupProbe

Déployez d'abord la version livrée par l'équipe : le même fichier, sans le bloc `startupProbe`.

```bash
sed -e '/startupProbe:/,/failureThreshold: 15/d' \
    -e 's|change-cause: .*|change-cause: "v1 : podinfo 6.7.0, sans startupProbe"|' paiement-deploy.yaml \
  | kubectl apply -f -
# Attendu : deployment.apps/paiement created

kubectl rollout status deployment/paiement --timeout=30s
# Attendu : error: timed out waiting for the condition
```

### 1.3 Diagnostiquer les redémarrages

```bash
kubectl get pods -l app=paiement
# Attendu : 4 Pods 0/1, Running ou CrashLoopBackOff, RESTARTS à 1 ou plus

POD=$(kubectl get pods -l app=paiement -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod "$POD" | grep -E 'Unhealthy|Killing'
# Attendu (extrait) :
# Warning  Unhealthy  ...  Readiness probe failed: Get "http://<ip>:9898/readyz": ... connect: connection refused
# Warning  Unhealthy  ...  Liveness probe failed: Get "http://<ip>:9898/healthz": ... connect: connection refused
# Normal   Killing    ...  Container web failed liveness probe, will be restarted

kubectl logs "$POD" --previous
# Attendu, en première ligne : chargement du cache (10 s)
```

Sans startupProbe, readiness et liveness démarrent avec le conteneur. La liveness interroge `/healthz` toutes les 3 s et redémarre le conteneur après 2 échecs : il est tué vers 6 s, avant la fin de ses 10 s de démarrage. Le Pod n'est jamais prêt et le Deployment ne progresse pas.

Des lignes `Readiness probe failed: HTTP probe failed with statuscode: 503` peuvent aussi apparaître : pendant les 5 s du `preStop`, podinfo finit parfois de démarrer, puis se déclare non prêt en recevant SIGTERM.

> **Bonne pratique.** Ne compensez pas un démarrage lent par un grand `initialDelaySeconds` sur la liveness : il retarde aussi la détection d'un vrai blocage. Utilisez une `startupProbe`, qui suspend liveness et readiness jusqu'à son premier succès.

### 1.4 Ajouter la startupProbe

```bash
kubectl diff -f paiement-deploy.yaml | grep -E '^[-+] '
# Attendu :
# -    kubernetes.io/change-cause: 'v1 : podinfo 6.7.0, sans startupProbe'
# +    kubernetes.io/change-cause: 'v1.1 : podinfo 6.7.0, startupProbe'
# -  generation: 1
# +  generation: 2
# +        startupProbe:
# +          failureThreshold: 15
# +          httpGet:
# +            path: /healthz
# +            port: http
# +            scheme: HTTP
# +          periodSeconds: 2
# +          successThreshold: 1
# +          timeoutSeconds: 1

kubectl apply -f paiement-deploy.yaml
kubectl rollout status deployment/paiement
# Attendu, en 60 à 80 s :
# deployment "paiement" successfully rolled out

kubectl get pods -l app=paiement
# Attendu : 4 Pods 1/1 Running, RESTARTS 0 (un ancien Pod peut rester quelques secondes en Terminating)

POD=$(kubectl get pods -l app=paiement --no-headers | awk '$2=="1/1" && $3=="Running" {print $1; exit}')
kubectl describe pod "$POD" | grep -E 'Unhealthy|Killing'
# Attendu : quelques "Startup probe failed: ... connection refused" pendant les 10 s de démarrage,
#           aucune ligne Liveness ni Killing
```

Les échecs de la startupProbe pendant le démarrage sont normaux : elle tolère 15 échecs, soit 30 s. Le filtre `awk` écarte les Pods en `Terminating`, qui portent encore les événements de la version cassée.

Le diff montre aussi `scheme`, `successThreshold` et `timeoutSeconds`, absents du fichier : ce sont les valeurs par défaut ajoutées par le serveur.

> **Bonne pratique.** La liveness ne doit tester que le processus lui-même. Si elle dépend d'une base de données, une panne de la base redémarre tous les Pods en même temps.

## Partie 2. Exposer et mesurer le trafic

```bash
cat > paiement-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: paiement
  namespace: rollout-prod
spec:
  selector:
    app: paiement
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f paiement-svc.yaml
# Attendu : service/paiement created
```

Le Service sélectionne `app: paiement` seulement, sans `track` : il enverra du trafic aux Pods `stable` comme aux Pods `canary`.

Lancez le client témoin. Il interroge `/version` toutes les 0,5 s et affiche la version qui répond, ou `ECHEC`.

```bash
kubectl run trafic --image=busybox:1.36 --restart=Never --command -- sh -c '
trap "exit 0" TERM
while true; do
  v=$(wget -q -T 2 -O- http://paiement/version 2>/dev/null | grep "\"version\"" | cut -d"\"" -f4)
  echo "$(date +%T) ${v:-ECHEC}"
  sleep 0.5
done'

kubectl wait --for=condition=Ready pod/trafic --timeout=60s
# Attendu : pod/trafic condition met

sleep 5; kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.0, aucune ligne ECHEC
```

La commande `kubectl logs trafic --since=<durée> | awk '{print $2}' | sort | uniq -c` compte les réponses par version. Elle sert de contrôle à chaque étape.

## Partie 3. Piloter un rollout

Scénario : la version 6.7.1 part en production. Vous voulez valider le premier Pod sous trafic réel avant de remplacer les autres.

### 3.1 Lancer la livraison puis la suspendre

Terminal 2 :

```bash
kubectl get rs -l app=paiement -w
```

Terminal 1, en un seul bloc : la première lecture de `kubectl get deploy` doit suivre de près le passage du nouveau Pod à `Ready`.

```bash
sed -i -e 's|podinfo:6.7.0|podinfo:6.7.1|' \
       -e 's|change-cause: .*|change-cause: "v2 : podinfo 6.7.1"|' paiement-deploy.yaml

kubectl apply -f paiement-deploy.yaml
sleep 2
kubectl rollout pause deployment/paiement
kubectl wait --for=condition=Ready pod -l app=paiement --timeout=60s
kubectl get deploy paiement
sleep 6; kubectl get deploy paiement
# Attendu :
# deployment.apps/paiement configured
# deployment.apps/paiement paused
# pod/paiement-... condition met (5 lignes)
# NAME       READY   UP-TO-DATE   AVAILABLE   AGE
# paiement   5/4     1            4           ...
# NAME       READY   UP-TO-DATE   AVAILABLE   AGE
# paiement   5/4     1            5           ...
```

Avec `maxSurge: 1` et `maxUnavailable: 0`, le contrôleur crée un seul nouveau Pod et attend qu'il soit disponible avant d'aller plus loin. La pause, posée 2 s après l'`apply`, fige le rollout à ce Pod.

### 3.2 Observer minReadySeconds

Le nouveau Pod est `Ready` dès que sa readiness réussit (`READY 5/4`), mais il n'est compté `AVAILABLE` qu'après être resté prêt 5 s (`minReadySeconds`). Le rollout n'avance qu'en fonction des Pods disponibles : une version qui devient prête puis plante dans les 5 s ne remplace aucun ancien Pod.

```bash
kubectl get rs -l app=paiement -o wide
# Attendu : 3 ReplicaSets
#   6.7.1, le nouveau          DESIRED 1
#   6.7.0 avec startupProbe    DESIRED 4
#   6.7.0 sans startupProbe    DESIRED 0 (Partie 1.2, gardé pour l'historique)

sleep 15; kubectl logs trafic --since=15s | awk '{print $2}' | sort | uniq -c
# Attendu : environ 4 réponses 6.7.0 pour 1 réponse 6.7.1, aucune ligne ECHEC
```

Le nouveau Pod reçoit environ un cinquième du trafic : c'est un canary rudimentaire, dont la part dépend du nombre de Pods.

### 3.3 Contrôler le Deployment suspendu

```bash
kubectl rollout status deployment/paiement --timeout=5s; echo "code retour : $?"
# Attendu :
# Waiting for deployment "paiement" rollout to finish: 1 out of 4 new replicas have been updated...
# error: timed out waiting for the condition
# code retour : 1

kubectl get deploy paiement -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status} {.status.conditions[?(@.type=="Progressing")].reason}{"\n"}'
# Attendu : Unknown DeploymentPaused

kubectl rollout undo deployment/paiement
# Attendu, après un Warning sur last-applied-configuration :
# error: you cannot rollback a paused deployment; resume it first with 'kubectl rollout resume' and try again
```

| Pendant une pause                           | Comportement                                              |
|---------------------------------------------|-----------------------------------------------------------|
| Modification du template                    | Enregistrée, appliquée au `resume` en un seul rollout     |
| `kubectl scale`                             | Appliqué immédiatement                                    |
| `progressDeadlineSeconds`                   | Ne court pas, condition `Progressing` à `Unknown`         |
| `kubectl rollout undo`                      | Refusé, il faut d'abord `resume`                          |

### 3.4 Reprendre et terminer

Le Pod 6.7.1 répond sans erreur : la livraison continue.

```bash
kubectl rollout resume deployment/paiement
kubectl rollout status deployment/paiement
# Attendu : deployment.apps/paiement resumed
#           deployment "paiement" successfully rolled out

kubectl logs trafic --since=90s | awk '{print $2}' | sort | uniq -c
# Attendu : des lignes 6.7.0 et 6.7.1, aucune ligne ECHEC
```

Arrêtez la surveillance du terminal 2 avec `Ctrl+C`.

> **Bonne pratique.** Dans un pipeline, enchaînez toujours `kubectl rollout status --timeout=<durée>` après une livraison et testez son code retour. Sans `--timeout`, la commande peut attendre indéfiniment.

## Partie 4. progressDeadlineSeconds

Scénario : le pipeline livre la 6.8.0 avec une nouvelle configuration. L'application démarre mais ne se déclare jamais prête (dépendance indisponible, simulée par `PODINFO_UNREADY`).

### 4.1 Livrer une version jamais prête

```bash
kubectl patch deployment paiement --type=json -p '[
  {"op":"replace","path":"/spec/template/spec/containers/0/image","value":"ghcr.io/stefanprodan/podinfo:6.8.0"},
  {"op":"add","path":"/spec/template/spec/containers/0/env/-","value":{"name":"PODINFO_UNREADY","value":"true"}}]'
kubectl annotate deployment paiement kubernetes.io/change-cause="v3 : podinfo 6.8.0, nouvelle config" --overwrite
kubectl rollout status deployment/paiement --timeout=20s; echo "code retour : $?"
kubectl get deploy paiement -o jsonpath='{.status.conditions[?(@.type=="Progressing")].status} {.status.conditions[?(@.type=="Progressing")].reason}{"\n"}'
# Attendu :
# deployment.apps/paiement patched
# deployment.apps/paiement annotated
# Waiting for deployment "paiement" rollout to finish: 1 out of 4 new replicas have been updated...
# error: timed out waiting for the condition
# code retour : 1
# True ReplicaSetUpdated
```

Lancez ce bloc d'un seul tenant. Un seul `patch` pour l'image et la variable : un seul rollout, deux commandes `kubectl set` en déclencheraient deux. Au bout de 20 s, le client abandonne, mais côté serveur le rollout est toujours considéré en cours (`True ReplicaSetUpdated`).

### 4.2 Délai client et délai serveur

```bash
kubectl rollout status deployment/paiement; echo "code retour : $?"
# Attendu, 60 s environ après le patch :
# error: deployment "paiement" exceeded its progress deadline
# code retour : 1

kubectl describe deploy paiement | sed -n '/^Conditions:/,/^OldReplicaSets/p'
# Attendu :
# Conditions:
#   Type           Status  Reason
#   ----           ------  ------
#   Available      True    MinimumReplicasAvailable
#   Progressing    False   ProgressDeadlineExceeded
# OldReplicaSets:  paiement-... (0/0 replicas created), paiement-... (0/0 replicas created), paiement-... (4/4 replicas created)
```

| Délai                     | Porté par                 | Visible par                               |
|---------------------------|---------------------------|-------------------------------------------|
| `--timeout` de `rollout status` | le client kubectl   | la seule commande qui l'a lancé          |
| `progressDeadlineSeconds` | le Deployment, côté serveur | tout le monde : `kubectl`, CI/CD, Argo CD, supervision |

`progressDeadlineSeconds` mesure le temps écoulé sans progression (nouveau Pod créé, prêt ou disponible), pas la durée totale du rollout. Il ne déclenche aucun rollback.

### 4.3 Diagnostiquer et revenir en arrière

```bash
kubectl get pods -l app=paiement
# Attendu : 4 Pods 1/1 et 1 Pod 0/1 Running avec RESTARTS 0

POD=$(kubectl get pods -l app=paiement --no-headers | awk '$2=="0/1" {print $1; exit}')
kubectl describe pod "$POD" | grep -E 'Unhealthy|Killing'
# Attendu :
# Warning  Unhealthy  ...  Startup probe failed: ... connect: connection refused
# Warning  Unhealthy  ...  Readiness probe failed: HTTP probe failed with statuscode: 503
# Aucune ligne Killing : la liveness réussit, le conteneur n'est pas redémarré.

kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.1, aucune ligne ECHEC
```

```bash
kubectl rollout undo deployment/paiement
kubectl rollout status deployment/paiement
# Attendu, après le Warning sur last-applied-configuration :
# deployment.apps/paiement rolled back
# deployment "paiement" successfully rolled out

kubectl diff -f paiement-deploy.yaml; echo "code retour diff : $?"
# Attendu : code retour diff : 0 (le cluster est revenu à l'état du fichier)
```

## Partie 5. Canary deployment

Scénario : la 6.8.0 est corrigée. Avant de la livrer à tous, l'équipe l'expose à une petite part du trafic, pour une durée choisie, avec un retour arrière immédiat.

Le canary est un second Deployment : mêmes labels `app: paiement`, label `track: canary`, une seule réplique. Le Service sélectionne les deux Deployments.

```yaml
# Deployment paiement : ses Pods uniquement
selector:
  matchLabels:
    app: paiement
    track: stable
---
# Deployment paiement-canary : ses Pods uniquement
selector:
  matchLabels:
    app: paiement
    track: canary
---
# Service paiement : les Pods des deux Deployments
selector:
  app: paiement
```

Les selectors des deux Deployments ne se recouvrent pas : chacun gère ses propres Pods.

### 5.1 Déployer le canary

Générez le manifeste du canary à partir de celui de production :

```bash
sed -e 's|^  name: paiement$|  name: paiement-canary|' \
    -e 's|track: stable|track: canary|' \
    -e 's|replicas: 4|replicas: 1|' \
    -e 's|podinfo:6.7.1|podinfo:6.8.0|' \
    -e 's|change-cause: .*|change-cause: "canary : podinfo 6.8.0"|' \
    paiement-deploy.yaml > paiement-canary.yaml

diff paiement-deploy.yaml paiement-canary.yaml
# Attendu : 6 lignes modifiées : name, change-cause, replicas, les deux labels track, image

kubectl apply -f paiement-canary.yaml
kubectl rollout status deployment/paiement-canary
# Attendu : deployment.apps/paiement-canary created
#           deployment "paiement-canary" successfully rolled out

kubectl get pods -l app=paiement -L track
# Attendu : 4 Pods TRACK stable et 1 Pod TRACK canary, tous 1/1

kubectl get endpointslices -l kubernetes.io/service-name=paiement
# Attendu : ENDPOINTS <ip>,<ip>,<ip> + 2 more... (5 Pods)
```

### 5.2 Mesurer et ajuster la part du canary

```bash
sleep 20; kubectl logs trafic --since=20s | awk '{print $2}' | sort | uniq -c
# Attendu : environ 20 % de 6.8.0 (1 Pod sur 5), aucune ligne ECHEC

kubectl get pods -l track=canary
# Attendu : RESTARTS 0
```

La part du canary est le rapport du nombre de Pods. Pour l'augmenter, scalez le canary :

```bash
kubectl scale deployment paiement-canary --replicas=2
kubectl rollout status deployment/paiement-canary
sleep 20; kubectl logs trafic --since=20s | awk '{print $2}' | sort | uniq -c
# Attendu : environ un tiers de 6.8.0 (2 Pods sur 6), aucune ligne ECHEC
```

| Décision           | Commande                                                   | Effet                               |
|--------------------|------------------------------------------------------------|-------------------------------------|
| Abandonner         | `kubectl delete -f paiement-canary.yaml`                   | 100 % du trafic sur stable, immédiat |
| Augmenter la part  | `kubectl scale deployment paiement-canary --replicas=N`    | N Pods canary sur 4 + N             |
| Promouvoir         | nouvelle image dans `paiement-deploy.yaml`, puis suppression du canary | rolling update de stable |

> **Bonne pratique.** Pour une part fine (1 %, 5 %) ou un routage par en-tête, le nombre de Pods ne suffit pas : utilisez les poids de la Gateway API, Argo Rollouts ou Flagger.

### 5.3 Promouvoir le canary

Le canary répond sans erreur : la 6.8.0 devient la version stable.

```bash
sed -i -e 's|podinfo:6.7.1|podinfo:6.8.0|' \
       -e 's|change-cause: .*|change-cause: "v3.1 : podinfo 6.8.0, validée en canary"|' paiement-deploy.yaml

kubectl apply -f paiement-deploy.yaml
kubectl rollout status deployment/paiement
# Attendu : deployment "paiement" successfully rolled out

kubectl delete -f paiement-canary.yaml
# Attendu : deployment.apps "paiement-canary" deleted from rollout-prod namespace

sleep 20; kubectl logs trafic --since=10s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.8.0, aucune ligne ECHEC

kubectl get deploy -l app=paiement
# Attendu : paiement 4/4. Le Deployment paiement-canary n'existe plus.
```

## Partie 6. Blue-green deployment

Scénario : la 6.8.0 du service `facture` change le format de ses réponses. Les clients ne doivent jamais recevoir un mélange des deux versions : on bascule tout le trafic d'un coup.

Deux Deployments complets tournent côte à côte : `facture-blue` (version en production) et `facture-green` (nouvelle version). Le Service choisit la couleur par son selector.

```yaml
# Service facture avant la bascule      # Service facture après la bascule
selector:                               # selector:
  app: facture                          #   app: facture
  slot: blue                            #   slot: green
```

### 6.1 Déployer la version blue

```bash
cat > facture-blue.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: facture-blue
  namespace: rollout-prod
  labels:
    app: facture
    slot: blue
spec:
  replicas: 3
  minReadySeconds: 5
  progressDeadlineSeconds: 60
  selector:
    matchLabels:
      app: facture
      slot: blue
  template:
    metadata:
      labels:
        app: facture
        slot: blue
    spec:
      containers:
        - name: web
          image: ghcr.io/stefanprodan/podinfo:6.7.1
          command: ["sh", "-c", "trap 'exit 143' TERM; echo 'chargement du cache (10 s)'; sleep 10 & wait; exec ./podinfo --port=9898"]
          ports:
            - name: http
              containerPort: 9898
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 2
            failureThreshold: 15
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 2
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 3
            failureThreshold: 2
          lifecycle:
            preStop:
              sleep:
                seconds: 5
EOF

cat > facture-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: facture
  namespace: rollout-prod
spec:
  selector:
    app: facture
    slot: blue
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: v1
kind: Service
metadata:
  name: facture-preview
  namespace: rollout-prod
spec:
  selector:
    app: facture
    slot: green
  ports:
    - name: http
      port: 80
      targetPort: http
EOF

kubectl apply -f facture-blue.yaml -f facture-svc.yaml
kubectl rollout status deployment/facture-blue
# Attendu : deployment.apps/facture-blue created
#           service/facture created
#           service/facture-preview created
#           deployment "facture-blue" successfully rolled out
```

Le Service `facture` sert la production. Le Service `facture-preview` vise la couleur inactive, pour tester une version avant de lui donner du trafic.

Lancez un second client témoin, sur `facture` :

```bash
kubectl run trafic-facture --image=busybox:1.36 --restart=Never --command -- sh -c '
trap "exit 0" TERM
while true; do
  v=$(wget -q -T 2 -O- http://facture/version 2>/dev/null | grep "\"version\"" | cut -d"\"" -f4)
  echo "$(date +%T) ${v:-ECHEC}"
  sleep 0.5
done'

kubectl wait --for=condition=Ready pod/trafic-facture --timeout=60s
sleep 5; kubectl logs trafic-facture --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.1, aucune ligne ECHEC
```

### 6.2 Déployer et tester la version green

```bash
sed -e 's|blue|green|g' -e 's|podinfo:6.7.1|podinfo:6.8.0|' facture-blue.yaml > facture-green.yaml

kubectl apply -f facture-green.yaml
kubectl rollout status deployment/facture-green
# Attendu : deployment "facture-green" successfully rolled out

kubectl get pods -l app=facture -L slot
# Attendu : 3 Pods SLOT blue et 3 Pods SLOT green, tous 1/1
```

Testez green par le Service de preview, depuis le client témoin :

```bash
kubectl exec trafic-facture -- wget -q -O- http://facture-preview/version; echo
# Attendu : un JSON qui contient "version": "6.8.0"

kubectl logs trafic-facture --since=30s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.1 : la production n'a pas changé
```

### 6.3 Basculer le trafic

```bash
kubectl patch service facture -p '{"spec":{"selector":{"slot":"green"}}}'
# Attendu : service/facture patched

kubectl get service facture -o jsonpath='{.spec.selector}{"\n"}'
# Attendu : {"app":"facture","slot":"green"}

kubectl get endpointslices -l kubernetes.io/service-name=facture -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{"\n"}{end}'
# Attendu : les 3 Pods facture-green-...

sleep 10; kubectl logs trafic-facture --since=40s | awk '{print $2}' | uniq -c
# Attendu : un bloc de lignes 6.7.1 puis un bloc de lignes 6.8.0, sans alternance, aucune ligne ECHEC
```

Sans `sort`, `uniq -c` compte les lignes consécutives : une seule transition prouve que les deux versions n'ont jamais été servies en alternance.

### 6.4 Revenir en arrière puis finaliser

Un client signale une anomalie sur la 6.8.0 : retour sur blue, qui tourne toujours.

```bash
kubectl patch service facture -p '{"spec":{"selector":{"slot":"blue"}}}'
sleep 10; kubectl logs trafic-facture --since=5s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.1, aucune ligne ECHEC
```

Le retour arrière est immédiat : aucun Pod à recréer. L'anomalie est levée, la bascule est rejouée, puis blue est mis à zéro.

```bash
kubectl patch service facture -p '{"spec":{"selector":{"slot":"green"}}}'
kubectl scale deployment facture-blue --replicas=0
# Attendu : service/facture patched
#           deployment.apps/facture-blue scaled

kubectl get deploy -l app=facture
# Attendu : facture-blue 0/0, facture-green 3/3

sleep 10; kubectl logs trafic-facture --since=5s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.8.0, aucune ligne ECHEC
```

> **Bonne pratique.** Laissez l'ancienne couleur tourner tant que la nouvelle n'est pas validée : c'est ce qui rend le retour arrière immédiat. Une fois à 0, revenir demande de la scaler, d'attendre `rollout status`, puis de rebasculer ; basculer avant qu'elle soit prête laisse le Service sans endpoint. Reportez le selector final dans `facture-svc.yaml`, sinon le prochain `kubectl apply` rebascule sur blue.

## Partie 7. PodDisruptionBudget

Scénario : l'équipe infrastructure va vider les workers un par un pour une mise à jour. `kubectl drain` évince les Pods par l'API Eviction, qui respecte les PodDisruptionBudgets. Le service `paiement` ne doit jamais perdre plus d'un Pod à la fois.

### 7.1 Créer le PDB

```bash
cat > paiement-pdb.yaml <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: paiement
  namespace: rollout-prod
spec:
  maxUnavailable: 1
  unhealthyPodEvictionPolicy: AlwaysAllow
  selector:
    matchLabels:
      app: paiement
EOF
kubectl apply -f paiement-pdb.yaml
# Attendu : poddisruptionbudget.policy/paiement created

sleep 2; kubectl get pdb paiement
# Attendu :
# NAME       MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# paiement   N/A             1                 1                     2s
```

| Champ                                     | Rôle                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------|
| `maxUnavailable: 1`                       | Au plus un Pod indisponible à cause d'une éviction ; suit le nombre de réplicas |
| `unhealthyPodEvictionPolicy: AlwaysAllow` | Un Pod déjà en échec peut toujours être évincé : il ne bloque pas le drain |
| `selector`                                | Les Pods protégés, ici `app: paiement`                                   |

### 7.2 Simuler les évictions faites par un drain

La fonction `evict` envoie la même requête que `kubectl drain`, pour un seul Pod de votre namespace :

```bash
evict() {
  kubectl create --raw "/api/v1/namespaces/rollout-prod/pods/$1/eviction" -f - <<EOF
{"apiVersion":"policy/v1","kind":"Eviction","metadata":{"name":"$1"}}
EOF
}

P1=$(kubectl get pods -l app=paiement --no-headers | awk '$2=="1/1" && $3=="Running" {print $1}' | sed -n 1p)
P2=$(kubectl get pods -l app=paiement --no-headers | awk '$2=="1/1" && $3=="Running" {print $1}' | sed -n 2p)

evict "$P1"
# Attendu : {"kind":"Status","apiVersion":"v1","metadata":{},"status":"Success","code":201}

kubectl get pdb paiement
# Attendu : ALLOWED DISRUPTIONS 0 (le remplaçant de P1 démarre)

evict "$P2"
# Attendu : Error from server (TooManyRequests): Cannot evict pod as it would violate the pod's disruption budget.
```

Un drain réel réessaie cette éviction toutes les 5 s, jusqu'à ce que le remplaçant de P1 soit prêt.

```bash
kubectl rollout status deployment/paiement
# Attendu : deployment "paiement" successfully rolled out (4 Pods disponibles)

kubectl get pdb paiement
# Attendu : ALLOWED DISRUPTIONS 1

evict "$P2"
# Attendu : {"kind":"Status","apiVersion":"v1","metadata":{},"status":"Success","code":201}

kubectl rollout status deployment/paiement
kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.8.0, aucune ligne ECHEC
```

### 7.3 Ce que le PDB ne protège pas

`kubectl delete pod` n'utilise pas l'API Eviction : le PDB n'est pas consulté.

```bash
kubectl get pods -l app=paiement --no-headers | awk '$3=="Running" {print $1}' | head -2 | xargs kubectl delete pod --wait=false
# Attendu : deux lignes pod "paiement-..." deleted from rollout-prod namespace, aucun refus

sleep 2; kubectl get pdb paiement
# Attendu : ALLOWED DISRUPTIONS 0 (deux Pods indisponibles en même temps)

kubectl rollout status deployment/paiement
```

Le rolling update n'est pas concerné non plus : le contrôleur de Deployment supprime les Pods sans passer par l'API Eviction. Ce sont `maxSurge` et `maxUnavailable` qui protègent la livraison.

Un PDB trop strict bloque les maintenances :

```bash
kubectl patch pdb paiement --type=merge -p '{"spec":{"maxUnavailable":0}}'
sleep 2; kubectl get pdb paiement
# Attendu : MAX UNAVAILABLE 0, ALLOWED DISRUPTIONS 0

P1=$(kubectl get pods -l app=paiement --no-headers | awk '$2=="1/1" && $3=="Running" {print $1}' | sed -n 1p)
evict "$P1"
# Attendu : Error from server (TooManyRequests): Cannot evict pod as it would violate the pod's disruption budget.

kubectl apply -f paiement-pdb.yaml
sleep 2; kubectl get pdb paiement
# Attendu : MAX UNAVAILABLE 1, ALLOWED DISRUPTIONS 1
```

Avec `maxUnavailable: 0` (ou `minAvailable` égal au nombre de réplicas), aucun drain ne peut vider le nœud : l'opération reste bloquée jusqu'à intervention manuelle.

> **Bonne pratique.** Un PDB par application critique, avec au moins 2 réplicas et `ALLOWED DISRUPTIONS` à 1 ou plus en régime normal. Préférez `maxUnavailable` à `minAvailable` : la valeur reste juste quand le nombre de réplicas change.

## Partie 8. Choisir une stratégie

| Stratégie                    | Mise en œuvre                                    | Deux versions servies ensemble | Retour arrière                  | Ressources en plus       |
|------------------------------|--------------------------------------------------|--------------------------------|---------------------------------|--------------------------|
| RollingUpdate                | Un Deployment, `maxSurge` / `maxUnavailable`     | Oui, pendant le rollout        | `rollout undo`, un rollout      | `maxSurge` Pods          |
| RollingUpdate avec pause     | `rollout pause` après le premier Pod             | Oui, part fixée par les Pods   | `resume` puis `undo`            | `maxSurge` Pods          |
| Canary                       | Deux Deployments, un Service commun              | Oui, part choisie              | Supprimer le canary, immédiat   | Pods du canary           |
| Blue-green                   | Deux Deployments, selector du Service            | Non, bascule d'un coup         | Rebasculer le selector, immédiat | Une seconde version complète |
| Recreate                     | `strategy.type: Recreate`                        | Non                            | `rollout undo`, avec coupure    | Aucune, mais coupure     |

## Vérification finale

```bash
kubectl get deploy
# Attendu : paiement 4/4, facture-blue 0/0, facture-green 3/3

kubectl get deploy paiement -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
# Attendu : ghcr.io/stefanprodan/podinfo:6.8.0

kubectl get deploy paiement -o jsonpath='{.spec.template.spec.containers[0].startupProbe.failureThreshold} {.spec.minReadySeconds} {.spec.progressDeadlineSeconds}{"\n"}'
# Attendu : 15 5 60

kubectl get service facture -o jsonpath='{.spec.selector}{"\n"}'
# Attendu : {"app":"facture","slot":"green"}

kubectl get pdb paiement -o jsonpath='{.spec.maxUnavailable} {.status.disruptionsAllowed}{"\n"}'
# Attendu : 1 1

kubectl diff -f paiement-deploy.yaml; echo "code retour diff : $?"
# Attendu : code retour diff : 0

kubectl logs trafic | grep -c ECHEC; kubectl logs trafic-facture | grep -c ECHEC
# Attendu : 0 et 0, sur l'ensemble du lab
```

## Nettoyage

```bash
kubectl delete namespace rollout-prod
# Attendu : namespace "rollout-prod" deleted

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/rollout-prod

kubectl get ns rollout-prod
# Attendu : Error from server (NotFound): namespaces "rollout-prod" not found
```
