# Lab 06_01 Scheduling en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Lire une décision du scheduler](#partie-1-lire-une-décision-du-scheduler)
  - [1.1 L'état des nœuds](#11-létat-des-nœuds)
  - [1.2 Un Pod en Pending](#12-un-pod-en-pending)
  - [1.3 nodeName contourne le scheduler](#13-nodename-contourne-le-scheduler)
- [Partie 2. Labels de nœud et nodeSelector](#partie-2-labels-de-nœud-et-nodeselector)
  - [2.1 Étiqueter les workers](#21-étiqueter-les-workers)
  - [2.2 Placer le batch sur le disque rapide](#22-placer-le-batch-sur-le-disque-rapide)
  - [2.3 Retirer un label en production](#23-retirer-un-label-en-production)
- [Partie 3. Node affinity](#partie-3-node-affinity)
- [Partie 4. Taints et tolerations, le nœud dédié](#partie-4-taints-et-tolerations-le-nœud-dédié)
  - [4.1 Poser le taint](#41-poser-le-taint)
  - [4.2 Une toleration seule ne suffit pas](#42-une-toleration-seule-ne-suffit-pas)
  - [4.3 Toleration et affinity ensemble](#43-toleration-et-affinity-ensemble)
  - [4.4 NoExecute et les tolerations par défaut](#44-noexecute-et-les-tolerations-par-défaut)
- [Partie 5. Répartir les réplicas pour la haute disponibilité](#partie-5-répartir-les-réplicas-pour-la-haute-disponibilité)
  - [5.1 Anti-affinity obligatoire](#51-anti-affinity-obligatoire)
  - [5.2 Le rolling update bloqué](#52-le-rolling-update-bloqué)
  - [5.3 topologySpreadConstraints](#53-topologyspreadconstraints)
- [Partie 6. Pod affinity](#partie-6-pod-affinity)
- [Partie 7. Choisir le bon outil](#partie-7-choisir-le-bon-outil)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- lire un message `FailedScheduling` et en déduire la cause pour chaque nœud ;
- placer des Pods avec `nodeSelector` et `nodeAffinity`, en `required` et en `preferred` ;
- construire un nœud dédié avec un taint, une toleration et une affinity ;
- répartir les réplicas d'un service sur les workers avec `podAntiAffinity` et `topologySpreadConstraints`, et connaître leurs pièges ;
- rapprocher deux applications avec `podAffinity` ;
- rendre les nœuds dans leur état d'origine.

## Prérequis

| Élément               | Valeur                                                          |
|-----------------------|-----------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                      |
| Kubernetes            | v1.37.4, runtime CRI-O                                          |
| Nœuds                 | 3 control-plane (taint `NoSchedule`) et 2 workers               |
| Namespace du lab      | `scheduling-prod`                                               |
| Répertoire de travail | `~/scheduling-prod`                                             |
| Images                | `nginx:1.27`, `nginx:1.28`                                      |
| Clés posées sur les nœuds | label `formation.lab/disque`, taint `formation.lab/dedie`   |
| Durée                 | 90 minutes environ                                              |

> Le cluster est partagé. Les Parties 2 et 4 modifient les workers : un taint sur `k8s-worker-01` empêche tous les autres participants d'y placer leurs Pods. Faites ces parties à tour de rôle, retirez le taint à la fin de la Partie 4, et ne lancez ni `kubectl cordon`, ni `kubectl drain`, ni taint `NoExecute`.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace scheduling-prod
# Attendu : namespace/scheduling-prod created

kubectl config set-context --current --namespace=scheduling-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : scheduling-prod

mkdir -p ~/scheduling-prod && cd ~/scheduling-prod
```

## Partie 1. Lire une décision du scheduler

### 1.1 L'état des nœuds

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key,EFFECT:.spec.taints[*].effect
# Attendu :
# NAME            TAINTS                                  EFFECT
# k8s-master-01   node-role.kubernetes.io/control-plane   NoSchedule
# k8s-master-02   node-role.kubernetes.io/control-plane   NoSchedule
# k8s-master-03   node-role.kubernetes.io/control-plane   NoSchedule
# k8s-worker-01   <none>                                  <none>
# k8s-worker-02   <none>                                  <none>

kubectl get nodes -l formation.lab/disque
# Attendu : No resources found
```

Le scheduler traite chaque Pod en trois temps : il filtre les nœuds possibles (ressources, taints, sélecteurs, affinités), note ceux qui restent, puis lie le Pod au meilleur. Si aucun nœud ne passe le filtre, le Pod reste en `Pending` et le scheduler écrit pourquoi dans un événement `FailedScheduling`.

### 1.2 Un Pod en Pending

L'équipe risques livre un Pod qui exige un disque NVMe. Aucun nœud ne porte ce label.

```bash
cat > nvme.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: calcul-nvme
  namespace: scheduling-prod
spec:
  nodeSelector:
    formation.lab/disque: nvme
  containers:
    - name: calcul
      image: nginx:1.27
      resources:
        requests:
          cpu: 50m
          memory: 32Mi
EOF
kubectl apply -f nvme.yaml
sleep 5; kubectl get pod calcul-nvme
# Attendu : STATUS Pending

kubectl describe pod calcul-nvme | sed -n '/^Events:/,$p'
# Attendu :
# Warning  FailedScheduling  ...  default-scheduler  0/5 nodes are available: 2 node(s) didn't match Pod's node affinity/selector, 3 node(s) had untolerated taint(s). preemption: 0/5 nodes are available: 5 Preemption is not helpful for scheduling.
```

| Morceau du message                                | Nœuds concernés | Cause                                   |
|---------------------------------------------------|-----------------|-----------------------------------------|
| `2 node(s) didn't match Pod's node affinity/selector` | les 2 workers | aucun n'a le label `formation.lab/disque=nvme` |
| `3 node(s) had untolerated taint(s)`              | les 3 control-planes | taint `control-plane` non toléré    |
| `5 Preemption is not helpful`                     | tous            | expulser des Pods ne changerait rien    |

La somme des nombres fait toujours le nombre de nœuds. Un nœud n'apparaît qu'une fois, sous la première raison qui l'a écarté.

```bash
kubectl delete pod calcul-nvme
```

### 1.3 nodeName contourne le scheduler

```bash
cat > epingle.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: epingle
  namespace: scheduling-prod
spec:
  nodeName: k8s-master-01
  containers:
    - name: web
      image: nginx:1.27
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
EOF
kubectl apply -f epingle.yaml
kubectl wait --for=condition=Ready pod/epingle --timeout=60s
kubectl get pod epingle -o wide --no-headers | awk '{print $1, $3, $7}'
# Attendu : epingle Running k8s-master-01

kubectl get events --field-selector involvedObject.name=epingle -o custom-columns=REASON:.reason,FROM:.source.component --no-headers | sort -u
# Attendu : Created, Pulled et Started (plus Pulling si l'image n'était pas sur le nœud), toutes venant de kubelet, aucune ligne Scheduled

kubectl delete pod epingle
```

Avec `nodeName`, le Pod est écrit directement pour un nœud : pas de scheduler, donc pas de filtre sur les taints ni sur les ressources. Le Pod tourne sur un control-plane malgré son taint `NoSchedule`.

> **Bonne pratique.** Pas de `nodeName` dans un manifeste de production : si le nœud disparaît, le Pod ne sera jamais replacé ailleurs. Il sert au dépannage et aux outils qui font leur propre placement.

## Partie 2. Labels de nœud et nodeSelector

Scénario : `k8s-worker-01` a des disques SSD, `k8s-worker-02` des disques classiques. Le batch de calcul des risques doit tourner sur SSD.

### 2.1 Étiqueter les workers

```bash
kubectl label node k8s-worker-01 formation.lab/disque=ssd
kubectl label node k8s-worker-02 formation.lab/disque=hdd
# Attendu : node/k8s-worker-01 labeled
#           node/k8s-worker-02 labeled

kubectl get nodes -L formation.lab/disque -l formation.lab/disque
# Attendu :
# NAME            STATUS   ROLES    AGE   VERSION   DISQUE
# k8s-worker-01   Ready    worker   ...   v1.37.4   ssd
# k8s-worker-02   Ready    worker   ...   v1.37.4   hdd
```

Préfixez vos labels de nœud par un domaine à vous (`formation.lab/`) : les préfixes `kubernetes.io/` et `k8s.io/` sont réservés à Kubernetes, et une clé sans préfixe risque d'entrer en collision avec celle d'un autre outil.

### 2.2 Placer le batch sur le disque rapide

```bash
cat > batch-risques.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-risques
  namespace: scheduling-prod
  labels:
    app: batch-risques
spec:
  replicas: 3
  selector:
    matchLabels:
      app: batch-risques
  template:
    metadata:
      labels:
        app: batch-risques
    spec:
      nodeSelector:
        formation.lab/disque: ssd
      containers:
        - name: calcul
          image: nginx:1.27
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f batch-risques.yaml
kubectl rollout status deployment/batch-risques --timeout=60s

kubectl get pods -l app=batch-risques -o wide --no-headers | awk '{print $7}' | sort | uniq -c
# Attendu :
#       3 k8s-worker-01
```

### 2.3 Retirer un label en production

Le disque SSD de `k8s-worker-01` doit être remplacé. L'équipe système retire le label.

```bash
kubectl label node k8s-worker-01 formation.lab/disque-
# Attendu : node/k8s-worker-01 unlabeled

kubectl get pods -l app=batch-risques -o wide --no-headers | awk '{print $3, $7}' | sort | uniq -c
# Attendu :
#       3 Running k8s-worker-01

kubectl scale deployment batch-risques --replicas=4
sleep 5; kubectl get pods -l app=batch-risques --no-headers | awk '{print $3}' | sort | uniq -c
# Attendu :
#       1 Pending
#       3 Running
```

Le `nodeSelector` n'est vérifié qu'au placement : les Pods déjà en place restent sur le nœud, même s'il ne correspond plus. Le nouveau Pod, lui, ne trouve aucun nœud SSD.

```bash
kubectl label node k8s-worker-01 formation.lab/disque=ssd
kubectl rollout status deployment/batch-risques --timeout=60s
# Attendu : deployment "batch-risques" successfully rolled out
```

Le label revenu, le Pod en attente est placé sans autre action.

## Partie 3. Node affinity

Scénario : le service `rapports` tourne sur n'importe quel worker qui a un label de disque, de préférence sur `hdd` pour laisser le SSD au batch.

```bash
cat > rapports.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rapports
  namespace: scheduling-prod
  labels:
    app: rapports
spec:
  replicas: 3
  selector:
    matchLabels:
      app: rapports
  template:
    metadata:
      labels:
        app: rapports
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: formation.lab/disque
                    operator: In
                    values: ["ssd", "hdd"]
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              preference:
                matchExpressions:
                  - key: formation.lab/disque
                    operator: In
                    values: ["hdd"]
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f rapports.yaml
kubectl rollout status deployment/rapports --timeout=60s

kubectl get pods -l app=rapports -o wide --no-headers | awk '{print $7}' | sort | uniq -c
# Attendu : 3 k8s-worker-02
```

| Bloc                                              | Rôle                    | Si aucun nœud ne correspond |
|---------------------------------------------------|-------------------------|-----------------------------|
| `requiredDuringSchedulingIgnoredDuringExecution`  | Filtre, comme `nodeSelector` | Pod en `Pending`        |
| `preferredDuringSchedulingIgnoredDuringExecution` | Bonus de score, `weight` de 1 à 100 | Pod placé ailleurs |

Dans `nodeSelectorTerms`, les termes se combinent en OU, les `matchExpressions` d'un même terme en ET. Les opérateurs `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt` et `Lt` couvrent ce que `nodeSelector` ne sait pas faire.

> **Bonne pratique.** `NotIn` et `DoesNotExist` acceptent aussi les nœuds qui n'ont pas le label, control-planes compris si le Pod les tolère. Pour exclure une valeur, combinez `Exists` et `NotIn` dans le même terme.

## Partie 4. Taints et tolerations, le nœud dédié

Scénario : `k8s-worker-01` est réservé à l'équipe conformité. Les autres applications ne doivent plus y arriver.

### 4.1 Poser le taint

```bash
kubectl taint node k8s-worker-01 formation.lab/dedie=conformite:NoSchedule
# Attendu : node/k8s-worker-01 tainted

kubectl get node k8s-worker-01 -o jsonpath='{.spec.taints}{"\n"}'
# Attendu : [{"effect":"NoSchedule","key":"formation.lab/dedie","value":"conformite"}]

kubectl get pods -l app=batch-risques -o wide --no-headers | awk '{print $3, $7}' | sort | uniq -c
# Attendu :
#       4 Running k8s-worker-01
```

`NoSchedule` ne touche pas aux Pods déjà en place : le batch reste sur `k8s-worker-01`. Seuls les nouveaux placements sont filtrés.

```bash
cat > vitrine.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vitrine
  namespace: scheduling-prod
  labels:
    app: vitrine
spec:
  replicas: 4
  selector:
    matchLabels:
      app: vitrine
  template:
    metadata:
      labels:
        app: vitrine
    spec:
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f vitrine.yaml
kubectl rollout status deployment/vitrine --timeout=60s

kubectl get pods -l app=vitrine -o wide --no-headers | awk '{print $7}' | sort | uniq -c
# Attendu :
#       4 k8s-worker-02
```

### 4.2 Une toleration seule ne suffit pas

```bash
cat > conformite.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: conformite
  namespace: scheduling-prod
  labels:
    app: conformite
spec:
  replicas: 4
  selector:
    matchLabels:
      app: conformite
  template:
    metadata:
      labels:
        app: conformite
    spec:
      tolerations:
        - key: formation.lab/dedie
          operator: Equal
          value: conformite
          effect: NoSchedule
      containers:
        - name: controle
          image: nginx:1.27
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f conformite.yaml
kubectl rollout status deployment/conformite --timeout=60s

kubectl get pods -l app=conformite -o wide --no-headers | awk '{print $7}' | sort | uniq -c
# Attendu : des Pods sur k8s-worker-01 et sur k8s-worker-02
```

La toleration autorise le nœud dédié, elle n'y attire pas : le scheduler répartit les Pods sur tous les nœuds acceptables, `k8s-worker-02` compris.

### 4.3 Toleration et affinity ensemble

Ajoutez l'affinity qui oblige les Pods à rejoindre le nœud dédié. Le label `formation.lab/dedie=conformite` sur le nœud sert de cible.

```bash
kubectl label node k8s-worker-01 formation.lab/dedie=conformite
# Attendu : node/k8s-worker-01 labeled

cat > conformite-affinity.yaml <<'EOF'
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: formation.lab/dedie
                    operator: In
                    values: ["conformite"]
EOF
kubectl patch deployment conformite --patch-file conformite-affinity.yaml
kubectl rollout status deployment/conformite --timeout=90s
# Attendu : deployment "conformite" successfully rolled out

kubectl get pods -l app=conformite -o wide --no-headers | awk '$3=="Running" {print $7}' | sort | uniq -c
# Attendu :
#       4 k8s-worker-01
```

Le filtre `$3=="Running"` écarte les anciens Pods encore en `Terminating` juste après le rollout.

| Élément                 | Ce qu'il garantit                                   |
|-------------------------|-----------------------------------------------------|
| Taint sur le nœud       | Les autres Pods n'y arrivent plus                   |
| Toleration sur le Pod   | Le Pod a le droit d'y aller                         |
| Affinity sur le Pod     | Le Pod ne va que là                                 |

Les trois ensemble font un nœud dédié. Le revers : si `k8s-worker-01` tombe, les Pods `conformite` restent en `Pending`, aucun autre nœud ne leur convient.

Le test est fini : retirez le taint tout de suite, il bloque les autres utilisateurs du cluster.

```bash
kubectl taint node k8s-worker-01 formation.lab/dedie=conformite:NoSchedule-
# Attendu : node/k8s-worker-01 untainted

kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key -l node-role.kubernetes.io/worker
# Attendu :
# NAME            TAINTS
# k8s-worker-01   <none>
# k8s-worker-02   <none>

kubectl get pods -o custom-columns=APP:.metadata.labels.app,NODE:.spec.nodeName --no-headers | sort | uniq -c
# Attendu : aucun Pod n'est déplacé
#       4 batch-risques   k8s-worker-01
#       4 conformite      k8s-worker-01
#       3 rapports        k8s-worker-02
#       4 vitrine         k8s-worker-02
```

Retirer un taint ne rééquilibre rien : les Pods de `vitrine` restent tous sur `k8s-worker-02`. Seul un nouveau placement (rollout, scale, Pod recréé) profite du nœud libéré.

### 4.4 NoExecute et les tolerations par défaut

Un taint `NoExecute` expulse aussi les Pods déjà en place qui ne le tolèrent pas. Ne le testez pas sur le cluster partagé : sur un worker, il expulserait metrics-server, le contrôleur MetalLB et les Pods des autres participants.

Le control plane pose lui-même des taints `NoExecute` quand un nœud ne répond plus. Chaque Pod reçoit à sa création deux tolerations qui fixent le délai avant son expulsion :

```bash
POD=$(kubectl get pods -l app=vitrine -o jsonpath='{.items[0].metadata.name}')
kubectl get pod "$POD" -o jsonpath='{range .spec.tolerations[*]}{.key} {.effect} {.tolerationSeconds}{"\n"}{end}'
# Attendu :
# node.kubernetes.io/not-ready NoExecute 300
# node.kubernetes.io/unreachable NoExecute 300
```

| Effet              | Nouveaux Pods | Pods déjà en place                                   |
|--------------------|---------------|------------------------------------------------------|
| `NoSchedule`       | refusés       | restent                                              |
| `PreferNoSchedule` | évités si possible | restent                                         |
| `NoExecute`        | refusés       | expulsés, après `tolerationSeconds` s'ils tolèrent avec un délai |

Quand un worker tombe, ses Pods sont donc recréés ailleurs après 5 minutes. Pour un service qui doit basculer plus vite, déclarez ces deux tolerations dans le template avec un `tolerationSeconds` plus court.

## Partie 5. Répartir les réplicas pour la haute disponibilité

Scénario : le service `paiement` ne doit jamais avoir deux réplicas sur le même worker. Une panne de nœud ne doit couper qu'un réplica.

### 5.1 Anti-affinity obligatoire

```bash
cat > paiement.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: paiement
  namespace: scheduling-prod
  labels:
    app: paiement
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: paiement
  template:
    metadata:
      labels:
        app: paiement
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: paiement
              topologyKey: kubernetes.io/hostname
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f paiement.yaml
kubectl rollout status deployment/paiement --timeout=60s

kubectl get pods -l app=paiement -o wide --no-headers | awk '{print $7}' | sort | uniq -c
# Attendu :
#       1 k8s-worker-01
#       1 k8s-worker-02
```

`topologyKey: kubernetes.io/hostname` définit le domaine : un nœud. Aucun nœud ne peut porter deux Pods `app=paiement`.

Le trafic augmente, l'équipe passe à 3 réplicas :

```bash
kubectl scale deployment paiement --replicas=3
sleep 5; kubectl get pods -l app=paiement --no-headers | awk '{print $3}' | sort | uniq -c
# Attendu :
#       1 Pending
#       2 Running

POD=$(kubectl get pods -l app=paiement --field-selector=status.phase=Pending -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod "$POD" | sed -n '/^Events:/,$p'
# Attendu : ... 0/5 nodes are available: 2 node(s) didn't match pod anti-affinity rules, 3 node(s) had untolerated taint(s). preemption: 0/5 nodes are available: 2 No preemption victims found for incoming pod, 3 Preemption is not helpful for scheduling.

kubectl scale deployment paiement --replicas=2
```

Avec deux workers, une anti-affinity obligatoire plafonne le service à deux réplicas.

### 5.2 Le rolling update bloqué

Même à 2 réplicas, la règle bloque la livraison suivante.

```bash
kubectl set image deployment/paiement web=nginx:1.28
kubectl rollout status deployment/paiement --timeout=30s; echo "code retour : $?"
# Attendu :
# Waiting for deployment "paiement" rollout to finish: 1 out of 2 new replicas have been updated...
# error: timed out waiting for the condition
# code retour : 1

kubectl get pods -l app=paiement --no-headers | awk '{print $3}' | sort | uniq -c
# Attendu :
#       1 Pending
#       2 Running
```

`maxSurge: 1` crée un troisième Pod avant de supprimer un ancien, et ce Pod n'a aucun nœud libre. `maxUnavailable: 0` interdit de supprimer d'abord. Pour livrer, il faut accepter un Pod de moins pendant le rollout :

```bash
kubectl patch deployment paiement -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":0,"maxUnavailable":1}}}}'
kubectl rollout status deployment/paiement --timeout=90s
# Attendu : deployment "paiement" successfully rolled out
```

### 5.3 topologySpreadConstraints

`topologySpreadConstraints` répartit au lieu d'interdire : `maxSkew: 1` tolère au plus un Pod d'écart entre deux domaines. Le Deployment change de règle de placement : supprimez-le puis recréez-le, une anti-affinity obligatoire empêcherait les nouveaux Pods de rejoindre les nœuds des anciens.

```bash
kubectl delete -f paiement.yaml
kubectl wait --for=delete pod -l app=paiement --timeout=60s
# Attendu : deployment.apps "paiement" deleted from scheduling-prod namespace, puis les Pods supprimés

cat > paiement.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: paiement
  namespace: scheduling-prod
  labels:
    app: paiement
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: paiement
  template:
    metadata:
      labels:
        app: paiement
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: paiement
      containers:
        - name: web
          image: nginx:1.28
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f paiement.yaml
sleep 10; kubectl get pods -l app=paiement -o wide --no-headers | awk '{print $3, $7}' | sort | uniq -c
# Attendu :
#       1 Pending <none>
#       1 Running k8s-worker-01
#       1 Running k8s-worker-02

POD=$(kubectl get pods -l app=paiement --field-selector=status.phase=Pending -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod "$POD" | sed -n '/^Events:/,$p'
# Attendu : ... 0/5 nodes are available: 2 node(s) didn't match pod topology spread constraints, 3 node(s) had untolerated taint(s). preemption: 0/5 nodes are available: 2 No preemption victims found for incoming pod, 3 Preemption is not helpful for scheduling.
```

Le troisième Pod est refusé alors que chaque worker n'en porte qu'un. Par défaut, `nodeTaintsPolicy` vaut `Ignore` : les 3 control-planes comptent comme des domaines, avec 0 Pod chacun. Un deuxième Pod sur un worker ferait un écart de 2 avec eux. `nodeTaintsPolicy: Honor` retire du calcul les nœuds dont le Pod ne tolère pas les taints.

```bash
sed -i 's|          whenUnsatisfiable: DoNotSchedule|          whenUnsatisfiable: DoNotSchedule\n          nodeTaintsPolicy: Honor|' paiement.yaml
grep -A6 'topologySpreadConstraints' paiement.yaml
# Attendu : nodeTaintsPolicy: Honor sous whenUnsatisfiable

kubectl apply -f paiement.yaml
kubectl rollout status deployment/paiement --timeout=90s
# Attendu : deployment "paiement" successfully rolled out

kubectl get pods -l app=paiement -o wide --no-headers | awk '$3=="Running" {print $7}' | sort | uniq -c
# Attendu : 2 Pods sur un worker, 1 sur l'autre

kubectl scale deployment paiement --replicas=4
kubectl rollout status deployment/paiement --timeout=60s
kubectl get pods -l app=paiement -o wide --no-headers | awk '$3=="Running" {print $7}' | sort | uniq -c
# Attendu :
#       2 k8s-worker-01
#       2 k8s-worker-02
```

| Règle                                    | 3 réplicas sur 2 workers | Rolling update `maxSurge: 1` |
|------------------------------------------|--------------------------|------------------------------|
| `podAntiAffinity` required               | 1 Pod en `Pending`       | Bloqué si réplicas = workers |
| `podAntiAffinity` preferred              | 2 et 1, sans garantie    | Passe                        |
| `topologySpreadConstraints`, `Honor`     | 2 et 1, écart garanti    | Passe                        |

> **Bonne pratique.** Pour répartir un service, utilisez `topologySpreadConstraints` avec `nodeTaintsPolicy: Honor`. Gardez l'anti-affinity obligatoire pour les cas où deux Pods sur le même nœud sont réellement interdits, une base de données répliquée par exemple.

## Partie 6. Pod affinity

Scénario : le cache du batch des risques doit tourner sur le même nœud que le batch, pour lire ses résultats sans passer par le réseau.

```bash
cat > cache-risques.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cache-risques
  namespace: scheduling-prod
  labels:
    app: cache-risques
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cache-risques
  template:
    metadata:
      labels:
        app: cache-risques
    spec:
      affinity:
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: batch-risques
              topologyKey: kubernetes.io/hostname
      containers:
        - name: cache
          image: nginx:1.27
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
EOF
kubectl apply -f cache-risques.yaml
kubectl rollout status deployment/cache-risques --timeout=60s

kubectl get pods -l 'app in (batch-risques,cache-risques)' -o custom-columns=APP:.metadata.labels.app,NODE:.spec.nodeName --no-headers | sort | uniq -c
# Attendu :
#       4 batch-risques   k8s-worker-01
#       2 cache-risques   k8s-worker-01
```

Le `labelSelector` d'une podAffinity cherche les Pods du même namespace que le Pod placé. Pour viser un autre namespace, ajoutez `namespaces` ou `namespaceSelector` au terme.

> **Bonne pratique.** Une podAffinity obligatoire lie le sort des deux applications : si le batch est arrêté, aucun nouveau Pod de cache ne peut être placé. En production, préférez la version `preferred`, sauf contrainte technique réelle.

## Partie 7. Choisir le bon outil

| Besoin                                        | Outil                                            |
|-----------------------------------------------|--------------------------------------------------|
| Exiger une caractéristique de nœud            | `nodeSelector`, ou `nodeAffinity` required       |
| Préférer une caractéristique de nœud          | `nodeAffinity` preferred                         |
| Réserver des nœuds à une équipe               | taint `NoSchedule` + toleration + `nodeAffinity` |
| Répartir les réplicas d'un service            | `topologySpreadConstraints`, `nodeTaintsPolicy: Honor` |
| Interdire deux Pods sur le même nœud          | `podAntiAffinity` required                       |
| Rapprocher deux applications                  | `podAffinity`, de préférence preferred           |
| Contourner le scheduler                       | `nodeName`, dépannage seulement                  |

## Vérification finale

```bash
kubectl get deploy
# Attendu : batch-risques 4/4, cache-risques 2/2, conformite 4/4, paiement 4/4, rapports 3/3, vitrine 4/4

kubectl get pods --field-selector=status.phase!=Running
# Attendu : No resources found in scheduling-prod namespace.

kubectl get pods -o custom-columns=NODE:.spec.nodeName --no-headers | sort | uniq -c
# Attendu : des Pods sur k8s-worker-01 et k8s-worker-02, aucun sur un control-plane

kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key -l node-role.kubernetes.io/worker
# Attendu : <none> pour les deux workers, le taint formation.lab/dedie est retiré
```

## Nettoyage

Supprimez le namespace, puis rendez les workers dans leur état d'origine.

```bash
kubectl delete namespace scheduling-prod
# Attendu : namespace "scheduling-prod" deleted

kubectl label node k8s-worker-01 k8s-worker-02 formation.lab/disque-
kubectl label node k8s-worker-01 formation.lab/dedie-
# Attendu :
# node/k8s-worker-01 unlabeled
# node/k8s-worker-02 unlabeled
# node/k8s-worker-01 unlabeled

kubectl get nodes -l 'formation.lab/disque' ; kubectl get nodes -l 'formation.lab/dedie'
# Attendu : No resources found, deux fois

kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key
# Attendu : le taint node-role.kubernetes.io/control-plane sur les 3 control-planes, <none> sur les workers

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/scheduling-prod

kubectl get ns scheduling-prod
# Attendu : Error from server (NotFound): namespaces "scheduling-prod" not found
```
