# Lab 12_01 Ingress en production avec Traefik

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Les applications, et un Ingress qui ne fait rien](#partie-1-les-applications-et-un-ingress-qui-ne-fait-rien)
  - [1.1 Quatre applications derrière des ClusterIP](#11-quatre-applications-derrière-des-clusterip)
  - [1.2 Un Ingress sans contrôleur](#12-un-ingress-sans-contrôleur)
- [Partie 2. Installer Traefik](#partie-2-installer-traefik)
  - [2.1 Le fichier de valeurs](#21-le-fichier-de-valeurs)
  - [2.2 L'installation](#22-linstallation)
  - [2.3 Ce que Traefik a ajouté au cluster](#23-ce-que-traefik-a-ajouté-au-cluster)
- [Partie 3. Le portail répond](#partie-3-le-portail-répond)
  - [3.1 L'en-tête Host](#31-len-tête-host)
  - [3.2 Ce que voit l'application](#32-ce-que-voit-lapplication)
- [Partie 4. Les règles de routage](#partie-4-les-règles-de-routage)
  - [4.1 pathType, la spécification et Traefik](#41-pathtype-la-spécification-et-traefik)
  - [4.2 Le site des conseillers, la commande d'examen](#42-le-site-des-conseillers-la-commande-dexamen)
  - [4.3 Une règle Exact qui perd](#43-une-règle-exact-qui-perd)
- [Partie 5. La page d'erreur maison](#partie-5-la-page-derreur-maison)
- [Partie 6. L'API ne connaît pas le préfixe /api](#partie-6-lapi-ne-connaît-pas-le-préfixe-api)
- [Partie 7. HTTPS pour le site des conseillers](#partie-7-https-pour-le-site-des-conseillers)
  - [7.1 Le certificat et le Secret](#71-le-certificat-et-le-secret)
  - [7.2 La section tls et le SNI](#72-la-section-tls-et-le-sni)
  - [7.3 Rediriger HTTP vers HTTPS](#73-rediriger-http-vers-https)
- [Partie 8. La perte d'un Pod Traefik](#partie-8-la-perte-dun-pod-traefik)
- [Partie 9. Diagnostic, cinq Ingress en panne](#partie-9-diagnostic-cinq-ingress-en-panne)
  - [9.1 Les symptômes](#91-les-symptômes)
  - [9.2 Les causes](#92-les-causes)
  - [9.3 La méthode](#93-la-méthode)
- [Partie 10. Durcir Traefik](#partie-10-durcir-traefik)
- [Partie 11. Et la Gateway API](#partie-11-et-la-gateway-api)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- expliquer la différence entre un Ingress, un Ingress Controller et une IngressClass ;
- installer Traefik avec Helm derrière un Service `LoadBalancer`, en version figée et avec un fichier de valeurs ;
- router par nom d'hôte et par chemin, et prévoir les écarts entre la spécification et le contrôleur ;
- servir une page d'erreur maison avec le bon code HTTP ;
- réécrire un chemin et rediriger HTTP vers HTTPS avec des middlewares Traefik ;
- terminer le TLS au contrôleur et lire le certificat présenté selon le SNI ;
- garder l'IP réelle du client jusqu'à l'application ;
- diagnostiquer un Ingress qui répond 404, 503 ou présente le mauvais certificat.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                              |
| Kubernetes            | v1.37.4, runtime CRI-O                                                  |
| Nœuds                 | `k8s-master-01` à `03` en `10.10.10.11` à `13`, `k8s-worker-01` et `02` en `10.10.10.21` et `22` |
| CNI                   | Calico, Pods dans `10.244.0.0/16`                                       |
| MetalLB               | v0.16.2, mode L2, pool `lab-pool` de `10.10.10.240` à `10.10.10.250`    |
| Helm                  | v3.22 sur `k8s-master-01`                                               |
| Ingress Controller    | Traefik v3.7.19, chart `traefik/traefik` 42.4.1, installé dans ce lab   |
| Adresse d'entrée      | `10.10.10.249`, fixée par annotation MetalLB                            |
| Namespaces            | `traefik` pour le contrôleur, `banque-web` pour les applications        |
| Répertoire de travail | `~/banque-web`                                                          |
| Images                | `traefik/whoami:v1.11.0`, `nginx:1.27-alpine`, `busybox:1.36`           |
| Durée                 | 120 minutes environ                                                     |

Le lab installe un composant pour tout le cluster : Traefik, ses CRDs, une IngressClass, une ClusterRole. Un seul participant à la fois sur ce cluster. Le nettoyage final n'est pas optionnel.

Le projet communautaire `ingress-nginx` est arrêté depuis mars 2026 : plus de correctifs de sécurité. Traefik est maintenu et gère l'API Ingress comme la Gateway API. La version est figée sur celle du support de cours. En production, prenez le dernier correctif de la branche choisie, et figez-le de la même façon.

Les noms `*.banque.lab` n'existent dans aucun DNS. Sur le master, on les simule avec `curl -H "Host: ..."` ou `curl --resolve`. Pour un navigateur sur votre poste, ajoutez cette ligne à `/etc/hosts` (sous Windows, `C:\Windows\System32\drivers\etc\hosts`, en administrateur) :

```text
10.10.10.249  www.banque.lab  conseiller.banque.lab
```

Scénario : la banque publie plusieurs sites web. Une adresse IP et un certificat par application, ce serait une IP du pool MetalLB par site et autant de certificats à suivre. L'architecture retient une seule entrée, un reverse proxy commun qui route selon l'URL et porte les certificats.

| Exigence                                                     | Réponse Kubernetes                                  | Partie |
|--------------------------------------------------------------|-----------------------------------------------------|--------|
| Une seule adresse pour tous les sites                        | Traefik derrière un LoadBalancer, `10.10.10.249`    | 2      |
| `www.banque.lab` : le portail, et l'API sous `/api`          | routage par hôte et par chemin                      | 3, 4   |
| `conseiller.banque.lab` : le back-office des conseillers     | routage par hôte                                    | 4      |
| Une page d'erreur maison, avec un vrai code 404              | backend par défaut                                  | 5      |
| L'API attend `/comptes/42`, pas `/api/comptes/42`            | middleware `stripPrefix`                            | 6      |
| Le site des conseillers en HTTPS uniquement                  | Secret TLS, middleware `redirectScheme`             | 7      |
| Le SOC veut l'IP réelle des clients                          | `externalTrafficPolicy: Local` sur le Service Traefik | 2, 3 |
| L'entrée survit à la perte d'un Pod du contrôleur            | deux réplicas répartis, PodDisruptionBudget         | 2, 8   |

Les applications sont des `traefik/whoami`. Chaque réponse affiche le nom de l'application (`Name`), le Pod, le chemin reçu et les en-têtes : on voit tout de suite ce que l'Ingress a fait de la requête.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

helm version --short
# Attendu : v3.22.x

kubectl get ingressclass
# Attendu : No resources found, aucun contrôleur n'est installé

kubectl -n metallb-system get ipaddresspool lab-pool -o jsonpath='{.status.availableIPv4}{"\n"}'
# Attendu : au moins 1, l'adresse 10.10.10.249 doit être libre

mkdir -p ~/banque-web && cd ~/banque-web
```

Traefik ajoute des objets de cluster. Photographiez-les avant l'installation, la comparaison se fait au nettoyage :

```bash
kubectl get crd,ingressclass,clusterrole,clusterrolebinding -o name | sort > ~/banque-web/cluster-avant.txt
wc -l < ~/banque-web/cluster-avant.txt
# Attendu : un nombre, à comparer en fin de lab

kubectl create namespace banque-web
# Attendu : namespace/banque-web created

kubectl config set-context --current --namespace=banque-web
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : banque-web
```

## Partie 1. Les applications, et un Ingress qui ne fait rien

### 1.1 Quatre applications derrière des ClusterIP

Un Ingress ne vise jamais des Pods. Il vise des Services, et ces Services restent en `ClusterIP` : aucune application n'a besoin de NodePort ni d'IP externe. Les trois sites whoami partagent le même modèle :

```bash
for app in portail-web api-comptes backoffice; do
cat <<EOF
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $app
  namespace: banque-web
  labels:
    app: $app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: $app
  template:
    metadata:
      labels:
        app: $app
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app: $app
      containers:
        - name: whoami
          image: traefik/whoami:v1.11.0
          args: ["--name=$app"]
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 3
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 32Mi
---
apiVersion: v1
kind: Service
metadata:
  name: $app
  namespace: banque-web
spec:
  selector:
    app: $app
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
done > applications.yaml
kubectl apply -f applications.yaml
# Attendu : 3 deployments et 3 services created
```

La page d'erreur est un nginx qui répond `404` partout, avec un texte maison, et `200` sur sa sonde :

```bash
cat > page-erreur.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: page-erreur
  namespace: banque-web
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
            return 404 "Banque Lab - page introuvable\n";
        }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: page-erreur
  namespace: banque-web
  labels:
    app: page-erreur
spec:
  replicas: 2
  selector:
    matchLabels:
      app: page-erreur
  template:
    metadata:
      labels:
        app: page-erreur
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app: page-erreur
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
            periodSeconds: 3
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 64Mi
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d
      volumes:
        - name: conf
          configMap:
            name: page-erreur
---
apiVersion: v1
kind: Service
metadata:
  name: page-erreur
  namespace: banque-web
spec:
  selector:
    app: page-erreur
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f page-erreur.yaml

kubectl rollout status deployment portail-web api-comptes backoffice page-erreur --timeout=180s
# Attendu : 4 fois successfully rolled out

kubectl get deploy,svc
# Attendu : 4 Deployments 2/2, 4 Services ClusterIP sur le port 80, aucune EXTERNAL-IP
```

Le Service expose le port `80` partout, quel que soit le port du conteneur (`80` pour whoami, `8080` pour nginx). L'Ingress ne connaîtra que le port du Service. Vérifiez une application de l'intérieur :

```bash
kubectl run client --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl wait --for=condition=Ready pod/client --timeout=60s
# Attendu : pod/client condition met

kubectl exec client -- wget -qO- http://api-comptes/comptes/42 | grep -E '^Name|^GET'
# Attendu :
# Name: api-comptes
# GET /comptes/42 HTTP/1.1

kubectl delete pod client --now
```

Un Pod client qui dort, puis `kubectl exec` : la sortie est propre, sans les messages d'attachement de `kubectl run --rm -i`.

### 1.2 Un Ingress sans contrôleur

L'équipe web livre ses règles avant que le contrôleur soit installé :

```bash
cat > portail.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: portail
  namespace: banque-web
spec:
  ingressClassName: traefik
  rules:
    - host: www.banque.lab
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-comptes
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: portail-web
                port:
                  number: 80
EOF
kubectl apply -f portail.yaml
# Attendu : ingress.networking.k8s.io/portail created

sleep 3; kubectl get ingress portail
# Attendu :
# NAME      CLASS     HOSTS            ADDRESS   PORTS   AGE
# portail   traefik   www.banque.lab             80      3s

kubectl describe ingress portail | sed -n '/^Rules/,$p'
# Attendu, entre autres :
#   www.banque.lab
#                   /api   api-comptes:80 (10.244.x.x:80,10.244.y.y:80)
#                   /      portail-web:80 (10.244.x.x:80,10.244.y.y:80)
# Events:           <none>
```

L'API a accepté l'objet, `describe` résout même les endpoints, mais `ADDRESS` est vide. Personne ne lit cette règle. La classe `traefik` n'existe pas encore : c'est l'installation du contrôleur qui la crée.

| Objet               | Ce que c'est                                                           | Qui le fournit              |
|---------------------|------------------------------------------------------------------------|-----------------------------|
| Ingress             | une liste de règles HTTP : hôte, chemin, Service, TLS                  | l'équipe applicative, en YAML |
| Ingress Controller  | le reverse proxy qui lit les Ingress et route le trafic                | l'équipe plateforme, avec Helm |
| IngressClass        | le lien entre `ingressClassName` et un contrôleur                      | installée avec le contrôleur |

## Partie 2. Installer Traefik

### 2.1 Le fichier de valeurs

Le dépôt du chart :

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update traefik
# Attendu : ...Successfully got an update from the "traefik" chart repository

helm search repo traefik/traefik --version 42.4.1
# Attendu :
# NAME              CHART VERSION   APP VERSION   DESCRIPTION
# traefik/traefik   42.4.1          v3.7.19       A Traefik based Kubernetes ingress controller
```

Les réglages vivent dans un fichier versionné, jamais dans une suite de `--set` tapés à la main :

```bash
cat > traefik-values.yaml <<'EOF'
# Deux Pods, un par worker : la perte d'un Pod ne coupe pas l'entrée
deployment:
  replicas: 2
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    nodeTaintsPolicy: Honor
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: traefik
# Au plus un Pod indisponible pendant un drain
podDisruptionBudget:
  enabled: true
  maxUnavailable: 1
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 256Mi
# Le Service d'entrée : MetalLB, IP fixe, IP du client conservée
service:
  spec:
    type: LoadBalancer
    externalTrafficPolicy: Local
  annotations:
    metallb.io/loadBalancerIPs: 10.10.10.249
# La classe "traefik", sans en faire la classe par défaut du cluster
ingressClass:
  enabled: true
  isDefaultClass: false
providers:
  kubernetesIngress:
    enabled: true
  kubernetesCRD:
    enabled: true
EOF
```

| Valeur                               | Raison                                                                |
|--------------------------------------|-----------------------------------------------------------------------|
| `deployment.replicas`, `topologySpreadConstraints` | un Pod par worker, l'entrée ne dépend pas d'un seul nœud |
| `podDisruptionBudget`                | un drain ne vide jamais les deux Pods à la fois                       |
| `service.spec.externalTrafficPolicy: Local` | pas de SNAT : Traefik voit l'IP du client et la transmet       |
| `metallb.io/loadBalancerIPs`         | l'adresse publiée dans le DNS ne bouge pas                            |
| `isDefaultClass: false`              | chaque Ingress doit nommer sa classe, rien n'est pris par hasard      |
| `kubernetesCRD`                      | active les objets Traefik, dont les `Middleware` des parties 6 et 7   |

Dans ce chart, le type du Service se règle sous `service.spec`. La syntaxe `--set service.type=LoadBalancer` des anciens tutoriels est refusée par le schéma du chart.

### 2.2 L'installation

```bash
helm upgrade --install traefik traefik/traefik --version 42.4.1 \
  --namespace traefik --create-namespace \
  -f traefik-values.yaml --wait --timeout 5m
# Attendu :
# Release "traefik" does not exist. Installing it now.
# STATUS: deployed
# traefik with docker.io/traefik:v3.7.19 has been deployed successfully on traefik namespace!

helm list -n traefik
# Attendu :
# NAME      NAMESPACE   REVISION   UPDATED   STATUS     CHART            APP VERSION
# traefik   traefik     1          ...       deployed   traefik-42.4.1   v3.7.19
```

`helm upgrade --install` sert à la première installation comme aux suivantes : la même commande, rejouée par un pipeline, donne le même résultat.

```bash
kubectl -n traefik get pods -o wide
# Attendu : 2 Pods traefik-... Running, un sur k8s-worker-01, un sur k8s-worker-02

kubectl -n traefik get svc traefik
# Attendu :
# NAME      TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)                      AGE
# traefik   LoadBalancer   10.x.y.z     10.10.10.249   80:3xxxx/TCP,443:3xxxx/TCP   ...

kubectl -n traefik get svc traefik -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'
# Attendu : Local

kubectl -n traefik get pdb
# Attendu :
# NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# traefik   N/A             1                 1                     ...
```

Traefik répond, mais n'a aucune route pour cette requête sans nom d'hôte :

```bash
curl -s -i http://10.10.10.249/ | head -1
# Attendu : HTTP/1.1 404 Not Found
```

Ce 404 est une bonne nouvelle : le paquet a traversé MetalLB, kube-proxy et Traefik.

### 2.3 Ce que Traefik a ajouté au cluster

```bash
kubectl get ingressclass
# Attendu :
# NAME      CONTROLLER                      PARAMETERS   AGE
# traefik   traefik.io/ingress-controller   <none>       ...

kubectl get crd,ingressclass,clusterrole,clusterrolebinding -o name | sort | diff ~/banque-web/cluster-avant.txt - | grep '^>' | sed 's/^> //' | cut -d/ -f1 | sort | uniq -c
# Attendu :
#       1 clusterrole.rbac.authorization.k8s.io
#       1 clusterrolebinding.rbac.authorization.k8s.io
#      25 customresourcedefinition.apiextensions.k8s.io
#       1 ingressclass.networking.k8s.io

kubectl get crd | grep -c gateway.networking
# Attendu : 0, le chart n'installe pas la Gateway API
```

Vingt-cinq CRDs, dans `traefik.io` et `hub.traefik.io`. Helm les installe mais ne les supprime jamais : le nettoyage devra le faire à la main.

## Partie 3. Le portail répond

### 3.1 L'en-tête Host

```bash
sleep 3; kubectl get ingress portail
# Attendu : ADDRESS 10.10.10.249
```

Traefik a lu la règle et recopié dans l'Ingress l'adresse de son propre Service. La colonne `ADDRESS` est la preuve qu'un contrôleur a pris l'Ingress en charge.

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://10.10.10.249/
# Attendu : 404, aucune règle pour l'hôte 10.10.10.249

curl -s -H "Host: www.banque.lab" http://10.10.10.249/accueil | grep -E '^Name|^GET'
# Attendu :
# Name: portail-web
# GET /accueil HTTP/1.1

curl -s --resolve www.banque.lab:80:10.10.10.249 http://www.banque.lab/accueil | grep -E '^Name|^Host'
# Attendu :
# Name: portail-web
# Host: www.banque.lab
```

Même adresse, même port : seul l'en-tête `Host` choisit le site. `--resolve` fait comme un navigateur dont le DNS répondrait `10.10.10.249`.

### 3.2 Ce que voit l'application

```bash
curl -s -H "Host: www.banque.lab" http://10.10.10.249/accueil | grep -E '^RemoteAddr|^X-'
# Attendu :
# RemoteAddr: 10.244.x.x:port
# X-Forwarded-For: 10.244.151.128
# X-Forwarded-Host: www.banque.lab
# X-Forwarded-Port: 80
# X-Forwarded-Proto: http
# X-Forwarded-Server: traefik-...
# X-Real-Ip: 10.244.151.128

kubectl -n traefik get pods -o custom-columns='POD:.metadata.name,IP:.status.podIP'
# Attendu : RemoteAddr est l'IP de l'un de ces deux Pods
```

`RemoteAddr` est un Pod Traefik : Traefik ouvre sa propre connexion vers un Pod de l'application, qu'il choisit dans les EndpointSlices, sans passer par la ClusterIP. L'adresse du client voyage dans `X-Forwarded-For` et `X-Real-Ip`. Depuis le master, c'est l'adresse tunl0 du master, `10.244.151.128` : le test part d'un nœud, il est traduit sur place, comme au lab 11.

Le vrai test se fait depuis une machine hors du cluster. Si votre poste joint le réseau `10.10.10.0/24` :

```bash
# Sur votre poste, pas sur le master
curl -s --resolve www.banque.lab:80:10.10.10.249 http://www.banque.lab/ | grep -E '^Name|^X-Forwarded-For|^X-Real-Ip'
# Attendu :
# Name: portail-web
# X-Forwarded-For: 10.10.10.1
# X-Real-Ip: 10.10.10.1
```

L'adresse de votre poste arrive jusqu'à l'application, grâce à `externalTrafficPolicy: Local` sur le Service de Traefik. En `Cluster`, l'application verrait l'adresse d'un worker, et le SOC n'aurait rien à corréler.

## Partie 4. Les règles de routage

### 4.1 pathType, la spécification et Traefik

Une fonction de test, gardez le même terminal :

```bash
t() {
  printf '%-32s -> ' "$1 $2"
  curl -s -H "Host: $1" http://10.10.10.249$2 | grep -E '^Name|^GET' | tr '\n' ' '
  echo
}

for p in / /accueil /api/ /api/comptes /apix; do t www.banque.lab $p; done
# Attendu :
# www.banque.lab /                 -> Name: portail-web GET / HTTP/1.1
# www.banque.lab /accueil          -> Name: portail-web GET /accueil HTTP/1.1
# www.banque.lab /api/             -> Name: api-comptes GET /api/ HTTP/1.1
# www.banque.lab /api/comptes      -> Name: api-comptes GET /api/comptes HTTP/1.1
# www.banque.lab /apix             -> Name: api-comptes GET /apix HTTP/1.1
```

Ne testez pas `/api` seul : whoami y répond en JSON, la fonction n'affiche rien. Le routage est correct, seul le format change.

La dernière ligne est fausse selon la spécification. Pour Kubernetes, `pathType: Prefix` compare des segments de chemin : `/api` couvre `/api` et `/api/comptes`, pas `/apix`. Traefik, par défaut, compare des chaînes de caractères. Une future route `/apix-partenaires` partirait vers l'API des comptes. La partie 10 corrige ce réglage.

| `pathType`               | Règle `/api`, selon la spécification                     |
|--------------------------|----------------------------------------------------------|
| `Exact`                  | `/api` seulement                                         |
| `Prefix`                 | `/api`, `/api/`, `/api/comptes`, pas `/apix`              |
| `ImplementationSpecific` | au choix du contrôleur                                   |

### 4.2 Le site des conseillers, la commande d'examen

```bash
kubectl create ingress conseiller --class=traefik --rule="conseiller.banque.lab/*=backoffice:80"
# Attendu : ingress.networking.k8s.io/conseiller created

kubectl get ingress conseiller -o jsonpath='{.spec.rules[0].http.paths[0].path} {.spec.rules[0].http.paths[0].pathType}{"\n"}'
# Attendu : / Prefix

sleep 3
t conseiller.banque.lab /
t conseiller.banque.lab /api/comptes
# Attendu : Name: backoffice deux fois, /api n'existe que sur www.banque.lab
```

| Syntaxe de `--rule`                  | Résultat                                   |
|--------------------------------------|--------------------------------------------|
| `hote/*=svc:port`                    | `path: /`, `pathType: Prefix`              |
| `hote/api*=svc:port`                 | `path: /api`, `pathType: Prefix`           |
| `hote/v2=svc:port`                   | `path: /v2`, `pathType: Exact`             |
| `hote/*=svc:port,tls=secret`         | ajoute une section `tls` avec ce Secret    |

Le port du backend est celui du Service, `80`, jamais celui du conteneur.

### 4.3 Une règle Exact qui perd

Le marketing veut `promo.banque.lab/v2` vers l'API, et tout le reste vers le portail :

```bash
kubectl create ingress promo --class=traefik --rule="promo.banque.lab/*=portail-web:80" --rule="promo.banque.lab/v2=api-comptes:80"
sleep 3
t promo.banque.lab /v2
# Attendu : Name: portail-web GET /v2 HTTP/1.1
```

Selon la spécification, `Exact /v2` gagne sur `Prefix /`. Traefik donne à chaque route une priorité égale à la longueur de sa règle interne : `Host(...) && PathPrefix(/)` est plus long que `Host(...) && Path(/v2)`, la route `/` gagne. La correction propre à Traefik passe par un Ingress séparé, avec une priorité explicite :

```bash
kubectl delete ingress promo
kubectl create ingress promo --class=traefik --rule="promo.banque.lab/*=portail-web:80"
kubectl create ingress promo-v2 --class=traefik --rule="promo.banque.lab/v2=api-comptes:80" \
  --annotation=traefik.ingress.kubernetes.io/router.priority=100
sleep 3
t promo.banque.lab /v2
t promo.banque.lab /v2/x
t promo.banque.lab /
# Attendu :
# promo.banque.lab /v2  -> Name: api-comptes
# promo.banque.lab /v2/x -> Name: portail-web
# promo.banque.lab /    -> Name: portail-web

kubectl delete ingress promo promo-v2
```

Chaque contrôleur interprète les cas limites à sa façon. Une règle qui n'a pas été testée avec `curl` n'est pas une règle livrée.

## Partie 5. La page d'erreur maison

Un hôte inconnu reçoit le 404 brut de Traefik :

```bash
curl -s -H "Host: inconnu.banque.lab" http://10.10.10.249/
# Attendu : 404 page not found
```

Un Ingress sans règle, avec seulement un `defaultBackend`, reçoit tout ce qu'aucune autre règle ne prend :

```bash
cat > defaut.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: defaut
  namespace: banque-web
spec:
  ingressClassName: traefik
  defaultBackend:
    service:
      name: page-erreur
      port:
        number: 80
EOF
kubectl apply -f defaut.yaml
sleep 3
kubectl get ingress defaut
# Attendu :
# NAME     CLASS     HOSTS   ADDRESS        PORTS   AGE
# defaut   traefik   *       10.10.10.249   80      3s

curl -s -i -H "Host: inconnu.banque.lab" http://10.10.10.249/ | sed -n '1p;$p'
# Attendu :
# HTTP/1.1 404 Not Found
# Banque Lab - page introuvable

curl -s -o /dev/null -w '%{http_code}\n' -H "Host: www.banque.lab" http://10.10.10.249/
# Attendu : 200, les règles existantes passent avant le défaut
```

La page renvoie `404`, pas `200`. Une page d'erreur en `200` ferait croire aux sondes de supervision et aux moteurs de recherche que l'adresse existe. Un seul `defaultBackend` par contrôleur : deux équipes qui en déclarent chacune un se marchent dessus.

## Partie 6. L'API ne connaît pas le préfixe /api

L'équipe de l'API a développé ses routes sous `/comptes/...`. Le portail les publie sous `/api/...`, et l'API reçoit le chemin tel quel :

```bash
curl -s -H "Host: www.banque.lab" http://10.10.10.249/api/comptes/42 | grep -E '^Name|^GET'
# Attendu :
# Name: api-comptes
# GET /api/comptes/42 HTTP/1.1
```

L'API Ingress ne prévoit ni réécriture, ni redirection. Chaque contrôleur les ajoute à sa façon. Chez Traefik, ce sont des objets `Middleware`, accrochés à un Ingress par une annotation. L'annotation s'applique à toutes les règles de l'Ingress : le chemin `/api` sort de `portail` et passe dans un Ingress dédié.

```bash
cat > portail.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: portail
  namespace: banque-web
spec:
  ingressClassName: traefik
  rules:
    - host: www.banque.lab
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: portail-web
                port:
                  number: 80
EOF

cat > portail-api.yaml <<'EOF'
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: strip-api
  namespace: banque-web
spec:
  stripPrefix:
    prefixes:
      - /api
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: portail-api
  namespace: banque-web
  annotations:
    # <namespace>-<nom du Middleware>@kubernetescrd
    traefik.ingress.kubernetes.io/router.middlewares: banque-web-strip-api@kubernetescrd
spec:
  ingressClassName: traefik
  rules:
    - host: www.banque.lab
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-comptes
                port:
                  number: 80
EOF
kubectl apply -f portail.yaml -f portail-api.yaml
# Attendu :
# ingress.networking.k8s.io/portail configured
# middleware.traefik.io/strip-api created
# ingress.networking.k8s.io/portail-api created

sleep 3
curl -s -H "Host: www.banque.lab" http://10.10.10.249/api/comptes/42 | grep -E '^Name|^GET|^X-Forwarded-Prefix'
# Attendu :
# Name: api-comptes
# GET /comptes/42 HTTP/1.1
# X-Forwarded-Prefix: /api

t www.banque.lab /accueil
# Attendu : Name: portail-web GET /accueil HTTP/1.1
```

`X-Forwarded-Prefix` permet à l'application de reconstruire ses liens absolus. Ne laissez jamais deux Ingress déclarer le même hôte et le même chemin : Traefik en sert un, sans erreur ni avertissement, et le choix ne se voit qu'au `curl`. C'est pour cela que `/api` a été retiré de `portail` dans le même `apply`.

## Partie 7. HTTPS pour le site des conseillers

### 7.1 Le certificat et le Secret

En production, le certificat vient de la PKI de l'entreprise ou de cert-manager. Ici, un certificat autosigné valable pour les deux noms :

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=banque.lab/O=Banque Lab" \
  -addext "subjectAltName=DNS:www.banque.lab,DNS:conseiller.banque.lab" 2>/dev/null

openssl x509 -in tls.crt -noout -subject -ext subjectAltName
# Attendu :
# subject=CN=banque.lab, O=Banque Lab
# X509v3 Subject Alternative Name:
#     DNS:www.banque.lab, DNS:conseiller.banque.lab

kubectl create secret tls banque-tls --cert=tls.crt --key=tls.key
kubectl get secret banque-tls -o jsonpath='{.type}{"\n"}'
# Attendu : kubernetes.io/tls
```

Le Secret doit être dans le namespace de l'Ingress qui le cite. Le fichier `tls.key` n'a rien à faire dans Git : le Secret est la seule copie utile.

### 7.2 La section tls et le SNI

L'Ingress `conseiller` créé en commande devient un manifeste, avec sa section `tls` :

```bash
cat > conseiller.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: conseiller
  namespace: banque-web
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - conseiller.banque.lab
      secretName: banque-tls
  rules:
    - host: conseiller.banque.lab
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: backoffice
                port:
                  number: 80
EOF
kubectl apply -f conseiller.yaml
# Attendu :
# Warning: resource ingresses/conseiller is missing the kubectl.kubernetes.io/last-applied-configuration annotation ...
# ingress.networking.k8s.io/conseiller configured

sleep 3; kubectl get ingress conseiller
# Attendu : PORTS 80, 443

curl -s --resolve conseiller.banque.lab:443:10.10.10.249 https://conseiller.banque.lab/ > /dev/null; echo "code $?"
# Attendu : code 60, certificat inconnu de curl

curl -s --cacert tls.crt --resolve conseiller.banque.lab:443:10.10.10.249 https://conseiller.banque.lab/ | grep -E '^Name|^X-Forwarded-Proto'
# Attendu :
# Name: backoffice
# X-Forwarded-Proto: https
```

L'avertissement de `kubectl apply` vient de la création en commande : l'objet n'a pas l'annotation `last-applied-configuration` qu'`apply` utilise pour calculer ses différences, `apply` la pose au passage. Un objet géré par fichier se crée directement avec `kubectl apply`, ou avec `kubectl create --save-config`.

Code 60 : curl refuse un certificat qu'il ne sait pas vérifier. Avec `--cacert`, la vérification passe. Le TLS s'arrête à Traefik, la suite vers le Pod est en HTTP clair : `X-Forwarded-Proto` le dit à l'application.

Traefik choisit le certificat d'après le nom demandé pendant la négociation TLS, le SNI :

```bash
echo | openssl s_client -connect 10.10.10.249:443 -servername conseiller.banque.lab 2>/dev/null | openssl x509 -noout -subject
# Attendu : subject=CN=banque.lab, O=Banque Lab

echo | openssl s_client -connect 10.10.10.249:443 -servername inconnu.banque.lab 2>/dev/null | openssl x509 -noout -subject
# Attendu : subject=CN=TRAEFIK DEFAULT CERT
```

Le certificat par défaut de Traefik signale un nom sans certificat. Vu par un client, c'est une alerte de sécurité dans le navigateur.

### 7.3 Rediriger HTTP vers HTTPS

Le site répond encore en clair :

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H "Host: conseiller.banque.lab" http://10.10.10.249/
# Attendu : 200
```

```bash
cat > redirect-https.yaml <<'EOF'
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: redirect-https
  namespace: banque-web
spec:
  redirectScheme:
    scheme: https
    permanent: true
EOF
kubectl apply -f redirect-https.yaml
kubectl annotate ingress conseiller traefik.ingress.kubernetes.io/router.middlewares=banque-web-redirect-https@kubernetescrd
sleep 3

curl -s -i -H "Host: conseiller.banque.lab" http://10.10.10.249/dossier | sed -n '1,2p'
# Attendu :
# HTTP/1.1 301 Moved Permanently
# Location: https://conseiller.banque.lab/dossier

curl -s -L --cacert tls.crt --resolve conseiller.banque.lab:80:10.10.10.249 --resolve conseiller.banque.lab:443:10.10.10.249 http://conseiller.banque.lab/dossier | grep -E '^Name|^GET'
# Attendu :
# Name: backoffice
# GET /dossier HTTP/1.1
```

L'annotation est posée par commande pour la démonstration. Reportez-la dans `conseiller.yaml` : au prochain `apply` du fichier, une annotation absente du manifeste disparaît. Depuis votre poste :

```bash
# Sur votre poste, pas sur le master
curl -s -i --resolve conseiller.banque.lab:80:10.10.10.249 http://conseiller.banque.lab/ | head -1
curl -sk --resolve conseiller.banque.lab:443:10.10.10.249 https://conseiller.banque.lab/ | grep -E '^Name|^X-Real-Ip'
# Attendu :
# HTTP/1.1 301 Moved Permanently
# Name: backoffice
# X-Real-Ip: 10.10.10.1
```

## Partie 8. La perte d'un Pod Traefik

Tout le trafic web passe par deux Pods. Supprimez-en un pendant 60 requêtes HTTPS, une toutes les 250 ms :

```bash
(for i in $(seq 1 60); do
   curl -s -o /dev/null -m 2 -w '%{http_code}\n' --cacert tls.crt --resolve conseiller.banque.lab:443:10.10.10.249 https://conseiller.banque.lab/
   sleep 0.25
 done | sort | uniq -c) &
sleep 2
kubectl -n traefik delete pod $(kubectl -n traefik get pods -o jsonpath='{.items[0].metadata.name}')
wait
# Attendu :
# pod "traefik-..." deleted from traefik namespace
#      60 200

kubectl -n traefik get pods -o wide
# Attendu : 2 Pods Running, l'un âgé de quelques secondes, toujours un par worker
```

Aucune requête perdue. Le Pod supprimé sort des endpoints du Service `traefik` dès qu'il passe en `Terminating`, et le chart lui laisse 5 secondes pour finir les requêtes en cours (`requestAcceptGraceTimeout` dans ses arguments). Le Deployment recrée le Pod, la contrainte de répartition le replace sur le worker libéré.

`kubectl delete pod` ignore le PodDisruptionBudget. Seules les évictions le respectent, celles d'un `kubectl drain` par exemple. Le PDB protège des opérations de maintenance, pas d'une erreur humaine ni d'une panne.

## Partie 9. Diagnostic, cinq Ingress en panne

### 9.1 Les symptômes

Cinq Ingress livrés avec une erreur chacun :

```bash
kubectl create ingress panne1 --class=traefik --rule="p1.banque.lab/*=portal-web:80"
kubectl create ingress panne2 --class=traefik --rule="p2.banque.lab/*=portail-web:8080"
kubectl create ingress panne3 --class=traefik --rule="p3.banque.lab/*=backoffice:80"
kubectl create ingress panne4 --rule="p4.banque.lab/*=portail-web:80"
kubectl create ingress panne5 --class=traefik --rule="p5.banque.lab/*=portail-web:80,tls=secret-inexistant"
kubectl scale deployment backoffice --replicas=0
sleep 6

for h in p1 p2 p3 p4; do
  printf '%s -> ' "$h"; curl -s -w ' (%{http_code})\n' -H "Host: $h.banque.lab" http://10.10.10.249/ | grep -E 'Name|introuvable|available|\(' | tr '\n' ' '; echo
done
# Attendu :
# p1 -> Banque Lab - page introuvable  (404)
# p2 -> Banque Lab - page introuvable  (404)
# p3 -> no available server  (503)
# p4 -> Name: portail-web ... (200)

echo | openssl s_client -connect 10.10.10.249:443 -servername p5.banque.lab 2>/dev/null | openssl x509 -noout -subject
# Attendu : subject=CN=TRAEFIK DEFAULT CERT
```

`p1` et `p2` tombent dans la page d'erreur maison : Traefik n'a pas pu construire leur route, la requête n'a trouvé que le `defaultBackend`. Sans la partie 5, ce serait le 404 brut de Traefik. `p4` fonctionne alors qu'il n'a pas de classe.

### 9.2 Les causes

```bash
kubectl get ingress panne1 panne4
# Attendu : CLASS <none> pour panne4

kubectl describe ingress panne1 | grep -A1 'p1.banque.lab'
# Attendu, sous l'hôte : /   portal-web:80 (<error: services "portal-web" not found>)

kubectl describe ingress panne3 | grep -A1 'p3.banque.lab'
# Attendu, sous l'hôte : /   backoffice:80 ()

kubectl -n traefik logs -l app.kubernetes.io/name=traefik --since=3m --tail=-1 | sed 's/\x1b\[[0-9;]*m//g' |
  grep -oE 'ERR (Cannot create service|Error configuring TLS) error="[^"]+" ingress=[a-z0-9]+' | sort -u
# Attendu :
# ERR Cannot create service error="service not found" ingress=panne1
# ERR Cannot create service error="service port not found" ingress=panne2
# ERR Error configuring TLS error="secret banque-web/secret-inexistant does not exist" ingress=panne5
```

| # | Symptôme                        | Cause                                    | Où le voir                                        | Correction                              |
|---|---------------------------------|------------------------------------------|---------------------------------------------------|-----------------------------------------|
| 1 | 404, page par défaut            | Service inexistant                       | `describe ingress` : `<error: services ... not found>`, journaux | corriger `service.name`   |
| 2 | 404, page par défaut            | port absent du Service                   | journaux : `service port not found`               | le port du Service, `80`                |
| 3 | 503                             | aucun Pod prêt derrière le Service       | `describe ingress` : `()`, EndpointSlices vides   | replicas, selector, sonde               |
| 4 | 200, inattendu                  | pas de classe, Traefik le prend quand même | `CLASS <none>`                                  | toujours `ingressClassName`, partie 10  |
| 5 | certificat `TRAEFIK DEFAULT CERT` | Secret TLS absent ou dans un autre namespace | journaux : `Error configuring TLS`           | créer le Secret dans le namespace de l'Ingress |

`describe ingress` ne voit pas l'erreur 2 : il résout les Pods du Service sans vérifier le port. Seuls les journaux de Traefik la donnent. `kubectl logs deploy/traefik` ne lit qu'un des deux Pods : `-l app.kubernetes.io/name=traefik` les lit tous.

Les lignes `Error while updating ingress status ... the object has been modified` sont sans gravité : les deux Pods Traefik écrivent le statut du même Ingress en même temps, l'un réessaie.

Remise en état. `panne4` reste pour la partie 10 :

```bash
kubectl scale deployment backoffice --replicas=2
kubectl delete ingress panne1 panne2 panne3 panne5
kubectl rollout status deployment backoffice --timeout=60s
```

### 9.3 La méthode

| # | Vérification                                   | Commande                                                         |
|---|------------------------------------------------|------------------------------------------------------------------|
| 1 | Le contrôleur tourne et a son adresse          | `kubectl -n traefik get pods,svc`                                |
| 2 | L'Ingress a la bonne classe et une `ADDRESS`   | `kubectl get ingress`                                            |
| 3 | Les backends sont résolus                      | `kubectl describe ingress <nom>`, colonne `Backends`             |
| 4 | Le Service répond de l'intérieur               | `kubectl exec client -- wget -qO- http://<svc>`, depuis un Pod client comme en 1.1 |
| 5 | Le client envoie le bon `Host` ou le bon SNI   | `curl -v -H "Host: ..."`, `openssl s_client -servername ...`     |
| 6 | Le contrôleur signale une erreur               | `kubectl -n traefik logs -l app.kubernetes.io/name=traefik`      |

Le code renvoyé oriente la recherche : `404` du contrôleur ou de la page par défaut, aucune route n'a pris la requête. `503` : la route existe, pas de Pod derrière. `502` ou `504` : un Pod existe, mais il refuse la connexion ou ne répond pas à temps.

## Partie 10. Durcir Traefik

Deux comportements de la configuration par défaut ont gêné : `/apix` part vers l'API (partie 4.1) et un Ingress sans classe est servi (partie 9). Les deux se corrigent dans le fichier de valeurs :

```bash
cat > traefik-values.yaml <<'EOF'
# Deux Pods, un par worker : la perte d'un Pod ne coupe pas l'entrée
deployment:
  replicas: 2
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    nodeTaintsPolicy: Honor
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: traefik
# Au plus un Pod indisponible pendant un drain
podDisruptionBudget:
  enabled: true
  maxUnavailable: 1
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 256Mi
# Le Service d'entrée : MetalLB, IP fixe, IP du client conservée
service:
  spec:
    type: LoadBalancer
    externalTrafficPolicy: Local
  annotations:
    metallb.io/loadBalancerIPs: 10.10.10.249
# La classe "traefik", sans en faire la classe par défaut du cluster
ingressClass:
  enabled: true
  isDefaultClass: false
providers:
  kubernetesIngress:
    enabled: true
    # Prefix compare des segments, comme le demande la spécification
    strictPrefixMatching: true
    # Seuls les Ingress de la classe "traefik" sont servis
    ingressClass: traefik
  kubernetesCRD:
    enabled: true
EOF
helm upgrade --install traefik traefik/traefik --version 42.4.1 \
  --namespace traefik -f traefik-values.yaml --wait --timeout 5m
# Attendu : Release "traefik" has been upgraded. ... REVISION: 2

kubectl -n traefik get deploy traefik -o jsonpath='{.spec.template.spec.containers[0].args}' | tr ',' '\n' | grep -E 'strictPrefix|ingressClass'
# Attendu :
# "--providers.kubernetesingress.ingressClass=traefik"
# "--providers.kubernetesingress.strictPrefixMatching=true"

sleep 5
t www.banque.lab /apix
t www.banque.lab /api/comptes
# Attendu :
# www.banque.lab /apix        -> Name: portail-web GET /apix HTTP/1.1
# www.banque.lab /api/comptes -> Name: api-comptes GET /comptes HTTP/1.1

curl -s -w ' (%{http_code})\n' -H "Host: p4.banque.lab" http://10.10.10.249/
# Attendu : Banque Lab - page introuvable (404)

kubectl delete ingress panne4
```

La mise à jour a remplacé les deux Pods un par un, sous la protection du PDB. `helm history traefik -n traefik` garde la trace des deux révisions, et `helm rollback` revient à la précédente.

## Partie 11. Et la Gateway API

L'API Ingress est figée. Son successeur, la Gateway API, sépare l'infrastructure (`GatewayClass`, `Gateway`) des routes applicatives (`HTTPRoute`), et rend standard ce qui demande ici des annotations Traefik : réécriture, redirection, répartition pondérée.

```bash
kubectl api-resources --api-group=gateway.networking.k8s.io
# Attendu : l'en-tête seul, les CRDs de la Gateway API ne sont pas installées sur ce cluster
```

| Besoin du lab               | Ingress avec Traefik                     | Gateway API                                    |
|-----------------------------|------------------------------------------|------------------------------------------------|
| Réécrire `/api`             | `Middleware` + annotation, propre à Traefik | filtre `URLRewrite` dans la `HTTPRoute`      |
| Rediriger vers HTTPS        | `Middleware` + annotation                | filtre `RequestRedirect`                       |
| Qui gère quoi               | un seul objet pour tout                  | `Gateway` pour la plateforme, `HTTPRoute` pour les équipes |

Les deux API sont au programme du CKA. Le module suivant installe la Gateway API.

## Vérification finale

```bash
kubectl get ingress
# Attendu :
# NAME          CLASS     HOSTS                   ADDRESS        PORTS     AGE
# conseiller    traefik   conseiller.banque.lab   10.10.10.249   80, 443   ...
# defaut        traefik   *                       10.10.10.249   80        ...
# portail       traefik   www.banque.lab          10.10.10.249   80        ...
# portail-api   traefik   www.banque.lab          10.10.10.249   80        ...

t www.banque.lab /
t www.banque.lab /api/comptes/42
# Attendu : portail-web, puis api-comptes avec GET /comptes/42

curl -s -o /dev/null -w '%{http_code}\n' -H "Host: conseiller.banque.lab" http://10.10.10.249/
curl -s -o /dev/null -w '%{http_code}\n' --cacert tls.crt --resolve conseiller.banque.lab:443:10.10.10.249 https://conseiller.banque.lab/
curl -s -o /dev/null -w '%{http_code}\n' -H "Host: inconnu.banque.lab" http://10.10.10.249/
# Attendu : 301, 200, 404

helm history traefik -n traefik | tail -2
# Attendu : révision 1 superseded, révision 2 deployed
```

## Nettoyage

Les applications d'abord, puis le contrôleur. Helm ne supprime pas les CRDs :

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace banque-web
# Attendu : namespace "banque-web" deleted

helm uninstall traefik -n traefik
# Attendu : release "traefik" uninstalled

kubectl delete namespace traefik
kubectl get crd -o name | grep 'traefik\.io$' | xargs kubectl delete
# Attendu : 25 lignes customresourcedefinition... deleted

helm repo remove traefik
# Attendu : "traefik" has been removed from your repositories
```

Vérifiez que le cluster est revenu à son état de départ :

```bash
kubectl get crd,ingressclass,clusterrole,clusterrolebinding -o name | sort | diff ~/banque-web/cluster-avant.txt - && echo "objets de cluster identiques"
# Attendu : objets de cluster identiques

kubectl -n metallb-system get ipaddresspool lab-pool -o jsonpath='{.status}{"\n"}'
# Attendu, si aucun autre Service LoadBalancer : {"assignedIPv4":0,"assignedIPv6":0,"availableIPv4":11,"availableIPv6":0}

cd ~ && rm -rf ~/banque-web
```
