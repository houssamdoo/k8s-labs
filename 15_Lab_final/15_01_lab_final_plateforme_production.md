# Lab 15_01 Lab final : une plateforme web de production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Architecture cible](#architecture-cible)
- [Partie 0. État du cluster](#partie-0-état-du-cluster)
- [Partie 1. Namespaces et gouvernance](#partie-1-namespaces-et-gouvernance)
  - [1.1 Les namespaces](#11-les-namespaces)
  - [1.2 LimitRange et ResourceQuota](#12-limitrange-et-resourcequota)
  - [1.3 Les garde-fous en action](#13-les-garde-fous-en-action)
- [Partie 2. Le contrôleur Ingress](#partie-2-le-contrôleur-ingress)
- [Partie 3. Les applications](#partie-3-les-applications)
  - [3.1 prod : frontend](#31-prod--frontend)
  - [3.2 prod : auth](#32-prod--auth)
  - [3.3 dev : frontend](#33-dev--frontend)
  - [3.4 apps : catalogue](#34-apps--catalogue)
  - [3.5 Vérifier le déploiement](#35-vérifier-le-déploiement)
- [Partie 4. Le routage HTTP](#partie-4-le-routage-http)
- [Partie 5. Les tests depuis le PC](#partie-5-les-tests-depuis-le-pc)
- [Partie 6. Rolling update sans coupure](#partie-6-rolling-update-sans-coupure)
- [Partie 7. Maintenance d'un nœud](#partie-7-maintenance-dun-nœud)
  - [7.1 La répartition avant l'intervention](#71-la-répartition-avant-lintervention)
  - [7.2 Le drain](#72-le-drain)
  - [7.3 Le retour du nœud](#73-le-retour-du-nœud)
- [Partie 8. Montée en charge et HPA](#partie-8-montée-en-charge-et-hpa)
  - [8.1 La chaîne de mesure](#81-la-chaîne-de-mesure)
  - [8.2 La charge](#82-la-charge)
  - [8.3 Le retour au calme](#83-le-retour-au-calme)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

Ce lab assemble les modules précédents sur un cas complet. À la fin, vous savez :

- découper un cluster en namespaces gouvernés par des `LimitRange` et des `ResourceQuota` qui laissent la place à l'autoscaling ;
- écrire des Deployments de production : stratégie `RollingUpdate`, sondes, ressources, ports nommés, contexte de sécurité ;
- répartir les Pods sur les workers et protéger la disponibilité avec un `PodDisruptionBudget` ;
- publier plusieurs applications derrière une seule IP MetalLB, avec Traefik, par nom d'hôte et par chemin, avec réécriture ;
- tester depuis votre poste comme le ferait un navigateur ;
- livrer une nouvelle version sans perdre une requête ;
- vider un worker pour maintenance sans coupure de la production ;
- dimensionner un HPA `autoscaling/v2`, le voir monter sous charge et redescendre.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`), plus votre PC pour la partie 5 |
| Kubernetes            | v1.37.4, runtime CRI-O                                                  |
| Nœuds                 | `k8s-master-01` à `03` en `10.10.10.11` à `13`, `k8s-worker-01` et `02` en `10.10.10.21` et `22` |
| CNI                   | Calico, Pods dans `10.244.0.0/16`                                       |
| MetalLB               | v0.16.2, mode L2, pool `lab-pool` de `10.10.10.240` à `10.10.10.250`    |
| metrics-server        | installé dans `kube-system`                                             |
| Helm                  | v3.22 sur `k8s-master-01`                                               |
| Ingress Controller    | Traefik v3.7.19, chart 42.4.1, installé dans ce lab sur `10.10.10.249`  |
| Namespaces            | `prod`, `dev`, `apps`, plus `traefik` pour le contrôleur et `charge` pour le test de charge |
| Répertoire de travail | `~/lab-final`                                                           |
| Images                | `traefik/whoami:v1.11.0`, `nginx:1.27-alpine`, `busybox:1.36`           |
| Durée                 | 2 h 30 environ                                                          |

Modules à connaître : ressources et quotas (05), scheduling (06), HPA (07), Services (09 à 11), Ingress (12). Le lab installe un contrôleur pour tout le cluster et met un worker en maintenance : un seul participant à la fois sur ce cluster, et le nettoyage final n'est pas optionnel.

## Architecture cible

```text
                         PC (navigateur, curl)
                                  |
                 10.10.10.249:80, IP fixe MetalLB (L2)
                                  |
              Service traefik, LoadBalancer, externalTrafficPolicy Local
                                  |
            Traefik, 2 Pods, un par worker, IngressClass "traefik"
                                  |
   +------------------------------+-------------------+---------------------+
   |                              |                   |                     |
 prod.domain.lan/           prod.domain.lan/auth   dev.domain.lan/    domain-app.lan/
   |                              | stripPrefix       |                     |
 Service frontend (prod)    Service auth (prod)   Service frontend (dev)  Service catalogue (apps)
 2 à 6 Pods, HPA, PDB       2 Pods, PDB           1 Pod                  2 Pods, PDB
```

| Exigence                                                   | Réponse Kubernetes                                       | Partie |
|------------------------------------------------------------|----------------------------------------------------------|--------|
| Chaque environnement isolé, avec un budget                  | namespaces, `ResourceQuota`, `LimitRange`, Pod Security   | 1      |
| Une seule entrée HTTP pour tous les sites                   | Traefik derrière un `LoadBalancer` MetalLB                | 2      |
| `prod.domain.lan/auth` sert l'authentification, sans le préfixe | Ingress par chemin, Middleware `stripPrefix`         | 4      |
| Une livraison ne coupe pas le service                       | `RollingUpdate`, `maxUnavailable: 0`, sondes, `preStop`   | 3, 6   |
| La perte ou la maintenance d'un worker ne coupe pas le service | `topologySpreadConstraints`, `PodDisruptionBudget`    | 3, 7   |
| La production absorbe un pic de trafic                      | HPA sur le CPU, quota dimensionné pour le maximum         | 1, 8   |

Les applications sont des `traefik/whoami` : chaque réponse donne le nom de l'application (`Name`), le Pod qui a répondu, le chemin reçu et les en-têtes. On lit ce que la plateforme a fait de la requête. La seconde application, `catalogue`, est un nginx qui sert une page fixe.

## Partie 0. État du cluster

```bash
ssh ubuntu@10.10.10.11
```

Avant de déployer quoi que ce soit, on regarde ce qui est en place. Les nœuds :

```bash
kubectl get nodes -o wide
# Attendu : 5 nœuds Ready en v1.37.4, 3 control-plane et 2 workers

kubectl get nodes -o custom-columns=NOM:.metadata.name,CPU:.status.allocatable.cpu,MEMOIRE:.status.allocatable.memory,TAINTS:.spec.taints[*].key
# Attendu : 2 CPU par nœud, les masters portent node-role.kubernetes.io/control-plane, les workers aucun taint
```

Seuls les deux workers reçoivent des applications : quatre CPU pour tout le lab. Le réseau des Pods et MetalLB :

```bash
kubectl -n kube-system get pods -l k8s-app=calico-node -o wide --no-headers | wc -l
# Attendu : 5, un Pod calico-node par nœud

kubectl -n metallb-system get pods
# Attendu : controller-... et 5 speaker-... Running

kubectl -n metallb-system get ipaddresspools,l2advertisements
# Attendu : lab-pool ["10.10.10.240-10.10.10.250"], lab-l2

kubectl get svc -A --field-selector spec.type=LoadBalancer
# Attendu : No resources found, 10.10.10.249 est libre
```

Le contrôleur Ingress et metrics-server :

```bash
kubectl get ingressclass
# Attendu : No resources found, aucun contrôleur Ingress

kubectl -n kube-system get deploy metrics-server
# Attendu : 1/1

kubectl get apiservice v1beta1.metrics.k8s.io
# Attendu : AVAILABLE True

kubectl top nodes
# Attendu : une ligne par nœud avec CPU et mémoire
```

Sans metrics-server, `kubectl top` échoue et le HPA de la partie 8 reste en `<unknown>`. Les namespaces du lab ne doivent pas exister :

```bash
kubectl get ns prod dev apps charge traefik
# Attendu : 5 lignes Error from server (NotFound)
```

Photographiez les objets de cluster que le lab va toucher. La comparaison se fait au nettoyage :

```bash
mkdir -p ~/lab-final/{prod,dev,apps} && cd ~/lab-final
kubectl get crd,ingressclass,clusterrole,clusterrolebinding -o name | sort > ~/lab-final/cluster-avant.txt
wc -l < ~/lab-final/cluster-avant.txt
# Attendu : un nombre, à comparer en fin de lab
```

## Partie 1. Namespaces et gouvernance

### 1.1 Les namespaces

Un namespace par environnement, et un pour l'application indépendante :

```bash
cat > 00-namespaces.yaml <<'EOF'
# prod et dev : Pod Security "restricted", aucun Pod root ni privilégié n'est admis
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    environnement: production
    app.kubernetes.io/part-of: lab-final
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    environnement: developpement
    app.kubernetes.io/part-of: lab-final
    pod-security.kubernetes.io/enforce: restricted
---
# apps : l'image nginx officielle démarre en root, le profil "baseline" l'accepte
apiVersion: v1
kind: Namespace
metadata:
  name: apps
  labels:
    environnement: production
    app.kubernetes.io/part-of: lab-final
    pod-security.kubernetes.io/enforce: baseline
EOF
kubectl apply -f 00-namespaces.yaml
# Attendu : namespace/prod created, namespace/dev created, namespace/apps created

kubectl get ns -l app.kubernetes.io/part-of=lab-final -L environnement,pod-security.kubernetes.io/enforce
# Attendu :
# NAME   STATUS   AGE   ENVIRONNEMENT   ENFORCE
# apps   Active   ...   production      baseline
# dev    Active   ...   developpement   restricted
# prod   Active   ...   production      restricted
```

Les labels servent aux sélecteurs : une NetworkPolicy, un outil de supervision ou un `kubectl` peuvent viser tous les namespaces de production d'un coup. Le label `pod-security.kubernetes.io/enforce` active Pod Security Admission, intégré à l'apiserver. En production, `apps` passerait en `restricted` avec une image nginx non-root.

### 1.2 LimitRange et ResourceQuota

Le `LimitRange` pose des valeurs par défaut sur les conteneurs qui n'en déclarent pas, et un plafond par conteneur. Le `ResourceQuota` plafonne le namespace entier. Les deux vont ensemble : dès qu'un quota porte sur `requests.cpu`, tout Pod sans `requests` est refusé, sauf si un `LimitRange` les fournit.

Le quota de `prod` se calcule depuis le pire cas, pas depuis l'état au repos : le HPA au maximum, plus le Pod de surplus d'un rolling update.

| Charge de `prod`                         | requests CPU | requests mémoire | limits CPU | limits mémoire | Pods |
|------------------------------------------|--------------|------------------|------------|----------------|------|
| `frontend` : 6 réplicas (max du HPA) + 1 en surge | 7 × 50m = 350m | 7 × 32Mi = 224Mi | 7 × 200m = 1400m | 7 × 64Mi = 448Mi | 7 |
| `auth` : 2 réplicas + 1 en surge          | 3 × 25m = 75m | 3 × 32Mi = 96Mi | 3 × 100m = 300m | 3 × 64Mi = 192Mi | 3 |
| Total au pire                            | 425m         | 320Mi            | 1700m      | 640Mi          | 10   |
| Quota retenu                             | 600m         | 512Mi            | 2          | 1Gi            | 12   |

La marge couvre un Pod de débogage ou un `Job` ponctuel. Un quota calculé sur les 2 réplicas du repos bloquerait le HPA au premier pic : les Pods supplémentaires seraient refusés par l'apiserver, avec un simple événement `FailedCreate` sur le ReplicaSet.

```bash
cat > 01-gouvernance.yaml <<'EOF'
# ---------- prod ----------
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-conteneurs
  namespace: prod
spec:
  limits:
    - type: Container
      defaultRequest:        # posé si le conteneur n'a pas de requests
        cpu: 50m
        memory: 32Mi
      default:               # posé si le conteneur n'a pas de limits
        cpu: 200m
        memory: 64Mi
      max:                   # aucun conteneur au-dessus
        cpu: 500m
        memory: 256Mi
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: budget
  namespace: prod
spec:
  hard:
    pods: "12"
    requests.cpu: 600m
    requests.memory: 512Mi
    limits.cpu: "2"
    limits.memory: 1Gi
    # Aucune exposition directe : tout passe par l'Ingress
    services.loadbalancers: "0"
    services.nodeports: "0"
---
# ---------- dev : 1 réplica + 1 en surge ----------
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-conteneurs
  namespace: dev
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 50m
        memory: 32Mi
      default:
        cpu: 200m
        memory: 64Mi
      max:
        cpu: 500m
        memory: 256Mi
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: budget
  namespace: dev
spec:
  hard:
    pods: "4"
    requests.cpu: 200m
    requests.memory: 256Mi
    limits.cpu: "1"
    limits.memory: 512Mi
    services.loadbalancers: "0"
    services.nodeports: "0"
---
# ---------- apps : 2 réplicas + 1 en surge ----------
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-conteneurs
  namespace: apps
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 25m
        memory: 32Mi
      default:
        cpu: 100m
        memory: 64Mi
      max:
        cpu: 500m
        memory: 256Mi
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: budget
  namespace: apps
spec:
  hard:
    pods: "5"
    requests.cpu: 200m
    requests.memory: 256Mi
    limits.cpu: "1"
    limits.memory: 512Mi
    services.loadbalancers: "0"
    services.nodeports: "0"
EOF
kubectl apply -f 01-gouvernance.yaml
# Attendu : 3 limitrange/limites-conteneurs created, 3 resourcequota/budget created

kubectl get resourcequota -A
# Attendu : une ligne budget dans apps, dev et prod, tout à 0 dans REQUEST et LIMIT
```

### 1.3 Les garde-fous en action

`--dry-run=server` envoie la requête à l'apiserver, qui passe toutes les admissions sans rien enregistrer. On voit ce que le cluster ferait d'un Pod.

Un Pod sans ressources dans `apps` reçoit celles du `LimitRange` :

```bash
kubectl -n apps run essai --image=nginx:1.27-alpine --dry-run=server -o jsonpath='{.spec.containers[0].resources}{"\n"}'
# Attendu : {"limits":{"cpu":"100m","memory":"64Mi"},"requests":{"cpu":"25m","memory":"32Mi"}}
```

Le même Pod, sans contexte de sécurité, dans `prod` :

```bash
kubectl -n prod run essai --image=busybox:1.36 --dry-run=server
# Attendu :
# Error from server (Forbidden): pods "essai" is forbidden: violates PodSecurity "restricted:latest":
# allowPrivilegeEscalation != false ..., unrestricted capabilities ..., runAsNonRoot != true ..., seccompProfile ...
```

Le message liste tout ce qui manque. Les Deployments de la partie 3 déclarent chacun de ces champs. Un Service exposé directement :

```bash
kubectl -n prod create service nodeport essai --tcp=80:8080 --dry-run=server
# Attendu :
# error: failed to create NodePort service: services "essai" is forbidden: exceeded quota: budget,
# requested: services.nodeports=1, used: services.nodeports=0, limited: services.nodeports=0
```

Personne ne contourne l'Ingress avec un NodePort ou une IP MetalLB de plus.

## Partie 2. Le contrôleur Ingress

Traefik, installé comme au lab 12 dans sa version durcie : deux Pods répartis, PodDisruptionBudget, IP client conservée, classe obligatoire.

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update traefik
helm search repo traefik/traefik --version 42.4.1
# Attendu : traefik/traefik   42.4.1   v3.7.19   ...

cat > traefik-values.yaml <<'EOF'
deployment:
  replicas: 2
  # Le label commun du lab : la maintenance de la partie 7 vise ces Pods
  podLabels:
    app.kubernetes.io/part-of: lab-final
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    nodeTaintsPolicy: Honor
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: traefik
    matchLabelKeys:
      - pod-template-hash
podDisruptionBudget:
  enabled: true
  maxUnavailable: 1
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 256Mi
service:
  spec:
    type: LoadBalancer
    externalTrafficPolicy: Local
  annotations:
    metallb.io/loadBalancerIPs: 10.10.10.249
ingressClass:
  enabled: true
  isDefaultClass: false
providers:
  kubernetesIngress:
    enabled: true
    # Seuls les Ingress de classe "traefik" sont servis
    ingressClass: traefik
    # /auth couvre /auth et /auth/..., pas /authentification
    strictPrefixMatching: true
  kubernetesCRD:
    enabled: true
EOF

helm upgrade --install traefik traefik/traefik --version 42.4.1 \
  --namespace traefik --create-namespace \
  -f traefik-values.yaml --wait --timeout 5m
# Attendu : STATUS: deployed ... traefik with docker.io/traefik:v3.7.19 has been deployed successfully on traefik namespace!
```

| Valeur                                    | Raison                                                                  |
|-------------------------------------------|-------------------------------------------------------------------------|
| `replicas: 2` et `topologySpreadConstraints` | un Pod par worker : l'entrée survit à la perte d'un nœud            |
| `nodeTaintsPolicy: Honor`                 | les masters et un worker en maintenance ne comptent pas dans le calcul de l'écart |
| `podDisruptionBudget`                     | un drain ne vide jamais les deux Pods à la fois                         |
| `externalTrafficPolicy: Local`            | pas de SNAT : les applications voient l'IP du PC                        |
| `metallb.io/loadBalancerIPs`              | l'adresse inscrite dans le DNS ou `/etc/hosts` ne bouge pas             |
| `ingressClass: traefik` dans le provider  | un Ingress sans classe n'est servi par personne                         |
| `strictPrefixMatching: true`              | `Prefix` suit la spécification : comparaison par segment de chemin      |

```bash
kubectl -n traefik get pods -o wide
# Attendu : 2 Pods traefik-... Running, un sur k8s-worker-01, un sur k8s-worker-02

kubectl -n traefik get svc traefik
# Attendu : TYPE LoadBalancer, EXTERNAL-IP 10.10.10.249, PORT(S) 80:3xxxx/TCP,443:3xxxx/TCP

kubectl get ingressclass
# Attendu : traefik   traefik.io/ingress-controller

curl -s -o /dev/null -w '%{http_code}\n' http://10.10.10.249/
# Attendu : 404, Traefik répond et n'a encore aucune route
```

## Partie 3. Les applications

Tous les Deployments suivent le même modèle :

| Réglage                                  | Pourquoi                                                                 |
|------------------------------------------|--------------------------------------------------------------------------|
| `maxSurge: 1`, `maxUnavailable: 0`       | un nouveau Pod prêt avant chaque arrêt : la capacité ne baisse jamais    |
| `minReadySeconds: 5`                     | un Pod doit rester prêt 5 secondes avant de compter comme disponible     |
| `readinessProbe`                         | pas de trafic avant que le Pod réponde, ni pendant qu'il ne répond plus  |
| `livenessProbe`                          | un processus bloqué est redémarré                                        |
| `preStop: sleep 5`                       | le Pod continue de servir pendant que Traefik et kube-proxy le retirent  |
| `requests` et `limits`                   | le scheduler place, le quota compte, le HPA calcule son pourcentage     |
| ports nommés `http`                      | sondes, Service et Ingress visent un nom, le numéro peut changer        |
| `securityContext`                        | non-root, système de fichiers en lecture seule, aucune capacité         |
| `topologySpreadConstraints`              | les réplicas se répartissent sur les deux workers                        |

Le `preStop` utilise l'action native `sleep` du kubelet : l'image whoami ne contient pas de shell, un `exec` de `sleep` y échouerait.

### 3.1 prod : frontend

```bash
cat > prod/frontend.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: prod
  labels:
    app.kubernetes.io/name: frontend
    app.kubernetes.io/part-of: lab-final
spec:
  # Pas de "replicas" : le HPA en est le seul propriétaire.
  # Un replicas ici serait réappliqué à chaque kubectl apply et écraserait le HPA.
  revisionHistoryLimit: 5
  minReadySeconds: 5
  progressDeadlineSeconds: 120
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: frontend
  template:
    metadata:
      labels:
        app.kubernetes.io/name: frontend
        app.kubernetes.io/part-of: lab-final
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: frontend
          # L'écart se calcule par révision : un rolling update ne compte pas les anciens Pods
          matchLabelKeys:
            - pod-template-hash
      containers:
        - name: whoami
          image: traefik/whoami:v1.11.0
          args: ["--name=frontend-v1", "--port=8080"]
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 200m
              memory: 64Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: prod
  labels:
    app.kubernetes.io/name: frontend
    app.kubernetes.io/part-of: lab-final
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: frontend
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60     # en % des requests CPU, 60 % de 50m = 30m par Pod
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60 # 300 par défaut, réduit pour le lab
      policies:
        - type: Pods
          value: 2
          periodSeconds: 30
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: frontend
  namespace: prod
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: frontend
EOF
```

`maxUnavailable: 1` plutôt que `minAvailable` : la règle reste juste quand le HPA change le nombre de réplicas.

### 3.2 prod : auth

Le service d'authentification. Même modèle, sans HPA, avec moins de ressources :

```bash
cat > prod/auth.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth
  namespace: prod
  labels:
    app.kubernetes.io/name: auth
    app.kubernetes.io/part-of: lab-final
spec:
  replicas: 2
  revisionHistoryLimit: 5
  minReadySeconds: 5
  progressDeadlineSeconds: 120
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: auth
  template:
    metadata:
      labels:
        app.kubernetes.io/name: auth
        app.kubernetes.io/part-of: lab-final
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: auth
          matchLabelKeys:
            - pod-template-hash
      containers:
        - name: whoami
          image: traefik/whoami:v1.11.0
          args: ["--name=auth", "--port=8080"]
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          resources:
            requests:
              cpu: 25m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: auth
  namespace: prod
  labels:
    app.kubernetes.io/name: auth
    app.kubernetes.io/part-of: lab-final
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: auth
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: auth
  namespace: prod
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: auth
EOF
```

### 3.3 dev : frontend

La même application, réglée pour le développement : un réplica, pas de HPA, pas de PDB. Une coupure de quelques secondes pendant une maintenance est acceptée en dev. Un PDB `maxUnavailable: 0` sur un réplica unique bloquerait au contraire tout drain du nœud.

```bash
cat > dev/frontend.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: dev
  labels:
    app.kubernetes.io/name: frontend
    app.kubernetes.io/part-of: lab-final
spec:
  replicas: 1
  revisionHistoryLimit: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: frontend
  template:
    metadata:
      labels:
        app.kubernetes.io/name: frontend
        app.kubernetes.io/part-of: lab-final
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: whoami
          image: traefik/whoami:v1.11.0
          args: ["--name=frontend-dev", "--port=8080"]
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 200m
              memory: 64Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: dev
  labels:
    app.kubernetes.io/name: frontend
    app.kubernetes.io/part-of: lab-final
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: frontend
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
```

### 3.4 apps : catalogue

La seconde application, indépendante : un nginx qui sert une page fixe. La configuration vit dans une ConfigMap, l'image reste celle de l'éditeur.

```bash
cat > apps/catalogue.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: catalogue-nginx
  namespace: apps
data:
  default.conf: |
    server {
        listen 8080;
        location = /healthz {
            access_log off;
            default_type text/plain;
            return 200 "ok\n";
        }
        location / {
            default_type text/plain;
            return 200 "catalogue - pod $hostname\n";
        }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  namespace: apps
  labels:
    app.kubernetes.io/name: catalogue
    app.kubernetes.io/part-of: lab-final
spec:
  replicas: 2
  revisionHistoryLimit: 5
  minReadySeconds: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: catalogue
  template:
    metadata:
      labels:
        app.kubernetes.io/name: catalogue
        app.kubernetes.io/part-of: lab-final
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: catalogue
          matchLabelKeys:
            - pod-template-hash
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          resources:
            requests:
              cpu: 25m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
          securityContext:
            allowPrivilegeEscalation: false
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d
              readOnly: true
      volumes:
        - name: conf
          configMap:
            name: catalogue-nginx
---
apiVersion: v1
kind: Service
metadata:
  name: catalogue
  namespace: apps
  labels:
    app.kubernetes.io/name: catalogue
    app.kubernetes.io/part-of: lab-final
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: catalogue
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: catalogue
  namespace: apps
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: catalogue
EOF
```

### 3.5 Vérifier le déploiement

```bash
kubectl apply -f prod/ -f dev/ -f apps/
# Attendu : chaque objet created, aucune ligne Warning

kubectl -n prod rollout status deployment frontend --timeout=120s
kubectl -n prod rollout status deployment auth --timeout=120s
kubectl -n dev rollout status deployment frontend --timeout=120s
kubectl -n apps rollout status deployment catalogue --timeout=120s
# Attendu : 4 fois successfully rolled out

kubectl -n prod get hpa frontend
# Attendu : TARGETS cpu: <unknown>/60%, MINPODS 2, MAXPODS 6, REPLICAS 1 ou 2
```

Le Deployment `frontend` de prod a démarré avec 1 Pod, la valeur par défaut, puis le HPA l'a porté à 2 : son minimum. `<unknown>` dure jusqu'à la première mesure de metrics-server sur les nouveaux Pods, une minute environ.

```bash
kubectl -n prod rollout status deployment frontend --timeout=120s
kubectl get pods -A -l app.kubernetes.io/part-of=lab-final -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,PRET:.status.containerStatuses[0].ready,NOEUD:.spec.nodeName --sort-by=.metadata.namespace
# Attendu : 9 Pods prêts
#   apps      catalogue-...  true  un sur chaque worker
#   dev       frontend-...   true  un worker
#   prod      auth-...       true  un sur chaque worker
#   prod      frontend-...   true  un sur chaque worker
#   traefik   traefik-...    true  un sur chaque worker
```

Les Pods de Traefik apparaissent aussi : ils portent le label commun grâce à `deployment.podLabels`. Le budget consommé :

```bash
kubectl describe resourcequota budget -n prod
# Attendu :
# Resource                Used   Hard
# --------                ----   ----
# limits.cpu              600m   2
# limits.memory           256Mi  1Gi
# pods                    4      12
# requests.cpu            150m   600m
# requests.memory         128Mi  512Mi
# services.loadbalancers   0      0
# services.nodeports      0      0
```

Les sondes et les EndpointSlices, de l'intérieur :

```bash
kubectl -n prod get endpointslices -l kubernetes.io/service-name=frontend
# Attendu : PORTS 8080, ENDPOINTS les IP des 2 Pods frontend

kubectl -n prod describe pod -l app.kubernetes.io/name=frontend | grep -E 'Liveness|Readiness' | sort -u
# Attendu :
#     Liveness:     http-get http://:http/health delay=0s timeout=1s period=10s successThreshold=1 failureThreshold=3
#     Readiness:    http-get http://:http/health delay=0s timeout=1s period=5s successThreshold=1 failureThreshold=2

kubectl -n prod get deploy frontend -o jsonpath='{.spec.template.spec.containers[0].lifecycle}{"\n"}'
# Attendu : {"preStop":{"sleep":{"seconds":5}}}
```

Les sondes visent le port par son nom, `http`.

## Partie 4. Le routage HTTP

Quatre Ingress et un Middleware. Chaque Ingress vit dans le namespace de son Service : un Ingress ne vise jamais un Service d'un autre namespace.

```bash
cat > prod/ingress.yaml <<'EOF'
# Retire /auth avant de transmettre : l'application auth attend /login, pas /auth/login
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: strip-auth
  namespace: prod
spec:
  stripPrefix:
    prefixes:
      - /auth
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend
  namespace: prod
spec:
  ingressClassName: traefik
  rules:
    - host: prod.domain.lan
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  name: http
---
# Un Ingress séparé pour /auth : l'annotation de middleware s'applique à toutes les règles d'un Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: auth
  namespace: prod
  annotations:
    traefik.ingress.kubernetes.io/router.middlewares: prod-strip-auth@kubernetescrd
spec:
  ingressClassName: traefik
  rules:
    - host: prod.domain.lan
      http:
        paths:
          - path: /auth
            pathType: Prefix
            backend:
              service:
                name: auth
                port:
                  name: http
EOF

cat > dev/ingress.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend
  namespace: dev
spec:
  ingressClassName: traefik
  rules:
    - host: dev.domain.lan
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  name: http
EOF

cat > apps/ingress.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: catalogue
  namespace: apps
spec:
  ingressClassName: traefik
  rules:
    - host: domain-app.lan
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: catalogue
                port:
                  name: http
EOF

kubectl apply -f prod/ingress.yaml -f dev/ingress.yaml -f apps/ingress.yaml
sleep 5
kubectl get ingress -A
# Attendu :
# NAMESPACE   NAME        CLASS     HOSTS             ADDRESS        PORTS   AGE
# apps        catalogue   traefik   domain-app.lan    10.10.10.249   80      ...
# dev         frontend    traefik   dev.domain.lan    10.10.10.249   80      ...
# prod        auth        traefik   prod.domain.lan   10.10.10.249   80      ...
# prod        frontend    traefik   prod.domain.lan   10.10.10.249   80      ...
```

Le port du backend est désigné par son nom, `http` : le Service peut changer de numéro sans toucher à l'Ingress. Les noms `*.lan` n'existent dans aucun DNS. Sur le master, `curl --resolve` associe le nom à l'IP pour une requête, comme le ferait une entrée DNS :

```bash
t() { printf '%-32s -> ' "$1$2"; curl -s --resolve "$1:80:10.10.10.249" "http://$1$2" | grep -E '^Name|^GET|^catalogue' | tr '\n' ' '; echo; }

t prod.domain.lan /
t prod.domain.lan /panier
t prod.domain.lan /auth
t prod.domain.lan /auth/login
t prod.domain.lan /authentification
t dev.domain.lan /
t domain-app.lan /
# Attendu :
# prod.domain.lan/                 -> Name: frontend-v1 GET / HTTP/1.1
# prod.domain.lan/panier           -> Name: frontend-v1 GET /panier HTTP/1.1
# prod.domain.lan/auth             -> Name: auth GET / HTTP/1.1
# prod.domain.lan/auth/login       -> Name: auth GET /login HTTP/1.1
# prod.domain.lan/authentification -> Name: frontend-v1 GET /authentification HTTP/1.1
# dev.domain.lan/                  -> Name: frontend-dev GET / HTTP/1.1
# domain-app.lan/                  -> catalogue - pod catalogue-...
```

`/auth/login` arrive en `/login` chez auth : le Middleware a retiré le préfixe. `/authentification` reste au frontend grâce à `strictPrefixMatching`. Sans ce réglage, Traefik compare des chaînes de caractères et l'enverrait à auth.

```bash
curl -s --resolve prod.domain.lan:80:10.10.10.249 http://prod.domain.lan/auth/login | grep -E '^X-Forwarded-(Prefix|Host|For)'
# Attendu :
# X-Forwarded-For: 10.244.151.128
# X-Forwarded-Host: prod.domain.lan
# X-Forwarded-Prefix: /auth

curl -s -o /dev/null -w '%{http_code}\n' --resolve inconnu.domain.lan:80:10.10.10.249 http://inconnu.domain.lan/
# Attendu : 404
```

`X-Forwarded-Prefix` dit à l'application sous quel chemin elle est publiée : elle en a besoin pour construire ses liens. `X-Forwarded-For` montre l'adresse tunl0 du master : un test lancé depuis un nœud est traduit sur place. L'adresse d'un vrai client se voit depuis le PC.

## Partie 5. Les tests depuis le PC

Le navigateur du PC doit résoudre les trois noms vers l'IP de Traefik. Sans serveur DNS du lab, on passe par le fichier `hosts` du PC : sous Linux et macOS `/etc/hosts`, sous Windows `C:\Windows\System32\drivers\etc\hosts`, à éditer en administrateur. Ajoutez une ligne :

```text
10.10.10.249  prod.domain.lan  dev.domain.lan  domain-app.lan
```

Le navigateur envoie alors le nom demandé dans l'en-tête `Host`, Traefik choisit la route d'après ce nom. Une seule IP sert les trois sites. Retirez la ligne en fin de lab. En entreprise, on crée un enregistrement DNS par nom, ou un joker `*.domain.lan`, vers `10.10.10.249`.

Le PC doit joindre le réseau `10.10.10.0/24`. Sans toucher au fichier `hosts`, `curl --resolve` fait le même test :

```bash
# Sur votre poste
curl -s --resolve prod.domain.lan:80:10.10.10.249 http://prod.domain.lan/ | grep -E '^Name|^X-Forwarded-For|^X-Real-Ip'
# Attendu :
# Name: frontend-v1
# X-Forwarded-For: 10.10.10.1
# X-Real-Ip: 10.10.10.1

curl -s --resolve prod.domain.lan:80:10.10.10.249 http://prod.domain.lan/auth/login | grep -E '^Name|^GET'
# Attendu :
# Name: auth
# GET /login HTTP/1.1

curl -s --resolve dev.domain.lan:80:10.10.10.249 http://dev.domain.lan/ | grep '^Name'
# Attendu : Name: frontend-dev

curl -s --resolve domain-app.lan:80:10.10.10.249 http://domain-app.lan/
# Attendu : catalogue - pod catalogue-...
```

`X-Forwarded-For` donne l'adresse du PC telle que le cluster la voit, `10.10.10.1` sur le cluster de formation : `externalTrafficPolicy: Local` supprime la traduction d'adresse. Avec la ligne dans `hosts`, ouvrez `http://prod.domain.lan/auth/login`, `http://dev.domain.lan/` et `http://domain-app.lan/` dans le navigateur. Rechargez `http://prod.domain.lan/` : `Hostname` alterne entre les deux Pods frontend.

## Partie 6. Rolling update sans coupure

La version 2 du frontend change le nom affiché. Le test envoie une requête toutes les 100 ms pendant la livraison et compte les réponses :

```bash
sed -i 's/--name=frontend-v1/--name=frontend-v2/' prod/frontend.yaml
grep -- '--name' prod/frontend.yaml
# Attendu : args: ["--name=frontend-v2", "--port=8080"]

(for i in $(seq 1 300); do
   curl -s -m 2 --resolve prod.domain.lan:80:10.10.10.249 http://prod.domain.lan/ | grep -m1 '^Name' || echo ECHEC
   sleep 0.1
 done | sort | uniq -c) &
sleep 2
kubectl apply -f prod/frontend.yaml
kubectl -n prod annotate deployment frontend kubernetes.io/change-cause="v2 : nouveau nom affiché" --overwrite
kubectl -n prod rollout status deployment frontend --timeout=120s
wait
# Attendu :
# deployment.apps/frontend configured
# service/frontend unchanged
# horizontalpodautoscaler.autoscaling/frontend unchanged
# poddisruptionbudget.policy/frontend configured
# ... successfully rolled out
#      73 Name: frontend-v1
#     227 Name: frontend-v2
# les nombres varient, aucune ligne ECHEC
```

Les réponses passent de v1 à v2 sans un échec. `maxUnavailable: 0` garde deux Pods prêts en permanence, la sonde de readiness retient le trafic tant que le nouveau Pod ne répond pas, et le `preStop` laisse 5 secondes à Traefik pour retirer l'ancien Pod avant qu'il s'arrête. `kubectl apply` n'a pas touché au nombre de réplicas : le fichier n'en déclare pas.

```bash
kubectl -n prod rollout history deployment frontend
# Attendu : REVISION 1 <none>, REVISION 2 v2 : nouveau nom affiché

kubectl -n prod get rs -l app.kubernetes.io/name=frontend
# Attendu : l'ancien ReplicaSet à 0, le nouveau à 2
```

En cas de problème, `kubectl -n prod rollout undo deployment frontend` revient à la révision 1, avec la même mécanique sans coupure. Le fichier, lui, dit toujours v2 : dans un dépôt Git, on corrige le fichier et on réapplique.

## Partie 7. Maintenance d'un nœud

### 7.1 La répartition avant l'intervention

```bash
kubectl get pods -A -l app.kubernetes.io/part-of=lab-final -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,NOEUD:.spec.nodeName --sort-by=.spec.nodeName
# Attendu : traefik, prod/frontend, prod/auth et apps/catalogue ont un Pod sur chaque worker, dev/frontend sur l'un des deux

kubectl get pdb -A | grep -E 'NAMESPACE|^(prod|apps|traefik) '
# Attendu :
# NAMESPACE     NAME                      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# apps          catalogue                 N/A             1                 1                     ...
# prod          auth                      N/A             1                 1                     ...
# prod          frontend                  N/A             1                 1                     ...
# traefik       traefik                   N/A             1                 1                     ...
```

Le `grep` écarte les PDB des composants du cluster, celui de `calico-kube-controllers` par exemple.

`ALLOWED DISRUPTIONS` à 1 : chaque application accepte de perdre un Pod. Le noyau d'un worker doit être mis à jour. Le pire cas pour les clients est le worker qui annonce `10.10.10.249` sur le réseau : MetalLB devra déplacer l'annonce pendant que le Pod Traefik de ce nœud s'arrête. C'est celui-là qu'on vide :

```bash
kubectl -n metallb-system get servicel2statuses -o custom-columns=NOEUD:.status.node,SERVICE:.status.serviceName,NS:.status.serviceNamespace
# Attendu : une ligne, k8s-worker-0x   traefik   traefik

NOEUD=$(kubectl -n metallb-system get servicel2statuses -o jsonpath='{.items[?(@.status.serviceName=="traefik")].status.node}')
echo $NOEUD
# Attendu : k8s-worker-01 ou k8s-worker-02

kubectl -n dev get pods -o wide
# Notez le nœud du Pod de dev : il n'a ni second réplica ni PDB
```

### 7.2 Le drain

Sur un cluster de production, on vide le nœud entier : `kubectl drain $NOEUD --ignore-daemonsets --delete-emptydir-data`. Ce cluster de formation est partagé : le drain se limite aux Pods du lab avec `--pod-selector`. Le nœud est quand même marqué non planifiable pour tout le monde.

Trois boucles de test tournent pendant le drain. La première part du PC, par le vrai chemin réseau : ARP, annonce MetalLB, nœud annonceur. Lancez-la, puis le drain sur le master dans les 10 secondes :

```bash
# Sur votre poste
for i in $(seq 1 450); do
  curl -s -o /dev/null -m 2 -w '%{http_code}\n' --resolve prod.domain.lan:80:10.10.10.249 http://prod.domain.lan/
  sleep 0.1
done | sort | uniq -c
# Attendu : 450 200
```

Les deux autres partent du master, l'une sur la prod, l'autre sur la dev. Depuis un nœud, kube-proxy envoie directement le trafic de `10.10.10.249` vers un Pod Traefik, sans ARP : elles testent les Pods, pas l'annonce réseau.

```bash
boucle() {
  for i in $(seq 1 300); do
    curl -s -o /dev/null -m 2 -w '%{http_code}\n' --resolve "$1:80:10.10.10.249" "http://$1/"
    sleep 0.1
  done | sort | uniq -c | sed "s/^/$1 /"
}
boucle prod.domain.lan > /tmp/drain-prod.txt &
boucle dev.domain.lan > /tmp/drain-dev.txt &
sleep 2

kubectl drain $NOEUD --ignore-daemonsets --delete-emptydir-data \
  --pod-selector=app.kubernetes.io/part-of=lab-final --timeout=180s
# Attendu, dans un ordre variable :
# node/k8s-worker-0x cordoned
# evicting pod traefik/traefik-...
# evicting pod prod/auth-...
# evicting pod apps/catalogue-...
# evicting pod prod/frontend-...
# evicting pod dev/frontend-...      si le Pod de dev était sur ce nœud
# pod/... evicted, une ligne par Pod
# node/k8s-worker-0x drained

wait
cat /tmp/drain-prod.txt /tmp/drain-dev.txt
# Attendu :
# prod.domain.lan     300 200
# dev.domain.lan      300 200, ou quelques lignes en erreur (502, 503 ou 000) si le Pod de dev était sur le nœud vidé

kubectl -n metallb-system get servicel2statuses -o custom-columns=NOEUD:.status.node,SERVICE:.status.serviceName,NS:.status.serviceNamespace
# Attendu : l'autre worker annonce maintenant 10.10.10.249
```

La production n'a perdu aucune requête, ni depuis le PC ni depuis le master. Le drain passe par l'API d'éviction, qui respecte les PodDisruptionBudgets. Ici, chaque application n'avait qu'un Pod sur le nœud vidé : toutes les évictions étaient permises, et c'est le second réplica, placé sur l'autre worker par la répartition, qui a servi pendant le remplacement. Le PDB devient décisif quand deux réplicas partagent un nœud, comme juste après ce drain : il interdit alors de les évincer ensemble. Côté réseau, MetalLB a déplacé l'annonce de `10.10.10.249` vers le worker qui garde un Pod Traefik prêt (`externalTrafficPolicy: Local`) et l'a signalé par un ARP gratuit. Pendant la bascule, le Pod Traefik qui s'arrête continue de servir les requêtes déjà arrivées sur son nœud.

Si le Pod de dev était sur le nœud vidé, la dev a répondu en erreur quelques secondes : son unique Pod a été évincé, et tant que le remplaçant n'est pas prêt, la route de `dev.domain.lan` n'a plus de Pod prêt. Selon l'instant, Traefik répond 503 (aucun endpoint, comme pour l'Ingress `panne3` du lab 12), 502 (il visait encore le Pod qui s'arrête : la dev n'a pas de `preStop`), ou la requête expire et curl affiche `000`. C'est le prix d'un réplica unique, accepté en dev. S'il était sur l'autre worker, la dev n'a rien vu.

```bash
kubectl get nodes
# Attendu : le nœud vidé en Ready,SchedulingDisabled

kubectl get pods -A -l app.kubernetes.io/part-of=lab-final -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,NOEUD:.spec.nodeName --sort-by=.spec.nodeName
# Attendu : tous les Pods du lab sur l'autre worker

kubectl get pdb -A | grep -E 'NAMESPACE|^(prod|apps|traefik) '
# Attendu : ALLOWED DISRUPTIONS à 1 partout, les Pods remplacés sont prêts
```

Les Pods remplacés ont trouvé leur place grâce à `nodeTaintsPolicy: Honor`. Le nœud vidé porte le taint `node.kubernetes.io/unschedulable` et sort du calcul de l'écart : tous les réplicas peuvent aller sur le seul worker restant. Avec la valeur par défaut, `Ignore`, les nœuds à taints comptent quand même : les trois masters, avec 0 Pod chacun, et le worker vidé. Sur ce cluster, un Deployment de 3 réplicas sans `Honor` laisse son troisième Pod en `Pending`, avec l'événement `0/5 nodes are available: 2 node(s) didn't match pod topology spread constraints, 3 node(s) had untolerated taint(s)`. En partie 8, le HPA augmenterait toujours le nombre de réplicas, mais seuls 2 Pods tourneraient : les autres resteraient en `Pending`.

L'arrêt brutal d'un worker suit un autre chemin : rien n'est évincé proprement. Le nœud passe `NotReady` quand le kubelet se tait plus longtemps que le délai de grâce du controller-manager (`node-monitor-grace-period`). Les Pods du nœud restent alors attribués à un nœud mort, jusqu'à l'expiration de deux tolérances que Kubernetes pose sur chaque Pod :

```bash
kubectl -n prod get pod -l app.kubernetes.io/name=frontend -o jsonpath='{range .items[0].spec.tolerations[*]}{.key} {.effect} {.tolerationSeconds}{"\n"}{end}'
# Attendu :
# node.kubernetes.io/not-ready NoExecute 300
# node.kubernetes.io/unreachable NoExecute 300
```

Cinq minutes avant que les Pods soient recréés ailleurs. Pendant ce temps, les réplicas de l'autre worker servent seuls la production : c'est la raison d'être de la répartition. L'arrêt d'un worker n'est pas simulé ici, le cluster est partagé.

### 7.3 Le retour du nœud

```bash
kubectl uncordon $NOEUD
# Attendu : node/k8s-worker-0x uncordoned

kubectl get pods -A -l app.kubernetes.io/part-of=lab-final -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,NOEUD:.spec.nodeName --sort-by=.spec.nodeName
# Attendu : toujours tous les Pods sur le même worker
```

Le scheduler place les nouveaux Pods, il ne déplace jamais ceux qui tournent. La répartition revient avec un redémarrage progressif :

```bash
kubectl -n traefik rollout restart deployment traefik
kubectl -n prod rollout restart deployment frontend auth
kubectl -n apps rollout restart deployment catalogue
kubectl -n traefik rollout status deployment traefik --timeout=180s
kubectl -n prod rollout status deployment frontend --timeout=180s
kubectl -n prod rollout status deployment auth --timeout=180s
kubectl -n apps rollout status deployment catalogue --timeout=180s

kubectl get pods -A -l app.kubernetes.io/part-of=lab-final -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,NOEUD:.spec.nodeName --sort-by=.spec.nodeName
# Attendu : de nouveau un Pod de chaque application sur chaque worker, sauf dev.
# Un Pod traefik de l'ancienne révision peut encore figurer quelques secondes, le temps de son arrêt.

kubectl get nodes
# Attendu : 5 nœuds Ready, aucun SchedulingDisabled
```

Le `rollout restart` de prod crée une révision : `kubectl rollout history` la montre. En production, un outil comme le descheduler fait ce rééquilibrage automatiquement.

## Partie 8. Montée en charge et HPA

### 8.1 La chaîne de mesure

```bash
kubectl top pods -n prod
# Attendu : les Pods frontend et auth, 1 ou 2 millicores chacun

kubectl -n prod get hpa frontend
# Attendu : TARGETS cpu: x%/60%, REPLICAS 2
```

Les Pods viennent de redémarrer en 7.3. Tant que metrics-server n'a pas leur première mesure, `kubectl top` en omet certains et le HPA affiche `<unknown>` : attendez une minute et relancez.

Le HPA lit la consommation CPU des Pods dans metrics-server, toutes les 15 secondes, et la compare à leurs `requests`. Sans `requests` CPU, il n'a pas de base de calcul et reste en `<unknown>`.

### 8.2 La charge

Le générateur de charge vit dans son propre namespace : un outil de test ne tourne jamais dans le namespace de production, où il consommerait le quota de l'application. Il envoie ses requêtes à Traefik, avec le nom de la production, comme le ferait un client :

```bash
cat > charge.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: charge
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: charge
  namespace: charge
spec:
  replicas: 2
  selector:
    matchLabels:
      app: charge
  template:
    metadata:
      labels:
        app: charge
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: wget
          image: busybox:1.36
          # 4 boucles de requêtes en parallèle par Pod, via le Service de Traefik.
          # Le shell est le PID 1 du conteneur : sans le trap, il ignore SIGTERM
          # et la suppression attend les 30 secondes du délai de grâce.
          command:
            - sh
            - -c
            - |
              trap 'exit 0' TERM
              for i in 1 2 3 4; do
                (while true; do wget -q -O /dev/null --header "Host: prod.domain.lan" http://traefik.traefik.svc.cluster.local/; done) &
              done
              wait
          resources:
            requests:
              cpu: 100m
              memory: 16Mi
            limits:
              cpu: 500m
              memory: 32Mi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
EOF
kubectl apply -f charge.yaml
# Attendu : namespace/charge created, deployment.apps/charge created
```

Suivez le HPA pendant trois minutes :

```bash
for i in $(seq 1 12); do
  sleep 15
  echo "$(date +%T) $(kubectl -n prod get hpa frontend --no-headers)"
done
# Attendu, par exemple :
# 00:50:40 frontend   Deployment/frontend   cpu: 122%/60%   2     6     2     ...
# 00:50:55 frontend   Deployment/frontend   cpu: 219%/60%   2     6     5     ...
# 00:51:10 frontend   Deployment/frontend   cpu: 141%/60%   2     6     6     ...
# 00:51:26 frontend   Deployment/frontend   cpu: 83%/60%    2     6     6     ...
# TARGETS dépasse largement 60 %, REPLICAS passe de 2 à 6 en une ou deux étapes, puis reste à 6
```

```bash
kubectl -n prod describe hpa frontend | sed -n '/^Events/,$p'
# Attendu, entre autres :
# Normal   SuccessfulRescale   ...   New size: 2; reason: Current number of replicas below Spec.MinReplicas
# Warning  FailedGetResourceMetric   ...   failed to get cpu utilization: ...
# Normal   SuccessfulRescale   ...   New size: 4 ou 5; reason: cpu resource utilization (percentage of request) above target
# Normal   SuccessfulRescale   ...   New size: 6; reason: cpu resource utilization (percentage of request) above target

kubectl top pods -n prod -l app.kubernetes.io/name=frontend
kubectl -n prod get pods -l app.kubernetes.io/name=frontend -o wide
# Attendu : 6 Pods frontend, 3 sur chaque worker

kubectl top pods -n traefik
# Attendu : les 2 Pods Traefik, chacun bien au-dessus de leur consommation au repos
```

Traefik encaisse toute la charge avant les applications. Il n'a pas de limite CPU, seulement une `request` : il peut prendre le CPU libre du nœud. En production, on le surveille et on lui donne lui aussi un HPA.

Le HPA calcule `réplicas voulus = réplicas actuels × utilisation mesurée / cible`, arrondi au-dessus, et plafonne à `maxReplicas`. Avec 122 % mesurés sur 2 Pods : 2 × 122 / 60 = 4,07, arrondi à 5. La montée n'a pas de fenêtre de stabilisation par défaut : au relevé suivant, la charge réclame encore plus et le HPA atteint son plafond. La répartition tient pendant la montée : la contrainte de topologie s'applique à chaque nouveau Pod. Les `Warning FailedGetResourceMetric` datent du démarrage des Pods, avant leur première mesure : sans gravité tant qu'ils ne durent pas.

```bash
kubectl describe resourcequota budget -n prod | grep -E 'Resource|pods|requests.cpu|limits.cpu'
# Attendu : pods 8/12, requests.cpu 350m/600m, limits.cpu 1400m/2
```

Le quota a tenu le pire cas sans bloquer le HPA. Il reste la place d'un rolling update en pleine charge.

### 8.3 Le retour au calme

```bash
kubectl delete namespace charge
# Attendu : namespace "charge" deleted

for i in $(seq 1 12); do
  sleep 15
  echo "$(date +%T) $(kubectl -n prod get hpa frontend --no-headers)"
done
# Attendu, par exemple :
# 00:54:22 frontend   Deployment/frontend   cpu: 35%/60%   2     6     6     ...
# 00:54:37 frontend   Deployment/frontend   cpu: 7%/60%    2     6     6     ...
# 00:55:22 frontend   Deployment/frontend   cpu: 2%/60%    2     6     4     ...
# 00:55:52 frontend   Deployment/frontend   cpu: 2%/60%    2     6     2     ...
# TARGETS retombe sous 10 %, REPLICAS reste à 6 environ 60 secondes, puis passe à 4, puis à 2
```

La descente attend la fenêtre de stabilisation de 60 secondes : le HPA prend la recommandation la plus haute de cette fenêtre, pour ne pas supprimer des Pods qu'un nouveau pic réclamerait aussitôt. Puis la politique limite la descente à 2 Pods toutes les 30 secondes. La montée, elle, n'attend pas.

```bash
kubectl -n prod describe hpa frontend | sed -n '/^Events/,$p' | tail -3
# Attendu : des lignes SuccessfulRescale ... reason: All metrics below target
```

## Vérification finale

```bash
kubectl get deploy,hpa,pdb -n prod
# Attendu : frontend 2/2, auth 2/2, HPA frontend REPLICAS 2, deux PDB ALLOWED DISRUPTIONS 1

kubectl get ingress -A
# Attendu : 4 Ingress, ADDRESS 10.10.10.249

t prod.domain.lan /
t prod.domain.lan /auth/login
t dev.domain.lan /
t domain-app.lan /
# Attendu : frontend-v2, auth avec GET /login, frontend-dev, catalogue

kubectl get nodes
# Attendu : 5 nœuds Ready, aucun SchedulingDisabled
```

## Nettoyage

Les applications, puis le contrôleur. Helm ne supprime pas les CRDs :

```bash
kubectl delete namespace prod dev apps
# Attendu : namespace "prod" deleted, namespace "dev" deleted, namespace "apps" deleted

kubectl get ns charge
# Attendu : Error from server (NotFound), supprimé en partie 8

helm uninstall traefik -n traefik
# Attendu : release "traefik" uninstalled

kubectl delete namespace traefik
kubectl get crd -o name | grep 'traefik\.io$' | xargs kubectl delete
# Attendu : 25 lignes customresourcedefinition... deleted

helm repo remove traefik
# Attendu : "traefik" has been removed from your repositories
```

Le cluster doit être revenu à son état de départ :

```bash
kubectl get crd,ingressclass,clusterrole,clusterrolebinding -o name | sort | diff ~/lab-final/cluster-avant.txt - && echo "objets de cluster identiques"
# Attendu : objets de cluster identiques

kubectl -n metallb-system get ipaddresspool lab-pool -o jsonpath='{.status.availableIPv4}{"\n"}'
# Attendu : 11, si aucun autre Service LoadBalancer

kubectl get nodes
# Attendu : 5 nœuds Ready, aucun SchedulingDisabled

rm -f /tmp/drain-prod.txt /tmp/drain-dev.txt
cd ~ && rm -rf ~/lab-final
```

Sur le PC, retirez la ligne ajoutée au fichier `hosts`.
