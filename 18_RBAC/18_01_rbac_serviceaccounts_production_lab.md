# Lab 18_01 Les droits d'une équipe, de sa CI et de sa supervision

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation](#partie-0-initialisation)
- [Partie 1. Le chemin d'une requête](#partie-1-le-chemin-dune-requête)
- [Partie 2. Le compte de déploiement de la CI](#partie-2-le-compte-de-déploiement-de-la-ci)
  - [2.1 Le Role et le RoleBinding](#21-le-role-et-le-rolebinding)
  - [2.2 La matrice de droits](#22-la-matrice-de-droits)
  - [2.3 Un token court pour la CI](#23-un-token-court-pour-la-ci)
- [Partie 3. L'application qui lit l'API](#partie-3-lapplication-qui-lit-lapi)
  - [3.1 Un ServiceAccount par application](#31-un-serviceaccount-par-application)
  - [3.2 Le token monté dans le Pod](#32-le-token-monté-dans-le-pod)
  - [3.3 Le ServiceAccount default](#33-le-serviceaccount-default)
  - [3.4 Le token lié à un Pod](#34-le-token-lié-à-un-pod)
  - [3.5 Le token permanent hérité](#35-le-token-permanent-hérité)
- [Partie 4. Une développeuse par certificat](#partie-4-une-développeuse-par-certificat)
  - [4.1 La clé et la demande](#41-la-clé-et-la-demande)
  - [4.2 Approuver et récupérer le certificat](#42-approuver-et-récupérer-le-certificat)
  - [4.3 Un kubeconfig à part](#43-un-kubeconfig-à-part)
  - [4.4 Les droits par groupe](#44-les-droits-par-groupe)
  - [4.5 La voie kubeadm](#45-la-voie-kubeadm)
- [Partie 5. La supervision, ClusterRole et ClusterRoleBinding](#partie-5-la-supervision-clusterrole-et-clusterrolebinding)
- [Partie 6. Une CRD, l'agrégation de view et edit](#partie-6-une-crd-lagrégation-de-view-et-edit)
- [Partie 7. Sous-ressources, noms d'objets et délégation](#partie-7-sous-ressources-noms-dobjets-et-délégation)
  - [7.1 L'astreinte](#71-lastreinte)
  - [7.2 La cheffe d'équipe qui distribue les droits](#72-la-cheffe-déquipe-qui-distribue-les-droits)
  - [7.3 Les droits qui mènent à l'escalade](#73-les-droits-qui-mènent-à-lescalade)
- [Partie 8. Audit et RBAC as code](#partie-8-audit-et-rbac-as-code)
  - [8.1 La revue](#81-la-revue)
  - [8.2 Les manifestes RBAC dans Git](#82-les-manifestes-rbac-dans-git)
- [Partie 9. Dépannage](#partie-9-dépannage)
  - [9.1 Quatre comptes sans droits](#91-quatre-comptes-sans-droits)
  - [9.2 Changer le rôle d'un binding](#92-changer-le-rôle-dun-binding)
- [Partie 10. Simulation d'examen](#partie-10-simulation-dexamen)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- lire le chemin d'une requête vers l'API et distinguer un 401 d'un 403 ;
- créer ServiceAccount, Role, ClusterRole et bindings en impératif et en YAML, et choisir la portée ;
- prouver des droits avec `kubectl auth can-i`, un cas permis et un cas interdit à chaque fois, rejoués par une matrice ;
- appeler l'API depuis un Pod, lire ce que contient son token, couper le montage quand l'application n'en a pas besoin ;
- donner à une CI un token court, et retrouver les tokens permanents qui traînent ;
- créer un accès nominatif par certificat, dans un kubeconfig séparé, avec les droits portés par le groupe ;
- étendre `view` et `edit` à une CRD par agrégation ;
- limiter une règle à une sous-ressource ou à un objet nommé, et déléguer la distribution de droits sans risque d'escalade ;
- auditer les droits d'un cluster, appliquer RBAC depuis des fichiers, et dépanner un binding qui ne donne rien.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`), `sudo` sans mot de passe (parties 1 et 4) |
| Kubernetes            | v1.37.4, kubeadm, autorisation `Node,RBAC`                              |
| API server            | `https://10.10.10.11:6443`                                              |
| Namespaces du lab     | `boutique-dev`, `boutique-prod`, `plateforme-ci`, `plateforme-supervision`, puis `exam-rbac` |
| Objets de niveau cluster | ClusterRoles `lab18-supervision`, `lab18-promotions-lecture`, `lab18-promotions-ecriture`, `lab18-delegation`, `deployment-clusterrole`, ClusterRoleBinding `lab18-supervision`, CRD `promotions.boutique.example.com`, CSR `lab18-alice` |
| Répertoire de travail | `~/rbac-lab`                                                             |
| Images                | `nginx:1.27` (contient `curl`), `nginx:1.28`                             |
| Outils                | `openssl`, `jq`, `base64`, `curl` sur `k8s-master-01`                    |
| Durée                 | 150 minutes environ                                                      |

Les noms sont fixes : un participant à la fois sur ce cluster. Avant de commencer, `kubectl get namespaces` ne doit montrer aucun des namespaces du lab.

Parcours court, pour un créneau de 20 minutes : parties 0, 2 et 10, puis le nettoyage. Les autres parties se font ensuite dans l'ordre, chacune s'appuie sur la précédente.

Scénario : la boutique en ligne tourne dans `boutique-dev` et `boutique-prod`. L'équipe plateforme héberge la CI dans `plateforme-ci` et la supervision dans `plateforme-supervision`. Jusqu'ici, tout le monde utilisait `admin.conf`. Vous mettez en place des accès nominatifs et minimaux.

| Exigence                                                                  | Réponse Kubernetes                                  | Partie |
|---------------------------------------------------------------------------|-----------------------------------------------------|--------|
| La CI déploie en dev et en prod, sans lire les Secrets ni rien supprimer  | ServiceAccount, Role par namespace, token court     | 2      |
| L'application `catalogue` lit ses ConfigMaps par l'API, rien d'autre      | ServiceAccount dédié, token monté, `default` sans token | 3  |
| Les développeurs modifient la dev et lisent la prod, Secrets de prod exclus | certificat, groupe, `edit` et `view` par RoleBinding | 4   |
| La supervision lit nœuds, volumes et Pods de tout le cluster              | ClusterRole et ClusterRoleBinding, `nonResourceURLs` | 5     |
| Les développeurs gèrent les promotions, une ressource maison              | CRD et ClusterRoles agrégés                         | 6      |
| L'astreinte lit les logs et entre dans les Pods de prod, et bascule le mode maintenance | `pods/log`, `pods/exec`, `resourceNames` | 7   |
| La cheffe d'équipe donne `view`, `edit` ou `admin` en dev, rien de plus    | `bind` limité par `resourceNames`                   | 7      |

## Partie 0. Initialisation

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl auth whoami
# Attendu :
# ATTRIBUTE                                           VALUE
# Username                                            kubernetes-admin
# Groups                                              [kubeadm:cluster-admins system:authenticated]
# Extra: authentication.kubernetes.io/credential-id   [X509SHA256=<empreinte du certificat>]
```

Vous êtes `kubernetes-admin`, membre de `kubeadm:cluster-admins`. Si `Groups` contient `system:masters`, votre kubeconfig vient de `super-admin.conf` : repassez sur une copie de `admin.conf`, la partie 1 montre pourquoi.

L'état du cluster avant le lab. RBAC laisse des restes de niveau cluster qu'aucune suppression de namespace n'emporte : ClusterRoles, ClusterRoleBindings, CSR, CRDs. On les relève, avec le nombre de règles de `view`, `edit` et `admin`, que la partie 6 fera grossir.

```bash
mkdir -p ~/rbac-lab/rbac && cd ~/rbac-lab
etat() {   # objets de niveau cluster et taille des rôles agrégés
  kubectl get namespaces,clusterroles,clusterrolebindings,csr,crd -o name
  for r in view edit admin; do
    echo "regles/$r $(kubectl get clusterrole $r -o json | jq '.rules | length')"
  done
}
etat | sort > etat-avant.txt
grep regles etat-avant.txt
# Attendu :
# regles/admin 30
# regles/edit 28
# regles/view 13
```

L'application, la même dans les deux environnements : un Deployment `vitrine`, sa configuration, et un Secret que personne hors de l'équipe ne doit lire.

```bash
for ns in boutique-dev boutique-prod; do
  kubectl create namespace $ns
  kubectl create deployment vitrine -n $ns --image=nginx:1.27
  kubectl create configmap vitrine-config -n $ns --from-literal=maintenance=off
  kubectl create secret generic vitrine-db -n $ns --from-literal=motdepasse=secret-$ns
done
kubectl create namespace plateforme-ci
kubectl create namespace plateforme-supervision
kubectl rollout status deployment/vitrine -n boutique-dev
kubectl rollout status deployment/vitrine -n boutique-prod
# Attendu : deployment "vitrine" successfully rolled out, deux fois
```

L'adresse de l'API et la CA du cluster, lues dans votre kubeconfig. Deux outils servent tout le lab : `jwt` décode la partie centrale d'un token, `kjeton` lance `kubectl` avec un token et rien d'autre, sans kubeconfig, comme le ferait une CI.

```bash
API=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > ca.crt
echo $API
# Attendu : https://10.10.10.11:6443

jwt() {     # jwt <token> [filtre jq] : décode la charge utile du JWT
  local p; p=$(cut -d. -f2 <<<"$1" | tr '_-' '/+')
  while [ $(( ${#p} % 4 )) -ne 0 ]; do p="$p="; done
  base64 -d <<<"$p" | jq "${2:-.}"
}
kjeton() {  # kjeton <token> <arguments kubectl> : kubectl avec ce seul token
  local t=$1; shift
  kubectl --kubeconfig=/dev/null --server="$API" --certificate-authority="$HOME/rbac-lab/ca.crt" --token="$t" "$@"
}
```

## Partie 1. Le chemin d'une requête

Une requête passe par l'authentification (qui es-tu ?), l'autorisation (as-tu le droit ?), puis l'admission (la requête est-elle conforme ?). Un échec d'authentification rend 401, un échec d'autorisation 403. On provoque les deux avec `curl`.

```bash
curl -s --cacert ca.crt -H "Authorization: Bearer jeton-invalide" $API/api/v1/namespaces | jq -c '{code, message}'
# Attendu : {"code":401,"message":"Unauthorized"}

curl -s --cacert ca.crt $API/api/v1/namespaces | jq -c '{code, message}'
# Attendu : {"code":403,"message":"namespaces is forbidden: User \"system:anonymous\" cannot list resource \"namespaces\" in API group \"\" at the cluster scope"}

kjeton jeton-invalide get pods
# Attendu : error: You must be logged in to the server (Unauthorized)
```

Un token faux est rejeté avant RBAC. Sans en-tête du tout, la requête passe l'authentification sous le nom `system:anonymous` : l'accès anonyme est actif avec kubeadm, et RBAC le refuse ensuite. Un 401 se corrige du côté de l'identité (certificat, token, kubeconfig), un 403 du côté des droits.

L'anonyme reçoit quand même la découverte publique, par un binding fourni par Kubernetes :

```bash
curl -s --cacert ca.crt $API/livez; echo
# Attendu : ok
kubectl get clusterrolebinding system:public-info-viewer -o jsonpath='{.subjects[*].name}{"\n"}'
# Attendu : system:authenticated system:unauthenticated
```

Les modules d'autorisation de l'API server, interrogés dans l'ordre :

```bash
sudo grep -E 'authorization-mode|service-account-issuer' /etc/kubernetes/manifests/kube-apiserver.yaml
# Attendu :
#     - --authorization-mode=Node,RBAC
#     - --service-account-issuer=https://kubernetes.default.svc.cluster.local
```

`Node` limite chaque kubelet aux objets de ses propres Pods, `RBAC` applique les rôles. RBAC ne refuse jamais : il autorise ou passe la main. Quand aucun module n'autorise, la requête est refusée. Il n'existe pas de règle « deny », on retire un droit en retirant la règle ou le binding qui le donne.

Kubernetes ne stocke aucun utilisateur. Un humain est authentifié par un certificat client signé par la CA du cluster ou par un fournisseur OIDC. Du certificat, l'API ne retient que deux choses : le `CN` devient le nom, chaque `O` un groupe. Les deux kubeconfigs que kubeadm a écrits sur ce nœud :

```bash
for f in admin.conf super-admin.conf; do
  echo "$f : $(sudo grep client-certificate-data /etc/kubernetes/$f | awk '{print $2}' | base64 -d | openssl x509 -noout -subject)"
done
# Attendu :
# admin.conf : subject=O=kubeadm:cluster-admins, CN=kubernetes-admin
# super-admin.conf : subject=O=system:masters, CN=kubernetes-super-admin
```

`admin.conf` doit ses droits à un ClusterRoleBinding, que l'on peut supprimer. `super-admin.conf` porte le groupe `system:masters`, que l'API server laisse passer avant même RBAC :

```bash
kubectl describe clusterrolebinding kubeadm:cluster-admins
# Attendu :
# Name:         kubeadm:cluster-admins
# Labels:       <none>
# Annotations:  <none>
# Role:
#   Kind:  ClusterRole
#   Name:  cluster-admin
# Subjects:
#   Kind   Name                    Namespace
#   ----   ----                    ---------
#   Group  kubeadm:cluster-admins
```

Supprimer un binding ne retire rien à `system:masters`. Seule l'expiration du certificat ou un changement de CA met fin à cet accès. En production, `super-admin.conf` reste sous clé, son usage est tracé, et `admin.conf` n'est jamais distribué : chaque personne reçoit un accès nominatif, comme en partie 4.

## Partie 2. Le compte de déploiement de la CI

La CI tourne dans `plateforme-ci`. Elle crée et met à jour le Deployment `vitrine` en dev et en prod, le met à l'échelle, gère Services et ConfigMaps. Elle ne lit pas les Secrets et ne supprime rien.

### 2.1 Le Role et le RoleBinding

L'identité :

```bash
kubectl create serviceaccount deployer -n plateforme-ci
# Attendu : serviceaccount/deployer created
```

Le Role vit dans le namespace où s'appliquent les droits, pas dans celui du ServiceAccount. Un Role par namespace cible, chacun avec son RoleBinding, générés par `kubectl create --dry-run=client -o yaml` : pas de faute d'indentation, et `kubectl` trouve seul le groupe d'API de chaque ressource. Les fichiers vont dans `rbac/`, le dossier qui serait versionné dans Git.

```bash
for ns in boutique-dev boutique-prod; do
  kubectl create role deployer -n $ns --verb=get,list,watch,create,update,patch \
    --resource=deployments.apps,deployments.apps/scale,services,configmaps \
    --dry-run=client -o yaml > rbac/$ns-role-deployer.yaml
  kubectl create rolebinding deployer -n $ns --role=deployer \
    --serviceaccount=plateforme-ci:deployer --dry-run=client -o yaml > rbac/$ns-rolebinding-deployer.yaml
done
cat rbac/boutique-dev-role-deployer.yaml
```

Deux règles : `apiGroups: [""]`, le groupe core, pour `services` et `configmaps`, et `apps` pour `deployments` et sa sous-ressource `deployments/scale`, que `kubectl scale` utilise. Pas de `delete` : un pipeline qui supprime se fait par une identité distincte, revue à part.

```bash
kubectl apply -f rbac/
# Attendu :
# role.rbac.authorization.k8s.io/deployer created
# rolebinding.rbac.authorization.k8s.io/deployer created
# role.rbac.authorization.k8s.io/deployer created
# rolebinding.rbac.authorization.k8s.io/deployer created

kubectl get rolebinding deployer -n boutique-prod -o wide
```

La colonne `SERVICEACCOUNTS` montre `plateforme-ci/deployer`. La forme du sujet change selon l'outil : `--serviceaccount=plateforme-ci:deployer` à la création du binding, `system:serviceaccount:plateforme-ci:deployer` pour `--as` et dans les messages d'erreur.

### 2.2 La matrice de droits

Un droit se prouve, il ne se déduit pas d'un YAML. Les exigences deviennent un fichier, une ligne par test : `yes` doit être accordé, `no` refusé. Chaque `yes` a un voisin `no`, même identité avec un autre verbe, une autre ressource ou un autre namespace.

Format d'une ligne : attendu, identité, verbe, ressource, namespace (`-` pour une ressource de niveau cluster), sous-ressource facultative. L'identité s'écrit `sa:<namespace>:<nom>` pour un ServiceAccount, `<nom>@<groupe>` pour un utilisateur et son groupe, `<nom>` seul pour un utilisateur sans groupe.

```bash
cat > droits.txt <<'EOF'
# attendu identité                    verbe   ressource     namespace      sous-ressource
yes  sa:plateforme-ci:deployer     patch   deployments   boutique-dev
yes  sa:plateforme-ci:deployer     create  deployments   boutique-prod
yes  sa:plateforme-ci:deployer     update  deployments   boutique-prod  scale
yes  sa:plateforme-ci:deployer     create  configmaps    boutique-dev
no   sa:plateforme-ci:deployer     delete  deployments   boutique-dev
no   sa:plateforme-ci:deployer     get     secrets       boutique-dev
no   sa:plateforme-ci:deployer     create  deployments   plateforme-ci
no   sa:plateforme-ci:default      list    pods          plateforme-ci
EOF
```

Le banc rejoue la matrice avec `kubectl auth can-i`, qui répond `yes` ou `no` sans rien exécuter. `--as` emprunte l'identité testée : votre compte a le verbe `impersonate`, que `cluster-admin` contient. Pour une ressource de niveau cluster, le banc passe `-A` et jamais `-n` : la partie 5 montre le faux `yes` que donne `-n`.

```bash
verifier() {   # rejoue ~/rbac-lab/droits.txt
  local att qui verbe res ns sous obt r pass=0 total=0
  local -a as portee
  while read -r att qui verbe res ns sous; do
    case "$att" in ""|\#*) continue ;; esac
    case "$qui" in
      sa:*) as=(--as="system:serviceaccount:${qui#sa:}") ;;
      *@*)  as=(--as="${qui%@*}" --as-group="${qui#*@}") ;;
      *)    as=(--as="$qui") ;;
    esac
    if [ "$ns" = "-" ]; then portee=(-A); else portee=(-n "$ns"); fi
    case "$res" in /*) portee=() ;; esac
    [ -n "$sous" ] && portee+=(--subresource="$sous")
    obt=$(kubectl auth can-i "$verbe" "$res" "${portee[@]}" "${as[@]}" 2>/dev/null)
    total=$((total+1))
    if [ "$att" = "$obt" ]; then r=PASS; pass=$((pass+1)); else r=ECHEC; fi
    printf "%-5s %-3s %-3s  %-36s %-6s %-32s %s\n" "$r" "$att" "$obt" "$qui" "$verbe" "$res${sous:+ ($sous)}" "$ns"
  done < ~/rbac-lab/droits.txt
  echo "$pass PASS sur $total"
}
verifier
# Attendu : 8 lignes PASS, puis 8 PASS sur 8
```

Le ServiceAccount `default` de `plateforme-ci` n'a rien : chaque namespace en reçoit un, sans aucun droit au-delà de la découverte de l'API.

La vue d'ensemble des droits d'une identité dans un namespace :

```bash
kubectl auth can-i --list -n boutique-dev --as=system:serviceaccount:plateforme-ci:deployer
```

Les deux règles du Role, plus ce que tout compte authentifié reçoit : les `self*reviews` (`auth whoami`, `auth can-i` sur soi-même), les `clustertrustbundles` en lecture, et les URLs de découverte, certaines en double parce que deux ClusterRoles fournis les donnent. `--list` répond pour un namespace : il ne dit rien de ce que l'identité peut faire ailleurs.

### 2.3 Un token court pour la CI

La CI tourne hors du cluster. Elle reçoit un token signé à la demande, limité dans le temps, stocké nulle part :

```bash
T=$(kubectl create token deployer -n plateforme-ci --duration=15m)
jwt "$T" '{iss, aud, sub, duree: (.exp - .iat)}'
# Attendu :
# {
#   "iss": "https://kubernetes.default.svc.cluster.local",
#   "aud": [
#     "https://kubernetes.default.svc.cluster.local"
#   ],
#   "sub": "system:serviceaccount:plateforme-ci:deployer",
#   "duree": 900
# }

kubectl create token deployer -n plateforme-ci --duration=5m
# Attendu : error: failed to create token: TokenRequest.authentication.k8s.io "" is invalid: spec.expirationSeconds: Invalid value: 300: may not specify a duration less than 10 minutes
```

Dix minutes au minimum, une heure par défaut. La durée accordée peut être plus courte que celle demandée si l'API server a un plafond (`--service-account-max-token-expiration`, absent ici).

La CI déploie avec ce seul token :

```bash
kjeton "$T" set image deployment/vitrine nginx=nginx:1.28 -n boutique-dev
# Attendu : deployment.apps/vitrine image updated
kjeton "$T" rollout status deployment/vitrine -n boutique-dev
# Attendu : deployment "vitrine" successfully rolled out

kjeton "$T" get secrets -n boutique-dev
# Attendu : Error from server (Forbidden): secrets is forbidden: User "system:serviceaccount:plateforme-ci:deployer" cannot list resource "secrets" in API group "" in the namespace "boutique-dev"

kjeton "$T" delete deployment vitrine -n boutique-dev
# Attendu : Error from server (Forbidden): deployments.apps "vitrine" is forbidden: User "system:serviceaccount:plateforme-ci:deployer" cannot delete resource "deployments" in API group "apps" in the namespace "boutique-dev"
```

La CI ne lit pas les Secrets par l'API. Elle peut pourtant écrire un Deployment dont le Pod monte un Secret, ou tourne sous un autre ServiceAccount du namespace : créer des workloads, c'est disposer de tout ce que le namespace contient. RBAC dit qui crée un Pod. Ce que le Pod a le droit d'être, c'est Pod Security et les politiques d'admission qui le décident.

## Partie 3. L'application qui lit l'API

`catalogue`, en dev, recharge sa configuration en lisant ses ConfigMaps par l'API. Elle n'a besoin de rien d'autre.

### 3.1 Un ServiceAccount par application

Un ServiceAccount par application, jamais `default`, jamais partagé entre deux applications. En YAML cette fois, tel qu'il serait livré avec l'application :

```bash
cat > 30-catalogue.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: catalogue
  namespace: boutique-dev
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: lecture-config
  namespace: boutique-dev
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: catalogue-lecture-config
  namespace: boutique-dev
subjects:
- kind: ServiceAccount
  name: catalogue
  namespace: boutique-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: lecture-config
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  namespace: boutique-dev
spec:
  replicas: 1
  selector:
    matchLabels: {app: catalogue}
  template:
    metadata:
      labels: {app: catalogue}
    spec:
      serviceAccountName: catalogue
      containers:
      - {name: nginx, image: nginx:1.27}
EOF
kubectl apply -f 30-catalogue.yaml
kubectl rollout status deployment/catalogue -n boutique-dev
```

Dans un sujet de type `ServiceAccount`, le champ `namespace` est obligatoire et pas d'`apiGroup`. Pour `User` et `Group`, c'est l'inverse : `apiGroup: rbac.authorization.k8s.io`, pas de namespace.

L'appel que ferait une bibliothèque cliente, fait à la main avec `curl` depuis le Pod. `appel` renvoie le code HTTP :

```bash
appel() {   # appel <deployment> <chemin> : code HTTP d'un appel fait avec le token monté dans le Pod
  kubectl exec -n boutique-dev deploy/"$1" -- sh -c '
    SA=/var/run/secrets/kubernetes.io/serviceaccount
    curl -s -o /dev/null -w "%{http_code}\n" --cacert $SA/ca.crt \
      -H "Authorization: Bearer $(cat $SA/token)" https://kubernetes.default.svc'"$2"
}
appel catalogue /api/v1/namespaces/boutique-dev/configmaps
# Attendu : 200
appel catalogue /api/v1/namespaces/boutique-dev/secrets
# Attendu : 403
appel catalogue /api/v1/namespaces/boutique-prod/configmaps
# Attendu : 403
```

Le corps d'un refus, tel que l'application le reçoit :

```bash
kubectl exec -n boutique-dev deploy/catalogue -- sh -c '
  SA=/var/run/secrets/kubernetes.io/serviceaccount
  curl -s --cacert $SA/ca.crt -H "Authorization: Bearer $(cat $SA/token)" \
    https://kubernetes.default.svc/api/v1/namespaces/boutique-dev/secrets' | jq -c '{code, reason, message}'
# Attendu : {"code":403,"reason":"Forbidden","message":"secrets is forbidden: User \"system:serviceaccount:boutique-dev:catalogue\" cannot list resource \"secrets\" in API group \"\" in the namespace \"boutique-dev\""}
```

Les lignes de la matrice :

```bash
cat >> droits.txt <<'EOF'
yes  sa:boutique-dev:catalogue     watch   configmaps    boutique-dev
no   sa:boutique-dev:catalogue     get     secrets       boutique-dev
no   sa:boutique-dev:catalogue     list    configmaps    boutique-prod
no   sa:boutique-dev:default       list    configmaps    boutique-dev
EOF
verifier | tail -5
# Attendu : 4 lignes PASS, puis 12 PASS sur 12
```

### 3.2 Le token monté dans le Pod

L'admission ServiceAccount a ajouté au Pod un volume projeté `kube-api-access-<suffixe>` : le token, la CA du cluster tirée du ConfigMap `kube-root-ca.crt`, et le namespace par l'API downward.

```bash
kubectl exec -n boutique-dev deploy/catalogue -- ls /var/run/secrets/kubernetes.io/serviceaccount
# Attendu :
# ca.crt
# namespace
# token

kubectl get pod -n boutique-dev -l app=catalogue -o jsonpath='{.items[0].spec.volumes[0].projected.sources[0]}{"\n"}'
# Attendu : {"serviceAccountToken":{"expirationSeconds":3607,"path":"token"}}
```

Le kubelet demande un token de 3607 secondes. Ce que l'API server lui a signé :

```bash
TP=$(kubectl exec -n boutique-dev deploy/catalogue -- cat /var/run/secrets/kubernetes.io/serviceaccount/token)
jwt "$TP" '{sub, pod: ."kubernetes.io".pod.name, duree: (.exp - .iat), alerte_apres: (."kubernetes.io".warnafter - .iat)}'
# Attendu :
# {
#   "sub": "system:serviceaccount:boutique-dev:catalogue",
#   "pod": "catalogue-<suffixe>",
#   "duree": 31536000,
#   "alerte_apres": 3607
# }
```

Un an de validité, et une date d'alerte à une heure. L'API server prolonge les tokens montés (`--service-account-extend-token-expiration`, actif par défaut) pour ne pas casser les vieux clients qui lisent le fichier une seule fois. Le kubelet, lui, réécrit le fichier avant l'heure, et l'API server signale tout usage d'un token après sa date `warnafter`. Une application correcte relit le fichier : les bibliothèques clientes officielles le font. Le token est lié au Pod, `pod` le montre, et meurt avec lui.

### 3.3 Le ServiceAccount default

`vitrine` n'appelle pas l'API. Elle tourne sous `default`, et reçoit quand même un token :

```bash
kubectl exec -n boutique-dev deploy/vitrine -- ls /var/run/secrets/kubernetes.io/serviceaccount
# Attendu :
# ca.crt
# namespace
# token

appel vitrine /api/v1/namespaces/boutique-dev/configmaps
# Attendu : 403
```

Le token de `default` authentifie, il n'autorise rien. Il suffit pourtant qu'un jour quelqu'un lie un rôle à `default` pour que tous les Pods du namespace en profitent. Un token inutile, c'est une identité à voler dans un conteneur compromis. On coupe le montage au niveau du ServiceAccount :

```bash
kubectl patch serviceaccount default -n boutique-dev -p '{"automountServiceAccountToken": false}'
# Attendu : serviceaccount/default patched

kubectl run sans-jeton -n boutique-dev --image=nginx:1.27
kubectl wait --for=condition=Ready pod/sans-jeton -n boutique-dev --timeout=60s
kubectl exec -n boutique-dev sans-jeton -- ls /var/run/secrets/kubernetes.io/serviceaccount
# Attendu :
# ls: cannot access '/var/run/secrets/kubernetes.io/serviceaccount': No such file or directory
# command terminated with exit code 2
```

Le réglage s'applique aux Pods créés ensuite. `vitrine` garde son token jusqu'à son prochain redémarrage :

```bash
kubectl rollout restart deployment/vitrine -n boutique-dev
kubectl rollout status deployment/vitrine -n boutique-dev
kubectl delete pod sans-jeton -n boutique-dev
```

Un Pod peut redemander le montage avec `automountServiceAccountToken: true` dans sa spec : la valeur du Pod l'emporte sur celle du ServiceAccount. Le ServiceAccount d'un Pod ne change pas après sa création : on change le template du Deployment, qui recrée les Pods.

### 3.4 Le token lié à un Pod

`kubectl create token --bound-object-kind=Pod` signe un token qui ne vaut que tant que ce Pod existe. Utile pour confier un accès à un outil le temps d'une intervention sur un Pod :

```bash
POD=$(kubectl get pod -n boutique-dev -l app=catalogue -o jsonpath='{.items[0].metadata.name}')
TL=$(kubectl create token catalogue -n boutique-dev --bound-object-kind=Pod --bound-object-name=$POD --duration=10m)
jwt "$TL" '{sub, pod: ."kubernetes.io".pod.name}'
kjeton "$TL" get configmaps -n boutique-dev -o name
# Attendu :
# configmap/kube-root-ca.crt
# configmap/vitrine-config

kubectl delete pod $POD -n boutique-dev
sleep 15
kjeton "$TL" get configmaps -n boutique-dev -o name
# Attendu : error: You must be logged in to the server (Unauthorized)
```

Le `sleep 15` n'est pas décoratif. L'API server garde en cache une authentification réussie une dizaine de secondes : un token déjà utilisé reste accepté ce temps-là après la suppression du Pod.

### 3.5 Le token permanent hérité

Avant la v1.24, chaque ServiceAccount recevait un Secret contenant un token sans expiration. On peut encore en créer un à la main, et un cluster ancien mis à jour en contient souvent :

```bash
cat > 31-jeton-permanent.yaml <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: catalogue-jeton
  namespace: boutique-dev
  annotations:
    kubernetes.io/service-account.name: catalogue
type: kubernetes.io/service-account-token
EOF
kubectl apply -f 31-jeton-permanent.yaml
sleep 3
TS=$(kubectl get secret catalogue-jeton -n boutique-dev -o jsonpath='{.data.token}' | base64 -d)
jwt "$TS" '{iss, sub, exp}'
# Attendu :
# {
#   "iss": "kubernetes/serviceaccount",
#   "sub": "system:serviceaccount:boutique-dev:catalogue",
#   "exp": null
# }

kjeton "$TS" get configmaps -n boutique-dev -o name
# Attendu : configmap/kube-root-ca.crt et configmap/vitrine-config
```

Pas d'`exp` : ce token vaut tant que le Secret existe. Quiconque lit les Secrets du namespace le récupère, c'est la raison pour laquelle `view` ne donne pas les Secrets. L'inventaire, avec le label que l'API server pose au premier usage du token :

```bash
kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token -L kubernetes.io/legacy-token-last-used
```

Un token hérité inutilisé depuis un an est marqué invalide (label `kubernetes.io/legacy-token-invalid-since`), puis supprimé un an plus tard. On n'attend pas : on supprime le Secret, le token meurt avec lui.

```bash
kubectl delete secret catalogue-jeton -n boutique-dev
sleep 15
kjeton "$TS" get configmaps -n boutique-dev -o name
# Attendu : error: You must be logged in to the server (Unauthorized)
```

## Partie 4. Une développeuse par certificat

Alice rejoint l'équipe. Elle reçoit un accès nominatif par certificat client, dans le groupe `boutique-devs` : les droits seront donnés au groupe, jamais à la personne.

### 4.1 La clé et la demande

Côté Alice, sur son poste. La clé privée ne le quitte pas :

```bash
openssl genrsa -out alice.key 3072
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice/O=boutique-devs"
openssl req -in alice.csr -noout -subject
# Attendu : subject=CN=alice, O=boutique-devs
```

`CN` sera le nom d'utilisateur, `O` le groupe. Plusieurs `O` donnent plusieurs groupes.

### 4.2 Approuver et récupérer le certificat

Côté administrateur. La demande devient un objet de l'API, `CertificateSigningRequest`, signé par la CA du cluster pour l'authentification client :

```bash
cat > 40-csr-alice.yaml <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: lab18-alice
spec:
  request: $(base64 -w0 alice.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 7200
  usages:
  - client auth
EOF
kubectl apply -f 40-csr-alice.yaml
kubectl get csr lab18-alice
# Attendu :
# NAME          AGE   SIGNERNAME                            REQUESTOR          REQUESTEDDURATION   CONDITION
# lab18-alice   0s    kubernetes.io/kube-apiserver-client   kubernetes-admin   120m                Pending
```

Avant d'approuver, on lit ce que l'on signe : le sujet dans la demande, pas dans le nom de l'objet.

```bash
kubectl get csr lab18-alice -o jsonpath='{.spec.request}' | base64 -d | openssl req -noout -subject
# Attendu : subject=CN=alice, O=boutique-devs

kubectl certificate approve lab18-alice
sleep 2
kubectl get csr lab18-alice
# Attendu : CONDITION Approved,Issued

kubectl get csr lab18-alice -o jsonpath='{.status.certificate}' | base64 -d > alice.crt
openssl x509 -in alice.crt -noout -subject -issuer -startdate -enddate; date -u '+maintenant=%b %d %H:%M:%S %Y GMT'
# Attendu :
# subject=O=boutique-devs, CN=alice
# issuer=CN=kubernetes
# notBefore=<maintenant moins 5 minutes>
# notAfter=<maintenant plus 2 heures>
# maintenant=<date et heure UTC>
```

Émetteur `CN=kubernetes`, la CA du cluster. Le début de validité est antidaté de 5 minutes, pour les horloges en retard, et la fin tombe deux heures après la signature. Kubernetes ne gère pas de révocation : ce certificat restera valide jusqu'à sa date de fin, quoi qu'on fasse. D'où des durées courtes, et OIDC dès qu'il y a un annuaire d'entreprise.

L'approbation est un droit sensible : approuver une CSR pour ce signataire, c'est fabriquer une identité au nom de son choix. L'API refuse seulement le groupe `system:masters` pour ce signataire.

### 4.3 Un kubeconfig à part

Le kubeconfig d'Alice est un fichier séparé. On ne touche pas au vôtre :

```bash
KA=~/rbac-lab/alice.kubeconfig
kubectl config set-cluster formation --server=$API --certificate-authority=ca.crt --embed-certs=true --kubeconfig=$KA
kubectl config set-credentials alice --client-key=alice.key --client-certificate=alice.crt --embed-certs=true --kubeconfig=$KA
kubectl config set-context alice@formation --cluster=formation --user=alice --namespace=boutique-dev --kubeconfig=$KA
kubectl config use-context alice@formation --kubeconfig=$KA
# Attendu :
# Cluster "formation" set.
# User "alice" set.
# Context "alice@formation" created.
# Switched to context "alice@formation".

kubectl --kubeconfig=$KA auth whoami
# Attendu :
# ATTRIBUTE                                           VALUE
# Username                                            alice
# Groups                                              [boutique-devs system:authenticated]
# Extra: authentication.kubernetes.io/credential-id   [X509SHA256=<empreinte du certificat>]

kubectl --kubeconfig=$KA get pods
# Attendu : Error from server (Forbidden): pods is forbidden: User "alice" cannot list resource "pods" in API group "" in the namespace "boutique-dev"
```

Alice est authentifiée, pas de 401. Elle n'a aucun droit, d'où le 403. `--embed-certs=true` met clé et certificats dans le fichier : il se transmet seul, et se protège comme un mot de passe.

Un refus se lit en cinq morceaux, chacun pointe un champ à vérifier :

| Morceau du message             | Champ à vérifier                                  |
|--------------------------------|---------------------------------------------------|
| `User "alice"`                 | `subjects` du binding, comparé à `auth whoami`    |
| `cannot list`                  | `verbs` du rôle                                   |
| `resource "pods"`              | `resources`, et la sous-ressource                 |
| `in API group ""`              | `apiGroups`                                        |
| `in the namespace "boutique-dev"` | namespace du binding                           |

### 4.4 Les droits par groupe

Les développeurs modifient la dev et lisent la prod. Les ClusterRoles fournis `edit` et `view`, liés par RoleBinding, donc limités au namespace du binding :

```bash
kubectl create rolebinding devs-edit -n boutique-dev --clusterrole=edit --group=boutique-devs
kubectl create rolebinding devs-view -n boutique-prod --clusterrole=view --group=boutique-devs

kubectl --kubeconfig=$KA get pods
# Attendu : les Pods catalogue et vitrine de boutique-dev
kubectl --kubeconfig=$KA scale deployment vitrine --replicas=2
# Attendu : deployment.apps/vitrine scaled
kubectl --kubeconfig=$KA get secret vitrine-db -o jsonpath='{.data.motdepasse}' | base64 -d; echo
# Attendu : secret-boutique-dev

kubectl --kubeconfig=$KA get pods -n boutique-prod
# Attendu : le Pod vitrine de boutique-prod
kubectl --kubeconfig=$KA scale deployment vitrine --replicas=2 -n boutique-prod
# Attendu : Error from server (Forbidden): deployments.apps "vitrine" is forbidden: User "alice" cannot patch resource "deployments/scale" in API group "apps" in the namespace "boutique-prod"
kubectl --kubeconfig=$KA get secrets -n boutique-prod
# Attendu : Error from server (Forbidden): secrets is forbidden: User "alice" cannot list resource "secrets" in API group "" in the namespace "boutique-prod"
kubectl --kubeconfig=$KA get rolebindings
# Attendu : Error from server (Forbidden): rolebindings.rbac.authorization.k8s.io is forbidden: User "alice" cannot list resource "rolebindings" in API group "rbac.authorization.k8s.io" in the namespace "boutique-dev"
```

Les nuances des rôles fournis. `view` ne lit ni les Secrets ni RBAC. `edit` lit les Secrets et lance un Pod sous n'importe quel ServiceAccount du namespace, dont il hérite ainsi les droits ; il ne voit pas RBAC. `admin` gère aussi Roles et RoleBindings du namespace, dans la limite de ses propres droits : c'est le rôle du responsable d'équipe.

Le banc teste Alice par son nom et son groupe. Sans le groupe, elle n'a rien :

```bash
cat >> droits.txt <<'EOF'
yes  alice@boutique-devs           create  deployments   boutique-dev
yes  alice@boutique-devs           get     secrets       boutique-dev
yes  alice@boutique-devs           list    pods          boutique-prod
no   alice@boutique-devs           patch   deployments   boutique-prod
no   alice@boutique-devs           get     secrets       boutique-prod
no   alice@boutique-devs           list    rolebindings  boutique-dev
no   alice                         list    pods          boutique-dev
EOF
verifier | tail -8
# Attendu : 7 lignes PASS, puis 19 PASS sur 19
```

Quand Alice quitte l'équipe, on la retire du groupe, ici en ne renouvelant pas son certificat. Supprimer un binding retire des droits, jamais une authentification.

### 4.5 La voie kubeadm

Sur un control plane, kubeadm signe directement avec la clé de la CA, sans CSR. Validité courte, toujours :

```bash
sudo kubeadm kubeconfig user --client-name=bob --org=boutique-devs --validity-period=30m > bob.kubeconfig
# Sur la sortie d'erreur, selon le jour : I<date> ... remote version is much newer: <dernière version publiée>; falling back to: stable-1.37
kubectl --kubeconfig=bob.kubeconfig auth whoami
# Attendu : Username bob, Groups [boutique-devs system:authenticated]
kubectl --kubeconfig=bob.kubeconfig get deployments -n boutique-dev
# Attendu : catalogue et vitrine

kubectl get csr
# Attendu : lab18-alice seule
```

La ligne de kubeadm sur la sortie d'erreur compare sa version à la dernière publiée : sans conséquence. Bob a les droits du groupe, et l'API n'a aucune trace de son certificat. Qui lit `/etc/kubernetes/pki/ca.key` fabrique n'importe quelle identité, `system:masters` comprise : c'est exactement ainsi que kubeadm crée `super-admin.conf`.

## Partie 5. La supervision, ClusterRole et ClusterRoleBinding

L'agent de supervision lit les nœuds, les volumes persistants, les namespaces et les Pods de tout le cluster, et les métriques de l'API server. Nœuds, volumes et namespaces sont des ressources de niveau cluster, `/metrics` n'est pas une ressource du tout : un Role ne peut porter ni les uns ni l'autre.

```bash
cat > 50-supervision.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: collecteur
  namespace: plateforme-supervision
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: lab18-supervision
rules:
- apiGroups: [""]
  resources: ["nodes", "persistentvolumes", "namespaces", "pods"]
  verbs: ["get", "list", "watch"]
- nonResourceURLs: ["/metrics"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: lab18-supervision
subjects:
- kind: ServiceAccount
  name: collecteur
  namespace: plateforme-supervision
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: lab18-supervision
EOF
kubectl apply -f 50-supervision.yaml
# Attendu :
# serviceaccount/collecteur created
# clusterrole.rbac.authorization.k8s.io/lab18-supervision created
# clusterrolebinding.rbac.authorization.k8s.io/lab18-supervision created
```

Le ClusterRoleBinding n'a pas de namespace, son sujet si. Avec un token du collecteur :

```bash
TC=$(kubectl create token collecteur -n plateforme-supervision --duration=10m)
kjeton "$TC" get nodes
# Attendu : les 5 nœuds
curl -s -o /dev/null -w '%{http_code}\n' --cacert ca.crt -H "Authorization: Bearer $TC" $API/metrics
# Attendu : 200
curl -s --cacert ca.crt -H "Authorization: Bearer $TC" $API/metrics | grep -m1 '^apiserver_request_total'
# Attendu : une ligne apiserver_request_total{...} suivie d'un compteur
```

Le même ClusterRole sert aussi de modèle. L'équipe boutique veut sa propre sonde, limitée à `boutique-dev` : un RoleBinding sur le ClusterRole existant, sans dupliquer les règles.

```bash
kubectl create serviceaccount sonde -n boutique-dev
kubectl create rolebinding sonde-supervision -n boutique-dev --clusterrole=lab18-supervision --serviceaccount=boutique-dev:sonde
```

| Rôle         | Binding              | Portée effective                    |
|--------------|----------------------|-------------------------------------|
| Role         | RoleBinding          | le namespace commun aux deux        |
| ClusterRole  | RoleBinding          | le namespace du RoleBinding         |
| ClusterRole  | ClusterRoleBinding   | tout le cluster                     |
| Role         | ClusterRoleBinding   | impossible, refusé par l'API        |

Par RoleBinding, les règles sur les nœuds ne donnent rien : un nœud n'est dans aucun namespace. Mais `can-i` avec `-n` se trompe :

```bash
kubectl auth can-i list nodes -n boutique-dev --as=system:serviceaccount:boutique-dev:sonde
# Attendu :
# Warning: resource 'nodes' is not namespace scoped
#
# yes
kubectl get nodes --as=system:serviceaccount:boutique-dev:sonde
# Attendu : Error from server (Forbidden): nodes is forbidden: User "system:serviceaccount:boutique-dev:sonde" cannot list resource "nodes" in API group "" at the cluster scope
kubectl auth can-i list nodes -A --as=system:serviceaccount:boutique-dev:sonde
# Attendu : no
```

Avec `-n`, `can-i` pose la question dans ce namespace, et le RoleBinding y répond `yes`. La vraie requête `get nodes` ne porte pas de namespace : refusée. L'avertissement le signale, encore faut-il le lire. Pour une ressource de niveau cluster, on teste avec `-A`, et sans `-n` le namespace de votre contexte s'applique : même piège. Le banc fait déjà `-A` pour la colonne `-`.

```bash
cat >> droits.txt <<'EOF'
yes  sa:plateforme-supervision:collecteur  list    nodes              -
yes  sa:plateforme-supervision:collecteur  list    persistentvolumes  -
yes  sa:plateforme-supervision:collecteur  list    pods               boutique-prod
yes  sa:plateforme-supervision:collecteur  get     /metrics           -
no   sa:plateforme-supervision:collecteur  delete  nodes              -
no   sa:plateforme-supervision:collecteur  get     secrets            boutique-prod
yes  sa:boutique-dev:sonde         list    pods          boutique-dev
no   sa:boutique-dev:sonde         list    pods          boutique-prod
no   sa:boutique-dev:sonde         list    nodes         -
EOF
verifier | tail -10
# Attendu : 9 lignes PASS, puis 28 PASS sur 28
```

## Partie 6. Une CRD, l'agrégation de view et edit

Les promotions de la boutique deviennent une ressource maison :

```bash
cat > 60-promotions-crd.yaml <<'EOF'
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: promotions.boutique.example.com
spec:
  group: boutique.example.com
  scope: Namespaced
  names:
    plural: promotions
    singular: promotion
    kind: Promotion
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        x-kubernetes-preserve-unknown-fields: true
EOF
kubectl apply -f 60-promotions-crd.yaml
kubectl wait --for=condition=Established crd/promotions.boutique.example.com --timeout=30s

kubectl --kubeconfig=$KA get promotions
# Attendu : Error from server (Forbidden): promotions.boutique.example.com is forbidden: User "alice" cannot list resource "promotions" in API group "boutique.example.com" in the namespace "boutique-dev"
```

Alice a `edit` dans `boutique-dev`, mais `edit` ne connaît que les ressources de Kubernetes. On ne modifie jamais `view`, `edit` ou `admin` : l'API server les réécrit. On les étend par agrégation. `view`, `edit` et `admin` portent un `aggregationRule` qui sélectionne les ClusterRoles par label, et un contrôleur recopie leurs règles.

```bash
kubectl get clusterrole view -o jsonpath='{.aggregationRule}{"\n"}'
# Attendu : {"clusterRoleSelectors":[{"matchLabels":{"rbac.authorization.k8s.io/aggregate-to-view":"true"}}]}

cat > 61-promotions-rbac.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: lab18-promotions-lecture
  labels:
    rbac.authorization.k8s.io/aggregate-to-view: "true"
rules:
- apiGroups: ["boutique.example.com"]
  resources: ["promotions"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: lab18-promotions-ecriture
  labels:
    rbac.authorization.k8s.io/aggregate-to-edit: "true"
    rbac.authorization.k8s.io/aggregate-to-admin: "true"
rules:
- apiGroups: ["boutique.example.com"]
  resources: ["promotions"]
  verbs: ["create", "update", "patch", "delete"]
EOF
kubectl apply -f 61-promotions-rbac.yaml
sleep 2
for r in view edit admin; do echo "$r $(kubectl get clusterrole $r -o json | jq '.rules | length')"; done
# Attendu :
# view 14
# edit 30
# admin 32
```

`view` gagne la règle de lecture. `edit` gagne les deux : la lecture lui arrive par `view`, qui porte lui-même le label `aggregate-to-edit`. `admin` suit `edit` de la même façon.

```bash
cat > 62-promotion-noel.yaml <<'EOF'
apiVersion: boutique.example.com/v1
kind: Promotion
metadata:
  name: noel
spec:
  remise: 20
EOF
kubectl --kubeconfig=$KA apply -f 62-promotion-noel.yaml
# Attendu : promotion.boutique.example.com/noel created
kubectl --kubeconfig=$KA get promotions -n boutique-prod
# Attendu : No resources found in boutique-prod namespace.
kubectl --kubeconfig=$KA apply -f 62-promotion-noel.yaml -n boutique-prod
# Attendu : un Forbidden, Alice n'a que view en prod
```

Un opérateur ou un chart qui installe une CRD livre ces ClusterRoles agrégés avec elle : les équipes y ont accès sans qu'on touche à un seul binding.

```bash
cat >> droits.txt <<'EOF'
yes  alice@boutique-devs           create  promotions.boutique.example.com  boutique-dev
yes  alice@boutique-devs           list    promotions.boutique.example.com  boutique-prod
no   alice@boutique-devs           create  promotions.boutique.example.com  boutique-prod
EOF
verifier | tail -4
# Attendu : 3 lignes PASS, puis 31 PASS sur 31
```

## Partie 7. Sous-ressources, noms d'objets et délégation

### 7.1 L'astreinte

Le groupe `boutique-astreinte` intervient en prod la nuit. Il lit les Pods et leurs logs, entre dans les conteneurs, et bascule le mode maintenance de `vitrine-config`. Rien d'autre, et surtout pas les autres ConfigMaps.

```bash
cat > 70-astreinte.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: astreinte
  namespace: boutique-prod
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
- apiGroups: [""]
  resources: ["pods/exec"]
  verbs: ["create"]
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["vitrine-config"]
  verbs: ["get", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: astreinte
  namespace: boutique-prod
subjects:
- kind: Group
  name: boutique-astreinte
  apiGroup: rbac.authorization.k8s.io
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: astreinte
EOF
kubectl apply -f 70-astreinte.yaml
```

Un droit sur `pods` ne donne ni `pods/log` ni `pods/exec` : chaque sous-ressource s'écrit à part. `kubectl exec` demande `create` sur `pods/exec`, `get` seul ne suffit pas. `pods/exec`, c'est un shell dans le conteneur, avec ses fichiers et son token : on le traite comme un droit d'écriture.

Claire, d'astreinte, au travail :

```bash
ASTR="--as=claire --as-group=boutique-astreinte"
P=$(kubectl get pod -n boutique-prod -l app=vitrine -o name $ASTR)
kubectl logs $P -n boutique-prod $ASTR | head -1
# Attendu : /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
kubectl exec $P -n boutique-prod $ASTR -- nginx -v
# Attendu : nginx version: nginx/1.27.<x>
kubectl patch configmap vitrine-config -n boutique-prod -p '{"data":{"maintenance":"on"}}' $ASTR
# Attendu : configmap/vitrine-config patched
kubectl get configmap vitrine-config -n boutique-prod -o jsonpath='{.data.maintenance}{"\n"}' $ASTR
# Attendu : on

kubectl get configmaps -n boutique-prod $ASTR
# Attendu : Error from server (Forbidden): configmaps is forbidden: User "claire" cannot list resource "configmaps" in API group "" in the namespace "boutique-prod"
kubectl logs deployment/vitrine -n boutique-prod $ASTR
# Attendu : un Forbidden sur deployments, Claire ne lit pas les Deployments
```

`resourceNames` limite la règle aux objets nommés : `get configmap vitrine-config` passe, `get configmaps`, qui liste la collection, est refusé. Il ne s'applique ni à `create`, le nom n'étant pas connu au moment de l'autorisation, ni à `deletecollection`. `kubectl logs deployment/vitrine` lit d'abord le Deployment pour trouver un Pod : Claire passe par le nom du Pod.

Pour `can-i`, la sous-ressource se passe avec `--subresource`. La forme `pods/log` se lit autrement : un objet `pods` nommé `log`. Le collecteur de la partie 5 lit les Pods, pas leurs logs :

```bash
kubectl auth can-i get pods/log -n boutique-prod --as=system:serviceaccount:plateforme-supervision:collecteur
# Attendu : yes
kubectl auth can-i get pods --subresource=log -n boutique-prod --as=system:serviceaccount:plateforme-supervision:collecteur
# Attendu : no
kubectl logs $P -n boutique-prod --as=system:serviceaccount:plateforme-supervision:collecteur
# Attendu : Error from server (Forbidden): pods "vitrine-<suffixe>" is forbidden: User "system:serviceaccount:plateforme-supervision:collecteur" cannot get resource "pods/log" in API group "" in the namespace "boutique-prod"
```

Le premier `yes` répond à « peut-il lire le Pod nommé log ? ». Le banc utilise la colonne sous-ressource pour cette raison, et la forme `ressource/nom` pour les objets nommés :

```bash
cat >> droits.txt <<'EOF'
yes  claire@boutique-astreinte     get     pods                       boutique-prod  log
yes  claire@boutique-astreinte     create  pods                       boutique-prod  exec
yes  claire@boutique-astreinte     patch   configmaps/vitrine-config  boutique-prod
no   claire@boutique-astreinte     patch   configmaps/autre-config    boutique-prod
no   claire@boutique-astreinte     list    configmaps                 boutique-prod
no   claire@boutique-astreinte     delete  pods                       boutique-prod
no   sa:plateforme-supervision:collecteur  get  pods           boutique-prod  log
EOF
verifier | tail -8
# Attendu : 7 lignes PASS, puis 38 PASS sur 38
```

### 7.2 La cheffe d'équipe qui distribue les droits

Léa dirige l'équipe. Elle donne `view`, `edit` ou `admin` en dev aux nouveaux arrivants, sans passer par l'équipe plateforme. Elle ne doit pas pouvoir se donner, ni donner à d'autres, plus que ces trois rôles.

L'API applique deux contrôles, même aux administrateurs de namespace. On ne crée un rôle que si l'on possède déjà toutes ses règles, sauf avec le verbe `escalate`. On ne lie un rôle que si l'on possède ses droits, sauf avec le verbe `bind` sur ce rôle. `bind`, limité par `resourceNames`, est la clé de la délégation :

```bash
cat > 71-delegation.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: lab18-delegation
rules:
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["rolebindings"]
  verbs: ["create", "get", "list", "delete"]
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["clusterroles"]
  verbs: ["bind"]
  resourceNames: ["admin", "edit", "view"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: leads-delegation
  namespace: boutique-dev
subjects:
- kind: Group
  name: boutique-leads
  apiGroup: rbac.authorization.k8s.io
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: lab18-delegation
EOF
kubectl apply -f 71-delegation.yaml
```

Léa donne `view` à un stagiaire, puis tente plus :

```bash
LEAD="--as=lea --as-group=boutique-leads"
kubectl create rolebinding stagiaire-view -n boutique-dev --clusterrole=view --user=stagiaire $LEAD
# Attendu : rolebinding.rbac.authorization.k8s.io/stagiaire-view created

kubectl create rolebinding stagiaire-root -n boutique-dev --clusterrole=cluster-admin --user=stagiaire $LEAD
# Attendu :
# error: failed to create rolebinding: rolebindings.rbac.authorization.k8s.io "stagiaire-root" is forbidden: user "lea" (groups=["boutique-leads" "system:authenticated"]) is attempting to grant RBAC permissions not currently held:
# {APIGroups:["*"], Resources:["*"], Verbs:["*"]}
# {NonResourceURLs:["*"], Verbs:["*"]}

kubectl create rolebinding stagiaire-view -n boutique-prod --clusterrole=view --user=stagiaire $LEAD
# Attendu : error: failed to create rolebinding: rolebindings.rbac.authorization.k8s.io is forbidden: User "lea" cannot create resource "rolebindings" in API group "rbac.authorization.k8s.io" in the namespace "boutique-prod"

kubectl create role lecture-secrets -n boutique-dev --verb=get,list --resource=secrets $LEAD
# Attendu : un Forbidden, Léa ne crée pas de rôles
```

Le refus sur `cluster-admin` liste les règles que Léa ne possède pas. Elle n'a aucun droit sur les Pods, et donne pourtant `view` : c'est `bind` qui le permet, pour ces trois rôles et pas un de plus.

```bash
cat >> droits.txt <<'EOF'
yes  lea@boutique-leads            create  rolebindings                boutique-dev
yes  lea@boutique-leads            bind    clusterroles/admin          boutique-dev
no   lea@boutique-leads            bind    clusterroles/cluster-admin  boutique-dev
no   lea@boutique-leads            create  rolebindings                boutique-prod
no   lea@boutique-leads            create  roles                       boutique-dev
yes  stagiaire                     list    pods                        boutique-dev
no   stagiaire                     get     secrets                     boutique-dev
EOF
verifier | tail -8
# Attendu : 7 lignes PASS, puis 45 PASS sur 45
```

### 7.3 Les droits qui mènent à l'escalade

Certains droits paraissent anodins dans un rôle et donnent en réalité bien plus. On les cherche à chaque revue :

| Droit accordé                                   | Ce qu'il permet en réalité                                            |
|-------------------------------------------------|-----------------------------------------------------------------------|
| `get`, `list` ou `watch` sur `secrets`          | lire tous les Secrets du namespace, tokens hérités compris            |
| `create` sur `pods` ou un workload              | lancer un Pod sous n'importe quel ServiceAccount du namespace, monter ses Secrets |
| `create` sur `pods/exec`                        | un shell dans un conteneur, avec ses fichiers et son token            |
| `create` sur `persistentvolumes`                | un volume `hostPath`, donc le disque du nœud                          |
| `get` sur `nodes/proxy`                         | l'API du kubelet, `exec` dans tous les Pods du nœud                   |
| `escalate`, `bind`, `impersonate`               | se donner ou emprunter des droits que l'on n'a pas                    |
| `approve` sur le signataire `kubernetes.io/kube-apiserver-client` | fabriquer un certificat au nom de n'importe qui      |
| `create` sur `serviceaccounts/token`            | un token pour un ServiceAccount existant, et ses droits               |
| `patch` sur `namespaces`, webhooks d'admission  | assouplir Pod Security, lire ou modifier tout objet admis             |

## Partie 8. Audit et RBAC as code

### 8.1 La revue

La revue trimestrielle commence par la question qui compte : qui a tout ?

```bash
kubectl get clusterrolebindings -o json | jq -r '.items[] | select(.roleRef.name == "cluster-admin")
  | .metadata.name + "  " + ([.subjects[]? | .kind + ":" + (.namespace // "") + ":" + .name] | join(" "))'
# Attendu :
# cluster-admin  Group::system:masters
# headlamp-admin  ServiceAccount:headlamp:headlamp
# headlamp-admin-user  ServiceAccount:headlamp:headlamp-admin
# kubeadm:cluster-admins  Group::kubeadm:cluster-admins
```

Sur ce cluster : `cluster-admin` pour `system:masters`, posé par l'API server à son démarrage, `kubeadm:cluster-admins`, posé par kubeadm, et deux ServiceAccounts de l'outil d'administration Headlamp. Chacun doit avoir un propriétaire connu. Un ServiceAccount `cluster-admin` est une faille de son Pod qui donne tout le cluster. Les rôles forts donnés dans les namespaces :

```bash
kubectl get rolebindings -A -o json | jq -r '.items[] | select(.roleRef.name | test("^(cluster-admin|admin|edit)$"))
  | .metadata.namespace + "/" + .metadata.name + " -> " + .roleRef.name + "  " + ([.subjects[]? | .kind + ":" + .name] | join(" "))'
# Attendu : boutique-dev/devs-edit -> edit  Group:boutique-devs
```

Les bindings sur un ServiceAccount `default`, dont profitent tous les Pods de leur namespace :

```bash
kubectl get rolebindings,clusterrolebindings -A -o json | jq -r '.items[]
  | select(any(.subjects[]?; .kind == "ServiceAccount" and .name == "default"))
  | .kind + " " + (.metadata.namespace // "-") + "/" + .metadata.name'
# Attendu : aucune ligne
```

La recherche se fait sur le type et le nom du sujet. Un `grep :default` sur `kubectl get ... -o wide` remonte aussi les groupes de bootstrap de kubeadm (`system:bootstrappers:kubeadm:default-node-token`), qui ne sont pas des ServiceAccounts.

Les tokens permanents restants, et les droits effectifs d'une identité :

```bash
kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token
# Attendu : No resources found
kubectl auth can-i --list -n boutique-prod --as=system:serviceaccount:plateforme-ci:deployer | head -4
```

`can-i` répond pour une identité donnée. La question inverse, « qui peut lire les Secrets de prod ? », demande un outil comme les plugins krew `who-can` ou `rbac-tool`, absents de ce cluster. Les journaux d'audit de l'API server, eux, disent qui a fait quoi : le module de sécurité les met en place.

### 8.2 Les manifestes RBAC dans Git

Les droits de la CI sont dans `rbac/`. Une évolution passe par le fichier, une revue, puis `kubectl auth reconcile`, qui sait créer, compléter et recréer les objets RBAC. La CI doit maintenant gérer les autoscalers de dev :

```bash
cp rbac/boutique-dev-role-deployer.yaml deployer-dev-v1.yaml
cat >> rbac/boutique-dev-role-deployer.yaml <<'EOF'
- apiGroups:
  - autoscaling
  resources:
  - horizontalpodautoscalers
  verbs:
  - get
  - list
  - create
  - patch
EOF
kubectl auth reconcile -f rbac/ --dry-run=client
# Attendu :
# role.rbac.authorization.k8s.io/deployer reconciled (dry run)
#     reconciliation required update
#     missing rules added:
#         {Verbs:[get] APIGroups:[autoscaling] Resources:[horizontalpodautoscalers] ResourceNames:[] NonResourceURLs:[]}
#         {Verbs:[list] APIGroups:[autoscaling] Resources:[horizontalpodautoscalers] ResourceNames:[] NonResourceURLs:[]}
#         {Verbs:[create] APIGroups:[autoscaling] Resources:[horizontalpodautoscalers] ResourceNames:[] NonResourceURLs:[]}
#         {Verbs:[patch] APIGroups:[autoscaling] Resources:[horizontalpodautoscalers] ResourceNames:[] NonResourceURLs:[]}
# rolebinding.rbac.authorization.k8s.io/deployer reconciled (dry run)
# role.rbac.authorization.k8s.io/deployer reconciled (dry run)
# rolebinding.rbac.authorization.k8s.io/deployer reconciled (dry run)
kubectl auth reconcile -f rbac/
kubectl auth can-i create horizontalpodautoscalers -n boutique-dev --as=system:serviceaccount:plateforme-ci:deployer
# Attendu : yes
```

Le dry-run ne signale que le Role de dev : les trois autres objets sont déjà conformes. En CI, le `--dry-run=client` est l'étape de revue, puis le banc `can-i` tourne sur un cluster éphémère avant la fusion. Le retour arrière, c'est remettre le fichier précédent :

```bash
cp deployer-dev-v1.yaml rbac/boutique-dev-role-deployer.yaml
kubectl auth reconcile -f rbac/
kubectl auth can-i create horizontalpodautoscalers -n boutique-dev --as=system:serviceaccount:plateforme-ci:deployer
# Attendu : yes

kubectl auth reconcile -f rbac/ --remove-extra-permissions
# Attendu : role.rbac.authorization.k8s.io/deployer reconciled, puis extra rules removed: et les quatre règles autoscaling
kubectl auth can-i create horizontalpodautoscalers -n boutique-dev --as=system:serviceaccount:plateforme-ci:deployer
# Attendu : no
```

`reconcile` ajoute ce qui manque et ne retire rien, sauf avec `--remove-extra-permissions` pour les règles et `--remove-extra-subjects` pour les sujets. Un retour arrière sans ces options laisse le droit en place : le pipeline les passe, ou la revue le sait.

## Partie 9. Dépannage

### 9.1 Quatre comptes sans droits

Une équipe a livré quatre ServiceAccounts et leurs droits. Les quatre applications reçoivent `Forbidden`. Appliquez le fichier sans le lire, le diagnostic part des symptômes :

```bash
cat > 90-livraison.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata: {name: export-commandes, namespace: boutique-prod}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: lecture-pods, namespace: boutique-dev}
rules:
- {apiGroups: [""], resources: ["pods"], verbs: ["get", "list"]}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: export-commandes, namespace: boutique-dev}
subjects:
- {kind: ServiceAccount, name: export-commandes, namespace: boutique-prod}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: lecture-pods}
---
apiVersion: v1
kind: ServiceAccount
metadata: {name: migration, namespace: boutique-dev}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: migration, namespace: boutique-dev}
rules:
- {apiGroups: [""], resources: ["deployments"], verbs: ["get", "list", "patch", "update"]}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: migration, namespace: boutique-dev}
subjects:
- {kind: ServiceAccount, name: migration, namespace: boutique-dev}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: migration}
---
apiVersion: v1
kind: ServiceAccount
metadata: {name: sauvegarde, namespace: boutique-prod}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: sauvegarde, namespace: boutique-prod}
subjects:
- {kind: ServiceAccount, name: sauvegarde, namespace: boutique-dev}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: view}
---
apiVersion: v1
kind: ServiceAccount
metadata: {name: rapport, namespace: boutique-prod}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: rapport, namespace: boutique-prod}
subjects:
- {kind: User, name: rapport, apiGroup: rbac.authorization.k8s.io}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: view}
EOF
kubectl apply -f 90-livraison.yaml
```

Le besoin, écrit dans la matrice :

```bash
cat >> droits.txt <<'EOF'
yes  sa:boutique-prod:export-commandes  list   pods         boutique-prod
no   sa:boutique-prod:export-commandes  list   pods         boutique-dev
yes  sa:boutique-dev:migration          patch  deployments  boutique-dev
yes  sa:boutique-prod:sauvegarde        list   deployments  boutique-prod
yes  sa:boutique-prod:rapport           list   pods         boutique-prod
EOF
verifier | grep -E 'ECHEC|PASS sur'
# Attendu :
# ECHEC yes no   sa:boutique-prod:export-commandes    list   pods                             boutique-prod
# ECHEC no  yes  sa:boutique-prod:export-commandes    list   pods                             boutique-dev
# ECHEC yes no   sa:boutique-dev:migration            patch  deployments                      boutique-dev
# ECHEC yes no   sa:boutique-prod:sauvegarde          list   deployments                      boutique-prod
# ECHEC yes no   sa:boutique-prod:rapport             list   pods                             boutique-prod
# 45 PASS sur 50
```

Cherchez avant de lire la suite. La méthode : lire le message, puis les bindings où apparaît le nom du compte, puis le rôle. `liaisons` liste, pour un nom de sujet, chaque binding avec son namespace, le type et le namespace du sujet, et le rôle visé :

```bash
liaisons() {   # liaisons <nom> : bindings dont un sujet porte ce nom
  kubectl get rolebindings,clusterrolebindings -A -o json | jq -r --arg n "$1" '.items[]
    | .metadata as $m | .roleRef as $r | .subjects[]? | select(.name == $n)
    | "\($m.namespace // "-")/\($m.name)  sujet \(.kind) \(.namespace // "-")  rôle \($r.kind)/\($r.name)"'
}
kubectl get pods -n boutique-prod --as=system:serviceaccount:boutique-prod:export-commandes
# Attendu : Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:boutique-prod:export-commandes" cannot list resource "pods" in API group "" in the namespace "boutique-prod"
liaisons export-commandes
# Attendu : boutique-dev/export-commandes  sujet ServiceAccount boutique-prod  rôle Role/lecture-pods

kubectl get deployments -n boutique-dev --as=system:serviceaccount:boutique-dev:migration
# Attendu : Error from server (Forbidden): deployments.apps is forbidden: User "system:serviceaccount:boutique-dev:migration" cannot list resource "deployments" in API group "apps" in the namespace "boutique-dev"
kubectl describe role migration -n boutique-dev
# Attendu :
# Name:         migration
# Labels:       <none>
# Annotations:  <none>
# PolicyRule:
#   Resources    Non-Resource URLs  Resource Names  Verbs
#   ---------    -----------------  --------------  -----
#   deployments  []                 []              [get list patch update]

liaisons sauvegarde
# Attendu : boutique-prod/sauvegarde  sujet ServiceAccount boutique-dev  rôle ClusterRole/view
liaisons rapport
# Attendu : boutique-prod/rapport  sujet User -  rôle ClusterRole/view
```

| Compte             | Symptôme                                      | Cause                                         | Correction                        |
|--------------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------|
| `export-commandes` | Forbidden en prod, et des droits en dev        | Role et binding posés dans `boutique-dev`      | les recréer dans `boutique-prod`  |
| `migration`        | `in API group "apps"` dans le message          | règle en `apiGroups: [""]`, `describe` montre `deployments` sans `.apps` | `apiGroups: ["apps"]` |
| `sauvegarde`       | rien ne change après le binding                | namespace du sujet faux                        | corriger `subjects`               |
| `rapport`          | rien ne change après le binding                | sujet `User` au lieu de `ServiceAccount`       | corriger `subjects`               |

Un binding vers un rôle ou un sujet qui n'existe pas est accepté sans erreur : RBAC ne valide pas les références. Un binding qui ne donne rien ne se signale jamais, seul un test le trouve.

Les corrections. `subjects` et `rules` se modifient en place :

```bash
kubectl delete rolebinding export-commandes -n boutique-dev
kubectl delete role lecture-pods -n boutique-dev
kubectl create role lecture-pods -n boutique-prod --verb=get,list --resource=pods
kubectl create rolebinding export-commandes -n boutique-prod --role=lecture-pods --serviceaccount=boutique-prod:export-commandes

kubectl patch role migration -n boutique-dev --type=json \
  -p='[{"op":"replace","path":"/rules/0/apiGroups","value":["apps"]}]'

kubectl patch rolebinding sauvegarde -n boutique-prod --type=json \
  -p='[{"op":"replace","path":"/subjects/0/namespace","value":"boutique-prod"}]'

kubectl patch rolebinding rapport -n boutique-prod --type=json \
  -p='[{"op":"replace","path":"/subjects/0","value":{"kind":"ServiceAccount","name":"rapport","namespace":"boutique-prod"}}]'

verifier | tail -6
# Attendu : 5 lignes PASS, puis 50 PASS sur 50
```

### 9.2 Changer le rôle d'un binding

La sauvegarde doit aussi restaurer : `edit` au lieu de `view`.

```bash
kubectl patch rolebinding sauvegarde -n boutique-prod --type=json \
  -p='[{"op":"replace","path":"/roleRef/name","value":"edit"}]'
# Attendu : The RoleBinding "sauvegarde" is invalid: roleRef: Invalid value: {"APIGroup":"rbac.authorization.k8s.io","Kind":"ClusterRole","Name":"edit"}: field is immutable
```

`roleRef` est immuable, le message cite la valeur refusée. Changer de rôle, c'est un nouveau binding, et l'occasion de revoir chaque sujet. Le droit de gérer les membres d'un binding (`update` sur `rolebindings`) ne permet donc pas de changer le rôle qu'il donne. `kubectl auth reconcile` supprime et recrée pour vous :

```bash
cat > 91-sauvegarde-edit.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: sauvegarde
  namespace: boutique-prod
subjects:
- kind: ServiceAccount
  name: sauvegarde
  namespace: boutique-prod
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: edit
EOF
kubectl auth reconcile -f 91-sauvegarde-edit.yaml --dry-run=client
# Attendu :
# rolebinding.rbac.authorization.k8s.io/sauvegarde reconciled (dry run)
#     reconciliation required recreate
kubectl auth reconcile -f 91-sauvegarde-edit.yaml

cat >> droits.txt <<'EOF'
yes  sa:boutique-prod:sauvegarde        create  deployments  boutique-prod
no   sa:boutique-prod:sauvegarde        list    rolebindings boutique-prod
EOF
verifier | tail -3
# Attendu : 2 lignes PASS, puis 52 PASS sur 52
```

## Partie 10. Simulation d'examen

Huit minutes, chronomètre lancé. La préparation n'est pas comptée :

```bash
kubectl create namespace exam-rbac
```

Énoncé : créez le ClusterRole `deployment-clusterrole` qui permet uniquement de créer des Deployments, des StatefulSets et des DaemonSets. Créez le ServiceAccount `cicd-token` dans le namespace `exam-rbac`. Liez le ClusterRole au ServiceAccount, avec effet dans le namespace `exam-rbac` seulement.

Solution, en impératif :

```bash
kubectl create clusterrole deployment-clusterrole --verb=create --resource=deployments,statefulsets,daemonsets
kubectl create serviceaccount cicd-token -n exam-rbac
kubectl create rolebinding deployment-clusterrole -n exam-rbac \
  --clusterrole=deployment-clusterrole --serviceaccount=exam-rbac:cicd-token
kubectl describe clusterrole deployment-clusterrole
# Attendu :
# PolicyRule:
#   Resources          Non-Resource URLs  Resource Names  Verbs
#   ---------          -----------------  --------------  -----
#   daemonsets.apps    []                 []              [create]
#   deployments.apps   []                 []              [create]
#   statefulsets.apps  []                 []              [create]
```

« Limité au namespace » veut dire RoleBinding : un ClusterRoleBinding donnerait le même droit dans tous les namespaces. Le contrôle, un permis et des interdits :

```bash
cat >> droits.txt <<'EOF'
yes  sa:exam-rbac:cicd-token       create  deployments   exam-rbac
yes  sa:exam-rbac:cicd-token       create  statefulsets  exam-rbac
yes  sa:exam-rbac:cicd-token       create  daemonsets    exam-rbac
no   sa:exam-rbac:cicd-token       create  deployments   boutique-dev
no   sa:exam-rbac:cicd-token       delete  deployments   exam-rbac
no   sa:exam-rbac:cicd-token       create  pods          exam-rbac
EOF
verifier | tail -7
# Attendu : 6 lignes PASS, puis 58 PASS sur 58 (14 PASS sur 14 en parcours court)
```

À l'examen : la commande `kubectl config use-context` de l'énoncé d'abord, `--serviceaccount=<namespace>:<nom>` sans `system:serviceaccount:`, le binding dans le namespace où s'appliquent les droits, et un `can-i` positif plus un négatif avant de passer à la question suivante.

## Vérification finale

```bash
verifier
# Attendu : 58 lignes PASS, puis 58 PASS sur 58

kubectl get pods -n boutique-dev -l app=vitrine -o jsonpath='{range .items[*]}{.metadata.name} {.spec.volumes}{"\n"}{end}'
# Attendu : deux Pods vitrine, sans volume : plus de token monté depuis la partie 3

ls ~/rbac-lab ~/rbac-lab/rbac
```

Ce répertoire est ce qu'on livre : les manifestes RBAC dans `rbac/` et les fichiers numérotés, la matrice `droits.txt`, et le banc qui la rejoue après chaque changement.

## Nettoyage

Les objets namespacés partent avec leur namespace. Les objets de niveau cluster, non : on les supprime par leur nom, puis on compare à l'état de départ.

```bash
cd ~
kubectl delete clusterrolebinding lab18-supervision --ignore-not-found
kubectl delete clusterrole lab18-supervision lab18-promotions-lecture lab18-promotions-ecriture lab18-delegation deployment-clusterrole --ignore-not-found
kubectl delete crd promotions.boutique.example.com --ignore-not-found
kubectl delete csr lab18-alice --ignore-not-found
kubectl delete namespace boutique-dev boutique-prod plateforme-ci plateforme-supervision exam-rbac --ignore-not-found
etat | sort | diff ~/rbac-lab/etat-avant.txt - && echo "cluster revenu à l'état initial"
# Attendu : cluster revenu à l'état initial
rm -rf ~/rbac-lab
unset -f etat jwt kjeton verifier appel liaisons
unset API T TP TL TS TC KA POD P ASTR LEAD
```

Le contrôleur supprime de lui-même une CSR signée au bout d'une heure, d'où le `--ignore-not-found`. Les certificats d'Alice et de Bob restent valides jusqu'à leur date de fin, deux heures et trente minutes après leur signature. Sans binding, ils n'ouvrent plus que la découverte de l'API.
