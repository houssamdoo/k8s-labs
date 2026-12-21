# Lab 03_03 Deployments en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Déployer avec un manifeste de production](#partie-1-déployer-avec-un-manifeste-de-production)
  - [1.1 Partir du squelette généré](#11-partir-du-squelette-généré)
  - [1.2 Écrire le manifeste de production](#12-écrire-le-manifeste-de-production)
  - [1.3 Valider puis appliquer](#13-valider-puis-appliquer)
  - [1.4 Contrôler le déploiement](#14-contrôler-le-déploiement)
- [Partie 2. Exposer et mesurer le trafic](#partie-2-exposer-et-mesurer-le-trafic)
  - [2.1 Créer le Service](#21-créer-le-service)
  - [2.2 Lancer le client témoin](#22-lancer-le-client-témoin)
- [Partie 3. Mise à jour sans interruption](#partie-3-mise-à-jour-sans-interruption)
  - [3.1 Préparer la version 6.7.1](#31-préparer-la-version-671)
  - [3.2 Lancer et suivre le rollout](#32-lancer-et-suivre-le-rollout)
  - [3.3 Contrôler le résultat](#33-contrôler-le-résultat)
- [Partie 4. Incident 1, image introuvable](#partie-4-incident-1-image-introuvable)
  - [4.1 Livrer le hotfix](#41-livrer-le-hotfix)
  - [4.2 Diagnostiquer le rollout bloqué](#42-diagnostiquer-le-rollout-bloqué)
  - [4.3 Revenir à la révision précédente](#43-revenir-à-la-révision-précédente)
- [Partie 5. Incident 2, application jamais prête](#partie-5-incident-2-application-jamais-prête)
  - [5.1 Livrer la version 6.8.0](#51-livrer-la-version-680)
  - [5.2 Diagnostiquer les probes](#52-diagnostiquer-les-probes)
  - [5.3 Revenir à une révision précise](#53-revenir-à-une-révision-précise)
  - [5.4 Corriger et relivrer](#54-corriger-et-relivrer)
- [Partie 6. Redémarrer sans changer de version](#partie-6-redémarrer-sans-changer-de-version)
- [Partie 7. Scaling](#partie-7-scaling)
  - [7.1 Mesurer avant de scaler](#71-mesurer-avant-de-scaler)
  - [7.2 Absorber un pic de charge](#72-absorber-un-pic-de-charge)
  - [7.3 Rendre le scaling durable](#73-rendre-le-scaling-durable)
- [Partie 8. Exercice de synthèse](#partie-8-exercice-de-synthèse)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- écrire un manifeste de Deployment prêt pour la production : labels et selector, `requests`/`limits`, `readinessProbe`/`livenessProbe`, stratégie `RollingUpdate` ;
- valider un manifeste avec `--dry-run=server` et `kubectl diff` avant de l'appliquer ;
- livrer une nouvelle version sans interruption de service et le prouver avec un client qui interroge l'application en continu ;
- régler `maxSurge`, `maxUnavailable`, `minReadySeconds`, `progressDeadlineSeconds` et `revisionHistoryLimit` ;
- diagnostiquer un rollout bloqué (`ImagePullBackOff`, probe en échec, Pod `Pending`) et lire la condition `ProgressDeadlineExceeded` ;
- revenir en arrière avec `rollout undo`, vers la révision précédente ou une révision précise, puis réaligner le fichier ;
- scaler un Deployment sans que le prochain `kubectl apply` annule le scaling.

## Prérequis

| Élément               | Valeur                                                                   |
|-----------------------|--------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                               |
| Kubernetes            | v1.37.4, runtime CRI-O                                                   |
| Nœuds                 | 3 control-plane (taint `NoSchedule`) et 2 workers                        |
| Namespace du lab      | `deployment-prod`                                                        |
| Répertoire de travail | `~/deployment-prod`                                                      |
| Images pré-tirées     | `ghcr.io/stefanprodan/podinfo:6.7.0`, `6.7.1`, `6.8.0`, `busybox:1.36`   |
| Add-on                | metrics-server (pour `kubectl top`)                                      |
| Labs précédents       | 03_01 et 03_02 (chaîne Deployment, ReplicaSet, Pod et `rollout history`) |
| Durée                 | 60 minutes environ                                                       |

L'application est `podinfo`, un petit service web qui expose `/version` (version en JSON), `/readyz` (prêt à recevoir du trafic) et `/healthz` (vivant). Son port d'écoute est piloté par la variable `PODINFO_PORT`.

Ouvrez deux terminaux sur `k8s-master-01`. Le terminal 1 lance les commandes, le terminal 2 sert à observer avec `-w`.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace deployment-prod
# Attendu : namespace/deployment-prod created

kubectl config set-context --current --namespace=deployment-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : deployment-prod

mkdir -p ~/deployment-prod && cd ~/deployment-prod
```

Dans le terminal 2, faites aussi `cd ~/deployment-prod`. Le namespace courant est stocké dans le kubeconfig : il vaut pour les deux terminaux.

## Partie 1. Déployer avec un manifeste de production

Scénario : l'équipe Boutique met en production le service `catalogue` (podinfo 6.7.0) avec 4 réplicas.

### 1.1 Partir du squelette généré

```bash
kubectl create deployment catalogue --image=ghcr.io/stefanprodan/podinfo:6.7.0 \
  --replicas=4 --port=9898 --dry-run=client -o yaml
```

Sortie attendue :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: catalogue
  name: catalogue
spec:
  replicas: 4
  selector:
    matchLabels:
      app: catalogue
  strategy: {}
  template:
    metadata:
      labels:
        app: catalogue
    spec:
      containers:
      - image: ghcr.io/stefanprodan/podinfo:6.7.0
        name: podinfo
        ports:
        - containerPort: 9898
        resources: {}
status: {}
```

Ce squelette suffit à l'examen, pas en production :

- `resources: {}` : sans `requests`, le scheduler place les Pods sans savoir ce qu'ils consomment ;
- aucune probe : un Pod est déclaré prêt dès que son processus démarre ;
- `strategy: {}` : la stratégie par défaut (25 % / 25 %) accepte de perdre de la capacité pendant une mise à jour.

### 1.2 Écrire le manifeste de production

```bash
cat > catalogue-deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  namespace: deployment-prod
  labels:
    app: catalogue
    tier: backend
  annotations:
    kubernetes.io/change-cause: "v1 : podinfo 6.7.0, mise en production"
spec:
  replicas: 4
  revisionHistoryLimit: 3
  minReadySeconds: 5
  progressDeadlineSeconds: 60
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: catalogue
  template:
    metadata:
      labels:
        app: catalogue
        tier: backend
    spec:
      containers:
        - name: catalogue
          image: ghcr.io/stefanprodan/podinfo:6.7.0
          ports:
            - name: http
              containerPort: 9898
          env:
            - name: PODINFO_PORT
              value: "9898"
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 3
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 5
EOF
```

| Champ                         | Valeur                     | Rôle en production                                                       |
|-------------------------------|----------------------------|--------------------------------------------------------------------------|
| `change-cause`                | texte                      | Raison de la révision, affichée par `rollout history`                    |
| `revisionHistoryLimit`        | 3                          | Anciens ReplicaSets gardés pour le rollback (défaut 10)                  |
| `minReadySeconds`             | 5                          | Un Pod doit rester Ready 5 s avant d'être compté `AVAILABLE`             |
| `progressDeadlineSeconds`     | 60                         | Délai sans progression avant `ProgressDeadlineExceeded` (défaut 600)     |
| `maxSurge` / `maxUnavailable` | 1 / 0                      | Un Pod en plus pendant la mise à jour, aucun en moins                    |
| `selector`                    | `app: catalogue`           | Immuable, ne contient que des labels stables                             |
| `image`                       | tag fixe                   | Jamais `latest` : la version déployée doit être connue et reproductible  |
| `ports.name`                  | `http`                     | Les probes et le Service visent le nom du port, pas son numéro           |
| `requests`                    | 50m / 64Mi                 | Réservation utilisée par le scheduler                                    |
| `limits`                      | 200m / 128Mi               | Plafond : au-delà de 128Mi, le conteneur est tué (`OOMKilled`)           |
| `readinessProbe`              | `/readyz` toutes les 3 s   | Le Pod ne reçoit du trafic que s'il répond                               |
| `livenessProbe`               | `/healthz` toutes les 10 s | Redémarre un conteneur bloqué, avec un délai initial plus tolérant       |
| `preStop.sleep`               | 5 s                        | Laisse le temps de retirer le Pod du Service avant l'arrêt (module 09)   |

> **Bonne pratique.** Ne mettez jamais une version ou un environnement dans le `selector`. Il est immuable : le changer impose de recréer le Deployment.

### 1.3 Valider puis appliquer

```bash
kubectl apply --dry-run=server -f catalogue-deploy.yaml
# Attendu : deployment.apps/catalogue created (server dry run)

kubectl apply -f catalogue-deploy.yaml
# Attendu : deployment.apps/catalogue created

kubectl rollout status deployment/catalogue
# Attendu, après une dizaine de secondes :
# Waiting for deployment "catalogue" rollout to finish: 0 of 4 updated replicas are available...
# deployment "catalogue" successfully rolled out
```

> **Bonne pratique.** `--dry-run=server` envoie le manifeste à l'API (validation et admission) sans rien créer. Il détecte des erreurs que `--dry-run=client` ne voit pas.

### 1.4 Contrôler le déploiement

```bash
kubectl get deploy,rs,pods -l app=catalogue -o wide
# Attendu : deployment catalogue 4/4, un ReplicaSet catalogue-<hash> à 4/4/4,
#           4 Pods Running 1/1 sur k8s-worker-01 et k8s-worker-02

kubectl describe deploy catalogue | grep -E 'Replicas:|StrategyType|MinReadySeconds|RollingUpdateStrategy'
# Attendu :
# Replicas:               4 desired | 4 updated | 4 total | 4 available | 0 unavailable
# StrategyType:           RollingUpdate
# MinReadySeconds:        5
# RollingUpdateStrategy:  0 max unavailable, 1 max surge

kubectl get pods -l app=catalogue -o custom-columns='NODE:.spec.nodeName' --no-headers | sort | uniq -c
# Attendu :
#       2 k8s-worker-01
#       2 k8s-worker-02

kubectl get pods -l app=catalogue -o jsonpath='{.items[0].status.qosClass}{"\n"}'
# Attendu : Burstable (requests inférieures aux limits)

kubectl rollout history deployment/catalogue
# Attendu :
# REVISION  CHANGE-CAUSE
# 1         v1 : podinfo 6.7.0, mise en production
```

## Partie 2. Exposer et mesurer le trafic

### 2.1 Créer le Service

```bash
cat > catalogue-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: catalogue
  namespace: deployment-prod
  labels:
    app: catalogue
spec:
  selector:
    app: catalogue
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f catalogue-svc.yaml
# Attendu : service/catalogue created

kubectl get endpointslices -l kubernetes.io/service-name=catalogue
# Attendu : PORTS 9898, ENDPOINTS <ip>,<ip>,<ip> + 1 more... (les 4 Pods)
```

`targetPort: http` vise le port nommé du conteneur : le Service suivra si le numéro de port change (Partie 5).

### 2.2 Lancer le client témoin

Le client interroge `/version` toutes les 0,5 s et affiche la version qui répond, ou `ECHEC`.

```bash
kubectl run trafic --image=busybox:1.36 --restart=Never --command -- sh -c '
trap "exit 0" TERM
while true; do
  v=$(wget -q -T 2 -O- http://catalogue/version 2>/dev/null | grep "\"version\"" | cut -d"\"" -f4)
  echo "$(date +%T) ${v:-ECHEC}"
  sleep 0.5
done'

kubectl wait --for=condition=Ready pod/trafic --timeout=60s
# Attendu : pod/trafic condition met

sleep 3; kubectl logs trafic --tail=3
# Attendu (heure UTC) :
# 21:13:49 6.7.0
# 21:13:50 6.7.0
# 21:13:50 6.7.0
```

Le client tourne jusqu'à la fin du lab. Commande de contrôle, à réutiliser à chaque étape :

```bash
kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.0, aucune ligne ECHEC
```

## Partie 3. Mise à jour sans interruption

Scénario : la version 6.7.1 corrige un bug. La livraison se fait en journée, aucun client ne doit voir d'erreur.

### 3.1 Préparer la version 6.7.1

Modifiez l'image et la `change-cause` dans le fichier, puis comparez avec le cluster.

```bash
sed -i -e 's|podinfo:6.7.0|podinfo:6.7.1|' \
       -e 's|change-cause: .*|change-cause: "v2 : podinfo 6.7.1, correctif"|' catalogue-deploy.yaml

kubectl diff -f catalogue-deploy.yaml | grep -E '^[-+] '
# Attendu :
# -    kubernetes.io/change-cause: 'v1 : podinfo 6.7.0, mise en production'
# +    kubernetes.io/change-cause: 'v2 : podinfo 6.7.1, correctif'
# -  generation: 1
# +  generation: 2
# -        image: ghcr.io/stefanprodan/podinfo:6.7.0
# +        image: ghcr.io/stefanprodan/podinfo:6.7.1
```

> **Bonne pratique.** `kubectl diff` avant chaque `apply` : vous voyez exactement ce qui va changer en production.

### 3.2 Lancer et suivre le rollout

Terminal 2 :

```bash
kubectl get rs -l app=catalogue -w
```

Terminal 1 :

```bash
kubectl apply -f catalogue-deploy.yaml
# Attendu : deployment.apps/catalogue configured

kubectl rollout status deployment/catalogue
# Attendu, en 20 à 30 s :
# Waiting for deployment "catalogue" rollout to finish: 1 out of 4 new replicas have been updated...
# Waiting for deployment "catalogue" rollout to finish: 2 out of 4 new replicas have been updated...
# Waiting for deployment "catalogue" rollout to finish: 3 out of 4 new replicas have been updated...
# Waiting for deployment "catalogue" rollout to finish: 1 old replicas are pending termination...
# deployment "catalogue" successfully rolled out
```

Dans le terminal 2, le nouveau ReplicaSet monte d'un Pod à la fois pendant que l'ancien descend d'un Pod à la fois. Arrêtez la surveillance avec `Ctrl+C`.

### 3.3 Contrôler le résultat

```bash
kubectl describe deploy catalogue | sed -n '/^Events:/,$p'
# Attendu :
# Scaled up replica set catalogue-<v1> from 0 to 4
# Scaled up replica set catalogue-<v2> from 0 to 1      <- 5 Pods : 4 + maxSurge 1
# Scaled down replica set catalogue-<v1> from 4 to 3    <- seulement quand le nouveau Pod est AVAILABLE
# Scaled up replica set catalogue-<v2> from 1 to 2
# ...
# Scaled up replica set catalogue-<v2> from 3 to 4
# Scaled down replica set catalogue-<v1> from 1 to 0

kubectl get rs -l app=catalogue -o wide
# Attendu : ancien ReplicaSet (podinfo:6.7.0) à 0, nouveau (podinfo:6.7.1) à 4

kubectl logs trafic --since=90s | awk '{print $2}' | sort | uniq -c
# Attendu (les nombres varient) :
#      26 6.7.0
#      22 6.7.1
# Aucune ligne ECHEC.
```

| `replicas` | `maxSurge` | `maxUnavailable` | Pods max | Disponibles min | Usage                                                     |
|------------|------------|------------------|----------|-----------------|-----------------------------------------------------------|
| 4          | 1          | 0                | 5        | 4               | Service critique, capacité garantie                       |
| 4          | 1          | 1                | 5        | 3               | Rollout plus rapide                                       |
| 4          | 0          | 1                | 4        | 3               | Cluster plein, aucune ressource en plus                   |
| 10         | 25 % → 3   | 25 % → 2         | 13       | 8               | Défaut : `maxSurge` arrondi à l'entier supérieur, `maxUnavailable` à l'entier inférieur |

> **Bonne pratique.** Pour un service critique : `maxUnavailable: 0` et une `readinessProbe`. `maxSurge` et `maxUnavailable` ne peuvent pas valoir 0 tous les deux.

## Partie 4. Incident 1, image introuvable

Scénario : un collègue pousse un hotfix en urgence, directement avec `kubectl`, et se trompe de tag.

### 4.1 Livrer le hotfix

```bash
kubectl set image deployment/catalogue catalogue=ghcr.io/stefanprodan/podinfo:6.7.x
kubectl annotate deployment catalogue kubernetes.io/change-cause="hotfix : podinfo 6.7.x" --overwrite
# Attendu : deployment.apps/catalogue image updated
#           deployment.apps/catalogue annotated

kubectl rollout status deployment/catalogue
# Attendu, au bout de 60 s (progressDeadlineSeconds) :
# Waiting for deployment "catalogue" rollout to finish: 1 out of 4 new replicas have been updated...
# error: deployment "catalogue" exceeded its progress deadline

echo $?
# Attendu : 1
```

Un pipeline CI/CD teste ce code retour pour détecter l'échec d'une livraison.

### 4.2 Diagnostiquer le rollout bloqué

```bash
kubectl get deploy catalogue
# Attendu : READY 4/4, UP-TO-DATE 1, AVAILABLE 4

kubectl get pods -l app=catalogue
# Attendu : 4 Pods Running 1/1 et 1 Pod 0/1 ErrImagePull ou ImagePullBackOff

kubectl get deploy catalogue -o jsonpath='{.status.conditions[?(@.type=="Progressing")].reason}{"\n"}'
# Attendu : ProgressDeadlineExceeded

POD=$(kubectl get pods -l app=catalogue --no-headers | awk '$3 ~ /ImagePull/ {print $1; exit}')
kubectl describe pod "$POD" | grep -m1 'Failed to pull image'
# Attendu : Warning  Failed  ...  Failed to pull image "ghcr.io/stefanprodan/podinfo:6.7.x": ...
#           reading manifest 6.7.x in ghcr.io/stefanprodan/podinfo: manifest unknown

kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.1, aucune ligne ECHEC
```

Grâce à `maxUnavailable: 0`, le rollout s'est arrêté au premier Pod : les 4 Pods 6.7.1 servent toujours le trafic. `ProgressDeadlineExceeded` ne déclenche aucun rollback automatique.

### 4.3 Revenir à la révision précédente

```bash
kubectl rollout undo deployment/catalogue
# Attendu :
# Warning: resource deployments/catalogue was previously managed with 'kubectl apply'. ...
# deployment.apps/catalogue rolled back

kubectl rollout status deployment/catalogue
# Attendu : deployment "catalogue" successfully rolled out

kubectl get pods -l app=catalogue
# Attendu : 4 Pods Running 1/1. Le Pod 6.7.x passe en Terminating puis disparaît.

kubectl rollout history deployment/catalogue
# Attendu :
# REVISION  CHANGE-CAUSE
# 1         v1 : podinfo 6.7.0, mise en production
# 3         hotfix : podinfo 6.7.x
# 4         v2 : podinfo 6.7.1, correctif
```

La révision 2 est devenue la 4 : le rollback réutilise l'ancien ReplicaSet (même `pod-template-hash`) et lui donne le numéro suivant. Le rollback est immédiat, car ce ReplicaSet avait gardé ses 4 Pods.

```bash
kubectl diff -f catalogue-deploy.yaml; echo "code retour diff : $?"
# Attendu : aucune différence affichée, puis "code retour diff : 0"
```

> **Bonne pratique.** Le fichier versionné reste la référence. Après une modification en urgence avec `kubectl`, `kubectl diff` montre la dérive entre le cluster et le fichier.

## Partie 5. Incident 2, application jamais prête

Scénario : la version 6.8.0 écoute désormais sur le port 8080. L'équipe de développement a changé `PODINFO_PORT`, mais pas le `containerPort`.

### 5.1 Livrer la version 6.8.0

```bash
sed -i -e 's|podinfo:6.7.1|podinfo:6.8.0|' \
       -e 's|value: "9898"|value: "8080"|' \
       -e 's|change-cause: .*|change-cause: "v3 : podinfo 6.8.0, port 8080"|' catalogue-deploy.yaml

kubectl diff -f catalogue-deploy.yaml | grep -E '^[-+] '
# Attendu : change-cause, generation, PODINFO_PORT "9898" -> "8080" et image 6.7.1 -> 6.8.0.
#           Aucune ligne containerPort : il reste à 9898.

kubectl apply -f catalogue-deploy.yaml
kubectl rollout status deployment/catalogue
# Attendu, au bout de 60 s :
# error: deployment "catalogue" exceeded its progress deadline
```

### 5.2 Diagnostiquer les probes

```bash
kubectl get pods -l app=catalogue
# Attendu : 4 Pods 1/1 et 1 Pod 0/1 Running (ou CrashLoopBackOff) avec RESTARTS à 1 ou plus

POD=$(kubectl get pods -l app=catalogue --no-headers | awk '$2=="0/1" {print $1; exit}')
kubectl describe pod "$POD" | sed -n '/^Events:/,$p'
# Attendu, entre autres :
# Normal   Killing    ...  spec.containers{catalogue}: Container catalogue failed liveness probe, will be restarted
# Warning  Unhealthy  ...  spec.containers{catalogue}: Readiness probe failed: Get "http://<ip>:9898/readyz":
#                          dial tcp <ip>:9898: connect: connection refused
# Warning  Unhealthy  ...  spec.containers{catalogue}: Liveness probe failed: Get "http://<ip>:9898/healthz":
#                          dial tcp <ip>:9898: connect: connection refused

kubectl logs "$POD" | grep -m1 'Starting HTTP Server'
# Attendu : {"level":"info",...,"msg":"Starting HTTP Server.","addr":":8080"}

kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.7.1, aucune ligne ECHEC
```

L'application écoute sur 8080, les probes interrogent 9898.

| Probe en échec | Symptôme                                    | Effet                                  |
|----------------|---------------------------------------------|----------------------------------------|
| readiness      | Pod `0/1`, absent des endpoints du Service  | Pas de trafic, le rollout n'avance pas |
| liveness       | `Container ... will be restarted`           | Redémarrage, `RESTARTS` augmente       |

Sans readiness probe, ce Pod aurait été déclaré prêt : le rollout serait allé jusqu'au bout et tout le trafic serait parti vers des Pods qui ne répondent pas.

### 5.3 Revenir à une révision précise

Identifiez la révision qui exécute 6.7.1 avec le port 9898.

```bash
kubectl rollout history deployment/catalogue
# Attendu :
# REVISION  CHANGE-CAUSE
# 1         v1 : podinfo 6.7.0, mise en production
# 3         hotfix : podinfo 6.7.x
# 4         v2 : podinfo 6.7.1, correctif
# 5         v3 : podinfo 6.8.0, port 8080

for r in $(kubectl rollout history deployment/catalogue | awk 'NR>2 && NF {print $1}'); do
  echo "== révision $r"
  kubectl rollout history deployment/catalogue --revision=$r | grep -E 'Image:|PODINFO_PORT'
done
# Attendu :
# == révision 1
#     Image:	ghcr.io/stefanprodan/podinfo:6.7.0
#       PODINFO_PORT:	9898
# == révision 3
#     Image:	ghcr.io/stefanprodan/podinfo:6.7.x
#       PODINFO_PORT:	9898
# == révision 4
#     Image:	ghcr.io/stefanprodan/podinfo:6.7.1
#       PODINFO_PORT:	9898
# == révision 5
#     Image:	ghcr.io/stefanprodan/podinfo:6.8.0
#       PODINFO_PORT:	8080
```

La cible est la révision 4.

```bash
kubectl rollout undo deployment/catalogue --to-revision=4
kubectl rollout status deployment/catalogue
# Attendu : deployment.apps/catalogue rolled back
#           deployment "catalogue" successfully rolled out

kubectl get deploy catalogue -o wide
# Attendu : 4/4, IMAGES ghcr.io/stefanprodan/podinfo:6.7.1
```

> **Bonne pratique.** En production, vérifiez la cible avec `rollout history --revision=N` puis ciblez-la avec `--to-revision`. Un `undo` sans argument revient à la révision précédente, qui n'est pas forcément une version saine.

### 5.4 Corriger et relivrer

La cause est dans le fichier : `containerPort` doit suivre `PODINFO_PORT`. Les probes et le Service visent le port nommé `http`, ils suivent sans autre modification.

```yaml
          ports:
            - name: http
              containerPort: 8080     # corrigé
          env:
            - name: PODINFO_PORT
              value: "8080"
          readinessProbe:
            httpGet:
              path: /readyz
              port: http              # suit containerPort
```

```bash
sed -i -e 's|containerPort: 9898|containerPort: 8080|' \
       -e 's|change-cause: .*|change-cause: "v3.1 : podinfo 6.8.0, port 8080 aligné"|' catalogue-deploy.yaml

kubectl diff -f catalogue-deploy.yaml | grep -E '^[-+] '
# Attendu : change-cause, generation, PODINFO_PORT 9898 -> 8080, image 6.7.1 -> 6.8.0,
#           et cette fois containerPort 9898 -> 8080

kubectl apply -f catalogue-deploy.yaml
kubectl rollout status deployment/catalogue
# Attendu : deployment "catalogue" successfully rolled out

kubectl get endpointslices -l kubernetes.io/service-name=catalogue
# Attendu : une EndpointSlice en 8080 avec les 4 nouveaux Pods. L'ancienne en 9898 peut encore
#           lister des Pods en cours d'arrêt, elle se vide en quelques secondes.

kubectl logs trafic --since=90s | awk '{print $2}' | sort | uniq -c
# Attendu : des lignes 6.7.1 et 6.8.0, aucune ligne ECHEC
```

Le port a changé en cours de rollout sans coupure : pendant le rollout, le Service envoyait le trafic sur 9898 aux anciens Pods et sur 8080 aux nouveaux.

## Partie 6. Redémarrer sans changer de version

Scénario : un certificat monté dans les Pods a été renouvelé. Le fichier est mis à jour dans le volume, mais l'application ne le lit qu'au démarrage. Il faut recréer les Pods sans changer de version et sans coupure.

```bash
kubectl rollout restart deployment/catalogue
# Attendu : deployment.apps/catalogue restarted

kubectl rollout status deployment/catalogue
# Attendu : deployment "catalogue" successfully rolled out

kubectl get deploy catalogue -o jsonpath='{.spec.template.metadata.annotations}{"\n"}'
# Attendu : {"kubectl.kubernetes.io/restartedAt":"2026-..."}

kubectl logs trafic --since=60s | grep -c ECHEC
# Attendu : 0
```

`rollout restart` ajoute une annotation horodatée dans le template : nouveau ReplicaSet, nouvelle révision, rolling update classique.

```bash
kubectl get rs -l app=catalogue
# Attendu : 4 ReplicaSets, 1 actif à 4 et 3 anciens à 0 (revisionHistoryLimit: 3)

kubectl rollout history deployment/catalogue
# Attendu :
# REVISION  CHANGE-CAUSE
# 5         v3 : podinfo 6.8.0, port 8080
# 6         v2 : podinfo 6.7.1, correctif
# 7         v3.1 : podinfo 6.8.0, port 8080 aligné
# 8         v3.1 : podinfo 6.8.0, port 8080 aligné
```

- Les révisions 1 (6.7.0) et 3 (6.7.x) ont disparu : `revisionHistoryLimit: 3` a supprimé leurs ReplicaSets.
- La révision 4 est devenue la 6 lors du rollback de la Partie 5.
- La révision 8 (restart) reprend la `change-cause` de la 7, car l'annotation n'a pas changé.

> **Bonne pratique.** `revisionHistoryLimit` fixe la profondeur de rollback possible. Trop bas, vous perdez des versions de repli ; trop haut, les ReplicaSets à 0 s'accumulent.

## Partie 7. Scaling

### 7.1 Mesurer avant de scaler

```bash
kubectl top pods -l app=catalogue
# Attendu : 1m à 2m de CPU et 12 à 13Mi de mémoire par Pod.
#           Un Pod démarré il y a moins d'une minute peut encore manquer.
```

Les `requests` (50m / 64Mi) couvrent largement la consommation réelle. En production, réglez les `requests` d'après ces mesures : trop hautes, elles gaspillent le cluster ; trop basses, les nœuds sont surchargés.

### 7.2 Absorber un pic de charge

Scénario : une opération commerciale démarre, l'équipe passe à 6 réplicas en urgence.

```bash
kubectl scale deployment catalogue --replicas=6
kubectl rollout status deployment/catalogue
# Attendu : deployment.apps/catalogue scaled
#           Waiting for deployment "catalogue" rollout to finish: 4 of 6 updated replicas are available...
#           deployment "catalogue" successfully rolled out

kubectl get rs -l app=catalogue
# Attendu : le même ReplicaSet actif qu'en Partie 6, DESIRED 6. Aucun nouveau ReplicaSet.

kubectl rollout history deployment/catalogue | tail -n 2
# Attendu : 8         v3.1 : podinfo 6.8.0, port 8080 aligné   (le scaling ne crée pas de révision)
```

Le lendemain, un collègue relivre le fichier sans savoir que le scaling a été fait à la main.

```bash
kubectl apply -f catalogue-deploy.yaml
# Attendu : deployment.apps/catalogue configured

kubectl get deploy catalogue
# Attendu : READY 4/4. Le scaling manuel est perdu.
```

### 7.3 Rendre le scaling durable

```bash
sed -i 's|replicas: 4|replicas: 6|' catalogue-deploy.yaml
kubectl diff -f catalogue-deploy.yaml | grep -E '^[-+] '
# Attendu :
# -  generation: <n>
# +  generation: <n+1>
# -  replicas: 4
# +  replicas: 6

kubectl apply -f catalogue-deploy.yaml
kubectl rollout status deployment/catalogue
kubectl get deploy catalogue
# Attendu : READY 6/6
```

> **Bonne pratique.** Un `kubectl scale` est une action d'urgence : reportez la valeur dans le fichier versionné. Si un HorizontalPodAutoscaler gère le Deployment (J2), retirez `replicas` du manifeste, sinon chaque `apply` écrase sa décision.

## Partie 8. Exercice de synthèse

Préparation, à lancer telle quelle :

```bash
kubectl patch deployment catalogue --type=json -p '[
  {"op":"replace","path":"/spec/template/spec/containers/0/resources/requests/memory","value":"8Gi"},
  {"op":"replace","path":"/spec/template/spec/containers/0/resources/limits/memory","value":"8Gi"}]'
kubectl annotate deployment catalogue kubernetes.io/change-cause="v4 : tuning mémoire" --overwrite
# Attendu : deployment.apps/catalogue patched
#           deployment.apps/catalogue annotated
```

Énoncé (10 minutes) :

1. Le dernier rollout de `catalogue` ne se termine pas. Trouvez la cause exacte, avec le message du scheduler.
2. Indiquez si les clients voient des erreurs.
3. Remettez le service dans l'état décrit par `catalogue-deploy.yaml` : 6 Pods prêts et aucune différence affichée par `kubectl diff -f catalogue-deploy.yaml`.

<details><summary>Solution</summary>

```bash
kubectl get pods -l app=catalogue
# Attendu : 6 Pods Running 1/1 et 1 Pod 0/1 Pending

POD=$(kubectl get pods -l app=catalogue --field-selector=status.phase=Pending -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod "$POD" | grep FailedScheduling
# Attendu : Warning  FailedScheduling  ...  0/5 nodes are available: 2 Insufficient memory,
#           3 node(s) had untolerated taint(s). preemption: ...

kubectl logs trafic --since=60s | awk '{print $2}' | sort | uniq -c
# Attendu : une seule ligne 6.8.0, aucune ligne ECHEC
```

Aucun worker ne dispose de 8Gi de mémoire allouable : le nouveau Pod reste `Pending`. Avec `maxUnavailable: 0`, le rollout s'arrête au premier Pod et les 6 Pods existants continuent de servir.

```bash
kubectl apply -f catalogue-deploy.yaml
kubectl rollout status deployment/catalogue
# Attendu : deployment.apps/catalogue configured
#           deployment "catalogue" successfully rolled out

kubectl diff -f catalogue-deploy.yaml; echo "code retour diff : $?"
# Attendu : code retour diff : 0
```

`kubectl apply` remet les valeurs du fichier versionné : c'est la correction à privilégier. `kubectl rollout undo` fonctionne aussi, mais contrôlez ensuite la dérive avec `kubectl diff`.

</details>

## Vérification finale

```bash
kubectl get deploy catalogue
# Attendu : READY 6/6, UP-TO-DATE 6, AVAILABLE 6

kubectl get deploy catalogue -o jsonpath='{.spec.template.spec.containers[0].image} {.spec.template.spec.containers[0].ports[0].containerPort}{"\n"}'
# Attendu : ghcr.io/stefanprodan/podinfo:6.8.0 8080

kubectl get deploy catalogue -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
# Attendu : {"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}}

kubectl get deploy catalogue -o jsonpath='{.spec.template.spec.containers[0].readinessProbe.httpGet.path} {.spec.template.spec.containers[0].livenessProbe.httpGet.path}{"\n"}'
# Attendu : /readyz /healthz

kubectl get deploy catalogue -o jsonpath='{.spec.strategy.rollingUpdate}{"\n"}'
# Attendu : {"maxSurge":1,"maxUnavailable":0}

kubectl get rs -l app=catalogue --no-headers | wc -l
# Attendu : 4

kubectl diff -f catalogue-deploy.yaml; echo "code retour diff : $?"
# Attendu : code retour diff : 0

kubectl logs trafic | grep -c ECHEC
# Attendu : 0 sur l'ensemble du lab
```

## Nettoyage

```bash
kubectl delete namespace deployment-prod
# Attendu : namespace "deployment-prod" deleted

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/deployment-prod

kubectl get ns deployment-prod
# Attendu : Error from server (NotFound): namespaces "deployment-prod" not found
```
