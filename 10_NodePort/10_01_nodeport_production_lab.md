# Lab 10_01 Services NodePort en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. Ce que le cluster ouvre vers l'extérieur](#partie-1-ce-que-le-cluster-ouvre-vers-lextérieur)
- [Partie 2. L'API cartes et sa ClusterIP](#partie-2-lapi-cartes-et-sa-clusterip)
- [Partie 3. Premier NodePort, la commande d'examen](#partie-3-premier-nodeport-la-commande-dexamen)
  - [3.1 kubectl expose](#31-kubectl-expose)
  - [3.2 Les cinq nœuds répondent](#32-les-cinq-nœuds-répondent)
  - [3.3 Personne n'écoute sur le nodePort](#33-personne-nécoute-sur-le-nodeport)
  - [3.4 create service nodeport et son selector](#34-create-service-nodeport-et-son-selector)
- [Partie 4. Le NodePort fixe de production](#partie-4-le-nodeport-fixe-de-production)
  - [4.1 Choisir le port](#41-choisir-le-port)
  - [4.2 Le manifeste, TCP et UDP](#42-le-manifeste-tcp-et-udp)
  - [4.3 Les erreurs d'allocation](#43-les-erreurs-dallocation)
  - [4.4 Un seul numéro en TCP et en UDP](#44-un-seul-numéro-en-tcp-et-en-udp)
  - [4.5 Changer de type sans perdre la ClusterIP](#45-changer-de-type-sans-perdre-la-clusterip)
- [Partie 5. Sous le capot](#partie-5-sous-le-capot)
  - [5.1 Le chemin dans iptables](#51-le-chemin-dans-iptables)
  - [5.2 L'adresse client vue par le Pod](#52-ladresse-client-vue-par-le-pod)
- [Partie 6. Garder l'IP du client](#partie-6-garder-lip-du-client)
  - [6.1 Passer en Local](#61-passer-en-local)
  - [6.2 Le test depuis le nœud ment](#62-le-test-depuis-le-nœud-ment)
  - [6.3 Les règles du mode Local](#63-les-règles-du-mode-local)
  - [6.4 Cluster ou Local](#64-cluster-ou-local)
- [Partie 7. Un équilibreur devant les nœuds](#partie-7-un-équilibreur-devant-les-nœuds)
  - [7.1 Déployer HAProxy](#71-déployer-haproxy)
  - [7.2 Le nœud sans Pod sort du pool](#72-le-nœud-sans-pod-sort-du-pool)
  - [7.3 Retour à deux réplicas](#73-retour-à-deux-réplicas)
  - [7.4 Livrer une version en mode Local](#74-livrer-une-version-en-mode-local)
- [Partie 8. Les réglages du cluster](#partie-8-les-réglages-du-cluster)
  - [8.1 nodePortAddresses](#81-nodeportaddresses)
  - [8.2 La plage des nodePorts](#82-la-plage-des-nodeports)
  - [8.3 NodePort, hostPort, hostNetwork, port-forward](#83-nodeport-hostport-hostnetwork-port-forward)
  - [8.4 Le lien avec LoadBalancer](#84-le-lien-avec-loadbalancer)
- [Partie 9. Diagnostic](#partie-9-diagnostic)
  - [9.1 Trois pannes, un seul symptôme](#91-trois-pannes-un-seul-symptôme)
  - [9.2 Code 7 ou code 28](#92-code-7-ou-code-28)
  - [9.3 Un seul nœud ne répond pas](#93-un-seul-nœud-ne-répond-pas)
  - [9.4 La méthode](#94-la-méthode)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- expliquer pourquoi une ClusterIP ne sort pas du cluster et ce qu'un NodePort ajoute ;
- créer un NodePort en commande d'examen et en manifeste, port automatique ou fixe ;
- choisir un nodePort fixe sans conflit et lire les erreurs d'allocation ;
- exposer un même Service en TCP et en UDP ;
- suivre un paquet dans iptables, de `KUBE-NODEPORTS` jusqu'au Pod ;
- choisir entre `externalTrafficPolicy: Cluster` et `Local`, en connaissant le prix de chacun ;
- placer un équilibreur avec contrôle de santé devant les nœuds ;
- diagnostiquer un NodePort qui répond code 7 ou code 28.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                              |
| Kubernetes            | v1.37.4, runtime CRI-O                                                  |
| Nœuds                 | `k8s-master-01` à `03` en `10.10.10.11` à `13`, `k8s-worker-01` et `02` en `10.10.10.21` et `22` |
| CNI                   | Calico, Pods dans `10.244.0.0/16`                                       |
| kube-proxy            | mode `iptables`, `nodePortAddresses` non défini                         |
| Plage des nodePorts   | `30000-32767`, valeur par défaut                                        |
| Accès aux autres nœuds | `ssh k8s-worker-01`, `ssh k8s-master-02` depuis le master, `sudo` sans mot de passe |
| Namespace du lab      | `nodeport-prod`                                                         |
| Répertoire de travail | `~/nodeport-prod`                                                       |
| Ports réservés        | nodePorts `30060` à `30063` et `30070`, port `8089` sur `k8s-master-01` |
| Images                | `registry.k8s.io/e2e-test-images/agnhost:2.53`, `haproxy:3.0`           |
| Durée                 | 110 minutes environ                                                     |

Un nodePort est unique dans tout le cluster, tous namespaces confondus, et le port `8089` est pris sur la machine elle-même. Deux participants sur le même cluster entrent en conflit : un seul à la fois, ou des numéros décalés convenus avec le formateur.

Scénario : la banque héberge son cluster dans son propre datacenter, sans LoadBalancer de cloud. L'API `cartes` (opposition et plafonds des cartes bancaires) doit être appelée par l'application du centre d'appels, qui tourne sur les postes des conseillers, hors du cluster. L'équipe réseau exploite un HAProxy devant les serveurs. Elle ne vise que des ports fixes, inscrits dans son registre. L'équipe anti-fraude exige l'IP réelle de chaque appelant dans les journaux. Les terminaux de paiement de recette envoient en plus un signal de vie en UDP.

L'application est `agnhost netexec`, un serveur de test du projet Kubernetes :

| Appel                         | Réponse                                             |
|-------------------------------|-----------------------------------------------------|
| `GET /hostname`               | nom du Pod qui a répondu                            |
| `GET /clientip`               | `IP:port` source vu par le Pod                      |
| `GET /header?key=<nom>`       | valeur de l'en-tête HTTP demandé                    |
| `GET /healthz`                | `200`, utilisé par la sonde                         |
| UDP 8081, message `hostname`  | nom du Pod                                          |

Le premier téléchargement de l'image prend jusqu'à trois minutes par worker.

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace nodeport-prod
# Attendu : namespace/nodeport-prod created

kubectl config set-context --current --namespace=nodeport-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : nodeport-prod

mkdir -p ~/nodeport-prod && cd ~/nodeport-prod
```

## Partie 1. Ce que le cluster ouvre vers l'extérieur

Avant d'exposer quoi que ce soit, relevez les adresses que le réseau de l'entreprise sait joindre et les réglages qui décident du comportement des NodePorts.

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,IP:.status.addresses[?(@.type=="InternalIP")].address'
# Attendu :
# NAME            IP
# k8s-master-01   10.10.10.11
# k8s-master-02   10.10.10.12
# k8s-master-03   10.10.10.13
# k8s-worker-01   10.10.10.21
# k8s-worker-02   10.10.10.22

kubectl -n kube-system get cm kube-proxy -o jsonpath='{.data.config\.conf}' | grep -E '^mode|^nodePortAddresses'
# Attendu :
# mode: iptables
# nodePortAddresses: null

kubectl -n kube-system get pods -l component=kube-apiserver -o yaml | grep -- '--service-node-port-range' || echo "plage par défaut : 30000-32767"
# Attendu : plage par défaut : 30000-32767
```

La plage est commune à tout le cluster. Listez les nodePorts déjà pris. La fonction sert pendant tout le lab, gardez le même terminal :

```bash
nodeports() {
  kubectl get svc -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,TYPE:.spec.type,NODEPORTS:.spec.ports[*].nodePort' | awk 'NR==1 || $4 != "<none>"'
}
nodeports
# Attendu, sur le cluster de formation :
# NAMESPACE   NAME       TYPE       NODEPORTS
# headlamp    headlamp   NodePort   32148
```

| Réglage                       | Valeur ici          | Conséquence                                                         |
|-------------------------------|---------------------|---------------------------------------------------------------------|
| mode de kube-proxy            | `iptables`          | un NodePort est une règle dans la table `nat`, aucun processus n'écoute |
| `nodePortAddresses`           | `null`              | toutes les IP de chaque nœud répondent, `127.0.0.1` compris          |
| `--service-node-port-range`   | absent              | plage `30000-32767`, 2 768 ports pour tout le cluster                |
| NodePorts existants           | Headlamp sur `32148` | ce numéro est pris pour tous les namespaces                         |

Un Service LoadBalancer consomme aussi un nodePort. La fonction liste tous les types, pas seulement `NodePort`.

## Partie 2. L'API cartes et sa ClusterIP

Le Deployment place un Pod par worker. Le mode `Local` et l'équilibreur des parties 6 et 7 en dépendent.

```bash
cat > cartes-deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cartes
  namespace: nodeport-prod
  labels:
    app: cartes
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cartes
  template:
    metadata:
      labels:
        app: cartes
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app: cartes
      containers:
        - name: api
          image: registry.k8s.io/e2e-test-images/agnhost:2.53
          args: ["netexec", "--http-port=8080", "--udp-port=8081"]
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
            - name: udp
              containerPort: 8081
              protocol: UDP
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 3
          resources:
            requests:
              cpu: 10m
              memory: 32Mi
            limits:
              cpu: 200m
              memory: 64Mi
EOF
kubectl apply -f cartes-deploy.yaml
kubectl rollout status deployment/cartes --timeout=300s
# Attendu : deployment "cartes" successfully rolled out

kubectl get pods -l app=cartes -o wide
# Attendu : 2 Pods Running, un sur k8s-worker-01, un sur k8s-worker-02
```

`nodeTaintsPolicy: Honor` retire du calcul les masters, porteurs du taint `NoSchedule`. Sans cette ligne, les trois masters comptent comme des domaines vides et la contrainte peut bloquer un scale.

Une ClusterIP pour commencer :

```bash
kubectl expose deployment cartes --name=cartes-interne --port=80 --target-port=http
# Attendu : service/cartes-interne exposed

CIP=$(kubectl get svc cartes-interne -o jsonpath='{.spec.clusterIP}')
echo $CIP
sleep 2
curl -s -m 3 http://$CIP/hostname; echo
# Attendu : cartes-...
```

Depuis un nœud, la ClusterIP répond, car kube-proxy a écrit ses règles sur ce nœud. Le poste d'un conseiller n'a pas ces règles, et le réseau de l'entreprise ne connaît pas `10.96.0.0/12`. Test facultatif, si votre machine joint le réseau `10.10.10.0/24` :

```bash
# Sur votre poste, pas sur le master. Remplacez l'IP par la ClusterIP affichée plus haut.
CIP=10.104.172.165
curl -s -m 3 http://$CIP/hostname || echo "ClusterIP injoignable (code $?)"
# Attendu : ClusterIP injoignable (code 28), ou code 7 selon le réseau du poste
```

Pour sortir du cluster, il faut une adresse du réseau des nœuds. C'est ce que fait un NodePort.

## Partie 3. Premier NodePort, la commande d'examen

### 3.1 kubectl expose

```bash
kubectl expose deployment cartes --name=cartes-np --type=NodePort --port=80 --target-port=http
# Attendu : service/cartes-np exposed

kubectl get svc cartes-np -o wide
# Attendu :
# NAME        TYPE       CLUSTER-IP   EXTERNAL-IP   PORT(S)        AGE   SELECTOR
# cartes-np   NodePort   10.x.y.z     <none>        80:3xxxx/TCP   1s    app=cartes

kubectl describe svc cartes-np | grep -E '^(Type|IP|Port|TargetPort|NodePort|Endpoints|External Traffic Policy):'
# Attendu :
# Type:                     NodePort
# IP:                       10.x.y.z
# Port:                     <unset>  80/TCP
# TargetPort:               http/TCP
# NodePort:                 <unset>  3xxxx/TCP
# Endpoints:                10.244.x.y:8080,10.244.x.y:8080
# External Traffic Policy:  Cluster
```

La colonne `PORT(S)` se lit `port:nodePort`. Quatre numéros, quatre endroits :

| Champ           | Où              | Valeur ici   | Rôle                                                          |
|-----------------|-----------------|--------------|---------------------------------------------------------------|
| `nodePort`      | chaque nœud     | `3xxxx`      | port ouvert sur toutes les IP de tous les nœuds               |
| `port`          | ClusterIP       | `80`         | port utilisé par les clients internes, inchangé               |
| `targetPort`    | Service → Pod   | `http`       | port visé dans le Pod, ici par son nom                        |
| `containerPort` | Pod             | `8080`       | port où le processus écoute                                   |

Un NodePort garde sa ClusterIP. Les Pods du cluster continuent d'appeler `cartes-np` sur le port 80.

Le nodePort a été tiré au-dessus de `30085`. Depuis v1.29, l'API server prend les ports automatiques dans la bande haute, `30086-32767`. Il ne puise dans la bande basse, `30000-30085`, qu'une fois la haute épuisée : elle reste pour les ports fixes.

### 3.2 Les cinq nœuds répondent

Les masters n'ont aucun Pod `cartes`. Avant de lancer la boucle, décidez s'ils vont répondre.

```bash
NP=$(kubectl get svc cartes-np -o jsonpath='{.spec.ports[0].nodePort}')
echo $NP
sleep 3
for ip in 10.10.10.11 10.10.10.12 10.10.10.13 10.10.10.21 10.10.10.22; do
  echo -n "$ip:$NP -> "; curl -s -m 3 http://$ip:$NP/hostname; echo
done
# Attendu : 5 lignes, chacune avec un nom de Pod cartes-..., masters compris

curl -s -m 3 http://localhost:$NP/hostname; echo
# Attendu : cartes-...
```

kube-proxy tourne sur les cinq nœuds et écrit les mêmes règles partout. Le nœud appelé ne dit rien du Pod qui répond : chaque nœud connaît la liste complète des Pods. `localhost` répond aussi en mode iptables. En mode nftables ou ipvs, il ne répond pas : testez toujours sur l'IP du nœud.

### 3.3 Personne n'écoute sur le nodePort

```bash
sudo ss -ltnp | grep ":$NP " || echo "aucun socket en écoute sur $NP"
# Attendu : aucun socket en écoute sur 3xxxx
```

Le paquet est réécrit dans la table `nat` avant d'atteindre une socket : `ss`, `netstat` et `lsof` ne voient rien. Pour savoir si un nodePort est pris, interrogez l'API server, qui tient le registre :

```bash
nodeports
# Attendu :
# NAMESPACE       NAME        TYPE       NODEPORTS
# headlamp        headlamp    NodePort   32148
# nodeport-prod   cartes-np   NodePort   3xxxx
```

### 3.4 create service nodeport et son selector

`kubectl expose` ne sait pas fixer le nodePort. À l'examen, un port imposé se crée avec `kubectl create service nodeport` :

```bash
kubectl create service nodeport cartes-fixe --tcp=80:8080 --node-port=30060 --dry-run=client -o yaml | grep -A1 'selector:'
# Attendu :
#   selector:
#     app: cartes-fixe
```

Le selector est déduit du nom du Service. Aucun Pod ne porte `app=cartes-fixe` : créé tel quel, ce Service n'aurait aucun endpoint. Après un `create service`, corrigez toujours le selector, par `kubectl patch` ou en éditant la sortie `--dry-run=client -o yaml` avant de l'appliquer.

## Partie 4. Le NodePort fixe de production

### 4.1 Choisir le port

L'équipe réseau configure son HAProxy une fois, sur un numéro fixe. Un port automatique change à chaque suppression du Service : il casse l'équilibreur et la règle du pare-feu.

Règles de choix :

- prendre le port dans la bande basse `30000-30085`, que l'API server n'attribue jamais en premier ;
- l'inscrire dans le registre de l'équipe réseau, avec l'équipe propriétaire ;
- vérifier dans l'API qu'il est libre, sur tout le cluster.

```bash
nodeports | grep -wE '3006[0-3]' || echo "30060 à 30063 libres"
# Attendu : 30060 à 30063 libres
```

Le registre attribue `30060` au HTTP de `cartes` et `30061` au signal de vie UDP.

### 4.2 Le manifeste, TCP et UDP

```bash
cat > cartes-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: cartes
  namespace: nodeport-prod
  labels:
    app: cartes
  annotations:
    reseau.banque.example/registre: "RES-2041 cartes 30060-30061"
spec:
  type: NodePort
  selector:
    app: cartes
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: http
      nodePort: 30060
    - name: tpe
      protocol: UDP
      port: 81
      targetPort: udp
      nodePort: 30061
EOF
kubectl apply -f cartes-svc.yaml
# Attendu : service/cartes created

kubectl get svc cartes
# Attendu :
# NAME     TYPE       CLUSTER-IP   EXTERNAL-IP   PORT(S)                     AGE
# cartes   NodePort   10.x.y.z     <none>        80:30060/TCP,81:30061/UDP   1s
```

Avec deux ports, le champ `name` devient obligatoire pour chacun. L'annotation relie le Service à la demande d'ouverture : celui qui trouve le port dans l'API sait à qui il appartient.

```bash
sleep 3
curl -s http://10.10.10.21:30060/hostname; echo
curl -s http://10.10.10.22:30060/hostname; echo
echo hostname | nc -u -w2 10.10.10.22 30061; echo
# Attendu : trois noms de Pod cartes-...
```

### 4.3 Les erreurs d'allocation

Trois erreurs que l'API server refuse avant toute création :

```bash
sed 's/name: cartes$/name: cartes-dup/' cartes-svc.yaml | kubectl apply -f -
# Attendu : The Service "cartes-dup" is invalid: spec.ports[0].nodePort: Invalid value: 30060: provided port is already allocated

sed -e 's/name: cartes$/name: cartes-hors/' -e 's/30060/8080/' cartes-svc.yaml | kubectl apply -f -
# Attendu : The Service "cartes-hors" is invalid: spec.ports[0].nodePort: Invalid value: 8080: provided port is not in the valid range. The range of valid ports is 30000-32767

sed -e 's/name: cartes$/name: cartes-hors/' -e 's/30060/32768/' cartes-svc.yaml | kubectl apply -f -
# Attendu : The Service "cartes-hors" is invalid: spec.ports[0].nodePort: Invalid value: 32768: provided port is not in the valid range. The range of valid ports is 30000-32767
```

La quatrième est la plus fréquente en production : le port est pris par une autre équipe, dans un namespace que vous ne regardez pas.

```bash
sed -e 's/name: cartes$/name: cartes-conflit/' -e 's/30060/32148/' cartes-svc.yaml | kubectl apply -f -
# Attendu : The Service "cartes-conflit" is invalid: spec.ports[0].nodePort: Invalid value: 32148: provided port is already allocated

kubectl get svc -A | grep ':32148/'
# Attendu : headlamp   headlamp   NodePort   ...   80:32148/TCP   ...
```

`already allocated` alors que `kubectl get svc` ne montre rien dans votre namespace : cherchez avec `-A`.

### 4.4 Un seul numéro en TCP et en UDP

La génération suivante de terminaux de paiement parle TCP et UDP sur le même numéro. L'équipe réseau veut ouvrir un seul port : `30062`.

```bash
cat > tpe-svc.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: tpe
  namespace: nodeport-prod
spec:
  type: NodePort
  selector:
    app: cartes
  ports:
    - name: tpe-tcp
      protocol: TCP
      port: 9000
      targetPort: http
      nodePort: 30062
    - name: tpe-udp
      protocol: UDP
      port: 9001
      targetPort: udp
      nodePort: 30062
EOF
kubectl apply -f tpe-svc.yaml
# Attendu : The Service "tpe" is invalid: spec.ports[1].nodePort: Invalid value: 30062: provided port is already allocated
```

L'API server attribue un nodePort par numéro de `port` du Service. Deux entrées qui partagent le même `port`, l'une en TCP, l'autre en UDP, partagent aussi le nodePort : c'est le cas du DNS sur 53. Deux numéros de `port` différents demandent deux nodePorts.

```bash
sed -i 's/port: 9001/port: 9000/' tpe-svc.yaml
kubectl apply -f tpe-svc.yaml
# Attendu : service/tpe created

kubectl get svc tpe
# Attendu : PORT(S) 9000:30062/TCP,9000:30062/UDP

sleep 3
curl -s http://10.10.10.21:30062/hostname; echo
echo hostname | nc -u -w2 10.10.10.21 30062; echo
# Attendu : deux noms de Pod cartes-...
```

### 4.5 Changer de type sans perdre la ClusterIP

Le back-office veut aussi joindre `cartes-interne` depuis l'extérieur, sur le port `30063` du registre. Une seule commande change le type et fixe le port :

```bash
CIP_AVANT=$(kubectl get svc cartes-interne -o jsonpath='{.spec.clusterIP}')
kubectl patch svc cartes-interne -p '{"spec":{"type":"NodePort","ports":[{"port":80,"nodePort":30063}]}}'
# Attendu : service/cartes-interne patched

kubectl get svc cartes-interne
# Attendu : TYPE NodePort, PORT(S) 80:30063/TCP, la même CLUSTER-IP qu'avant
echo "avant : $CIP_AVANT"
```

Le patch fusionne la liste `ports` sur la clé `port` : seule l'entrée 80 reçoit le nodePort. Le back-office change d'avis, retour en ClusterIP :

```bash
kubectl patch svc cartes-interne -p '{"spec":{"type":"ClusterIP"}}'
kubectl get svc cartes-interne -o jsonpath='{.spec.type} {.spec.clusterIP} nodePort={.spec.ports[0].nodePort}{"\n"}'
# Attendu : ClusterIP 10.x.y.z nodePort=     (la même IP, le nodePort est libéré)

nodeports | grep -w 30063 || echo "30063 libéré"
# Attendu : 30063 libéré
```

Changer de type ne touche pas la ClusterIP : les clients internes ne voient rien. Les Services automatiques ne servent plus :

```bash
kubectl delete svc cartes-np cartes-interne
```

## Partie 5. Sous le capot

### 5.1 Le chemin dans iptables

Le paquet d'un conseiller arrive sur `10.10.10.21:30060`. Suivez-le sur `k8s-worker-01` :

```bash
ssh k8s-worker-01 "sudo iptables-save -t nat" > nat-worker-01.txt

grep -- '-A KUBE-SERVICES.*KUBE-NODEPORTS' nat-worker-01.txt
# Attendu : -A KUBE-SERVICES -m comment --comment "kubernetes service nodeports; NOTE: this must be the last rule in this chain" -m addrtype --dst-type LOCAL -j KUBE-NODEPORTS

grep -- '-A KUBE-NODEPORTS.*nodeport-prod/cartes:http' nat-worker-01.txt
# Attendu, deux lignes vers la même chaîne KUBE-EXT- :
# -A KUBE-NODEPORTS -d 127.0.0.0/8 -p tcp -m comment --comment "nodeport-prod/cartes:http" -m tcp --dport 30060 -m nfacct --nfacct-name  localhost_nps_accepted_pkts -j KUBE-EXT-XXXX
# -A KUBE-NODEPORTS -p tcp -m comment --comment "nodeport-prod/cartes:http" -m tcp --dport 30060 -j KUBE-EXT-XXXX

EXT=$(grep -- '-A KUBE-NODEPORTS -p tcp.*nodeport-prod/cartes:http' nat-worker-01.txt | grep -o 'KUBE-EXT-[A-Z0-9]*')
SVC=${EXT/EXT/SVC}
echo "$EXT $SVC"

grep -- "-A $EXT " nat-worker-01.txt
# Attendu :
# -A KUBE-EXT-XXXX -m comment --comment "masquerade traffic for nodeport-prod/cartes:http external destinations" -j KUBE-MARK-MASQ
# -A KUBE-EXT-XXXX -j KUBE-SVC-XXXX

grep -- "-A $SVC " nat-worker-01.txt
# Attendu : une règle KUBE-MARK-MASQ pour la ClusterIP, puis une règle par Pod :
# ... -> 10.244.x.y:8080" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-...
# ... -> 10.244.x.y:8080" -j KUBE-SEP-...

grep -- '-A KUBE-POSTROUTING' nat-worker-01.txt
# Attendu, en dernière ligne : -A KUBE-POSTROUTING -m comment --comment "kubernetes service traffic requiring SNAT" -j MASQUERADE --random-fully
```

| Étape | Chaîne               | Ce qui se passe                                                            |
|-------|----------------------|----------------------------------------------------------------------------|
| 1     | `KUBE-SERVICES`      | dernière règle : toute destination locale au nœud passe à `KUBE-NODEPORTS` |
| 2     | `KUBE-NODEPORTS`     | le port 30060 désigne `nodeport-prod/cartes:http`                          |
| 3     | `KUBE-EXT-...`       | le paquet est marqué pour le SNAT, puis envoyé au Service                  |
| 4     | `KUBE-SVC-...`       | tirage aléatoire d'un Pod, comme pour la ClusterIP                         |
| 5     | `KUBE-SEP-...`       | DNAT vers `10.244.x.y:8080`                                                |
| 6     | `KUBE-POSTROUTING`   | le paquet marqué repart avec l'adresse du nœud comme source                |

Les étapes 4 et 5 sont les chaînes de la ClusterIP. Un NodePort ajoute seulement une entrée et un SNAT.

### 5.2 L'adresse client vue par le Pod

`k8s-master-01` joue le poste du conseiller et appelle les autres nœuds :

```bash
for ip in 10.10.10.12 10.10.10.21 10.10.10.22; do
  echo -n "via $ip -> client vu par le Pod : "; curl -s http://$ip:30060/clientip; echo
done
# Attendu : jamais 10.10.10.11. Une adresse du nœud d'entrée : son IP 10.10.10.x, ou l'IP de son tunnel Calico 10.244.x.y

for n in k8s-master-02 k8s-worker-01 k8s-worker-02; do echo -n "$n : "; ssh $n "ip -4 -br addr show tunl0"; done
# Attendu, sur le cluster de formation :
# k8s-master-02 : tunl0@NONE  UNKNOWN  10.244.95.0/32
# k8s-worker-01 : tunl0@NONE  UNKNOWN  10.244.36.192/32
# k8s-worker-02 : tunl0@NONE  UNKNOWN  10.244.118.64/32
```

Le nœud d'entrée remplace l'IP du client par l'une des siennes. Sans ce SNAT, le Pod répondrait directement au client avec sa propre adresse, et le client rejetterait une réponse qui ne vient pas de `10.10.10.21:30060`. Le prix : le Pod ne voit jamais le vrai client.

Qui en souffre : les journaux d'accès, l'anti-fraude, une NetworkPolicy qui filtre sur `ipBlock`, toute limite de débit par IP.

## Partie 6. Garder l'IP du client

L'équipe anti-fraude ouvre un incident : toutes les requêtes du centre d'appels viennent de `10.10.10.x` ou de `10.244.x.y`, impossible de rattacher une opposition à un poste.

### 6.1 Passer en Local

Un seul Pod rend l'effet visible :

```bash
kubectl scale deployment cartes --replicas=1
until [ "$(kubectl get pods -l app=cartes --no-headers | wc -l)" -eq 1 ]; do sleep 2; done
kubectl get pods -l app=cartes -o wide
# Attendu : 1 Pod Running, sur l'un des deux workers

POD_NODE=$(kubectl get pods -l app=cartes -o jsonpath='{.items[0].spec.nodeName}')
for n in k8s-worker-01 k8s-worker-02; do [ "$n" != "$POD_NODE" ] && SANS_POD=$n; done
echo "Pod sur $POD_NODE, aucun Pod sur $SANS_POD"
```

La boucle attend la disparition du Pod supprimé. En mode Local, kube-proxy envoie encore le trafic vers un Pod en cours d'arrêt qui passe sa sonde, quand le nœud n'en a pas d'autre : un test lancé trop tôt montre un nœud qui répond encore.

```bash
kubectl patch svc cartes -p '{"spec":{"externalTrafficPolicy":"Local"}}'
kubectl get svc cartes -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'
# Attendu : Local

sleep 3
for ip in 10.10.10.12 10.10.10.13 10.10.10.21 10.10.10.22; do
  echo -n "via $ip -> "; curl -s -m 3 http://$ip:30060/clientip || echo -n "ECHEC (code $?)"; echo
done
# Attendu : l'IP du nœud qui porte le Pod répond 10.10.10.11:xxxxx, la vraie adresse du client
#           les trois autres : ECHEC (code 28)
```

Le Pod voit enfin le client. Les nœuds sans Pod ne répondent plus du tout : le paquet est jeté, le client attend jusqu'au timeout.

### 6.2 Le test depuis le nœud ment

`k8s-master-01` n'a aucun Pod `cartes` :

```bash
curl -s -m 3 http://10.10.10.11:30060/clientip; echo
curl -s -m 3 http://localhost:30060/clientip; echo
# Attendu : deux réponses, avec l'IP du tunnel de master-01 (10.244.151.128 sur le cluster de formation)
```

Le trafic émis par le nœud lui-même est traité comme en mode Cluster, avec SNAT. Un `curl` lancé sur un nœud vers sa propre IP répond toujours, et fait croire que le mode Local fonctionne partout. Testez depuis une autre machine. Si votre poste joint le réseau `10.10.10.0/24` :

```bash
# Sur votre poste, pas sur le master
for ip in 10.10.10.11 10.10.10.12 10.10.10.21 10.10.10.22; do
  echo -n "via $ip -> "; curl -s -m 3 http://$ip:30060/clientip || echo -n "ECHEC (code $?)"; echo
done
# Attendu : seul le nœud qui porte le Pod répond, avec l'IP de votre poste. 10.10.10.11 échoue aussi.
```

### 6.3 Les règles du mode Local

Sur le worker sans Pod, une règle de la table `filter` jette le trafic :

```bash
ssh $SANS_POD "sudo iptables-save -t filter" | grep 'nodeport-prod/cartes'
# Attendu, une ligne par port du Service :
# -A KUBE-EXTERNAL-SERVICES -p tcp -m comment --comment "nodeport-prod/cartes:http has no local endpoints" -m addrtype --dst-type LOCAL -m tcp --dport 30060 -j DROP
# -A KUBE-EXTERNAL-SERVICES -p udp -m comment --comment "nodeport-prod/cartes:tpe has no local endpoints" -m addrtype --dst-type LOCAL -m udp --dport 30061 -j DROP
```

`DROP` et non `REJECT` : le client ne reçoit rien et attend, d'où le code 28. La chaîne `KUBE-EXT` des deux workers :

```bash
EXT=$(ssh $POD_NODE "sudo iptables-save -t nat" | grep -- '-A KUBE-NODEPORTS -p tcp.*nodeport-prod/cartes:http' | grep -o 'KUBE-EXT-[A-Z0-9]*')
ssh $POD_NODE "sudo iptables -t nat -L $EXT -n"
# Attendu, 4 règles :
# KUBE-SVC-XXXX   all  --  10.244.0.0/16  0.0.0.0/0  /* pod traffic for nodeport-prod/cartes:http external destinations */
# KUBE-MARK-MASQ  all  --  0.0.0.0/0      0.0.0.0/0  /* masquerade LOCAL traffic for ... */ ADDRTYPE match src-type LOCAL
# KUBE-SVC-XXXX   all  --  0.0.0.0/0      0.0.0.0/0  /* route LOCAL traffic for ... */ ADDRTYPE match src-type LOCAL
# KUBE-SVL-XXXX   all  --  0.0.0.0/0      0.0.0.0/0

ssh $SANS_POD "sudo iptables -t nat -L $EXT -n"
# Attendu : les trois premières règles, sans KUBE-SVL
```

| Règle de `KUBE-EXT`        | Effet                                                                 |
|----------------------------|-----------------------------------------------------------------------|
| `pod traffic`              | un Pod qui appelle le nodePort est servi comme en Cluster             |
| `masquerade LOCAL traffic` | le trafic émis par le nœud lui-même est marqué pour le SNAT           |
| `route LOCAL traffic`      | puis envoyé à tous les Pods : c'est le piège de la partie 6.2         |
| `KUBE-SVL-...`             | le trafic externe ne va qu'aux Pods du nœud, sans SNAT                |

### 6.4 Cluster ou Local

| Critère                       | Cluster, par défaut                   | Local                                             |
|-------------------------------|---------------------------------------|---------------------------------------------------|
| Nœuds qui répondent           | tous                                  | ceux qui ont un Pod prêt                          |
| IP source vue par le Pod      | une adresse du nœud d'entrée          | l'IP réelle du client                             |
| Saut entre nœuds              | possible                              | jamais                                            |
| Répartition                   | égale entre les Pods                  | par nœud : un nœud à 1 Pod reçoit autant qu'un nœud à 5 Pods |
| Ce qu'il faut devant          | rien d'obligatoire                    | un équilibreur qui sonde les nœuds                |
| Nœud appelé sans Pod          | renvoi vers un autre nœud             | paquet jeté, timeout côté client                  |

En Local, répartissez les Pods de façon égale sur les nœuds, avec `topologySpreadConstraints` comme dans `cartes-deploy.yaml`. Sinon le Pod seul sur son nœud reçoit autant de trafic que tous les Pods de l'autre nœud réunis.

## Partie 7. Un équilibreur devant les nœuds

Les conseillers ne doivent jamais recevoir l'IP d'un nœud :

- un nœud tombe ou part en maintenance, ses clients n'ont plus de service ;
- en mode Local, la liste des nœuds qui répondent change à chaque déploiement ;
- `30060` ne se retient pas, et les pare-feux d'entreprise n'aiment pas les ports hauts ;
- chaque nœud ouvert au réseau des postes est une porte de plus à surveiller.

L'équipe réseau place une VIP HAProxy devant les workers. Le lab la simule avec un Pod HAProxy en `hostNetwork` sur `k8s-master-01`, port `8089`. En production, c'est une VM ou une appliance hors du cluster, avec une VIP keepalived.

### 7.1 Déployer HAProxy

```bash
sudo ss -ltn | grep -q ':8089 ' && echo "8089 déjà pris" || echo "8089 libre"
# Attendu : 8089 libre

cat > haproxy.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: haproxy-config
  namespace: nodeport-prod
data:
  haproxy.cfg: |
    global
      log stdout format raw local0
    defaults
      mode http
      log global
      option httplog
      timeout connect 3s
      timeout client  30s
      timeout server  30s
    frontend cartes_front
      bind *:8089
      default_backend cartes_nodes
    backend cartes_nodes
      balance roundrobin
      option forwardfor
      option httpchk GET /healthz
      server worker-01 10.10.10.21:30060 check inter 2s fall 2 rise 2
      server worker-02 10.10.10.22:30060 check inter 2s fall 2 rise 2
---
apiVersion: v1
kind: Pod
metadata:
  name: haproxy
  namespace: nodeport-prod
  labels:
    app: haproxy
spec:
  hostNetwork: true
  nodeName: k8s-master-01
  tolerations:
    - key: node-role.kubernetes.io/control-plane
      operator: Exists
      effect: NoSchedule
  containers:
    - name: haproxy
      image: haproxy:3.0
      resources:
        requests:
          cpu: 50m
          memory: 64Mi
        limits:
          memory: 128Mi
      volumeMounts:
        - name: config
          mountPath: /usr/local/etc/haproxy
  volumes:
    - name: config
      configMap:
        name: haproxy-config
EOF
kubectl apply -f haproxy.yaml
kubectl wait --for=condition=Ready pod/haproxy --timeout=180s
# Attendu : pod/haproxy condition met

kubectl get pod haproxy -o wide
# Attendu : IP 10.10.10.11, NODE k8s-master-01
```

| Directive                      | Sens                                                                  |
|--------------------------------|-----------------------------------------------------------------------|
| `bind *:8089`                  | port d'écoute, directement sur les IP de `k8s-master-01` (`hostNetwork`) |
| `balance roundrobin`           | un nœud après l'autre                                                 |
| `option forwardfor`            | ajoute l'en-tête `X-Forwarded-For` avec l'IP du client                |
| `option httpchk GET /healthz`  | sonde HTTP à travers le nodePort, donc à travers kube-proxy           |
| `inter 2s fall 2 rise 2`       | une sonde toutes les 2 s, DOWN après 2 échecs, UP après 2 succès      |

`nodeName` contourne le scheduler : on veut HAProxy sur une machine précise, comme une VM d'équilibrage. La toleration autorise le master.

### 7.2 Le nœud sans Pod sort du pool

Le Service est toujours en Local avec un seul Pod. HAProxy doit sortir de lui-même le worker sans Pod :

```bash
HAP_SANS_POD=${SANS_POD#k8s-}
timeout 60 sh -c "until kubectl logs haproxy | grep -q '$HAP_SANS_POD is DOWN'; do sleep 2; done"
kubectl logs haproxy | grep 'is DOWN' | tail -1
# Attendu, avec ou sans le préfixe [WARNING] :
# Server cartes_nodes/worker-0x is DOWN, reason: Layer4 timeout, check duration: 200xms. 1 active and 0 backup servers left. ...
# worker-0x est le worker sans Pod
```

HAProxy écrit chaque changement d'état deux fois, dans son journal et sur la sortie d'erreur avec le préfixe `[WARNING]`. `Layer4 timeout` : le `DROP` de la partie 6.3 vu par l'équilibreur. `k8s-master-02` joue maintenant le poste du conseiller et passe par la VIP :

```bash
ssh k8s-master-02 'for i in 1 2 3 4; do curl -s http://10.10.10.11:8089/clientip; echo; done'
# Attendu : 4 réponses 10.10.10.11:xxxxx, aucune erreur

ssh k8s-master-02 'curl -s "http://10.10.10.11:8089/header?key=X-Forwarded-For"'; echo
# Attendu : 10.10.10.12

kubectl logs haproxy --tail=4
# Attendu : 4 lignes 10.10.10.12:xxxxx [...] cartes_front cartes_nodes/worker-0x ... 200 ..., toujours le worker qui porte le Pod
```

Aucune requête perdue. Le Pod voit `10.10.10.11` : en mode Local, il voit l'adresse de celui qui ouvre la connexion, ici HAProxy. Le vrai poste, `10.10.10.12`, est dans `X-Forwarded-For`. L'anti-fraude doit lire cet en-tête et ne l'accepter que s'il vient de l'adresse de l'équilibreur. Pour un protocole qui n'est pas du HTTP, il n'y a pas d'en-tête : HAProxy peut envoyer le PROXY protocol (`send-proxy`), si l'application sait le lire.

### 7.3 Retour à deux réplicas

```bash
kubectl scale deployment cartes --replicas=2
kubectl rollout status deployment/cartes --timeout=120s
kubectl get pods -l app=cartes -o wide
# Attendu : un Pod par worker, la contrainte de répartition place le nouveau Pod sur le worker vide

timeout 60 sh -c "until kubectl logs haproxy | grep -q '$HAP_SANS_POD is UP'; do sleep 2; done"
kubectl logs haproxy | grep 'is UP' | tail -1
# Attendu, avec ou sans le préfixe [WARNING] : Server cartes_nodes/worker-0x is UP, reason: Layer7 check passed, code: 200, ...

ssh k8s-master-02 'for i in 1 2 3 4; do curl -s http://10.10.10.11:8089/hostname; echo; done'
# Attendu : les deux noms de Pod en alternance

kubectl logs haproxy --tail=4
# Attendu : alternance cartes_nodes/worker-01 et cartes_nodes/worker-02
```

En Local, chaque worker ne sert que son propre Pod : le `roundrobin` de HAProxy entre nœuds devient un `roundrobin` entre Pods. Un point d'entrée unique, aucune requête perdue quand un nœud se vide, l'IP du poste dans l'en-tête : c'est le fonctionnement d'un Service LoadBalancer en Local.

### 7.4 Livrer une version en mode Local

Pendant un rollout, le dernier Pod d'un worker est remplacé. HAProxy ne s'en rend compte qu'après deux sondes ratées, chacune expirant au bout de 2 s : 4 à 6 secondes pendant lesquelles quelques requêtes partent encore vers ce nœud. kube-proxy réduit la fenêtre : quand un nœud n'a plus de Pod prêt, il envoie encore le trafic vers un Pod en cours d'arrêt qui passe sa sonde. Les leviers :

| Levier                                   | Effet                                                    |
|------------------------------------------|----------------------------------------------------------|
| `preStop` avec un `sleep` de 5 à 10 s    | le Pod sert encore pendant que HAProxy le retire          |
| `inter 1s fall 1` sur l'équilibreur      | retrait plus rapide, au prix de faux DOWN sur un incident réseau |
| plusieurs Pods par nœud, `maxUnavailable` bas | un nœud ne se vide jamais d'un coup                  |

Le lab 09_01, partie 7, mesure l'effet de `preStop` sur une ClusterIP. Le même réglage vaut ici.

## Partie 8. Les réglages du cluster

Les réglages de cette partie touchent tous les Services du cluster. Ils ne s'exécutent pas sur un cluster partagé : lisez-les, et vérifiez les valeurs actuelles.

### 8.1 nodePortAddresses

Un nœud de production a souvent deux interfaces, une d'administration et une de service. Avec `nodePortAddresses` non défini, le nodePort répond sur les deux. Dans le ConfigMap `kube-proxy`, clé `config.conf` :

```yaml
mode: iptables
nodePortAddresses:
  - 10.10.10.0/24
```

Après la modification, `kubectl -n kube-system rollout restart daemonset kube-proxy`. Le nodePort ne répond plus que sur les IP de `10.10.10.0/24`, et plus sur `127.0.0.1`. En mode nftables, la valeur par défaut est déjà `primary`, l'IP principale de chaque nœud.

### 8.2 La plage des nodePorts

La plage se change sur chaque kube-apiserver. Avec kubeadm, dans la `ClusterConfiguration`, pour qu'elle survive aux mises à jour :

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
apiServer:
  extraArgs:
    - name: service-node-port-range
      value: "30000-32767"
```

Les trois masters doivent avoir la même plage : sinon, un Service accepté par un API server est refusé par un autre. La borne haute par défaut n'est pas un hasard :

```bash
sysctl net.ipv4.ip_local_port_range
# Attendu : net.ipv4.ip_local_port_range = 32768	60999
```

Linux prend ses ports source éphémères à partir de 32768. Une plage étendue au-delà de 32767 entre en collision avec les connexions sortantes des nœuds. Avant d'agrandir la plage, vérifiez aussi les ports des services système des nœuds et la règle du pare-feu.

### 8.3 NodePort, hostPort, hostNetwork, port-forward

| Mécanisme               | Où le port s'ouvre                              | Plage           | Usage                                       |
|-------------------------|-------------------------------------------------|-----------------|---------------------------------------------|
| NodePort                | tous les nœuds, vers tous les Pods du Service   | 30000-32767     | exposer une application, derrière un équilibreur |
| `hostPort`              | le seul nœud qui porte le Pod                   | libre           | agent par nœud, rarement conseillé          |
| `hostNetwork`           | le Pod partage la pile réseau du nœud           | libre           | composants système, le HAProxy de ce lab    |
| `kubectl port-forward`  | le poste de l'administrateur, via l'API server  | libre           | dépannage ponctuel, s'arrête avec le terminal |

`hostPort` et `hostNetwork` sont refusés par les Pod Security Standards `baseline` et `restricted`. Un namespace applicatif en production ne doit pas pouvoir les utiliser.

### 8.4 Le lien avec LoadBalancer

Un Service LoadBalancer est un NodePort plus une IP externe : `PORT(S)` affiche `80:3xxxx/TCP`, un vrai nodePort pris dans la même plage. Le load balancer joue le rôle du HAProxy de la partie 7. En Local, il reçoit en plus un port de santé dédié, `healthCheckNodePort`, qui n'existe que pour le type LoadBalancer :

```bash
kubectl get svc cartes -o jsonpath='{.spec.externalTrafficPolicy} healthCheckNodePort={.spec.healthCheckNodePort}{"\n"}'
# Attendu : Local healthCheckNodePort=
```

Un NodePort n'en a pas : c'est l'équilibreur qui sonde `/healthz` à travers le nodePort.

## Partie 9. Diagnostic

### 9.1 Trois pannes, un seul symptôme

Trois demandes arrivent le même matin. Aucune ne fonctionne.

```bash
# oppositions : exposé en vitesse par une autre équipe
kubectl expose deployment cartes --name=oppositions --type=NodePort --port=80 --target-port=80

# plafonds : créé avec la commande d'examen, port fixe du registre
kubectl create service nodeport plafonds --tcp=80:8080 --node-port=30070

sleep 3
NP_OPP=$(kubectl get svc oppositions -o jsonpath='{.spec.ports[0].nodePort}')
curl -s -m 3 http://10.10.10.21:$NP_OPP/hostname || echo "oppositions : code $?"
curl -s -m 3 http://10.10.10.21:30070/hostname || echo "plafonds : code $?"

# le centre d'appels a saisi 30066 au lieu de 30060
curl -s -m 3 http://10.10.10.21:30066/hostname || echo "30066 : code $?"
# Attendu :
# oppositions : code 7
# plafonds : code 7
# 30066 : code 7
```

Trois fois `Connection refused`. Vu du client, impossible de les distinguer. Le cluster, lui, dit tout :

```bash
kubectl get svc -A | grep ':30066/' || echo "aucun Service sur 30066"
# Attendu : aucun Service sur 30066

kubectl get endpointslices | grep -E 'NAME|oppositions|plafonds'
# Attendu :
# NAME                ADDRESSTYPE   PORTS     ENDPOINTS                 AGE
# oppositions-xxxxx   IPv4          80        10.244.x.y,10.244.x.y     ...
# plafonds-xxxxx      IPv4          <unset>   <unset>                   ...

kubectl get svc plafonds -o jsonpath='{.spec.selector}{"\n"}'
# Attendu : {"app":"plafonds"}
```

| Panne         | Ce que montre le cluster                   | Cause                                         | Correction                       |
|---------------|--------------------------------------------|-----------------------------------------------|----------------------------------|
| `oppositions` | des endpoints, sur le port 80              | le conteneur écoute sur 8080                  | `targetPort: http`               |
| `plafonds`    | aucun endpoint                             | selector `app=plafonds`, déduit du nom        | selector `app=cartes`            |
| `30066`       | aucun Service ne porte ce nodePort         | le client se trompe de port, rien n'écoute    | corriger la configuration du client |

```bash
kubectl patch svc oppositions --type=json -p '[{"op":"replace","path":"/spec/ports/0/targetPort","value":"http"}]'
kubectl patch svc plafonds -p '{"spec":{"selector":{"app":"cartes"}}}'
sleep 3
curl -s http://10.10.10.21:$NP_OPP/hostname; echo
curl -s http://10.10.10.21:30070/hostname; echo
# Attendu : deux noms de Pod cartes-...
```

En production, ces Services sont dans Git : corrigez le manifeste, sinon le prochain déploiement remet la panne.

### 9.2 Code 7 ou code 28

Le code de retour de `curl` coupe le diagnostic en deux dès le départ :

| Code | Signification         | Causes probables sur un NodePort                                         |
|------|-----------------------|--------------------------------------------------------------------------|
| 7    | Connection refused    | pas d'endpoint, mauvais targetPort, mauvais nodePort, Service supprimé   |
| 28   | Timeout               | Local et nœud sans Pod, pare-feu qui jette, nœud injoignable             |
| 52   | Réponse vide          | le Pod accepte la connexion et ferme sans répondre, mauvais protocole    |
| 56   | Connexion coupée      | Pod qui redémarre pendant la requête                                     |

7 : quelqu'un a refusé, le paquet est arrivé. 28 : personne n'a répondu, le paquet s'est perdu ou a été jeté. Pour un code 28, vérifiez d'abord la politique et le placement des Pods :

```bash
kubectl get svc cartes -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'
kubectl get pods -l app=cartes -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,READY:.status.containerStatuses[0].ready
# Attendu : Local, puis un Pod prêt sur chaque worker
```

### 9.3 Un seul nœud ne répond pas

Symptôme : en mode Cluster, `k8s-worker-02` part en timeout, les quatre autres nœuds répondent. Trois vérifications, toutes en lecture :

```bash
kubectl -n kube-system get pods -l k8s-app=kube-proxy -o wide
# Attendu : 5 Pods Running, un par nœud

ssh k8s-worker-02 "sudo iptables -t nat -L KUBE-NODEPORTS -n" | grep 'dpt:30060'
# Attendu : 2 lignes KUBE-EXT-... dpt:30060, l'une vers 127.0.0.0/8, l'autre vers 0.0.0.0/0

ssh k8s-worker-02 "sudo ufw status"
# Attendu : Status: inactive
```

| Constat                                    | Piste                                                          |
|--------------------------------------------|----------------------------------------------------------------|
| Pod kube-proxy absent ou en erreur sur le nœud | `kubectl -n kube-system logs` du Pod kube-proxy de ce nœud  |
| pas de ligne `dpt:30060` sur ce nœud       | kube-proxy ne synchronise plus, ses logs le disent             |
| pare-feu actif                             | un pare-feu local réactivé après une mise à jour : la cause la plus courante |

Variante : tout répond depuis les nœuds, rien depuis les postes. Service, endpoints et règles sont bons, le paquet se perd entre le poste et le nœud. Un `tcpdump -ni any port 30060` sur le nœud qui ne voit rien arriver le confirme : demandez à l'équipe réseau d'ouvrir la plage, de l'équilibreur vers les nœuds seulement.

### 9.4 La méthode

| # | Vérification                         | Commande                                                      | Si KO                                       |
|---|--------------------------------------|---------------------------------------------------------------|---------------------------------------------|
| 1 | Le bon numéro                        | `kubectl get svc -A \| grep ':<nodePort>/'`                   | le client se trompe de port                 |
| 2 | Le Service répond en interne         | `curl http://<ClusterIP>:<port>` depuis un nœud               | selector ou targetPort                      |
| 3 | Des endpoints, sur le bon port       | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | selector ou targetPort                   |
| 4 | Un Pod prêt sur le nœud appelé, si Local | `externalTrafficPolicy` et `kubectl get pods -o wide`     | appeler un nœud avec Pod, ou un équilibreur |
| 5 | Les règles existent sur le nœud      | `sudo iptables -t nat -L KUBE-NODEPORTS -n \| grep <nodePort>` | kube-proxy du nœud                         |
| 6 | Le chemin réseau jusqu'au nœud       | `curl` depuis un nœud, puis depuis le poste                   | pare-feu, routage                           |

Les étapes 2 et 3 sont celles d'une ClusterIP : un NodePort qui ne répond pas en interne n'a aucune chance de répondre de l'extérieur.

## Vérification finale

```bash
kubectl get svc -o custom-columns='NAME:.metadata.name,TYPE:.spec.type,NODEPORTS:.spec.ports[*].nodePort,POLICY:.spec.externalTrafficPolicy' --sort-by=.metadata.name
# Attendu :
# NAME          TYPE       NODEPORTS     POLICY
# cartes        NodePort   30060,30061   Local
# oppositions   NodePort   3xxxx         Cluster
# plafonds      NodePort   30070         Cluster
# tpe           NodePort   30062,30062   Cluster

kubectl get pods -l app=cartes -o wide
# Attendu : 2 Pods Running, un par worker

kubectl logs haproxy | grep -E 'is (DOWN|UP)' | tail -1
# Attendu, avec ou sans le préfixe [WARNING] : Server cartes_nodes/worker-0x is UP, ...

ssh k8s-master-02 'curl -s -o /dev/null -w "%{http_code}\n" http://10.10.10.11:8089/healthz'
# Attendu : 200
```

## Nettoyage

```bash
kubectl delete namespace nodeport-prod
# Attendu : namespace "nodeport-prod" deleted

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/nodeport-prod

nodeports
# Attendu : seul headlamp 32148, les nodePorts du lab sont libérés

sudo ss -ltn | grep -q ':8089 ' && echo "8089 encore pris" || echo "8089 libéré"
# Attendu : 8089 libéré
```
