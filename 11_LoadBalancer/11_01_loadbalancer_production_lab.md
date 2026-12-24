# Lab 11_01 Services LoadBalancer en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation du namespace](#partie-0-initialisation-du-namespace)
- [Partie 1. MetalLB, ce qui est déjà en place](#partie-1-metallb-ce-qui-est-déjà-en-place)
- [Partie 2. L'API de paiement](#partie-2-lapi-de-paiement)
- [Partie 3. Premier LoadBalancer, la commande d'examen](#partie-3-premier-loadbalancer-la-commande-dexamen)
  - [3.1 kubectl expose](#31-kubectl-expose)
  - [3.2 Qui a donné l'adresse](#32-qui-a-donné-ladresse)
  - [3.3 Trois portes vers les mêmes Pods](#33-trois-portes-vers-les-mêmes-pods)
- [Partie 4. Le mode L2 sous le capot](#partie-4-le-mode-l2-sous-le-capot)
  - [4.1 Le nœud annonceur](#41-le-nœud-annonceur)
  - [4.2 La preuve par ARP](#42-la-preuve-par-arp)
  - [4.3 Le test depuis un nœud ne prouve rien](#43-le-test-depuis-un-nœud-ne-prouve-rien)
- [Partie 5. Maintenance du nœud annonceur](#partie-5-maintenance-du-nœud-annonceur)
- [Partie 6. Une adresse fixe pour les partenaires](#partie-6-une-adresse-fixe-pour-les-partenaires)
  - [6.1 Réserver 10.10.10.245](#61-réserver-101010245)
  - [6.2 Les refus de MetalLB](#62-les-refus-de-metallb)
  - [6.3 Une annotation qui déplace l'adresse](#63-une-annotation-qui-déplace-ladresse)
  - [6.4 Supprimer et recréer](#64-supprimer-et-recréer)
- [Partie 7. L'IP réelle du commerçant](#partie-7-lip-réelle-du-commerçant)
  - [7.1 Passer en Local](#71-passer-en-local)
  - [7.2 Vérifier l'adresse vue par le Pod](#72-vérifier-ladresse-vue-par-le-pod)
  - [7.3 L'annonce suit le Pod](#73-lannonce-suit-le-pod)
- [Partie 8. Fermer les portes](#partie-8-fermer-les-portes)
  - [8.1 loadBalancerSourceRanges](#81-loadbalancersourceranges)
  - [8.2 La porte dérobée du NodePort](#82-la-porte-dérobée-du-nodeport)
  - [8.3 allocateLoadBalancerNodePorts](#83-allocateloadbalancernodeports)
  - [8.4 Un quota sur les adresses](#84-un-quota-sur-les-adresses)
- [Partie 9. Les options d'adressage](#partie-9-les-options-dadressage)
  - [9.1 Deux Services sur une même IP](#91-deux-services-sur-une-même-ip)
  - [9.2 Un pool dédié aux flux critiques](#92-un-pool-dédié-aux-flux-critiques)
  - [9.3 loadBalancerClass](#93-loadbalancerclass)
- [Partie 10. Diagnostic](#partie-10-diagnostic)
  - [10.1 EXTERNAL-IP reste pending](#101-external-ip-reste-pending)
  - [10.2 Une IP attribuée qui ne répond pas](#102-une-ip-attribuée-qui-ne-répond-pas)
  - [10.3 La méthode](#103-la-méthode)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- dire qui fournit l'IP externe d'un Service `LoadBalancer` sur un cluster sans cloud ;
- créer un LoadBalancer en commande d'examen et en manifeste, avec une IP automatique ou fixe ;
- trouver le nœud qui porte l'IP en mode L2 et le prouver par ARP ;
- déplacer l'IP avant la maintenance d'un nœud ;
- garder l'IP réelle du client avec `externalTrafficPolicy: Local` ;
- limiter les sources avec `loadBalancerSourceRanges` et supprimer les NodePorts inutiles ;
- partager une IP, réserver un pool, reconnaître une `loadBalancerClass` étrangère ;
- diagnostiquer un `EXTERNAL-IP <pending>` et une IP attribuée qui ne répond pas.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                              |
| Kubernetes            | v1.37.4, runtime CRI-O                                                  |
| Nœuds                 | `k8s-master-01` à `03` en `10.10.10.11` à `13`, `k8s-worker-01` et `02` en `10.10.10.21` et `22` |
| CNI                   | Calico, Pods dans `10.244.0.0/16`                                       |
| kube-proxy            | mode `iptables`                                                         |
| MetalLB               | v0.16.2, mode L2, pool `lab-pool` de `10.10.10.240` à `10.10.10.250`, annonce `lab-l2` |
| Accès aux autres nœuds | `ssh k8s-worker-01`, `ssh k8s-master-02` depuis le master, `sudo` sans mot de passe |
| Namespace du lab      | `paiement-prod`                                                         |
| Répertoire de travail | `~/paiement-prod`                                                       |
| Adresses utilisées    | `10.10.10.240` (première libre du pool), `.245`, `.247`, `.248`, `.251` |
| Image                 | `registry.k8s.io/e2e-test-images/agnhost:2.53`                          |
| Durée                 | 120 minutes environ                                                     |

Le lab crée un pool MetalLB et pose pendant quelques secondes un label sur un worker. Ce sont des objets de tout le cluster, et les adresses du pool sont partagées par tous les namespaces. Un seul participant à la fois sur ce cluster, ou des adresses convenues avec le formateur.

Scénario : la banque ouvre son API de paiement aux commerçants partenaires. Le cluster tourne dans le datacenter de la banque, sans load-balancer de cloud. MetalLB fournit les adresses externes en mode L2, dans la plage que l'équipe réseau a réservée. Le réseau des partenaires est simulé par `k8s-worker-01` (`10.10.10.21`).

| Exigence                                                     | Réponse Kubernetes                        | Partie |
|--------------------------------------------------------------|-------------------------------------------|--------|
| Une adresse dédiée, sur le port 80                           | Service `LoadBalancer`                    | 3      |
| Le service continue pendant la maintenance d'un nœud         | bascule de l'annonce L2                   | 5      |
| Une IP qui ne change jamais, inscrite dans le DNS et les pare-feu des partenaires | annotation `metallb.io/loadBalancerIPs` | 6 |
| L'IP réelle du commerçant dans les journaux anti-fraude      | `externalTrafficPolicy: Local`            | 7      |
| Seul le réseau des partenaires entre                         | `loadBalancerSourceRanges`                | 8      |
| Pas d'accès par les NodePorts                                | `allocateLoadBalancerNodePorts: false`    | 8      |
| Une adresse réservée au flux de compensation                 | pool MetalLB dédié                        | 9      |

L'application est `agnhost netexec`, un serveur de test du projet Kubernetes :

| Appel             | Réponse                                  |
|-------------------|------------------------------------------|
| `GET /hostname`   | nom du Pod qui a répondu                 |
| `GET /clientip`   | `IP:port` source vu par le Pod           |
| `GET /healthz`    | `200`, utilisé par la sonde              |

## Partie 0. Initialisation du namespace

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl create namespace paiement-prod
# Attendu : namespace/paiement-prod created

kubectl config set-context --current --namespace=paiement-prod
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : paiement-prod

mkdir -p ~/paiement-prod && cd ~/paiement-prod
```

Le lab ajoute un pool à la configuration MetalLB, qui sert à tout le cluster. Photographiez-la avant d'y toucher, la comparaison se fait au nettoyage :

```bash
kubectl -n metallb-system get ipaddresspools,l2advertisements -o jsonpath='{range .items[*]}{.kind}/{.metadata.name} {.spec}{"\n"}{end}' > ~/paiement-prod/metallb-avant.txt
cat ~/paiement-prod/metallb-avant.txt
# Attendu :
# IPAddressPool/lab-pool {"addresses":["10.10.10.240-10.10.10.250"],"autoAssign":true,"avoidBuggyIPs":false}
# L2Advertisement/lab-l2 {"ipAddressPools":["lab-pool"]}
```

## Partie 1. MetalLB, ce qui est déjà en place

Kubernetes ne sait pas fabriquer un load-balancer. Un Service `type: LoadBalancer` est une demande. Dans un cloud, le cloud-controller-manager crée l'équilibreur du fournisseur et écrit son adresse dans le Service. Dans un datacenter, sans rien d'installé, le Service reste en `<pending>`. Ici, MetalLB répond à la demande :

| Composant              | Rôle                                                                 |
|------------------------|----------------------------------------------------------------------|
| `controller`, Deployment | choisit une IP libre dans un pool et l'écrit dans le Service      |
| `speaker`, DaemonSet   | sur chaque nœud, annonce l'IP sur le réseau, par ARP en mode L2     |
| `IPAddressPool`        | la plage d'adresses que MetalLB peut distribuer                      |
| `L2Advertisement`      | dit quels pools annoncer en mode L2                                  |

```bash
kubectl -n metallb-system get pods -o wide
# Attendu : 1 Pod controller-... et 5 Pods speaker-..., un par nœud, tous Running
# Les speakers ont l'IP du nœud : ils tournent en hostNetwork pour répondre à l'ARP.

kubectl -n metallb-system get deploy controller -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
# Attendu : quay.io/metallb/controller:v0.16.2

kubectl -n metallb-system get ipaddresspools,l2advertisements
# Attendu :
# NAME                                AUTO ASSIGN   AVOID BUGGY IPS   ADDRESSES
# ipaddresspool.metallb.io/lab-pool   true          false             ["10.10.10.240-10.10.10.250"]
#
# NAME                                IPADDRESSPOOLS   IPADDRESSPOOL SELECTORS   INTERFACES
# l2advertisement.metallb.io/lab-l2   ["lab-pool"]

kubectl -n metallb-system get ipaddresspool lab-pool -o jsonpath='{.status}{"\n"}'
# Attendu sur un pool libre : {"assignedIPv4":0,"assignedIPv6":0,"availableIPv4":11,"availableIPv6":0}

kubectl get svc -A --field-selector spec.type=LoadBalancer
# Attendu : No resources found
```

Onze adresses pour tout le cluster. Chaque Service `LoadBalancer` en consomme une : c'est une ressource rare, à gérer comme telle.

Les masters ne portent jamais d'IP de LoadBalancer. kubeadm leur a posé un label que MetalLB respecte :

```bash
kubectl get nodes -l node.kubernetes.io/exclude-from-external-load-balancers
# Attendu : les 3 masters, pas les workers
```

Le label a une valeur vide, une colonne `-L` l'afficherait vide. Seuls les deux workers peuvent annoncer une adresse.

## Partie 2. L'API de paiement

Deux réplicas, un par worker, avec une sonde de disponibilité :

```bash
cat > api-paiement.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-paiement
  namespace: paiement-prod
  labels:
    app: api-paiement
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-paiement
  template:
    metadata:
      labels:
        app: api-paiement
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app: api-paiement
      containers:
        - name: api
          image: registry.k8s.io/e2e-test-images/agnhost:2.53
          args: ["netexec", "--http-port=8080"]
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
              cpu: 20m
              memory: 32Mi
            limits:
              memory: 64Mi
EOF
kubectl apply -f api-paiement.yaml
kubectl rollout status deployment api-paiement --timeout=180s
# Attendu : deployment "api-paiement" successfully rolled out

kubectl get pods -l app=api-paiement -o wide
# Attendu : 2 Pods Running, un sur k8s-worker-01, un sur k8s-worker-02
```

`nodeTaintsPolicy: Honor` écarte les masters du calcul de répartition : sans lui, la contrainte compterait des nœuds où les Pods ne peuvent pas aller.

## Partie 3. Premier LoadBalancer, la commande d'examen

### 3.1 kubectl expose

```bash
kubectl expose deployment api-paiement --type=LoadBalancer --port=80 --target-port=http
# Attendu : service/api-paiement exposed

kubectl get svc api-paiement -o wide
# Attendu :
# NAME           TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)        AGE   SELECTOR
# api-paiement   LoadBalancer   10.x.y.z       10.10.10.240   80:3xxxx/TCP   1s    app=api-paiement
```

L'IP arrive en moins d'une seconde. Si `<pending>` s'affiche, relancez la commande une fois. Au-delà de quelques secondes, c'est un problème, traité en partie 10.

`PORT(S)` affiche `80:3xxxx` : un LoadBalancer est un NodePort, lui-même construit sur une ClusterIP. Le type `LoadBalancer` ajoute une couche, il ne remplace rien.

Deux fonctions servent jusqu'à la fin du lab, gardez le même terminal :

```bash
vip() {
  kubectl get svc "$1" -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
}
annonceur() {
  kubectl -n metallb-system get servicel2statuses --no-headers \
    -o custom-columns='NODE:.status.node,SVC:.status.serviceName,NS:.status.serviceNamespace' |
    awk -v s="$1" '$2 == s && $3 == "paiement-prod" {print $1}'
}

VIP=$(vip api-paiement); echo "$VIP"
# Attendu : 10.10.10.240
```

### 3.2 Qui a donné l'adresse

L'adresse se lit à trois endroits, du plus résumé au plus brut :

```bash
kubectl describe svc api-paiement | sed -n '/^Type:/,$p'
# Attendu, entre autres :
# Type:                     LoadBalancer
# LoadBalancer Ingress:     10.10.10.240 (VIP)
# Port:                     <unset>  80/TCP
# TargetPort:               http/TCP
# NodePort:                 <unset>  3xxxx/TCP
# Endpoints:                10.244.x.x:8080,10.244.y.y:8080
# External Traffic Policy:  Cluster
# Events:
#   Type    Reason        Age   From                Message
#   Normal  IPAllocated   5s    metallb-controller  Assigned IP ["10.10.10.240"]
#   Normal  nodeAssigned  5s    metallb-speaker     announcing from node "k8s-worker-0x" with protocol "layer2"

kubectl get svc api-paiement -o jsonpath='{.status}{"\n"}'
# Attendu : {"loadBalancer":{"ingress":[{"ip":"10.10.10.240","ipMode":"VIP"}]}}

kubectl get events --field-selector involvedObject.kind=Service,involvedObject.name=api-paiement
# Attendu : les mêmes événements IPAllocated et nodeAssigned
```

Les deux événements racontent le travail des deux composants. `metallb-controller` a choisi l'IP dans le pool, `metallb-speaker` a désigné le nœud qui l'annonce. `ipMode: VIP` dit que kube-proxy intercepte l'adresse sur chaque nœud, comme une ClusterIP.

Le pool a une adresse de moins :

```bash
kubectl -n metallb-system get ipaddresspool lab-pool -o jsonpath='{.status}{"\n"}'
# Attendu : {"assignedIPv4":1,"assignedIPv6":0,"availableIPv4":10,"availableIPv6":0}
```

### 3.3 Trois portes vers les mêmes Pods

```bash
CIP=$(kubectl get svc api-paiement -o jsonpath='{.spec.clusterIP}')
NP=$(kubectl get svc api-paiement -o jsonpath='{.spec.ports[0].nodePort}')

curl -s -m 3 http://$CIP/hostname; echo "   <- ClusterIP, dans le cluster seulement"
curl -s -m 3 http://10.10.10.21:$NP/hostname; echo "   <- NodePort, IP d'un nœud"
curl -s -m 3 http://$VIP/hostname; echo "   <- IP externe, port 80"
# Attendu : trois noms de Pod api-paiement-..., les deux Pods apparaissent si vous relancez
```

Les partenaires n'utiliseront que la troisième. Les deux autres existent toujours, la partie 8 montre ce que cela coûte.

## Partie 4. Le mode L2 sous le capot

### 4.1 Le nœud annonceur

En mode L2, un seul nœud à la fois répond aux requêtes ARP pour l'IP. Tout le trafic du Service entre par lui, puis kube-proxy répartit vers les Pods. Ce n'est pas une répartition entre nœuds : c'est une adresse flottante avec bascule.

```bash
kubectl -n metallb-system get servicel2statuses
# Attendu :
# NAME       ALLOCATED NODE   SERVICE NAME   SERVICE NAMESPACE
# l2-xxxxx   k8s-worker-0x    api-paiement   paiement-prod

NODE=$(annonceur api-paiement); echo "$NODE"
# Attendu : k8s-worker-01 ou k8s-worker-02
```

Le nom `l2-xxxxx` change à chaque nouvelle annonce : filtrez sur `SERVICE NAME`, jamais sur le nom de l'objet. C'est ce que fait la fonction `annonceur`.

### 4.2 La preuve par ARP

Videz l'entrée ARP de l'IP sur le master et provoquez une résolution avec un seul ping :

```bash
sudo ip neigh flush to $VIP
ping -c 1 -W 1 $VIP | grep 'packet loss'
# Attendu : 1 packets transmitted, 0 received, 100% packet loss, time 0ms

ip neigh show $VIP
# Attendu : 10.10.10.240 dev ens33 lladdr 00:0c:29:xx:xx:xx REACHABLE

ssh $NODE "ip -br link show ens33"
# Attendu : ens33   UP   00:0c:29:xx:xx:xx ...   la même MAC que ci-dessus
```

Le ping échoue, c'est normal : kube-proxy ne traite que les ports TCP déclarés dans le Service, rien ne répond à l'ICMP. Le ping sert seulement à déclencher l'ARP. Ne supervisez jamais une IP de LoadBalancer par ping, supervisez-la par une requête HTTP.

La réponse ARP porte la MAC du nœud annonceur. Le poste d'un partenaire envoie donc ses paquets à ce nœud précis. Si votre machine joint le réseau `10.10.10.0/24` :

```bash
# Sur votre poste, pas sur le master. Adaptez l'IP si votre EXTERNAL-IP diffère.
VIP=10.10.10.240
curl -s -m 3 http://$VIP/hostname; echo
curl -s -m 3 http://$VIP/clientip; echo
ip neigh show $VIP
# Attendu :
# api-paiement-...
# 10.10.10.2x:port ou 10.244.x.x:port, une adresse du nœud annonceur (son IP ou son tunl0), pas celle de votre poste
# 10.10.10.240 dev ... lladdr 00:0c:29:xx:xx:xx, la MAC du nœud annonceur
# Sous Windows : arp -a | findstr 10.10.10.240
```

Le Pod voit une adresse du nœud annonceur : en `externalTrafficPolicy: Cluster`, kube-proxy fait un SNAT, au cas où le Pod choisi serait sur un autre nœud. La partie 7 règle ce point.

Côté nœud, l'IP externe est une règle de plus dans `KUBE-SERVICES`, à côté de celle de la ClusterIP. Lecture seule :

```bash
sudo iptables -t nat -L KUBE-SERVICES -n | grep 'paiement-prod/api-paiement'
# Attendu :
# KUBE-SVC-XXXXXXXXXXXXXXXX  tcp  --  0.0.0.0/0  10.x.y.z      /* paiement-prod/api-paiement cluster IP */ tcp dpt:80
# KUBE-EXT-XXXXXXXXXXXXXXXX  tcp  --  0.0.0.0/0  10.10.10.240  /* paiement-prod/api-paiement loadbalancer IP */ tcp dpt:80
```

La règle existe sur les cinq nœuds, pas seulement sur l'annonceur. MetalLB attire le trafic vers un nœud, kube-proxy fait le reste.

### 4.3 Le test depuis un nœud ne prouve rien

```bash
curl -s -m 3 http://$VIP/clientip; echo
# Attendu : 10.244.151.128:port, l'adresse tunl0 de k8s-master-01
```

Le paquet n'a jamais quitté le master. La règle `KUBE-SERVICES` l'a intercepté en sortie et envoyé directement vers un Pod, par le tunnel Calico. Un `curl` depuis un nœud vers l'IP externe répond même si MetalLB n'annonce plus rien. Pour tester l'annonce, il faut une machine hors du cluster, ou l'ARP comme en 4.2.

## Partie 5. Maintenance du nœud annonceur

Le nœud annonceur doit être redémarré pour un correctif. Avant l'intervention, déplacez l'IP vers l'autre worker : posez sur le nœud le label que portent déjà les masters. La bascule se fait à froid, au moment choisi, et non au redémarrage.

```bash
NODE=$(annonceur api-paiement); echo "annonceur actuel : $NODE"

kubectl label node $NODE node.kubernetes.io/exclude-from-external-load-balancers=true
# Attendu : node/k8s-worker-0x labeled

SECONDS=0
until [ -n "$(annonceur api-paiement)" ] && [ "$(annonceur api-paiement)" != "$NODE" ]; do
  sleep 1; [ $SECONDS -ge 60 ] && break
done
echo "bascule en $SECONDS s vers $(annonceur api-paiement)"
# Attendu : bascule en 0 s ou 1 s vers l'autre worker

kubectl describe svc api-paiement | sed -n '/^Events:/,$p'
# Attendu : un nouvel événement nodeAssigned, announcing from node "k8s-worker-0y", l'autre worker

sudo ip neigh flush to $VIP
ping -c 1 -W 1 $VIP > /dev/null
ip neigh show $VIP
# Attendu : une autre MAC, celle du nouvel annonceur
```

À la bascule, le nouveau speaker envoie un ARP gratuit : les machines du réseau mettent leur table à jour sans attendre l'expiration de l'ancienne entrée. Si votre machine joint le réseau, vérifiez de votre côté avant de retirer le label :

```bash
# Sur votre poste, pas sur le master
VIP=10.10.10.240
curl -s -m 3 http://$VIP/hostname; echo
ip neigh show $VIP
# Attendu : l'API répond, la MAC est celle du nouvel annonceur
```

Fin de la maintenance, retirez le label :

```bash
kubectl label node $NODE node.kubernetes.io/exclude-from-external-load-balancers-
# Attendu : node/k8s-worker-0x unlabeled

sleep 3
annonceur api-paiement
# Attendu : en général le nœud d'origine

kubectl get nodes -l node.kubernetes.io/exclude-from-external-load-balancers
# Attendu : les 3 masters seulement
```

L'élection est un calcul sur le nom des nœuds et l'IP : avec les mêmes nœuds disponibles, le même nœud gagne. Un label oublié sur un worker laisse un seul nœud capable d'annoncer, sans aucune alerte. La dernière commande fait partie de la procédure de maintenance.

Une panne réelle du nœud déclenche la même réélection, une fois que les autres speakers ont constaté sa disparition.

## Partie 6. Une adresse fixe pour les partenaires

### 6.1 Réserver 10.10.10.245

Les partenaires inscrivent l'adresse dans leur DNS et dans leurs pare-feu. Une IP automatique est la première libre du pool au moment de la création : rien ne garantit qu'elle sera la même après une reconstruction. L'équipe réseau a attribué `10.10.10.245` à l'API partenaires :

```bash
cat > api-partenaires.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: api-partenaires
  namespace: paiement-prod
  annotations:
    metallb.io/loadBalancerIPs: 10.10.10.245
spec:
  type: LoadBalancer
  selector:
    app: api-paiement
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f api-partenaires.yaml
# Attendu : service/api-partenaires created

sleep 3; kubectl get svc api-partenaires
# Attendu :
# NAME              TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)        AGE
# api-partenaires   LoadBalancer   10.x.y.z     10.10.10.245   80:3xxxx/TCP   3s

curl -s -m 3 http://10.10.10.245/hostname; echo
# Attendu : api-paiement-...
```

Le champ `spec.loadBalancerIP` fait la même chose mais il est déprécié depuis Kubernetes v1.24. L'annotation est la méthode de MetalLB.

### 6.2 Les refus de MetalLB

Deux erreurs courantes : une adresse hors du pool, une adresse déjà prise.

```bash
sed -e 's/name: api-partenaires/name: api-hors-pool/' -e 's/10.10.10.245/10.10.10.200/' api-partenaires.yaml | kubectl apply -f -
sed -e 's/name: api-partenaires/name: api-doublon/' api-partenaires.yaml | kubectl apply -f -
sleep 4
kubectl get svc api-hors-pool api-doublon
# Attendu : EXTERNAL-IP <pending> pour les deux

kubectl describe svc api-hors-pool | sed -n '/^Events:/,$p'
# Attendu :
#   Warning  AllocationFailed  ...  metallb-controller  Failed to allocate IP for "paiement-prod/api-hors-pool": ["10.10.10.200"] is not allowed in config

kubectl describe svc api-doublon | sed -n '/^Events:/,$p'
# Attendu :
#   Warning  AllocationFailed  ...  metallb-controller  Failed to allocate IP for "paiement-prod/api-doublon": can't change sharing key for "paiement-prod/api-doublon", address also in use by paiement-prod/api-partenaires

kubectl delete svc api-hors-pool api-doublon
```

Le `kubectl apply` a réussi dans les deux cas. Le Service est créé, seule l'attribution échoue, et l'erreur n'apparaît que dans les événements. Après un déploiement, vérifiez toujours la colonne `EXTERNAL-IP`.

### 6.3 Une annotation qui déplace l'adresse

L'annotation s'applique à chaud, sans confirmation. Sur le Service d'examen :

```bash
kubectl annotate svc api-paiement metallb.io/loadBalancerIPs=10.10.10.248
# Attendu : service/api-paiement annotated

sleep 4; kubectl get svc api-paiement
# Attendu : EXTERNAL-IP 10.10.10.248

kubectl get events --field-selector involvedObject.name=api-paiement --sort-by=.lastTimestamp | tail -2
# Attendu, entre autres : IPAllocated   service/api-paiement   Assigned IP ["10.10.10.248"]

curl -s -m 3 http://10.10.10.248/hostname; echo
# Attendu : api-paiement-...
```

Tous les clients de l'ancienne adresse viennent de perdre le service. Une modification d'annotation sur un Service exposé passe par le même circuit de validation qu'un changement de pare-feu. Le Service d'examen a fini son rôle :

```bash
kubectl delete svc api-paiement
# Attendu : service "api-paiement" deleted
```

### 6.4 Supprimer et recréer

L'IP fixe est dans le manifeste, pas dans l'état du cluster. Une suppression accidentelle ne la perd pas :

```bash
kubectl delete svc api-partenaires
kubectl apply -f api-partenaires.yaml
sleep 3; kubectl get svc api-partenaires
# Attendu : EXTERNAL-IP 10.10.10.245, un nouveau CLUSTER-IP et un nouveau nodePort
```

La ClusterIP et le nodePort ont changé, l'adresse publiée est restée. C'est la seule qui compte pour les partenaires.

## Partie 7. L'IP réelle du commerçant

### 7.1 Passer en Local

L'anti-fraude doit voir l'IP du commerçant. En `Cluster`, le nœud annonceur fait un SNAT et le Pod voit l'IP du nœud. En `Local`, le trafic ne quitte pas le nœud d'entrée : il n'y a plus de SNAT, mais seul un nœud qui héberge un Pod prêt peut recevoir le trafic.

```bash
kubectl patch svc api-partenaires -p '{"spec":{"externalTrafficPolicy":"Local"}}'
# Attendu : service/api-partenaires patched

HC=$(kubectl get svc api-partenaires -o jsonpath='{.spec.healthCheckNodePort}'); echo "$HC"
# Attendu : un port de la plage 30000-32767, attribué par le passage en Local
```

kube-proxy ouvre ce port sur chaque nœud et y publie le nombre de Pods prêts du Service sur ce nœud. Un équilibreur de cloud l'interroge pour choisir ses nœuds. MetalLB, lui, lit directement les endpoints.

```bash
for ip in 10.10.10.21 10.10.10.22 10.10.10.11; do
  printf '%s -> ' "$ip"; curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://$ip:$HC/healthz
done
# Attendu :
# 10.10.10.21 -> 200
# 10.10.10.22 -> 200
# 10.10.10.11 -> 503

curl -s -m 3 http://10.10.10.11:$HC/healthz | grep localEndpoints
# Attendu : "localEndpoints": 0,
```

Le master n'a pas de Pod de l'API, il répond 503.

### 7.2 Vérifier l'adresse vue par le Pod

Le test depuis le master vers l'IP externe ment, pour la raison vue en 4.3 :

```bash
curl -s -m 3 http://10.10.10.245/clientip; echo
# Attendu : 10.244.151.128:port, l'adresse tunl0 du master, même en Local
```

Le trafic émis par un nœud lui-même est toujours traité comme en `Cluster`. Pour voir l'effet du mode Local depuis le master, passez par le NodePort d'un worker qui héberge un Pod :

```bash
NP=$(kubectl get svc api-partenaires -o jsonpath='{.spec.ports[0].nodePort}')
curl -s -m 3 http://10.10.10.21:$NP/clientip; echo
# Attendu : 10.10.10.11:port, l'IP réelle du master
```

Le vrai test se fait depuis une machine hors du cluster. Si votre poste joint le réseau `10.10.10.0/24` :

```bash
# Sur votre poste, pas sur le master
curl -s -m 3 http://10.10.10.245/clientip; echo
# Attendu : 10.10.10.1:port, l'IP de votre poste, alors qu'en 4.2 le Pod voyait le nœud annonceur
```

### 7.3 L'annonce suit le Pod

Un incident fait tomber une réplique. En `Local`, MetalLB n'annonce l'IP que depuis un nœud qui a un Pod prêt :

```bash
kubectl scale deployment api-paiement --replicas=1
until [ "$(kubectl get pods -l app=api-paiement --no-headers | wc -l)" -eq 1 ]; do sleep 2; done
POD_NODE=$(kubectl get pods -l app=api-paiement -o jsonpath='{.items[0].spec.nodeName}'); echo "Pod restant sur $POD_NODE"

SECONDS=0
until [ "$(annonceur api-partenaires)" = "$POD_NODE" ]; do
  sleep 1; [ $SECONDS -ge 60 ] && break
done
echo "annonceur : $(annonceur api-partenaires) après $SECONDS s"
# Attendu : annonceur : le nœud du Pod restant, après 0 à 2 s

for ip in 10.10.10.21 10.10.10.22; do
  printf '%s -> ' "$ip"; curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://$ip:$HC/healthz
done
# Attendu : 200 sur le nœud du Pod, 503 sur l'autre worker
```

Avec un seul nœud capable d'annoncer, la bascule de la partie 5 n'a plus de cible. `Local` se paie : au moins deux réplicas sur deux nœuds différents, et un `PodDisruptionBudget` en production.

```bash
kubectl scale deployment api-paiement --replicas=2
kubectl rollout status deployment api-paiement --timeout=120s
# Attendu : deployment "api-paiement" successfully rolled out
```

## Partie 8. Fermer les portes

### 8.1 loadBalancerSourceRanges

Seul le réseau des partenaires doit joindre l'API. Dans ce lab, il est représenté par `k8s-worker-01` :

```bash
kubectl patch svc api-partenaires -p '{"spec":{"loadBalancerSourceRanges":["10.10.10.21/32"]}}'
# Attendu : service/api-partenaires patched
sleep 3

curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://10.10.10.245 || echo "refusé, code $?"
# Attendu :
# 000
# refusé, code 28

ssh k8s-worker-01 'curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.10.245'
# Attendu : 200

ssh k8s-worker-02 'curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.10.245 || echo "refusé, code $?"'
# Attendu : 000 puis refusé, code 28
```

Le `sleep 3` laisse à kube-proxy le temps de réécrire ses règles : lancé juste après le patch, le premier `curl` passe encore. Code 28 : un délai dépassé, le paquet est jeté sans réponse. Un pare-feu qui jette ne renseigne pas l'attaquant. kube-proxy traduit la liste en une chaîne `KUBE-FW` et une règle de rejet. Lecture seule :

```bash
sudo iptables-save -t nat | grep -E '^-A KUBE-FW.*paiement-prod/api-partenaires'
# Attendu :
# -A KUBE-FW-XXXXXXXXXXXXXXXX -s 10.10.10.21/32 -m comment --comment "paiement-prod/api-partenaires:http loadbalancer IP" -j KUBE-EXT-XXXXXXXXXXXXXXXX
# -A KUBE-FW-XXXXXXXXXXXXXXXX -m comment --comment "other traffic to paiement-prod/api-partenaires:http will be dropped by KUBE-PROXY-FIREWALL"

sudo iptables-save -t filter | grep 'paiement-prod/api-partenaires'
# Attendu, entre autres :
# -A KUBE-PROXY-FIREWALL -d 10.10.10.245/32 -p tcp -m comment --comment "paiement-prod/api-partenaires:http traffic not accepted by KUBE-FW-XXXXXXXXXXXXXXXX" -m tcp --dport 80 -j DROP
```

Depuis votre poste, hors de la liste :

```bash
# Sur votre poste, pas sur le master
curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://10.10.10.245 || echo "refusé, code $?"
# Attendu : 000 puis refusé, code 28
```

kube-proxy applique la liste sur le nœud d'entrée, à l'adresse source du paquet tel qu'il arrive. Derrière un équipement qui fait du SNAT en amont, toutes les sources prennent l'adresse de l'équipement et le filtre ne distingue plus personne.

### 8.2 La porte dérobée du NodePort

Le filtre porte sur l'IP externe. Le NodePort, lui, reste ouvert sur chaque nœud :

```bash
NP=$(kubectl get svc api-partenaires -o jsonpath='{.spec.ports[0].nodePort}')
curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://10.10.10.21:$NP
# Attendu : 200, depuis le master pourtant refusé sur 10.10.10.245
```

N'importe quelle machine qui joint les nœuds contourne `loadBalancerSourceRanges`.

### 8.3 allocateLoadBalancerNodePorts

MetalLB en L2 n'utilise pas les NodePorts : kube-proxy intercepte l'IP externe directement. Supprimez-les :

```bash
kubectl patch svc api-partenaires --type=json -p '[
  {"op":"add","path":"/spec/allocateLoadBalancerNodePorts","value":false},
  {"op":"remove","path":"/spec/ports/0/nodePort"}
]'
# Attendu : service/api-partenaires patched

kubectl get svc api-partenaires
# Attendu : PORT(S) 80/TCP, sans nodePort

curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://10.10.10.21:$NP || echo "fermé, code $?"
# Attendu : 000 puis fermé, code 7

ssh k8s-worker-01 'curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.10.245'
# Attendu : 200, le partenaire passe toujours
```

Passer le champ à `false` ne libère pas un nodePort déjà attribué : il faut aussi le retirer du port, d'où le patch JSON en deux opérations. Dans un manifeste neuf, le champ suffit. Le `healthCheckNodePort` du mode Local reste en place, il ne sert pas au trafic.

Ne retirez les NodePorts que si l'équilibreur n'en a pas besoin. MetalLB et les équilibreurs de cloud qui visent directement les Pods s'en passent, un équilibreur qui vise les nœuds sur leur NodePort tombe.

### 8.4 Un quota sur les adresses

Une équipe qui expose dix Services en `LoadBalancer` vide le pool pour tout le cluster. Le quota de namespace limite le nombre d'adresses, et le nombre de NodePorts :

```bash
kubectl create quota lb-quota --hard=services.loadbalancers=2,services.nodeports=0
# Attendu : resourcequota/lb-quota created

kubectl describe quota lb-quota
# Attendu :
# Resource                Used  Hard
# --------                ----  ----
# services.loadbalancers  1     2
# services.nodeports      0     0

kubectl expose deployment api-paiement --name=api-test --type=LoadBalancer --port=80 --target-port=http
# Attendu : Error from server (Forbidden): services "api-test" is forbidden: exceeded quota: lb-quota, requested: services.nodeports=1, used: services.nodeports=0, limited: services.nodeports=0
```

`api-partenaires` ne compte pour aucun NodePort depuis 8.3. Avec `services.nodeports=0`, le namespace ne peut plus créer de LoadBalancer avec NodePort : la règle de 8.3 devient une politique, pas une bonne intention. Un Service conforme passe :

```bash
kubectl create service loadbalancer api-test --tcp=80:8080 --dry-run=client -o yaml |
  sed 's/^spec:/spec:\n  allocateLoadBalancerNodePorts: false/' | kubectl apply -f -
# Attendu : service/api-test created

kubectl describe quota lb-quota | grep services
# Attendu :
# services.loadbalancers  2     2
# services.nodeports      0     0

kubectl delete svc api-test
kubectl delete quota lb-quota
```

`kubectl create service loadbalancer` prend le nom du Service comme selector (`app=api-test`) : ce Service n'a pas d'endpoints, il ne servait qu'au quota. Le quota est retiré pour la partie 9, qui crée plusieurs Services. En production, il reste.

## Partie 9. Les options d'adressage

### 9.1 Deux Services sur une même IP

Le portail des commerçants a deux entrées, le site sur le port 80 et l'administration sur le port 8443. L'équipe réseau n'a ouvert qu'une adresse, `10.10.10.247`. Deux Services peuvent la partager s'ils portent la même clé de partage et des ports différents :

```bash
cat > portail.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: portail-web
  namespace: paiement-prod
  annotations:
    metallb.io/loadBalancerIPs: 10.10.10.247
    metallb.io/allow-shared-ip: portail-commercants
spec:
  type: LoadBalancer
  selector:
    app: api-paiement
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: v1
kind: Service
metadata:
  name: portail-admin
  namespace: paiement-prod
  annotations:
    metallb.io/loadBalancerIPs: 10.10.10.247
    metallb.io/allow-shared-ip: portail-commercants
spec:
  type: LoadBalancer
  selector:
    app: api-paiement
  ports:
    - name: admin
      port: 8443
      targetPort: http
EOF
kubectl apply -f portail.yaml
sleep 4; kubectl get svc portail-web portail-admin
# Attendu :
# NAME            TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)          AGE
# portail-web     LoadBalancer   10.x.y.z     10.10.10.247   80:3xxxx/TCP     4s
# portail-admin   LoadBalancer   10.x.y.z     10.10.10.247   8443:3xxxx/TCP   4s

curl -s -m 3 http://10.10.10.247/hostname; echo
curl -s -m 3 http://10.10.10.247:8443/hostname; echo
# Attendu : deux réponses api-paiement-...
```

Le même port sur la même IP est refusé :

```bash
sed -e 's/name: portail-admin/name: portail-doublon/' -e 's/port: 8443/port: 80/' portail.yaml | kubectl apply -f -
# Attendu : service/portail-web unchanged, service/portail-doublon created

sleep 3; kubectl describe svc portail-doublon | sed -n '/^Events:/,$p'
# Attendu :
#   Warning  AllocationFailed  ...  Failed to allocate IP for "paiement-prod/portail-doublon": port TCP/80 is already in use on "10.10.10.247"

kubectl delete svc portail-doublon
```

Les Services qui partagent une IP doivent être en `Cluster`, ou en `Local` avec exactement le même selector : en `Local`, l'annonce suit les Pods, et une seule adresse ne peut suivre qu'un jeu de Pods.

### 9.2 Un pool dédié aux flux critiques

Le flux de compensation interbancaire ne doit jamais manquer d'adresse, même si les autres équipes vident `lab-pool`. L'administrateur du cluster lui réserve `10.10.10.251` dans un pool à part, que MetalLB ne distribue que sur demande explicite :

```bash
cat > pool-compensation.yaml <<'EOF'
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: paiement-compensation
  namespace: metallb-system
spec:
  addresses:
    - 10.10.10.251/32
  autoAssign: false
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: paiement-compensation-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - paiement-compensation
EOF
kubectl apply -f pool-compensation.yaml
# Attendu :
# ipaddresspool.metallb.io/paiement-compensation created
# l2advertisement.metallb.io/paiement-compensation-l2 created

kubectl -n metallb-system get ipaddresspools
# Attendu : lab-pool en AUTO ASSIGN true, paiement-compensation en false
```

Sans `L2Advertisement` qui le cite, le pool distribuerait l'adresse sans que personne ne l'annonce. `autoAssign: false` réserve le pool aux Services qui le demandent par son nom :

```bash
cat > compensation.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: compensation
  namespace: paiement-prod
  annotations:
    metallb.io/address-pool: paiement-compensation
spec:
  type: LoadBalancer
  allocateLoadBalancerNodePorts: false
  selector:
    app: api-paiement
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f compensation.yaml
sleep 3; kubectl get svc compensation
# Attendu : EXTERNAL-IP 10.10.10.251, PORT(S) 80/TCP

curl -s -m 3 http://10.10.10.251/hostname; echo
# Attendu : api-paiement-...
```

Le pool a une seule adresse. Un deuxième Service, ou une faute dans le nom du pool :

```bash
sed 's/name: compensation$/name: compensation-2/' compensation.yaml | kubectl apply -f -
sed -e 's/name: compensation$/name: compensation-typo/' -e 's/address-pool: paiement-compensation/address-pool: paiement-compensaton/' compensation.yaml | kubectl apply -f -
sleep 3
kubectl describe svc compensation-2 | sed -n '/^Events:/,$p'
# Attendu : ... Failed to allocate IP for "paiement-prod/compensation-2": no available IPs in pool paiement-compensation

kubectl describe svc compensation-typo | sed -n '/^Events:/,$p'
# Attendu : ... Failed to allocate IP for "paiement-prod/compensation-typo": unknown pool "paiement-compensaton"

kubectl delete svc compensation-2 compensation-typo
```

Les pools MetalLB n'ont pas de droits par namespace : n'importe quel Service qui cite le pool peut prendre son adresse. Pour réserver un pool à un namespace, MetalLB propose `spec.serviceAllocation` dans l'`IPAddressPool`, à combiner avec une revue des annotations.

### 9.3 loadBalancerClass

L'équipe réseau évalue un équilibreur matériel, piloté par son propre contrôleur. Un Service qui lui est destiné porte une `loadBalancerClass`, et MetalLB doit l'ignorer :

```bash
cat > api-f5.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: api-f5
  namespace: paiement-prod
spec:
  type: LoadBalancer
  loadBalancerClass: example.com/f5
  selector:
    app: api-paiement
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -f api-f5.yaml
sleep 4; kubectl get svc api-f5
# Attendu : EXTERNAL-IP <pending>

kubectl get events --field-selector involvedObject.name=api-f5
# Attendu : No resources found in paiement-prod namespace.
```

Aucun événement : aucun contrôleur ne s'est occupé du Service. Ici, ce silence est voulu. Sur un cluster où la classe est mal écrite, le même silence est une panne. La classe est immuable :

```bash
kubectl patch svc api-f5 -p '{"spec":{"loadBalancerClass":null}}'
# Attendu : The Service "api-f5" is invalid: spec.loadBalancerClass: Invalid value: null: may not change once set

kubectl delete svc api-f5
```

Sans `loadBalancerClass`, le Service va au contrôleur par défaut du cluster, ici MetalLB. Une erreur de classe se corrige en supprimant et recréant le Service, donc en perdant son adresse si elle n'est pas fixée.

## Partie 10. Diagnostic

### 10.1 EXTERNAL-IP reste pending

Toutes les causes de `<pending>` rencontrées dans le lab se lisent dans les événements du Service :

| Événement ou symptôme                                    | Cause                                        |
|----------------------------------------------------------|----------------------------------------------|
| `is not allowed in config`                               | IP demandée hors de tout pool                |
| `can't change sharing key` ou `port TCP/80 is already in use` | IP déjà prise, sans clé de partage commune ou sur le même port |
| `no available IPs in pool`                               | pool plein                                   |
| `unknown pool`                                           | faute dans l'annotation `metallb.io/address-pool` |
| aucun événement                                          | `loadBalancerClass` d'un autre contrôleur, ou MetalLB absent |
| `Forbidden` à la création, pas de Service                | quota `services.loadbalancers` ou `services.nodeports` |

Si aucun événement n'apparaît et qu'il n'y a pas de classe, vérifiez que MetalLB a accepté sa propre configuration :

```bash
kubectl -n metallb-system get configurationstates
# Attendu : RESULT Valid pour le controller et pour chacun des 5 speakers
```

Un pool mal écrit, par exemple qui chevauche un autre pool, passe `kubectl apply` puis apparaît ici en `Invalid`, avec un résumé dans `ERRORSUMMARY`. Les journaux du controller contiennent des lignes `"level":"error"` pour chaque attribution refusée : leur nombre ne dit rien, cherchez le nom du Service.

### 10.2 Une IP attribuée qui ne répond pas

Un changement de libellés arrive en production avec une faute dans le selector. Reproduisez-le sur un Service de test :

```bash
kubectl expose deployment api-paiement --name=api-diag --type=LoadBalancer --port=80 --target-port=http
sleep 3
kubectl patch svc api-diag -p '{"spec":{"selector":{"app":"api-paiment"}}}'
sleep 5

kubectl get svc api-diag
# Attendu : une EXTERNAL-IP attribuée, 10.10.10.240

DIAG=$(vip api-diag)
sudo ip neigh flush to $DIAG
curl -sS -m 10 -o /dev/null http://$DIAG || echo "échec, code $?"
# Attendu, après 3 secondes environ :
# curl: (7) Failed to connect to 10.10.10.240 port 80 after 3xxx ms: Could not connect to server
# échec, code 7

ip neigh show $DIAG
# Attendu : 10.10.10.240 dev ens33 FAILED
```

L'IP est là, rien ne répond. `FAILED` : aucune machine n'a répondu à la requête ARP pour cette adresse. Le noyau abandonne après trois tentatives d'une seconde, d'où l'échec en trois secondes. Les trois niveaux, dans l'ordre :

```bash
kubectl describe svc api-diag | sed -n '/^Events:/,$p'
# Attendu : IPAllocated et nodeAssigned, comme pour un Service sain

kubectl -n metallb-system get servicel2statuses | grep -E 'NAME|api-diag'
# Attendu : l'en-tête seul, aucune ligne pour api-diag

kubectl get endpointslices -l kubernetes.io/service-name=api-diag
# Attendu : ENDPOINTS <unset>
```

Les événements sont de l'historique : `nodeAssigned` date d'avant la faute. `servicel2statuses` est l'état présent : MetalLB a retiré l'annonce, car un Service sans endpoint n'a rien à servir.

Le symptôme dépend du cache ARP du client. Un client qui garde en cache la MAC de l'ancien annonceur lui envoie ses paquets, et ce nœud les jette sans répondre : délai dépassé, code 28, jusqu'à l'expiration de l'entrée. Un client sans entrée échoue en trois secondes, code 7. Le même incident donne donc des symptômes différents selon les clients. Depuis votre poste :

```bash
# Sur votre poste, pas sur le master
curl -sS -m 10 -o /dev/null http://10.10.10.240 || echo "échec, code $?"
ip neigh show 10.10.10.240
# Attendu : code 28 si votre poste gardait la MAC de la partie 5, code 7 sinon
```

La correction :

```bash
kubectl patch svc api-diag -p '{"spec":{"selector":{"app":"api-paiement"}}}'
sleep 5
annonceur api-diag
# Attendu : un worker, l'annonce est revenue

curl -s -m 3 http://$DIAG/hostname; echo
# Attendu : api-paiement-...
```

### 10.3 La méthode

| # | Vérification                         | Commande                                                      | Si KO                                       |
|---|--------------------------------------|---------------------------------------------------------------|---------------------------------------------|
| 1 | Une IP est attribuée                 | `kubectl get svc <svc>`                                       | événements du Service, tableau 10.1         |
| 2 | Le Service a des endpoints           | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | selector, sonde de disponibilité         |
| 3 | Un nœud annonce l'IP                 | `kubectl -n metallb-system get servicel2statuses`             | endpoints, labels d'exclusion des nœuds, `L2Advertisement` du pool |
| 4 | L'ARP pointe vers ce nœud            | `ip neigh show <ip>` depuis une machine du réseau             | `FAILED` : aucune annonce ; autre MAC : conflit d'adresse |
| 5 | La source est acceptée               | `kubectl get svc <svc> -o jsonpath='{.spec.loadBalancerSourceRanges}'` | ajouter la source, ou SNAT en amont |
| 6 | L'application répond via la ClusterIP | `curl http://<ClusterIP>` depuis un nœud                     | problème ClusterIP, pas LoadBalancer        |

Tester depuis une machine hors du cluster. Depuis un nœud, l'étape 3 et l'étape 4 sont invisibles, la partie 4.3 l'a montré.

## Vérification finale

```bash
kubectl get svc -o custom-columns='NAME:.metadata.name,EXTERNAL-IP:.status.loadBalancer.ingress[0].ip,PORTS:.spec.ports[*].port,NODEPORTS:.spec.ports[*].nodePort,POLICY:.spec.externalTrafficPolicy,SOURCES:.spec.loadBalancerSourceRanges' --sort-by=.metadata.name
# Attendu :
# NAME              EXTERNAL-IP    PORTS   NODEPORTS   POLICY    SOURCES
# api-diag          10.10.10.240   80      3xxxx       Cluster   <none>
# api-partenaires   10.10.10.245   80      <none>      Local     [10.10.10.21/32]
# compensation      10.10.10.251   80      <none>      Cluster   <none>
# portail-admin     10.10.10.247   8443    3xxxx       Cluster   <none>
# portail-web       10.10.10.247   80      3xxxx       Cluster   <none>

kubectl -n metallb-system get servicel2statuses -o custom-columns='SERVICE:.status.serviceName,NODE:.status.node' --sort-by=.status.serviceName
# Attendu : une ligne par Service, chacun sur un worker

ssh k8s-worker-01 'curl -s -o /dev/null -w "%{http_code}\n" http://10.10.10.245/healthz'
# Attendu : 200
```

## Nettoyage

Le namespace emporte les Services, et libère leurs adresses :

```bash
kubectl delete namespace paiement-prod
# Attendu : namespace "paiement-prod" deleted

kubectl -n metallb-system get ipaddresspool lab-pool -o jsonpath='{.status}{"\n"}'
# Attendu : {"assignedIPv4":0,"assignedIPv6":0,"availableIPv4":11,"availableIPv6":0}
```

Le pool dédié est un objet de `metallb-system`, il ne part pas avec le namespace :

```bash
cd ~/paiement-prod
kubectl delete -f pool-compensation.yaml
# Attendu :
# ipaddresspool.metallb.io "paiement-compensation" deleted from metallb-system namespace
# l2advertisement.metallb.io "paiement-compensation-l2" deleted from metallb-system namespace

kubectl -n metallb-system get ipaddresspools,l2advertisements -o jsonpath='{range .items[*]}{.kind}/{.metadata.name} {.spec}{"\n"}{end}' | diff ~/paiement-prod/metallb-avant.txt - && echo "configuration MetalLB identique"
# Attendu : configuration MetalLB identique

kubectl get nodes -l node.kubernetes.io/exclude-from-external-load-balancers
# Attendu : les 3 masters seulement

kubectl -n metallb-system get servicel2statuses
# Attendu : No resources found in metallb-system namespace.

kubectl config set-context --current --namespace=default
cd ~ && rm -rf ~/paiement-prod
```
