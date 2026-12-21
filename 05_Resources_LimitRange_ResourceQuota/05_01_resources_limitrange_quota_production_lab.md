# Lab 05_01 Resources, LimitRange et ResourceQuota en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Requests, limits et classes QoS](#partie-1-requests-limits-et-classes-qos)
  - [1.1 Lire la capacité d'un nœud](#11-lire-la-capacité-dun-nœud)
  - [1.2 Trois Pods, trois classes QoS](#12-trois-pods-trois-classes-qos)
  - [1.3 Ce que le noyau applique](#13-ce-que-le-noyau-applique)
- [Partie 2. Dépassement mémoire et OOMKilled](#partie-2-dépassement-mémoire-et-oomkilled)
- [Partie 3. Limite CPU et throttling](#partie-3-limite-cpu-et-throttling)
  - [3.1 Mesurer le bridage](#31-mesurer-le-bridage)
  - [3.2 Redimensionner sans redémarrer](#32-redimensionner-sans-redémarrer)
- [Partie 4. Requests trop grosses et Pod en Pending](#partie-4-requests-trop-grosses-et-pod-en-pending)
- [Partie 5. ResourceQuota, le budget de l'équipe](#partie-5-resourcequota-le-budget-de-léquipe)
  - [5.1 Poser le quota](#51-poser-le-quota)
  - [5.2 Un Deployment sans resources est bloqué](#52-un-deployment-sans-resources-est-bloqué)
- [Partie 6. LimitRange, valeurs par défaut et garde-fous](#partie-6-limitrange-valeurs-par-défaut-et-garde-fous)
  - [6.1 Injecter des valeurs par défaut](#61-injecter-des-valeurs-par-défaut)
  - [6.2 Refuser les Pods hors cadre](#62-refuser-les-pods-hors-cadre)
- [Partie 7. Quota atteint](#partie-7-quota-atteint)
  - [7.1 Scaler au-delà du budget](#71-scaler-au-delà-du-budget)
  - [7.2 Rolling update bloqué par le quota](#72-rolling-update-bloqué-par-le-quota)
- [Partie 8. Quotas sur les objets](#partie-8-quotas-sur-les-objets)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- lire la capacité, l'allocatable et les réservations d'un nœud ;
- prévoir la classe QoS d'un Pod et retrouver dans le cgroup ce que le noyau applique ;
- reconnaître un `OOMKilled` et un conteneur bridé par sa limite CPU ;
- modifier les ressources d'un Pod en cours d'exécution, sans redémarrage ;
- diagnostiquer un Pod en `Pending` faute de ressources ;
- poser un ResourceQuota et un LimitRange sur le namespace d'une équipe ;
- diagnostiquer un Deployment bloqué par un quota, au démarrage comme pendant un rolling update.

## Prérequis

| Élément               | Valeur                                                          |
|-----------------------|-----------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                      |
| Kubernetes            | v1.37.4, runtime CRI-O, cgroups v2                              |
| Nœuds                 | 3 control-plane (taint `NoSchedule`) et 2 workers à 2 CPU       |
| metrics-server        | installé (`kubectl top` répond)                                 |
| Namespace du lab      | `ressources-prod`                                               |
| Répertoire de travail | `~/ressources-prod`                                             |
| Images                | `nginx:1.27`, `nginx:1.28`, `busybox:1.36`                      |
| Durée                 | 75 minutes environ                                              |

Scénario : l'équipe plateforme ouvre le namespace `ressources-prod` à l'équipe agences, qui y déploie l'application `guichet`. Avant de lui confier le namespace, vous vérifiez comment les ressources sont réservées, limitées et plafonnées.

Toutes les mesures passent par `kubectl` : les fichiers du cgroup sont lus depuis le conteneur, sans accès aux workers.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace ressources-prod
# Attendu : namespace/ressources-prod created

kubectl config set-context --current --namespace=ressources-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : ressources-prod

mkdir -p ~/ressources-prod && cd ~/ressources-prod
```

## Partie 1. Requests, limits et classes QoS

### 1.1 Lire la capacité d'un nœud

```bash
kubectl describe node k8s-worker-01 | sed -n '/^Capacity:/,/^System Info:/p'
# Attendu :
# Capacity:
#   cpu:                2
#   ...
#   memory:             3430972Ki
# Allocatable:
#   cpu:                2
#   ...
#   memory:             3328572Ki

kubectl describe node k8s-worker-01 | sed -n '/^Allocated resources:/,/^Events:/p'
# Attendu : la somme des requests et des limits des Pods déjà placés sur le nœud
```

| Valeur        | Signification                                                                     |
|---------------|-----------------------------------------------------------------------------------|
| `Capacity`    | Ce que la machine possède                                                         |
| `Allocatable` | Ce que le scheduler peut distribuer. Ici, 100Mi de mémoire en moins : le seuil d'éviction du kubelet |
| `Allocated`   | La somme des **requests** des Pods du nœud, pas leur consommation réelle          |

Le scheduler place un Pod si ses requests tiennent dans `Allocatable - Allocated`. La consommation réelle (`kubectl top`) n'entre pas dans ce calcul.

### 1.2 Trois Pods, trois classes QoS

```bash
cat > qos.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: best-effort
  namespace: ressources-prod
spec:
  containers:
    - name: web
      image: nginx:1.27
---
apiVersion: v1
kind: Pod
metadata:
  name: burstable
  namespace: ressources-prod
spec:
  containers:
    - name: web
      image: nginx:1.27
      resources:
        requests:
          cpu: 100m
          memory: 64Mi
        limits:
          memory: 128Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed
  namespace: ressources-prod
spec:
  containers:
    - name: web
      image: nginx:1.27
      resources:
        requests:
          cpu: 100m
          memory: 64Mi
        limits:
          cpu: 100m
          memory: 64Mi
EOF
kubectl apply -f qos.yaml
kubectl wait --for=condition=Ready pod --all --timeout=60s

kubectl get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
# Attendu :
# NAME          QOS
# best-effort   BestEffort
# burstable     Burstable
# guaranteed    Guaranteed
```

| Classe       | Règle                                                          | Sous pression mémoire du nœud |
|--------------|----------------------------------------------------------------|-------------------------------|
| `Guaranteed` | Chaque conteneur a requests = limits, en CPU et en mémoire     | Expulsé en dernier            |
| `Burstable`  | Au moins une request ou une limit, sans être Guaranteed        | Selon le dépassement de sa request |
| `BestEffort` | Aucune request, aucune limit, dans aucun conteneur             | Expulsé en premier            |

La classe se calcule sur tous les conteneurs du Pod : un seul sidecar sans resources suffit à faire passer un Pod de `Guaranteed` à `Burstable`.

### 1.3 Ce que le noyau applique

```bash
for p in best-effort burstable guaranteed; do
  echo "== $p"
  kubectl exec "$p" -- cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.weight
done
# Attendu :
# == best-effort
# max 100000
# max
# 1
# == burstable
# max 100000
# 134217728
# 17
# == guaranteed
# 10000 100000
# 67108864
# 17
```

| Champ du Pod      | Fichier du cgroup | Effet                                                                 |
|-------------------|-------------------|-----------------------------------------------------------------------|
| `limits.cpu`      | `cpu.max`         | `10000 100000` : 10 ms de CPU par période de 100 ms, soit 100m        |
| `requests.cpu`    | `cpu.weight`      | Part relative du CPU quand le nœud est saturé ; rien ne bride hors contention |
| `limits.memory`   | `memory.max`      | Plafond dur : au-delà, le noyau tue le processus                      |
| `requests.memory` | aucun             | Sert au scheduler et à l'ordre d'éviction, ne réserve rien dans le noyau |

> **Bonne pratique.** Pour un service critique, fixez la limit mémoire égale à la request : le Pod réserve ce qu'il peut consommer, et un nœud plein ne le tue pas par surprise.

## Partie 2. Dépassement mémoire et OOMKilled

Scénario : un traitement charge un fichier entier en mémoire et dépasse sa limit de 64Mi.

```bash
cat > oom.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: oom
  namespace: ressources-prod
spec:
  containers:
    - name: chargeur
      image: busybox:1.36
      command: ["sh", "-c", "tail /dev/zero"]
      resources:
        requests:
          cpu: 50m
          memory: 32Mi
        limits:
          cpu: 100m
          memory: 64Mi
EOF
kubectl apply -f oom.yaml
sleep 20; kubectl get pod oom
# Attendu : READY 0/1 ou 1/1, STATUS OOMKilled, Running ou CrashLoopBackOff, RESTARTS 1 ou plus

kubectl get pod oom -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason} {.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'
# Attendu : OOMKilled 137

kubectl describe pod oom | grep -A3 'Last State'
# Attendu :
#     Last State:     Terminated
#       Reason:       OOMKilled
#       Exit Code:    137
#       Started:      ...
```

`tail /dev/zero` lit un flux sans fin de ligne et garde tout en mémoire. Quand `memory.max` est atteint, le noyau tue le processus : code 137, soit 128 + 9 (SIGKILL). Le kubelet redémarre le conteneur, qui retombe dans la même boucle, avec un délai croissant (`CrashLoopBackOff`).

Le statut affiché alterne entre `OOMKilled`, `Running` et `CrashLoopBackOff` selon l'instant. Le champ `lastState.terminated.reason` garde la cause du dernier arrêt : c'est lui qu'il faut lire, et que la supervision doit surveiller.

| Arrêt          | Qui tue           | Où le voir                                        |
|----------------|-------------------|---------------------------------------------------|
| `OOMKilled`    | le noyau, le conteneur a dépassé sa limit | `lastState.terminated.reason`, code 137 |
| `Evicted`      | le kubelet, le nœud manque de mémoire     | Pod en `Failed`, raison `Evicted`, message `The node was low on resource: memory` |

## Partie 3. Limite CPU et throttling

Scénario : un service de calcul est lent alors que le nœud a du CPU libre.

### 3.1 Mesurer le bridage

```bash
cat > spin.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: spin
  namespace: ressources-prod
spec:
  containers:
    - name: calcul
      image: busybox:1.36
      command: ["sh", "-c", "while true; do :; done"]
      resources:
        requests:
          cpu: 50m
          memory: 16Mi
        limits:
          cpu: 100m
          memory: 32Mi
EOF
kubectl apply -f spin.yaml
kubectl wait --for=condition=Ready pod/spin --timeout=60s

kubectl exec spin -- cat /sys/fs/cgroup/cpu.max
# Attendu : 10000 100000

kubectl exec spin -- grep -E 'nr_periods|nr_throttled' /sys/fs/cgroup/cpu.stat
sleep 10
kubectl exec spin -- grep -E 'nr_periods|nr_throttled' /sys/fs/cgroup/cpu.stat
# Attendu : nr_throttled égal ou presque à nr_periods, les deux augmentent d'environ 100 en 10 s

timeout 120 sh -c 'until kubectl top pod spin >/dev/null 2>&1; do sleep 5; done'
kubectl top pod spin
# Attendu : CPU(cores) autour de 100m
```

La boucle voudrait un CPU entier. Le noyau la coupe à chaque période de 100 ms dès qu'elle a consommé ses 10 ms : `nr_throttled` compte ces périodes bridées. `kubectl top` montre 100m, la limit, et pas la demande réelle : un service bridé paraît calme dans les métriques de consommation.

### 3.2 Redimensionner sans redémarrer

Sur ce cluster, les ressources d'un Pod se modifient en place par la sous-ressource `resize`, sans recréer le Pod.

```bash
kubectl patch pod spin --subresource resize \
  -p '{"spec":{"containers":[{"name":"calcul","resources":{"limits":{"cpu":"200m"}}}]}}'
# Attendu : pod/spin patched

sleep 5
kubectl get pod spin
# Attendu : RESTARTS 0

kubectl exec spin -- cat /sys/fs/cgroup/cpu.max
# Attendu : 20000 100000

sleep 45; kubectl top pod spin
# Attendu : CPU(cores) autour de 200m
```

Le changement de classe QoS reste interdit :

```bash
kubectl patch pod guaranteed --subresource resize \
  -p '{"spec":{"containers":[{"name":"web","resources":{"limits":{"cpu":"200m"}}}]}}'
# Attendu : The Pod "guaranteed" is invalid: spec: Invalid value: "Guaranteed": Pod QOS Class may not change as a result of resizing
```

Passer la limit CPU à 200m en gardant la request à 100m ferait de ce Pod un `Burstable` : refusé.

> **Bonne pratique.** Le resize corrige un Pod, pas son Deployment : au prochain rollout, les Pods repartent avec les valeurs du template. Reportez toujours la valeur retenue dans le manifeste.

## Partie 4. Requests trop grosses et Pod en Pending

Scénario : un batch demande 3 CPU. Aucun worker n'en a autant.

```bash
cat > geant.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: geant
  namespace: ressources-prod
spec:
  containers:
    - name: batch
      image: nginx:1.27
      resources:
        requests:
          cpu: "3"
          memory: 64Mi
EOF
kubectl apply -f geant.yaml
sleep 5; kubectl get pod geant
# Attendu : STATUS Pending

kubectl describe pod geant | sed -n '/^Events:/,$p'
# Attendu :
# Warning  FailedScheduling  ...  default-scheduler  0/5 nodes are available: 2 Insufficient cpu, 3 node(s) had untolerated taint(s). preemption: 0/5 nodes are available: 5 Preemption is not helpful for scheduling.
```

Le message se lit nœud par nœud : 2 workers sans assez de CPU allouable, 3 control-planes refusés par leur taint. La somme fait toujours le nombre de nœuds. La préemption ne servirait à rien : même en expulsant tous les Pods d'un worker, 3 CPU n'y tiennent pas.

```bash
kubectl delete pod geant
```

## Partie 5. ResourceQuota, le budget de l'équipe

### 5.1 Poser le quota

Videz d'abord le namespace : le quota s'applique aux créations, et les Pods de test fausseraient sa consommation.

```bash
kubectl delete pod --all
kubectl get pods
# Attendu : No resources found in ressources-prod namespace.
```

```bash
cat > quota.yaml <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: budget-agences
  namespace: ressources-prod
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
    pods: "5"
    services.nodeports: "0"
    services.loadbalancers: "0"
EOF
kubectl apply -f quota.yaml
# Attendu : resourcequota/budget-agences created

kubectl describe resourcequota budget-agences
# Attendu :
# Resource                Used  Hard
# --------                ----  ----
# limits.cpu              0     2
# limits.memory           0     2Gi
# pods                    0     5
# requests.cpu            0     1
# requests.memory         0     1Gi
# services.loadbalancers  0     0
# services.nodeports      0     0
```

### 5.2 Un Deployment sans resources est bloqué

L'équipe agences livre son premier manifeste, sans bloc `resources`.

```bash
cat > guichet.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guichet
  namespace: ressources-prod
  labels:
    app: guichet
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: guichet
  template:
    metadata:
      labels:
        app: guichet
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
EOF
kubectl apply -f guichet.yaml
kubectl rollout status deployment/guichet --timeout=20s
# Attendu : error: timed out waiting for the condition

kubectl get deploy,rs -l app=guichet
# Attendu : deployment READY 0/3, replicaset DESIRED 3 CURRENT 0

kubectl get events --field-selector reason=FailedCreate -o jsonpath='{.items[0].message}{"\n"}'
# Attendu : Error creating: pods "guichet-..." is forbidden: failed quota: budget-agences: must specify limits.cpu for: nginx; limits.memory for: nginx; requests.cpu for: nginx; requests.memory for: nginx
```

Dès qu'un quota porte sur `requests.cpu` ou `limits.memory`, chaque Pod du namespace doit déclarer ces valeurs. Le refus a lieu à l'admission : aucun Pod n'existe, `kubectl get pods` est vide, et l'erreur n'apparaît que dans les événements du ReplicaSet.

## Partie 6. LimitRange, valeurs par défaut et garde-fous

### 6.1 Injecter des valeurs par défaut

```bash
cat > limites.yaml <<'EOF'
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-agences
  namespace: ressources-prod
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 100m
        memory: 64Mi
      default:
        cpu: 200m
        memory: 128Mi
      min:
        cpu: 10m
        memory: 16Mi
      max:
        cpu: "1"
        memory: 512Mi
      maxLimitRequestRatio:
        cpu: "4"
EOF
kubectl apply -f limites.yaml
# Attendu : limitrange/limites-agences created

kubectl describe limitrange limites-agences
# Attendu :
# Type        Resource  Min   Max    Default Request  Default Limit  Max Limit/Request Ratio
# ----        --------  ---   ---    ---------------  -------------  -----------------------
# Container   cpu       10m   1      100m             200m           4
# Container   memory    16Mi  512Mi  64Mi             128Mi          -
```

| Champ                  | Effet à la création d'un conteneur                      |
|------------------------|---------------------------------------------------------|
| `defaultRequest`       | Request injectée si absente                             |
| `default`              | Limit injectée si absente                               |
| `min` / `max`          | Refus si une request est sous `min` ou une limit au-dessus de `max` |
| `maxLimitRequestRatio` | Refus si limit / request dépasse le ratio               |

Le LimitRange n'agit qu'à la création des Pods. Le ReplicaSet bloqué réessaie de lui-même, avec un délai croissant entre deux essais : il crée ses Pods dès l'essai suivant, sans autre action.

```bash
kubectl rollout status deployment/guichet --timeout=120s
# Attendu : deployment "guichet" successfully rolled out

kubectl get pods -l app=guichet -o jsonpath='{.items[0].spec.containers[0].resources}{"\n"}'
# Attendu : {"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"100m","memory":"64Mi"}}

kubectl get pods -l app=guichet -o jsonpath='{.items[0].metadata.annotations.kubernetes\.io/limit-ranger}{"\n"}'
# Attendu : LimitRanger plugin set: cpu, memory request for container nginx; cpu, memory limit for container nginx

kubectl describe resourcequota budget-agences | grep -E 'pods|requests|limits'
# Attendu :
# limits.cpu              600m   2
# limits.memory           384Mi  2Gi
# pods                    3      5
# requests.cpu            300m   1
# requests.memory         192Mi  1Gi
```

L'annotation `kubernetes.io/limit-ranger` indique les valeurs injectées : c'est la première chose à lire quand un Pod a des ressources que personne n'a écrites.

### 6.2 Refuser les Pods hors cadre

L'équipe soumet trois Pods mal dimensionnés.

```bash
cat > refus.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: trop-gros
  namespace: ressources-prod
spec:
  containers:
    - name: web
      image: nginx:1.27
      resources:
        limits:
          memory: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: gourmand
  namespace: ressources-prod
spec:
  containers:
    - name: web
      image: nginx:1.27
      resources:
        requests:
          cpu: 100m
        limits:
          cpu: "1"
---
apiVersion: v1
kind: Pod
metadata:
  name: requete-seule
  namespace: ressources-prod
spec:
  containers:
    - name: web
      image: nginx:1.27
      resources:
        requests:
          memory: 300Mi
EOF
kubectl apply -f refus.yaml
# Attendu :
# Error from server (Forbidden): error when creating "refus.yaml": pods "trop-gros" is forbidden: maximum memory usage per Container is 512Mi, but limit is 1Gi
# Error from server (Forbidden): error when creating "refus.yaml": pods "gourmand" is forbidden: cpu max limit to request ratio per Container is 4, but provided ratio is 10.000000
# Error from server (Invalid): error when creating "refus.yaml": Pod "requete-seule" is invalid: spec.containers[0].resources.requests: Invalid value: "300Mi": must be less than or equal to memory limit of 128Mi
```

Le troisième refus est un piège classique : le Pod ne déclare qu'une request de 300Mi, le LimitRange lui ajoute la limit par défaut de 128Mi, et une request supérieure à sa limit est invalide. Déclarez toujours la limit avec la request.

> **Bonne pratique.** Un LimitRange par namespace. Avec plusieurs LimitRanges qui définissent des valeurs par défaut, celle qui s'applique n'est pas prévisible.

## Partie 7. Quota atteint

### 7.1 Scaler au-delà du budget

Le jour de la campagne, l'équipe demande 8 Pods.

```bash
kubectl scale deployment guichet --replicas=8
sleep 5; kubectl get deploy guichet
# Attendu : READY 5/8

kubectl describe resourcequota budget-agences | grep -E 'pods|requests.cpu'
# Attendu :
# pods                    5      5
# requests.cpu            500m   1

kubectl get events --field-selector reason=FailedCreate --sort-by=.lastTimestamp -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | tail -1
# Attendu : (combined from similar events): Error creating: pods "guichet-..." is forbidden: exceeded quota: budget-agences, requested: pods=1, used: pods=5, limited: pods=5
```

Le Deployment affiche 8 réplicas voulus, le quota en autorise 5. Rien n'est en `Pending` : les 3 Pods manquants n'ont jamais été créés.

Le budget reste à 5 Pods : revenez à 5 réplicas.

```bash
kubectl scale deployment guichet --replicas=5
kubectl rollout status deployment/guichet --timeout=30s
# Attendu : deployment "guichet" successfully rolled out
```

### 7.2 Rolling update bloqué par le quota

Scénario : livraison de nginx 1.28, avec 5 réplicas et un quota de 5 Pods.

```bash
kubectl set image deployment/guichet nginx=nginx:1.28
kubectl rollout status deployment/guichet --timeout=30s; echo "code retour : $?"
# Attendu :
# Waiting for deployment "guichet" rollout to finish: 0 out of 5 new replicas have been updated...
# error: timed out waiting for the condition
# code retour : 1

kubectl get rs -l app=guichet -o wide | awk '{print $1, $2, $3, $4, $7}'
# Attendu :
# NAME DESIRED CURRENT READY IMAGES
# guichet-... 1 0 0 nginx:1.28
# guichet-... 5 5 5 nginx:1.27
```

Avec `maxSurge: 1` et `maxUnavailable: 0`, le rollout doit créer un sixième Pod avant d'en supprimer un. Le quota l'interdit, et `maxUnavailable: 0` interdit de supprimer d'abord : la livraison est bloquée sans erreur visible dans les Pods.

| Correction                                  | Qui la fait     | Effet                                    |
|---------------------------------------------|-----------------|------------------------------------------|
| `pods` du quota à `replicas + maxSurge`     | équipe plateforme | Le rollout reprend sans perte de capacité |
| `maxSurge: 0`, `maxUnavailable: 1`          | équipe applicative | Le rollout reprend avec un Pod de moins pendant la livraison |

L'équipe plateforme relève le quota à 6 Pods :

```bash
sed -i 's|pods: "5"|pods: "6"|' quota.yaml
kubectl apply -f quota.yaml
# Attendu : resourcequota/budget-agences configured

kubectl rollout status deployment/guichet --timeout=120s
# Attendu : deployment "guichet" successfully rolled out, en moins d'une minute

kubectl get deploy guichet -o jsonpath='{.spec.template.spec.containers[0].image} {.status.readyReplicas}{"\n"}'
# Attendu : nginx:1.28 5
```

Comme en 6.1, le ReplicaSet réessaie seul la création du Pod refusé : le rollout reprend sans autre action.

> **Bonne pratique.** Dimensionnez le quota `pods` et `requests.*` sur `replicas + maxSurge` de chaque Deployment, plus la marge d'un HPA s'il y en a un. Un quota calé au plus juste bloque la première livraison.

## Partie 8. Quotas sur les objets

Le quota interdit aussi les Services exposés hors du cluster : `services.nodeports` et `services.loadbalancers` sont à 0.

```bash
kubectl expose deployment guichet --port=80
# Attendu : service/guichet exposed

kubectl expose deployment guichet --port=80 --type=NodePort --name=guichet-np
# Attendu : Error from server (Forbidden): services "guichet-np" is forbidden: exceeded quota: budget-agences, requested: services.nodeports=1, used: services.nodeports=0, limited: services.nodeports=0

kubectl expose deployment guichet --port=80 --type=LoadBalancer --name=guichet-lb
# Attendu : ... exceeded quota: budget-agences, requested: services.loadbalancers=1,services.nodeports=1, ...
```

Le Service `LoadBalancer` consomme aussi un NodePort : Kubernetes en alloue un par défaut à chaque Service de ce type. Un quota `services.nodeports: 0` suffit donc à bloquer les deux.

| Clé de quota                | Ce qu'elle compte                                   |
|-----------------------------|-----------------------------------------------------|
| `pods`                      | Pods non terminés du namespace                      |
| `services.nodeports`        | Services NodePort, et LoadBalancer avec NodePort    |
| `services.loadbalancers`    | Services LoadBalancer                               |
| `count/deployments.apps`    | Deployments, même syntaxe pour tout type d'objet    |
| `persistentvolumeclaims`    | PVC                                                 |

## Vérification finale

```bash
kubectl get deploy guichet
# Attendu : READY 5/5

kubectl get resourcequota budget-agences -o jsonpath='{.status.used.pods}/{.status.hard.pods} {.status.used.requests\.cpu}/{.status.hard.requests\.cpu}{"\n"}'
# Attendu : 5/6 500m/1

kubectl get limitrange limites-agences -o jsonpath='{.spec.limits[0].defaultRequest} {.spec.limits[0].default}{"\n"}'
# Attendu : {"cpu":"100m","memory":"64Mi"} {"cpu":"200m","memory":"128Mi"}

kubectl get pods -l app=guichet -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,IMAGE:.spec.containers[0].image --no-headers | awk '{print $2, $3}' | sort | uniq -c
# Attendu : 5 Burstable nginx:1.28

kubectl get svc
# Attendu : le seul Service guichet, de type ClusterIP
```

## Nettoyage

```bash
kubectl delete namespace ressources-prod
# Attendu : namespace "ressources-prod" deleted

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/ressources-prod

kubectl get ns ressources-prod
# Attendu : Error from server (NotFound): namespaces "ressources-prod" not found
```
