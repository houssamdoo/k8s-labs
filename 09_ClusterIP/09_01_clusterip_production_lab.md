# Lab 09_01 Services ClusterIP en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Les briques réseau du cluster](#partie-1-les-briques-réseau-du-cluster)
- [Partie 2. Incident, une IP de Pod en dur](#partie-2-incident-une-ip-de-pod-en-dur)
- [Partie 3. Exposer l'API comptes](#partie-3-exposer-lapi-comptes)
  - [3.1 Les commandes d'examen](#31-les-commandes-dexamen)
  - [3.2 Le manifeste de production](#32-le-manifeste-de-production)
  - [3.3 Les EndpointSlices](#33-les-endpointslices)
  - [3.4 Appeler le Service](#34-appeler-le-service)
  - [3.5 Depuis où la ClusterIP répond](#35-depuis-où-la-clusterip-répond)
- [Partie 4. Le DNS des Services](#partie-4-le-dns-des-services)
  - [4.1 Les trois noms d'un Service](#41-les-trois-noms-dun-service)
  - [4.2 Depuis le namespace d'une autre équipe](#42-depuis-le-namespace-dune-autre-équipe)
  - [4.3 Les variables d'environnement](#43-les-variables-denvironnement)
- [Partie 5. Le Service suit les Pods](#partie-5-le-service-suit-les-pods)
  - [5.1 Zéro endpoint](#51-zéro-endpoint)
  - [5.2 Sortir un Pod du trafic](#52-sortir-un-pod-du-trafic)
  - [5.3 Mettre un Pod en quarantaine](#53-mettre-un-pod-en-quarantaine)
  - [5.4 Un Pod non prêt ne reçoit rien](#54-un-pod-non-prêt-ne-reçoit-rien)
- [Partie 6. Les règles iptables sur les nœuds](#partie-6-les-règles-iptables-sur-les-nœuds)
- [Partie 7. Livrer sans perdre de requêtes](#partie-7-livrer-sans-perdre-de-requêtes)
- [Partie 8. Les variantes](#partie-8-les-variantes)
  - [8.1 Affinité de session](#81-affinité-de-session)
  - [8.2 ClusterIP fixe](#82-clusterip-fixe)
  - [8.3 Service headless](#83-service-headless)
  - [8.4 Service sans selector](#84-service-sans-selector)
  - [8.5 Service ExternalName](#85-service-externalname)
- [Partie 9. Diagnostic](#partie-9-diagnostic)
  - [9.1 Trois pannes, un seul symptôme](#91-trois-pannes-un-seul-symptôme)
  - [9.2 L'application écoute sur 127.0.0.1](#92-lapplication-écoute-sur-127001)
  - [9.3 La méthode](#93-la-méthode)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- exposer un Deployment avec un Service ClusterIP, en commande d'examen et en manifeste ;
- distinguer `port`, `targetPort` et `containerPort`, et viser un port par son nom ;
- lire les EndpointSlices pour savoir quels Pods reçoivent le trafic ;
- appeler un Service par ses trois noms DNS, depuis son namespace et depuis un autre ;
- retirer un Pod du trafic sans le supprimer, avec ou sans perte de capacité ;
- lire sur un nœud les règles iptables écrites par kube-proxy ;
- livrer une nouvelle version sans perdre de requêtes, avec `preStop` ;
- choisir entre affinité de session, ClusterIP fixe, headless, Service sans selector et ExternalName ;
- diagnostiquer un Service qui répond `Connection refused`.

## Prérequis

| Élément               | Valeur                                                          |
|-----------------------|-----------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                      |
| Kubernetes            | v1.37.4, runtime CRI-O                                          |
| Nœuds                 | 3 control-plane, 2 workers                                      |
| CNI                   | Calico, Pods dans `10.244.0.0/16`                               |
| Plage des Services    | `10.96.0.0/12`                                                  |
| kube-proxy            | mode `iptables`, DaemonSet sur les 5 nœuds                      |
| DNS                   | CoreDNS, Service `kube-dns` en `10.96.0.10`, domaine `cluster.local` |
| Accès aux workers     | `ssh k8s-worker-01` depuis le master, `sudo` sans mot de passe  |
| Namespaces du lab     | `services-prod`, `portail-prod`                                 |
| Répertoire de travail | `~/services-prod`                                               |
| Images                | `hashicorp/http-echo:1.0.0`, `busybox:1.36`                     |
| Durée                 | 100 minutes environ                                             |

Scénario : la banque en ligne découpe son portail. L'API `comptes`, qui renvoie les soldes, tourne en 3 réplicas. Le portail web, géré par une autre équipe dans un autre namespace, l'appelle. Le mois dernier, le portail avait l'IP d'un Pod `comptes` dans sa configuration : un redémarrage de nœud pendant le week-end a coupé le service jusqu'au lundi matin.

`http-echo` est un petit serveur HTTP qui renvoie un texte fixe. Chaque Pod renvoie ici son propre nom : on voit quel Pod a traité chaque requête. Le premier téléchargement de l'image prend environ une minute par worker.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace services-prod
# Attendu : namespace/services-prod created

kubectl config set-context --current --namespace=services-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : services-prod

mkdir -p ~/services-prod && cd ~/services-prod
```

## Partie 1. Les briques réseau du cluster

Un Service repose sur quatre composants. Vérifiez-les avant de chercher une panne dans votre propre manifeste.

```bash
kubectl get servicecidr
# Attendu :
# NAME         CIDRS          AGE
# kubernetes   10.96.0.0/12   ...

kubectl -n kube-system get ds kube-proxy
# Attendu : DESIRED 5, READY 5

kubectl -n kube-system get cm kube-proxy -o jsonpath='{.data.config\.conf}' | grep '^mode'
# Attendu : mode: iptables

kubectl -n kube-system get svc kube-dns
# Attendu : CLUSTER-IP 10.96.0.10, PORT(S) 53/UDP,53/TCP,9153/TCP

kubectl -n kube-system get pods -l k8s-app=kube-dns
# Attendu : 2 Pods coredns-... Running
```

| Composant                 | Rôle                                                        | Si en panne                                        |
|---------------------------|-------------------------------------------------------------|----------------------------------------------------|
| API server                | enregistre le Service, attribue la ClusterIP dans la plage  | création refusée                                   |
| Contrôleur EndpointSlice  | liste les Pods qui correspondent au selector, prêts ou non  | les EndpointSlices ne suivent plus les Pods        |
| kube-proxy (chaque nœud)  | traduit les EndpointSlices en règles iptables               | règles figées sur ce nœud seulement                |
| CoreDNS (Service `kube-dns`) | répond au nom du Service par sa ClusterIP                | `bad address` par le nom, l'appel par IP marche encore |

## Partie 2. Incident, une IP de Pod en dur

L'API `comptes` :

```bash
cat > comptes-deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: comptes
  namespace: services-prod
  labels:
    app: comptes
spec:
  replicas: 3
  selector:
    matchLabels:
      app: comptes
  template:
    metadata:
      labels:
        app: comptes
        tier: api
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:1.0.0
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          args:
            - "-listen=:8080"
            - "-text=comptes $(POD_NAME)"
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 3
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              cpu: 200m
              memory: 32Mi
EOF
kubectl apply -f comptes-deploy.yaml
kubectl rollout status deployment/comptes --timeout=180s
# Attendu :
# deployment.apps/comptes created
# deployment "comptes" successfully rolled out
```

`$(POD_NAME)` dans `args` est remplacé par la variable d'environnement `POD_NAME`, remplie par la Downward API.

Un Pod de diagnostic, d'où partent tous les appels du lab :

```bash
kubectl run client --image=busybox:1.36 --command -- sleep 36000
kubectl wait --for=condition=Ready pod/client --timeout=60s
# Attendu : pod/client condition met

kubectl get pods -o wide
# Attendu : 3 Pods comptes-... et le Pod client, Running, avec des IP en 10.244.x.y
```

L'ancienne configuration du portail, rejouée :

```bash
IP=$(kubectl get pods -l app=comptes -o jsonpath='{.items[0].status.podIP}')
echo $IP
kubectl exec client -- wget -qO- -T 2 http://$IP:8080
# Attendu : comptes comptes-...

P=$(kubectl get pods -l app=comptes -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $P
kubectl rollout status deployment/comptes --timeout=60s
kubectl get pods -l app=comptes -o wide
# Attendu : 3 Pods, dont un nouveau, avec une autre IP

kubectl exec client -- wget -qO- -T 2 http://$IP:8080
# Attendu :
# wget: download timed out
# command terminated with exit code 1
```

`kubectl exec` ajoute `command terminated with exit code 1` à chaque commande qui échoue dans le conteneur. Les lignes « Attendu » suivantes ne le répètent pas.

L'IP d'un Pod change à chaque recréation : crash, rolling update, scale, panne ou maintenance de nœud. Un Service donne une adresse et un nom stables devant un ensemble de Pods qui change sans arrêt.

## Partie 3. Exposer l'API comptes

### 3.1 Les commandes d'examen

```bash
kubectl expose deployment comptes --port=80 --target-port=http --dry-run=client -o yaml
# Attendu :
# apiVersion: v1
# kind: Service
# metadata:
#   labels:
#     app: comptes
#   name: comptes
# spec:
#   ports:
#   - port: 80
#     protocol: TCP
#     targetPort: http
#   selector:
#     app: comptes
# status:
#   loadBalancer: {}
```

`kubectl expose` reprend le selector du Deployment. `kubectl create service clusterip` le déduit du nom du Service :

```bash
kubectl create service clusterip api-comptes --tcp=80:8080 --dry-run=client -o yaml | grep -A1 'selector:'
# Attendu :
#   selector:
#     app: api-comptes
```

Aucun Pod ne porte `app=api-comptes`. Le Service serait créé sans erreur et sans aucun endpoint. À l'examen comme en production, `kubectl expose` est le plus sûr.

| Option de `expose`    | Rôle                                                      |
|-----------------------|-----------------------------------------------------------|
| `deployment comptes`  | le selector du Service est celui du Deployment            |
| `--name`              | nom du Service, donc son nom DNS (par défaut, celui de l'objet exposé) |
| `--port`              | port du Service, celui qu'appellent les clients           |
| `--target-port`       | port du conteneur, en numéro ou en nom                    |
| `--type`              | `ClusterIP` par défaut                                    |

### 3.2 Le manifeste de production

Le Service est versionné avec l'application, dans le même dépôt :

```bash
cat > comptes-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: comptes
  namespace: services-prod
  labels:
    app: comptes
spec:
  type: ClusterIP
  selector:
    app: comptes
    tier: api
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: http
EOF
kubectl apply --dry-run=server -f comptes-svc.yaml
# Attendu : service/comptes created (server dry run)

kubectl apply -f comptes-svc.yaml
# Attendu : service/comptes created

kubectl get svc comptes -o wide
# Attendu : TYPE ClusterIP, CLUSTER-IP 10.x.y.z, PORT(S) 80/TCP, SELECTOR app=comptes,tier=api

kubectl describe svc comptes | grep -E '^(Port|TargetPort|Endpoints):'
# Attendu :
# Port:                     http  80/TCP
# TargetPort:               http/TCP
# Endpoints:                10.244.x.y:8080,10.244.x.y:8080,10.244.x.y:8080
```

| Champ          | Valeur      | Rôle                                                                 |
|----------------|-------------|----------------------------------------------------------------------|
| `selector`     | 2 labels    | le Pod doit porter tous les labels. Pas de `matchExpressions` dans un Service |
| `ports[].name` | `http`      | obligatoire dès qu'il y a plusieurs ports, repris dans l'EndpointSlice |
| `port`         | `80`        | port appelé par les clients sur la ClusterIP                         |
| `targetPort`   | `http`      | nom du port dans le Pod. Sans `targetPort`, Kubernetes reprend la valeur de `port` |
| `protocol`     | `TCP`       | `TCP` par défaut, `UDP` ou `SCTP`                                    |

Le jour où une nouvelle version écoute sur 9090, seul le `containerPort` du Deployment change. Le Service vise le nom `http` : il ne bouge pas, et pendant le rolling update chaque Pod reçoit le trafic sur son propre port.

### 3.3 Les EndpointSlices

```bash
kubectl get endpointslices -l kubernetes.io/service-name=comptes
# Attendu :
# NAME            ADDRESSTYPE   PORTS   ENDPOINTS                               AGE
# comptes-xxxxx   IPv4          8080    10.244.x.y,10.244.x.y,10.244.x.y        ...

kubectl get pods -l app=comptes -o jsonpath='{.items[*].status.podIP}{"\n"}'
# Attendu : les 3 mêmes IP, dans un ordre qui peut différer

kubectl get endpoints comptes
# Attendu : Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
```

Le contrôleur EndpointSlice, dans kube-controller-manager, surveille les Pods. Il écrit dans l'EndpointSlice du Service les Pods qui portent tous les labels du selector, avec leur état. kube-proxy lit les EndpointSlices et programme chaque nœud. Personne d'autre ne décide qui reçoit le trafic.

### 3.4 Appeler le Service

```bash
CIP=$(kubectl get svc comptes -o jsonpath='{.spec.clusterIP}')
echo $CIP

kubectl exec client -- wget -qO- http://$CIP
# Attendu : comptes comptes-...

kubectl exec client -- wget -qO- http://comptes
# Attendu : comptes comptes-...

kubectl exec client -- sh -c 'for i in $(seq 1 12); do wget -qO- http://comptes; done' | sort | uniq -c
# Attendu : les 3 Pods, avec des nombres qui varient, par exemple 5, 4 et 3
```

La répartition est un tirage aléatoire à chaque nouvelle connexion, pas un tourniquet. Une connexion qui dure (keep-alive HTTP, gRPC, pool de connexions JDBC) reste sur le même Pod. Après un scale de 2 à 6 Pods, les clients déjà connectés continuent de charger les 2 premiers : limitez l'âge des connexions côté serveur.

### 3.5 Depuis où la ClusterIP répond

Depuis le nœud `k8s-master-01` :

```bash
curl -s -m 3 http://$CIP
# Attendu : comptes comptes-...

ping -c 2 -W 1 $CIP | grep 'packet loss'
# Attendu : 2 packets transmitted, 0 received, 100% packet loss, ...
```

| Depuis                     | ClusterIP joignable                                            |
|----------------------------|----------------------------------------------------------------|
| un Pod du cluster          | oui                                                            |
| un nœud du cluster         | oui, kube-proxy programme aussi les nœuds                      |
| un poste hors du cluster   | non : NodePort, LoadBalancer ou Ingress (labs suivants)        |
| `ping`                     | non : seuls les ports TCP ou UDP déclarés existent. Ne concluez rien d'un ping |

Pour un accès ponctuel depuis le poste d'administration, sans exposer le Service :

```bash
kubectl port-forward svc/comptes 18080:80 >/dev/null &
sleep 2
curl -s http://localhost:18080
# Attendu : comptes comptes-...
kill $!
```

`port-forward` passe par l'API server et s'arrête avec la commande. C'est l'accès d'administration aux bases et aux consoles internes, jamais un moyen de publier une application.

## Partie 4. Le DNS des Services

### 4.1 Les trois noms d'un Service

```bash
kubectl exec client -- cat /etc/resolv.conf
# Attendu :
# search services-prod.svc.cluster.local svc.cluster.local cluster.local
# nameserver 10.96.0.10
# options ndots:5

kubectl exec client -- nslookup comptes.services-prod.svc.cluster.local
# Attendu :
# Server:    10.96.0.10
# ...
# Name:   comptes.services-prod.svc.cluster.local
# Address: la ClusterIP de comptes

for n in comptes comptes.services-prod comptes.services-prod.svc.cluster.local; do kubectl exec client -- wget -qO- http://$n; done
# Attendu : 3 lignes comptes comptes-...
```

| Nom                                        | Résolu grâce à                                      |
|--------------------------------------------|-----------------------------------------------------|
| `comptes`                                  | `search services-prod.svc.cluster.local`, même namespace seulement |
| `comptes.services-prod`                    | `search svc.cluster.local`                          |
| `comptes.services-prod.svc.cluster.local`  | nom complet : `<service>.<namespace>.svc.<domaine>` |

Avec `nslookup` et un nom court, busybox essaie chaque suffixe et affiche des `NXDOMAIN` : utilisez le nom complet pour une sortie lisible.

### 4.2 Depuis le namespace d'une autre équipe

L'équipe portail travaille dans son propre namespace :

```bash
kubectl create namespace portail-prod
kubectl -n portail-prod run portail --image=busybox:1.36 --command -- sleep 36000
kubectl -n portail-prod wait --for=condition=Ready pod/portail --timeout=60s
# Attendu :
# namespace/portail-prod created
# pod/portail created
# pod/portail condition met

kubectl -n portail-prod exec portail -- wget -qO- -T 3 http://comptes
# Attendu : wget: bad address 'comptes'

kubectl -n portail-prod exec portail -- wget -qO- -T 3 http://comptes.services-prod.svc.cluster.local
# Attendu : comptes comptes-...
```

Le nom court est résolu avec le namespace du client : `comptes.portail-prod.svc.cluster.local` n'existe pas. Dans une configuration qui traverse les namespaces, écrivez le nom complet.

Le namespace n'est pas une frontière réseau : le portail joint l'API sans aucune autorisation. Pour isoler, il faut des NetworkPolicies (lab 13).

Pour un nom hors du cluster, `ndots:5` coûte cher : `api.partenaire.com` a moins de 5 points, le Pod essaie d'abord les 3 suffixes de `search`, soit 3 `NXDOMAIN` avant la bonne réponse. Écrivez le nom avec un point final (`api.partenaire.com.`), ou baissez `ndots` dans `spec.dnsConfig` des Pods qui appellent surtout l'extérieur.

### 4.3 Les variables d'environnement

```bash
kubectl exec client -- env | grep -c '^COMPTES_'
# Attendu : 0

kubectl run env-test --image=busybox:1.36 --restart=Never --command -- sh -c 'env | grep ^COMPTES_SERVICE | sort'
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/env-test --timeout=60s
kubectl logs env-test
# Attendu :
# COMPTES_SERVICE_HOST=la ClusterIP de comptes
# COMPTES_SERVICE_PORT=80
# COMPTES_SERVICE_PORT_HTTP=80
```

Le kubelet injecte ces variables au démarrage du Pod, pour chaque Service qui existe déjà dans son namespace. `client` a démarré avant le Service : il n'a rien. Un Pod qui démarre trop tôt, un Service recréé avec une autre IP : les variables mentent. Utilisez le DNS.

Elles posent aussi des collisions. Un Service nommé `kafka` injecte `KAFKA_PORT=tcp://10.x.y.z:9092` dans tous les Pods du namespace, et une application qui lit `KAFKA_PORT` en attendant `9092` ne démarre plus. Coupez l'injection :

```bash
kubectl run env-test2 --image=busybox:1.36 --restart=Never --overrides='{"spec":{"enableServiceLinks":false}}' --command -- sh -c 'env | grep _SERVICE_HOST'
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/env-test2 --timeout=60s
kubectl logs env-test2
# Attendu : KUBERNETES_SERVICE_HOST=10.96.0.1

kubectl delete pod env-test env-test2
```

Seule la variable du Service `kubernetes` reste : les clients de l'API en ont besoin.

## Partie 5. Le Service suit les Pods

### 5.1 Zéro endpoint

```bash
kubectl scale deployment comptes --replicas=0
kubectl wait --for=delete pod -l app=comptes --timeout=60s

kubectl get endpointslices -l kubernetes.io/service-name=comptes
# Attendu :
# NAME            ADDRESSTYPE   PORTS     ENDPOINTS   AGE
# comptes-xxxxx   IPv4          <unset>   <unset>     ...

kubectl exec client -- wget -qO- -T 3 http://comptes
# Attendu : wget: can't connect to remote host (10.x.y.z): Connection refused
```

Le refus est immédiat, sans attendre le timeout. kube-proxy a posé une règle de rejet sur chaque nœud :

```bash
ssh k8s-worker-01 "sudo iptables-save -t filter" | grep 'services-prod/comptes'
# Attendu : -A KUBE-SERVICES -d 10.x.y.z/32 -p tcp -m comment --comment "services-prod/comptes:http has no endpoints" -m tcp --dport 80 -j REJECT --reject-with icmp-port-unreachable

kubectl scale deployment comptes --replicas=3
kubectl rollout status deployment/comptes --timeout=120s
# Attendu : deployment "comptes" successfully rolled out
```

Un Service sans endpoint ne produit ni erreur ni événement. Surveillez les EndpointSlices vides, pas seulement l'existence des Services.

### 5.2 Sortir un Pod du trafic

Scénario : un Pod répond lentement. L'équipe veut l'observer sans qu'il reçoive de trafic.

```bash
P=$(kubectl get pods -l app=comptes -o jsonpath='{.items[0].metadata.name}')
kubectl label pod $P tier=maintenance --overwrite
# Attendu : pod/comptes-... labeled

kubectl get pods -l app=comptes -L tier
# Attendu : 3 Pods, dont $P avec TIER maintenance

kubectl get endpointslices -l kubernetes.io/service-name=comptes -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{"\n"}{end}'
# Attendu : 2 noms de Pods, sans $P

kubectl get deployment comptes
# Attendu : READY 3/3
```

Le ReplicaSet sélectionne `app=comptes` et `pod-template-hash`, pas `tier` : il compte toujours le Pod et n'en crée pas d'autre. Le service tourne sur 2 Pods au lieu de 3. Remettez le Pod en service :

```bash
kubectl label pod $P tier=api --overwrite
kubectl get endpointslices -l kubernetes.io/service-name=comptes -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{"\n"}{end}' | wc -l
# Attendu : 3
```

### 5.3 Mettre un Pod en quarantaine

Scénario : un Pod renvoie des soldes faux. L'équipe veut le garder pour l'analyse, sans trafic, et sans perdre de capacité.

```bash
Q=$(kubectl get pods -l app=comptes -o jsonpath='{.items[0].metadata.name}')
kubectl label pod $Q app=comptes-quarantaine --overwrite
sleep 5
kubectl rollout status deployment/comptes --timeout=60s

kubectl get pods -L app
# Attendu : 3 Pods app=comptes, dont un nouveau, et $Q avec APP comptes-quarantaine

kubectl get pod $Q -o jsonpath='{.metadata.ownerReferences}{"\n"}'
# Attendu : une ligne vide

kubectl exec client -- wget -qO- -T 2 http://$(kubectl get pod $Q -o jsonpath='{.status.podIP}'):8080
# Attendu : comptes $Q
```

Le Pod ne correspond plus au selector du ReplicaSet : celui-ci l'a relâché et a créé un remplaçant. Le Pod isolé tourne toujours et répond sur son IP : on peut l'analyser. Il n'appartient plus à personne, supprimez-le à la main après l'analyse.

```bash
kubectl delete pod $Q
```

| Label modifié                         | Service      | ReplicaSet              | Capacité      |
|---------------------------------------|--------------|-------------------------|---------------|
| label du Service seulement (`tier`)   | Pod retiré   | Pod toujours compté     | réduite       |
| label des deux selectors (`app`)      | Pod retiré   | Pod relâché, remplaçant créé | conservée |

### 5.4 Un Pod non prêt ne reçoit rien

Un Pod qui porte les bons labels, mais dont la readiness probe vise un port fermé :

```bash
cat > pas-pret.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: comptes-pas-pret
  namespace: services-prod
  labels:
    app: comptes
    tier: api
spec:
  containers:
    - name: api
      image: hashicorp/http-echo:1.0.0
      args: ["-listen=:8080", "-text=NE DEVRAIT PAS REPONDRE"]
      ports:
        - name: http
          containerPort: 8080
      readinessProbe:
        httpGet:
          path: /
          port: 9999
        periodSeconds: 3
EOF
kubectl apply -f pas-pret.yaml
sleep 10

kubectl get pod comptes-pas-pret
# Attendu : READY 0/1, STATUS Running

kubectl get endpointslices -l kubernetes.io/service-name=comptes -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{" ready="}{.conditions.ready}{"\n"}{end}'
# Attendu :
# comptes-... ready=true    (3 lignes)
# comptes-pas-pret ready=false

kubectl exec client -- sh -c 'for i in $(seq 1 20); do wget -qO- http://comptes; done' | sort | uniq -c
# Attendu : uniquement les 3 Pods du Deployment, jamais NE DEVRAIT PAS REPONDRE

kubectl delete pod comptes-pas-pret
```

Le Pod figure dans l'EndpointSlice avec `ready: false` : kube-proxy l'ignore. Le ReplicaSet ne l'adopte pas, son selector exige `pod-template-hash`. Sans readiness probe, un Pod reçoit du trafic dès que son conteneur démarre, avant que l'application soit prête.

## Partie 6. Les règles iptables sur les nœuds

Aucun processus n'écoute sur la ClusterIP. kube-proxy écrit des règles dans le noyau de chaque nœud, et le noyau réécrit la destination de chaque nouvelle connexion.

```bash
ssh k8s-worker-01 "sudo iptables-save -t nat" | grep 'services-prod/comptes:http'
# Attendu, avec vos IP et vos suffixes :
# -A KUBE-SEP-AAAA -s 10.244.x.y/32 -m comment --comment "services-prod/comptes:http" -j KUBE-MARK-MASQ
# -A KUBE-SEP-AAAA -p tcp -m comment --comment "services-prod/comptes:http" -m tcp -j DNAT --to-destination 10.244.x.y:8080
# ... (2 lignes par Pod)
# -A KUBE-SERVICES -d 10.x.y.z/32 -p tcp -m comment --comment "services-prod/comptes:http cluster IP" -m tcp --dport 80 -j KUBE-SVC-XXXX
# -A KUBE-SVC-XXXX ! -s 10.244.0.0/16 -d 10.x.y.z/32 -p tcp ... -j KUBE-MARK-MASQ
# -A KUBE-SVC-XXXX -m comment --comment "services-prod/comptes:http -> 10.244.x.y:8080" -m statistic --mode random --probability 0.33333333349 -j KUBE-SEP-AAAA
# -A KUBE-SVC-XXXX -m comment --comment "services-prod/comptes:http -> 10.244.x.y:8080" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-BBBB
# -A KUBE-SVC-XXXX -m comment --comment "services-prod/comptes:http -> 10.244.x.y:8080" -j KUBE-SEP-CCCC
```

| Chaîne          | Ce qu'elle fait                                                             |
|-----------------|-----------------------------------------------------------------------------|
| `KUBE-SERVICES` | reconnaît la ClusterIP et le port 80, saute vers la chaîne du Service       |
| `KUBE-SVC-…`    | tire un Pod : 1 chance sur 3, puis 1 sur 2 parmi les restants, puis le dernier |
| `KUBE-SEP-…`    | DNAT : la destination devient `IP_du_Pod:8080`                              |

Avec 4 Pods :

```bash
kubectl scale deployment comptes --replicas=4
kubectl rollout status deployment/comptes --timeout=60s
sleep 2
ssh k8s-worker-01 "sudo iptables-save -t nat" | grep 'services-prod/comptes:http ->' | grep -o 'probability [0-9.]*'
# Attendu :
# probability 0.25000000000
# probability 0.33333333349
# probability 0.50000000000
```

Chaque nœud porte les mêmes règles, écrites par son propre kube-proxy :

```bash
ssh k8s-worker-02 "sudo iptables-save -t nat" | grep -c 'services-prod/comptes:http ->'
# Attendu : 4

sudo iptables-save -t nat | grep -c 'services-prod/comptes:http ->'
# Attendu : 4

kubectl scale deployment comptes --replicas=3
```

Si kube-proxy s'arrête sur un nœud, ses règles restent en place mais ne suivent plus les Pods. Les clients de ce nœud seulement tombent sur des Pods disparus : la panne semble aléatoire. Testez depuis deux Pods placés sur deux nœuds différents ; si un seul échoue, regardez `kubectl -n kube-system logs` du kube-proxy de ce nœud.

## Partie 7. Livrer sans perdre de requêtes

Scénario : à chaque livraison de `comptes`, le portail remonte des erreurs pendant une minute. Mesurez-les. Le script tourne dans `client` et appelle le Service en boucle pendant 40 s :

```bash
cat > mesure.sh <<'EOF'
ok=0; ko=0; fin=$(($(date +%s)+40))
while [ $(date +%s) -lt $fin ]; do
  if wget -qO- -T 5 http://comptes >/dev/null 2>>/tmp/erreurs; then ok=$((ok+1)); else ko=$((ko+1)); fi
done
echo "OK=$ok KO=$ko"
sort /tmp/erreurs 2>/dev/null | uniq -c
rm -f /tmp/erreurs
EOF
kubectl cp mesure.sh client:/tmp/mesure.sh
```

Une livraison, mesurée. `rollout restart` remplace tous les Pods, comme une nouvelle version :

```bash
kubectl exec client -- sh /tmp/mesure.sh > sans-prestop.txt &
sleep 3
kubectl rollout restart deployment/comptes
kubectl rollout status deployment/comptes --timeout=120s
wait
cat sans-prestop.txt
# Attendu, avec des nombres qui varient d'un essai à l'autre :
# OK=8000 KO=15
#      12 wget: can't connect to remote host (10.x.y.z): Connection refused
#       3 wget: download timed out
```

Une dizaine d'échecs ou plus, surtout des `Connection refused`. Si vous obtenez `KO=0`, relancez le bloc : c'est une course, elle se perd presque à chaque fois.

À la suppression d'un Pod, deux choses partent en même temps :

| Côté Pod                                   | Côté réseau                                                    |
|--------------------------------------------|----------------------------------------------------------------|
| le kubelet envoie SIGTERM, `http-echo` ferme son port tout de suite | l'endpoint passe `ready: false`, chaque kube-proxy retire sa règle, avec un léger délai |

Pendant ce délai, des nœuds envoient encore des connexions vers un Pod qui n'écoute plus. Le remède : retarder l'arrêt de quelques secondes avec un `preStop`, le temps que tous les nœuds retirent le Pod.

```bash
sed -i 's|^          readinessProbe:|          lifecycle:\n            preStop:\n              sleep:\n                seconds: 5\n          readinessProbe:|' comptes-deploy.yaml
grep -A5 'lifecycle:' comptes-deploy.yaml
# Attendu :
#           lifecycle:
#             preStop:
#               sleep:
#                 seconds: 5
#           readinessProbe:
#             httpGet:

kubectl apply -f comptes-deploy.yaml
kubectl rollout status deployment/comptes --timeout=120s
timeout 60 sh -c 'while kubectl get pods -l app=comptes --no-headers | grep -q Terminating; do sleep 2; done'
# Attendu :
# deployment.apps/comptes configured
# deployment "comptes" successfully rolled out
```

La même livraison, mesurée :

```bash
kubectl exec client -- sh /tmp/mesure.sh > avec-prestop.txt &
sleep 3
kubectl rollout restart deployment/comptes
kubectl rollout status deployment/comptes --timeout=120s
wait
cat avec-prestop.txt
# Attendu : KO à 0 ou de quelques unités, des download timed out plutôt que des Connection refused
```

L'action `sleep` de `preStop` est exécutée par le kubelet : l'image n'a pas besoin de shell, et `http-echo` n'en a pas. Sur une image qui en a un, on voit souvent `exec: command: ["sleep", "5"]`, même effet. `terminationGracePeriodSeconds` (30 s par défaut) doit couvrir le `preStop` plus l'arrêt propre de l'application, qui doit finir les requêtes en cours après SIGTERM.

Il peut rester un ou deux `download timed out` sur des milliers de requêtes. Un client de production les absorbe avec une nouvelle tentative et un délai d'attente court. S'il reste des `Connection refused`, allongez le `sleep` : sur un cluster chargé, kube-proxy met plus de temps à retirer le Pod.

Mesurez chaque livraison d'un seul bloc, en collant les commandes ensemble : la fenêtre de mesure ne dure que 40 s.

## Partie 8. Les variantes

### 8.1 Affinité de session

Scénario : un ancien module garde le panier de l'utilisateur en mémoire. Chaque client doit retomber sur le même Pod.

```bash
cat > comptes-session.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: comptes-session
  namespace: services-prod
spec:
  selector:
    app: comptes
    tier: api
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 600
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f comptes-session.yaml
sleep 5

kubectl exec client -- sh -c 'for i in $(seq 1 10); do wget -qO- http://comptes-session; done' | sort | uniq -c
# Attendu : 10 comptes comptes-..., toujours le même Pod
```

L'affinité ne voit que l'IP source. Derrière un proxy, une passerelle NAT ou un Ingress, tous les clients ont la même IP et chargent un seul Pod. Pour un vrai état partagé, Redis ou une base de données. Le délai par défaut est de 10 800 s, soit 3 heures.

### 8.2 ClusterIP fixe

Scénario : un ancien agent de supervision ne fait pas de DNS. Il lit l'adresse de son collecteur dans un fichier figé : il lui faut une IP connue d'avance, comme les Pods pour `kube-dns`.

```bash
cat > comptes-fixe.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: comptes-fixe
  namespace: services-prod
spec:
  clusterIP: 10.96.0.200
  selector:
    app: comptes
    tier: api
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f comptes-fixe.yaml
kubectl get svc comptes-fixe
# Attendu : CLUSTER-IP 10.96.0.200

sleep 3
kubectl exec client -- wget -qO- http://10.96.0.200
# Attendu : comptes comptes-...
```

Les trois refus classiques :

```bash
sed 's/name: comptes-fixe$/name: comptes-fixe2/' comptes-fixe.yaml | kubectl apply -f -
# Attendu : The Service "comptes-fixe2" is invalid: spec.clusterIPs: Invalid value: ["10.96.0.200"]: failed to allocate IP 10.96.0.200: provided IP is already allocated

sed -e 's/name: comptes-fixe$/name: comptes-fixe3/' -e 's/10.96.0.200/192.168.50.10/' comptes-fixe.yaml | kubectl apply -f -
# Attendu : The Service "comptes-fixe3" is invalid: spec.clusterIPs: Invalid value: ["192.168.50.10"]: failed to allocate IP 192.168.50.10: the provided network does not match the current range

kubectl patch svc comptes-fixe -p '{"spec":{"clusterIP":"10.96.0.201"}}'
# Attendu : The Service "comptes-fixe" is invalid: spec.clusterIPs[0]: Invalid value: ["10.96.0.201"]: may not change once set
```

La ClusterIP est immuable : pour en changer, ou pour passer en headless, il faut recréer le Service, avec une coupure. Kubernetes attribue les IP automatiques en priorité hors du bas de la plage. Sur `10.96.0.0/12`, choisissez une IP fixe entre `10.96.0.1` et `10.96.0.255` : le risque qu'un autre Service l'ait déjà prise est faible. `kube-dns` utilise ainsi `10.96.0.10`.

### 8.3 Service headless

Scénario : un client veut connaître chaque Pod, pour répartir lui-même ou pour joindre un membre précis d'un cluster de base de données.

```bash
kubectl expose deployment comptes --name=comptes-headless --cluster-ip=None --port=8080 --target-port=http
# Attendu : service/comptes-headless exposed

kubectl get svc comptes-headless
# Attendu : CLUSTER-IP None

sleep 3
kubectl exec client -- nslookup comptes-headless.services-prod.svc.cluster.local
# Attendu : 3 lignes Address, les IP des 3 Pods

kubectl exec client -- wget -qO- -T 3 http://comptes-headless:8080
# Attendu : comptes comptes-...

kubectl exec client -- wget -qO- -T 3 http://comptes-headless
# Attendu : wget: can't connect to remote host (10.244.x.y): Connection refused
```

Le second appel échoue : un headless n'a pas de règle kube-proxy, donc pas de traduction de port. Le client se connecte directement au port 80 du Pod, où rien n'écoute.

| ClusterIP                                 | Headless                                                  |
|-------------------------------------------|-----------------------------------------------------------|
| une IP virtuelle, répartition par kube-proxy | pas d'IP, aucune règle kube-proxy                     |
| le DNS renvoie la ClusterIP               | le DNS renvoie les IP des Pods prêts                      |
| `port` traduit vers `targetPort`          | le client utilise directement le port du Pod              |
| applications sans état                    | StatefulSets, clients qui répartissent eux-mêmes, gRPC    |

### 8.4 Service sans selector

Scénario : le référentiel clients tourne encore sur une VM, hors du cluster. Les applications doivent l'appeler par un nom de Service, pour que sa migration dans le cluster ne change aucune configuration.

Dans ce lab, la VM est simulée par le port de santé de kube-proxy sur `k8s-master-01` : une vraie adresse hors du réseau des Pods, qui répond en HTTP.

```bash
cat > referentiel.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: referentiel
  namespace: services-prod
spec:
  ports:
    - name: http
      port: 80
      targetPort: 10256
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: referentiel-vm
  namespace: services-prod
  labels:
    kubernetes.io/service-name: referentiel
    endpointslice.kubernetes.io/managed-by: equipe-plateforme
addressType: IPv4
ports:
  - name: http
    port: 10256
    protocol: TCP
endpoints:
  - addresses:
      - "10.10.10.11"
EOF
kubectl apply -f referentiel.yaml
# Attendu :
# service/referentiel created
# endpointslice.discovery.k8s.io/referentiel-vm created

kubectl get svc referentiel -o wide
# Attendu : SELECTOR <none>

sleep 3
kubectl exec client -- wget -qO- -T 3 http://referentiel/healthz; echo
# Attendu : une ligne JSON qui commence par {"lastUpdated":
```

Le label `kubernetes.io/service-name` rattache l'EndpointSlice au Service. Sans selector, le contrôleur ne touche pas à cette EndpointSlice : l'équipe qui l'a écrite la tient à jour. Le label `managed-by` le dit à ceux qui la liront. Le jour de la migration, on ajoute un selector au Service et on supprime l'EndpointSlice : les clients ne voient rien.

### 8.5 Service ExternalName

Scénario : un alias DNS vers un nom qui existe déjà, interne ou externe.

```bash
kubectl create service externalname annuaire --external-name=kubernetes.default.svc.cluster.local
# Attendu : service/annuaire created

kubectl get svc annuaire
# Attendu : TYPE ExternalName, CLUSTER-IP <none>, EXTERNAL-IP kubernetes.default.svc.cluster.local

kubectl exec client -- nslookup annuaire.services-prod.svc.cluster.local
# Attendu :
# annuaire.services-prod.svc.cluster.local	canonical name = kubernetes.default.svc.cluster.local
# Name:	kubernetes.default.svc.cluster.local
# Address: 10.96.0.1
```

`ExternalName` ne crée qu'un enregistrement CNAME : pas d'IP, pas de port, pas de règle kube-proxy. Deux limites en production : le port n'est pas traduit, et un certificat HTTPS ne connaît pas le nom `annuaire`. Le client doit appeler le bon port et vérifier le certificat du nom réel.

| Variante          | Champ clé               | Le DNS renvoie          | kube-proxy | Cas d'usage                              |
|-------------------|-------------------------|-------------------------|------------|------------------------------------------|
| ClusterIP         | `type: ClusterIP`       | la ClusterIP            | oui        | microservices internes                   |
| ClusterIP fixe    | `clusterIP: 10.96.0.x`  | l'IP choisie            | oui        | IP connue d'avance                       |
| Headless          | `clusterIP: None`       | les IP des Pods         | non        | StatefulSets, répartition côté client    |
| Sans selector     | pas de `selector`       | la ClusterIP            | oui        | serveur externe, migration               |
| ExternalName      | `type: ExternalName`    | un CNAME                | non        | alias vers un nom DNS                    |

## Partie 9. Diagnostic

### 9.1 Trois pannes, un seul symptôme

Trois équipes ont livré trois Services. Aucun ne répond.

```bash
# soldes
kubectl create service clusterip soldes --tcp=80:8080
kubectl patch svc soldes -p '{"spec":{"selector":{"app":"comtpes"}}}'

# virements
kubectl expose deployment comptes --name=virements --port=80 --target-port=80

# releves
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: releves
  namespace: services-prod
spec:
  selector:
    app: comptes
  ports:
    - port: 80
      targetPort: web
EOF
sleep 3

for s in soldes virements releves; do kubectl exec client -- wget -qO- -T 3 http://$s; done
# Attendu, 3 fois : wget: can't connect to remote host (10.x.y.z): Connection refused
```

Le message ne distingue rien. Les EndpointSlices, si :

```bash
kubectl get endpointslices | grep -E 'NAME|soldes|virements|releves'
# Attendu :
# NAME              ADDRESSTYPE   PORTS     ENDPOINTS                            AGE
# releves-xxxxx     IPv4          <unset>   10.244.x.y,10.244.x.y,10.244.x.y     ...
# soldes-xxxxx      IPv4          <unset>   <unset>                              ...
# virements-xxxxx   IPv4          80        10.244.x.y,10.244.x.y,10.244.x.y     ...

kubectl get svc soldes -o jsonpath='{.spec.selector}{"\n"}'
# Attendu : {"app":"comtpes"}

kubectl get pods -l app=comtpes
# Attendu : No resources found in services-prod namespace.

kubectl get pods -l app=comptes -o jsonpath='{.items[0].spec.containers[0].ports}{"\n"}'
# Attendu : [{"containerPort":8080,"name":"http","protocol":"TCP"}]
```

| Service     | EndpointSlice                   | Cause                                              |
|-------------|---------------------------------|----------------------------------------------------|
| `soldes`    | aucune adresse                  | selector `app=comtpes`, aucun Pod ne correspond    |
| `virements` | adresses, port 80               | le conteneur écoute sur 8080                       |
| `releves`   | adresses, port `<unset>`        | le port nommé `web` n'existe pas dans le Pod       |

Corrigez :

```bash
kubectl patch svc soldes -p '{"spec":{"selector":{"app":"comptes"}}}'
kubectl patch svc virements --type=json -p '[{"op":"replace","path":"/spec/ports/0/targetPort","value":8080}]'
kubectl patch svc releves --type=json -p '[{"op":"replace","path":"/spec/ports/0/targetPort","value":"http"}]'
sleep 3

for s in soldes virements releves; do kubectl exec client -- wget -qO- -T 3 http://$s; done
# Attendu : 3 lignes comptes comptes-...
```

En production, ces Services sont dans Git : corrigez le manifeste et réappliquez, sinon le prochain déploiement remettra la panne.

### 9.2 L'application écoute sur 127.0.0.1

Scénario : l'équipe historique livre son service. Selector juste, endpoints présents, Pod `Running` et `Ready`. Et pourtant :

```bash
kubectl run historique --image=hashicorp/http-echo:1.0.0 --labels=app=historique -- -listen=127.0.0.1:8080 -text=historique
kubectl wait --for=condition=Ready pod/historique --timeout=60s
kubectl expose pod historique --port=80 --target-port=8080
sleep 3

kubectl get endpointslices -l kubernetes.io/service-name=historique
# Attendu : PORTS 8080, ENDPOINTS l'IP du Pod historique

kubectl exec client -- wget -qO- -T 3 http://historique
# Attendu : wget: can't connect to remote host (10.x.y.z): Connection refused

kubectl exec client -- wget -qO- -T 3 http://$(kubectl get pod historique -o jsonpath='{.status.podIP}'):8080
# Attendu : wget: can't connect to remote host (10.244.x.y): Connection refused
```

Le Pod lui-même refuse sur son IP. L'image `http-echo` ne contient ni shell ni `netstat` : un conteneur éphémère apporte les outils, dans le même réseau que le Pod.

```bash
kubectl debug pod/historique --image=busybox:1.36 --container=diag -- netstat -tln
sleep 8
kubectl logs historique -c diag
# Attendu :
# Active Internet connections (only servers)
# Proto Recv-Q Send-Q Local Address           Foreign Address         State
# tcp        0      0 127.0.0.1:8080          0.0.0.0:*               LISTEN
```

L'application écoute sur `127.0.0.1`, joignable seulement depuis le Pod lui-même. Il faut `0.0.0.0:8080` ou `:::8080` : c'est une option de démarrage ou une variable de l'application, pas un réglage Kubernetes. Cas réel : une application Spring Boot avec `server.address=localhost`, parfaite sur le poste du développeur.

Une readiness probe HTTP sur le port aurait bloqué le Pod en `0/1` : sans endpoint prêt, le Service n'aurait jamais envoyé de trafic, et le problème aurait été visible avant la mise en service.

### 9.3 La méthode

| # | Vérification                                   | Commande                                                         | Si KO                                       |
|---|------------------------------------------------|------------------------------------------------------------------|---------------------------------------------|
| 1 | Le nom se résout                               | `kubectl exec client -- nslookup <svc>.<ns>.svc.cluster.local`   | nom, namespace, CoreDNS                     |
| 2 | Le Service a des endpoints prêts               | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | selector, labels, readiness                 |
| 3 | Le port de l'EndpointSlice est renseigné et juste | colonne `PORTS`                                               | `targetPort` faux ou nom inconnu            |
| 4 | Le Pod répond sur `IP:targetPort`              | `kubectl exec client -- wget -qO- http://<podIP>:<port>`         | application arrêtée ou sur 127.0.0.1        |
| 5 | Les règles existent sur le nœud du client      | `sudo iptables-save -t nat \| grep <ns>/<svc>`                   | kube-proxy de ce nœud                       |

| Message du client                | Ce qu'il veut dire        | Où chercher                                                     |
|----------------------------------|---------------------------|-----------------------------------------------------------------|
| `Connection refused`             | paquet rejeté tout de suite | aucun endpoint prêt, mauvais `targetPort`, application sur 127.0.0.1 |
| `download timed out`             | aucune réponse            | port non déclaré sur le Service, NetworkPolicy, réseau entre nœuds |
| `bad address`                    | le nom n'existe pas       | faute de frappe, autre namespace, CoreDNS                       |
| réponse d'une autre application  | selector trop large       | labels partagés entre deux applications                         |
| erreurs pendant un déploiement   | arrêt des Pods trop rapide | readiness probe, `preStop`                                     |

Ces pannes ne se rejouent pas sur un cluster partagé, retenez le test qui les tranche :

| Panne                                  | Le test qui tranche                                                    |
|----------------------------------------|------------------------------------------------------------------------|
| CoreDNS en panne                       | par le nom KO, par la ClusterIP OK : le Service va bien. `kubectl -n kube-system get pods -l k8s-app=kube-dns` |
| kube-proxy arrêté sur un nœud          | KO depuis un nœud, OK depuis l'autre : logs du kube-proxy de ce nœud   |
| Plage des Services épuisée             | création refusée, `failed to allocate IP`. Ajouter un `ServiceCIDR`    |
| Selector trop large                    | `kubectl get pods -l <selector> --show-labels` montre des Pods d'une autre équipe |

## Vérification finale

```bash
kubectl get svc -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,CLUSTER-IP:.spec.clusterIP --sort-by=.metadata.name
# Attendu :
# NAME               TYPE           CLUSTER-IP
# annuaire           ExternalName   <none>
# comptes            ClusterIP      10.x.y.z
# comptes-fixe       ClusterIP      10.96.0.200
# comptes-headless   ClusterIP      None
# comptes-session    ClusterIP      10.x.y.z
# historique         ClusterIP      10.x.y.z
# referentiel        ClusterIP      10.x.y.z
# releves            ClusterIP      10.x.y.z
# soldes             ClusterIP      10.x.y.z
# virements          ClusterIP      10.x.y.z

kubectl get endpointslices -l kubernetes.io/service-name=comptes -o jsonpath='{range .items[*].endpoints[*]}{.conditions.ready}{"\n"}{end}' | sort | uniq -c
# Attendu : 3 true

kubectl get deploy comptes -o jsonpath='{.spec.template.spec.containers[0].lifecycle.preStop.sleep.seconds}{"\n"}'
# Attendu : 5

for s in comptes soldes virements releves comptes-fixe; do kubectl exec client -- wget -qO- -T 3 http://$s >/dev/null && echo "$s OK"; done
# Attendu : 5 lignes OK
```

## Nettoyage

```bash
kubectl delete namespace services-prod portail-prod
# Attendu :
# namespace "services-prod" deleted
# namespace "portail-prod" deleted

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/services-prod

kubectl get ns services-prod portail-prod
# Attendu :
# Error from server (NotFound): namespaces "services-prod" not found
# Error from server (NotFound): namespaces "portail-prod" not found
```
