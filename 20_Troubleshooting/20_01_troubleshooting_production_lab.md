# Lab 20_01 Troubleshooting, six incidents de production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [La méthode](#la-méthode)
- [Partie 0. Initialisation](#partie-0-initialisation)
- [Partie 1. La facturation ne démarre pas](#partie-1-la-facturation-ne-démarre-pas)
- [Partie 2. L'annuaire ne répond plus](#partie-2-lannuaire-ne-répond-plus)
- [Partie 3. Plus aucun nom ne se résout](#partie-3-plus-aucun-nom-ne-se-résout)
- [Partie 4. Un worker passe NotReady](#partie-4-un-worker-passe-notready)
  - [4.1 Préparer le Node](#41-préparer-le-node)
  - [4.2 Variante a, le service kubelet](#42-variante-a-le-service-kubelet)
  - [4.3 Variante b, la configuration du kubelet](#43-variante-b-la-configuration-du-kubelet)
  - [4.4 Fin de l'incident 4](#44-fin-de-lincident-4)
- [Partie 5. kubeconfig et control plane](#partie-5-kubeconfig-et-control-plane)
  - [5.1 Incident 5a, un kubeconfig cassé](#51-incident-5a-un-kubeconfig-cassé)
  - [5.2 Incident 5b, préparer le master](#52-incident-5b-préparer-le-master)
  - [5.3 Incident 5b, le kube-scheduler tombe](#53-incident-5b-le-kube-scheduler-tombe)
  - [5.4 Fin de l'incident 5b](#54-fin-de-lincident-5b)
- [Partie 6. Le namespace manque de ressources](#partie-6-le-namespace-manque-de-ressources)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)
- [Si quelque chose ne marche pas](#si-quelque-chose-ne-marche-pas)
- [Questions de compréhension](#questions-de-compréhension)
- [Aide-mémoire](#aide-mémoire)

## Objectifs

À la fin du lab, vous savez :

- appliquer la méthode en quatre temps : état, logs, chaîne des objets, une seule correction à la fois ;
- distinguer `ImagePullBackOff`, `CrashLoopBackOff`, `OOMKilled` et `Pending` par `describe`, les events et les codes de sortie, et lire le message d'un conteneur mort, avec `kubectl logs` ou `kubectl logs --previous` selon l'état du Pod ;
- remonter la chaîne Pod, Service, EndpointSlice et trouver un sélecteur faux, un `targetPort` faux et une readiness probe qui échoue ;
- séparer une panne DNS du cluster (CoreDNS) d'une panne locale au namespace (NetworkPolicy, `dnsPolicy`) ;
- diagnostiquer un Node `NotReady` depuis l'API, puis sur le Node avec `systemctl` et `journalctl -u kubelet` ;
- réparer un kubeconfig, et diagnostiquer un composant du control plane avec `crictl` quand `kubectl` ne suffit plus ;
- trouver le Pod qui consomme le plus avec `kubectl top` et écrire une réponse dans un fichier, comme à l'examen.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`), `sudo` sans mot de passe, `ssh` sans mot de passe vers les autres Nodes |
| Kubernetes            | v1.37.4, kubeadm, 3 masters `k8s-master-01` à `03` (`10.10.10.11` à `13`, etcd empilé), 2 workers `k8s-worker-01` et `02` (`10.10.10.21` et `22`) |
| Système et runtime    | Ubuntu 26.04.1, CRI-O 1.37.5 (socket `unix:///var/run/crio/crio.sock`, journal `-u crio`) |
| Réseau                | Calico, kube-proxy en mode iptables, Pods en `10.244.0.0/16`, Services en `10.96.0.0/12`, `kube-dns` en `10.96.0.10` |
| API server            | `https://10.10.10.11:6443`, pas de VIP : votre `kubectl` ne parle qu'à `k8s-master-01` |
| Add-on                | metrics-server dans `kube-system`, première mesure d'un Pod environ une minute après son démarrage |
| Namespaces du lab     | `tshoot-lab`, et `tshoot-lab-2` vide, qui sert de témoin                |
| Répertoire de travail | `~/tshoot-lab` sur `k8s-master-01`                                      |
| Sauvegardes           | `/root/tshoot-backup` sur `k8s-worker-02` (incident 4) et `k8s-master-03` (incident 5b) |
| Images                | `busybox:1.36`, `nginx:1.27-alpine`                                     |
| Durée                 | 100 minutes environ                                                     |

Scénario : l'équipe d'exploitation vous confie le cluster pour la semaine. Six tickets attendent : une application de facturation qui ne démarre pas, un annuaire qui ne répond plus, des Pods qui ne résolvent plus aucun nom, un worker passé `NotReady`, un poste d'administration qui n'arrive plus à joindre l'API et un composant du control plane qui redémarre, enfin un namespace qui manque de ressources. Pour chaque ticket, vous appliquez la mise en panne, puis vous diagnostiquez avec la méthode, sans deviner, comme à l'examen.

| N°  | Incident                                                     | Domaine CKA (Troubleshooting, 30 %)              | Durée        | En parallèle |
|-----|--------------------------------------------------------------|--------------------------------------------------|--------------|--------------|
| 1   | Application qui ne démarre pas, `ImagePullBackOff` puis `CrashLoopBackOff` | Manage and evaluate container output streams | 8 min | oui |
| 2   | Service qui ne répond pas, trois causes à trouver une par une | Troubleshoot services and networking            | 12 min       | oui          |
| 3   | Résolution DNS en échec dans un namespace                    | Troubleshoot services and networking             | 10 min       | oui          |
| 4   | Node `NotReady`, kubelet arrêté puis `config.yaml` faux      | Troubleshoot clusters and nodes                  | 12 min (6 + 6) | **non**, un groupe à la fois |
| 5a  | kubeconfig cassé de trois façons                             | Troubleshoot cluster components                  | 6 min        | oui, sur une copie |
| 5b  | `kube-scheduler` en panne sur `k8s-master-03`                | Troubleshoot cluster components                  | 8 min        | **non**, un groupe à la fois |
| 6   | `OOMKilled`, `Pending`, Pod qui consomme du CPU              | Monitor cluster and application resource usage   | 12 min       | oui          |

Tous les participants partagent le compte `ubuntu` de `k8s-master-01`, donc le même `~/.kube/config`, le même répertoire personnel et les mêmes Nodes. Trois conséquences :

- **Incidents 4 et 5b.** Ils cassent un vrai Node (`k8s-worker-02`) et un vrai composant du control plane (`k8s-master-03`). Ils se font un groupe à la fois, ou en démonstration par le formateur, jamais pendant un examen ni pendant une autre session. Pendant une démonstration, les participants ne lancent que les commandes de lecture (`kubectl get`, `kubectl describe`, `systemctl status`, `journalctl`, `crictl ps`, `crictl logs`), jamais `systemctl`, `sed`, `cp` ou `mv` sur un Node. Leur sauvegarde commence par `sudo mkdir /root/tshoot-backup`, sans `-p` : si la commande répond `File exists`, un autre groupe est sur l'incident, ou un nettoyage a été oublié (le vôtre, celui d'un autre groupe, ou celui de la démo du formateur, qui utilise le même répertoire). Arrêtez-vous et appelez le formateur.
- **Incidents 1, 2, 3, 5a et 6.** Ils restent dans le namespace du lab et sur une copie de kubeconfig, ils se font en parallèle sans risque pour le cluster. Les noms sont fixes : si plusieurs groupes travaillent en même temps, chacun ajoute un suffixe à tous ses noms (`tshoot-lab-g2`, `tshoot-lab-2-g2`, `~/tshoot-lab-g2`) et le reporte dans chaque commande et chaque manifeste.
- **Le namespace par défaut.** La partie 0 lance `kubectl config set-context --current --namespace=tshoot-lab` : le contexte de `~/.kube/config` change pour tous ceux qui utilisent le compte. Toutes les commandes du lab portent `-n`, elles restent justes quel que soit le contexte. Le nettoyage remet le contexte sur `default`.

Règles du lab : on ne casse jamais etcd, ni CoreDNS ni sa ConfigMap, ni `/etc/kubernetes/admin.conf`, on ne touche à `~/.kube/config` que pour son namespace par défaut, et on ne supprime jamais kube-proxy. Les pannes réelles visent seulement `k8s-worker-02` cordonné et drainé, ou `k8s-master-03`, par lequel votre `kubectl` ne passe pas. Avant chacune, une sauvegarde va dans `/root/tshoot-backup` et le bloc de restauration est lu **avant** la commande qui casse.

Le mieux est de travailler en binôme : l'un applique la mise en panne, l'autre ne lit que le contexte, le symptôme et la tâche. Les noms des objets ne disent pas où est la panne, le bloc de mise en panne, lui, le montre.

## La méthode

Chaque solution suit cet ordre :

1. **Lire l'état.** `kubectl get` et `kubectl describe`, puis les events triés par date (`kubectl get events --sort-by=.lastTimestamp`).
2. **Lire les logs.** `kubectl logs` si le Pod est en `Error` ou `OOMKilled`, `kubectl logs --previous` s'il tourne de nouveau après un redémarrage, puis sur le Node `journalctl -u kubelet`, `journalctl -u crio` et `crictl`.
3. **Remonter la chaîne.** Pod, ReplicaSet, Deployment, puis Service, EndpointSlice, kube-proxy, DNS.
4. **Corriger une seule cause à la fois**, et vérifier avant de passer à la suivante.

Le runtime est CRI-O : on lit `journalctl -u crio`, et `crictl` parle à `unix:///var/run/crio/crio.sock`.

## Partie 0. Initialisation

```bash
ssh ubuntu@10.10.10.11
```

L'état du cluster avant de commencer :

```bash
kubectl version
# Attendu :
# Client Version: v1.37.4
# Kustomize Version: v5.8.1
# Server Version: v1.37.4
kubectl get nodes -o wide
# Attendu : 5 nœuds Ready, VERSION v1.37.4, ROLES control-plane pour les masters et worker pour les workers,
# OS-IMAGE Ubuntu 26.04.1 LTS, CONTAINER-RUNTIME cri-o://1.37.5
kubectl get apiservice v1beta1.metrics.k8s.io
# Attendu :
# NAME                     SERVICE                      AVAILABLE   AGE
# v1beta1.metrics.k8s.io   kube-system/metrics-server   True        4d2h
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 12 Pods 1/1 Running, etcd, kube-apiserver, kube-controller-manager et kube-scheduler
# sur chacun des trois masters
kubectl get --raw='/readyz?verbose' | tail -4
# Attendu :
# [+]poststarthook/apiservice-openapi-controller ok
# [+]poststarthook/apiservice-openapiv3-controller ok
# [+]shutdown ok
# readyz check passed
```

Le répertoire de travail, les deux namespaces et les contrôles de départ :

```bash
mkdir -p ~/tshoot-lab && cd ~/tshoot-lab
kubectl create namespace tshoot-lab
# Attendu : namespace/tshoot-lab created
kubectl create namespace tshoot-lab-2
# Attendu : namespace/tshoot-lab-2 created
kubectl config set-context --current --namespace=tshoot-lab
# Attendu : Context "kubernetes-admin@kubernetes" modified.
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
# Attendu : deux Pods coredns-<hash>-<id> 1/1 Running, IP en 10.244.x.y
kubectl get node k8s-worker-02 -o jsonpath='{.spec.unschedulable}{"\n"}'
# Attendu : une ligne vide, k8s-worker-02 n'est pas cordonné
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}'
# Attendu : https://10.10.10.11:6443
```

Si `k8s-worker-02` répond `true`, quelqu'un est sur l'incident 4 : faites les autres incidents d'abord. La dernière ligne donne l'adresse de l'API par laquelle passe votre `kubectl`, l'incident 5b en a besoin. Toutes les commandes suivantes se lancent sur `k8s-master-01`, dans `~/tshoot-lab`.

## Partie 1. La facturation ne démarre pas

**Contexte.** L'équipe facturation a livré une nouvelle version de son traitement. Le Deployment `facturation` existe, mais aucun Pod n'est prêt, et l'équipe accuse le registre d'images. Sa configuration doit venir de la ConfigMap `facturation-config`, qui existe bien dans le namespace.

**Mise en panne.**

```bash
cat <<'EOF' > ~/tshoot-lab/incident1.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: facturation-config
  namespace: tshoot-lab
  labels:
    incident: "1"
data:
  app.conf: |
    devise=DZD
    tva=19
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: facturation
  namespace: tshoot-lab
  labels:
    app: facturation
    incident: "1"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: facturation
  template:
    metadata:
      labels:
        app: facturation
        incident: "1"
    spec:
      containers:
      - name: app
        image: busybox:1.63
        command:
        - sh
        - -c
        - |
          echo "demarrage facturation"
          if [ ! -f /config/app.conf ]; then
            echo "ERREUR fichier /config/app.conf introuvable" >&2
            exit 1
          fi
          echo "configuration chargee"
          cat /config/app.conf
          sleep 3600
EOF
kubectl apply -f ~/tshoot-lab/incident1.yaml
# Attendu :
# configmap/facturation-config created
# deployment.apps/facturation created
sleep 30
```

**Symptôme.** Le Deployment reste à `READY 0/1`, aucun Pod ne passe `Running`.

**Tâche (8 min).**

1. Le Deployment `facturation` du namespace `tshoot-lab` doit avoir 1 Pod `Running`, `READY 1/1`, sans redémarrage.
2. Trouvez et corrigez chaque cause, une à la fois. Ne modifiez ni la commande du conteneur ni la ConfigMap.
3. Écrivez dans `~/tshoot-lab/incident1.txt` le message d'erreur exact que l'application a écrit avant de s'arrêter.

<details>
<summary>Indice 1</summary>

L'état du Pod et la section `Events` de `kubectl describe` disent à quelle étape il bloque, avant ou après le démarrage du conteneur.

</details>

<details>
<summary>Indice 2</summary>

Une fois l'image corrigée, le Pod redémarre en boucle. Le message de l'application est dans les logs du conteneur qui vient de mourir : regardez `STATUS` avant de choisir entre `kubectl logs` et `kubectl logs --previous`.

</details>

<details>
<summary>Indice 3</summary>

Une ConfigMap qui existe n'est visible dans un conteneur que si le Pod la déclare en volume et la monte. Comparez le chemin lu par la commande avec les `volumeMounts` du conteneur.

</details>

<details>
<summary>Solution</summary>

**Lire l'état.**

```bash
kubectl -n tshoot-lab get deploy,rs,pods -l app=facturation
# Attendu, STATUS ImagePullBackOff ou ErrImagePull selon l'instant :
# NAME                          READY   UP-TO-DATE   AVAILABLE   AGE
# deployment.apps/facturation   0/1     1            0           30s
#
# NAME                                    DESIRED   CURRENT   READY   AGE
# replicaset.apps/facturation-<hash>      1         1         0       30s
#
# NAME                              READY   STATUS             RESTARTS   AGE
# pod/facturation-<hash>-<id>       0/1     ImagePullBackOff   0          30s
kubectl -n tshoot-lab describe pod -l app=facturation | sed -n '/^Events:/,$p'
# Attendu, âges et ordre variables :
# Events:
#   Type     Reason     Age                From               Message
#   ----     ------     ----               ----               -------
#   Normal   Scheduled  30s                default-scheduler  Successfully assigned tshoot-lab/facturation-<hash>-<id> to k8s-worker-02
#   Normal   BackOff    26s                kubelet            spec.containers{app}: Back-off pulling image "busybox:1.63"
#   Warning  Failed     26s                kubelet            spec.containers{app}: Error: ImagePullBackOff
#   Normal   Pulling    11s (x2 over 29s)  kubelet            spec.containers{app}: Pulling image "busybox:1.63"
#   Warning  Failed     9s (x2 over 27s)   kubelet            spec.containers{app}: Failed to pull image "busybox:1.63": unable to pull image or OCI artifact: pull image err: initializing source docker://busybox:1.63: reading manifest 1.63 in docker.io/library/busybox: manifest unknown; artifact err: [...] manifest unknown
#   Warning  Failed     9s (x2 over 27s)   kubelet            spec.containers{app}: Error: ErrImagePull
kubectl -n tshoot-lab get events --sort-by=.lastTimestamp | tail -5
# Attendu : les mêmes events, le plus récent en bas : BackOff, Failed (ImagePullBackOff), Pulling,
# Failed (manifest unknown), Failed (ErrImagePull)
```

Le Pod est planifié (event `Scheduled`), le scheduler n'y est pour rien. Le kubelet ne peut pas tirer l'image : `manifest unknown`, le tag n'existe pas dans le registre. CRI-O tente l'image puis un artefact OCI, d'où deux `manifest unknown` dans le même message. Le tag attendu est `1.36`, la version imposée du lab, `1.63` est une inversion de chiffres. Retenez `manifest unknown` (tag absent), face à `unauthorized` (droits) ou `no such host` (nom du registre).

**Corriger la première cause.** L'image se change dans le Deployment, pas dans le Pod.

```bash
kubectl -n tshoot-lab set image deployment/facturation app=busybox:1.36
# Attendu : deployment.apps/facturation image updated
sleep 20
kubectl -n tshoot-lab get rs,pods -l app=facturation
# Attendu :
# NAME                                     DESIRED   CURRENT   READY   AGE
# replicaset.apps/facturation-<hash-2>     1         1         0       21s
# replicaset.apps/facturation-<hash-1>     0         0         0       51s
#
# NAME                               READY   STATUS   RESTARTS      AGE
# pod/facturation-<hash-2>-<id>      0/1     Error    2 (19s ago)   20s
```

Le nouveau ReplicaSet porte la bonne image. L'ancien est déjà à 0 : son Pod n'a jamais été disponible, le Deployment le supprime sans attendre le nouveau, il n'y a aucune disponibilité à protéger. Le nouveau Pod démarre puis meurt, c'est un autre problème. `STATUS` alterne entre `Error` et `CrashLoopBackOff` selon l'instant.

**Lire les logs**, puis l'état du conteneur et ses montages.

```bash
kubectl -n tshoot-lab logs deploy/facturation -c app
# Attendu :
# demarrage facturation
# ERREUR fichier /config/app.conf introuvable
kubectl -n tshoot-lab describe pod -l app=facturation | grep -A6 'Last State'
# Attendu :
#     Last State:     Terminated
#       Reason:       Error
#       Exit Code:    1
#       Started:      <date>
#       Finished:     <date>
#     Ready:          False
#     Restart Count:  2
kubectl -n tshoot-lab get pod -l app=facturation -o yaml | grep -A12 volumeMounts
# Attendu : deux blocs (spec, puis status), chacun avec un seul montage, celui du ServiceAccount :
#       volumeMounts:
#       - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
#         name: kube-api-access-<id>
#         readOnly: true
```

Quel conteneur lire, selon `STATUS` :

- `Error` ou `OOMKilled` : `kubectl logs`, sans `--previous`. Le conteneur courant est déjà le conteneur mort, celui d'avant a été supprimé par le kubelet, qui ne garde qu'un conteneur mort.
- `Running` avec `RESTARTS` supérieur à 0 : `kubectl logs --previous`. Le conteneur a redémarré et tourne de nouveau, le mort est l'instance précédente.

Le piège : sur un Pod en `Error`, `kubectl logs --previous` répond `unable to retrieve container logs for cri-o://<id>`, sans retour à la ligne, et un `grep` derrière ne trouve rien. En cas de doute, `kubectl logs` d'abord : s'il ne montre qu'une instance qui tourne, `--previous` donne l'instance morte.

Trois sources concordent : les logs donnent le message de l'application, `Exit Code 1` désigne une erreur applicative (ni un `137`, ni un `127` de commande introuvable), et seul le volume du ServiceAccount est monté. La ConfigMap existe, mais rien ne la monte en `/config`.

La réponse de la tâche 3. La phase d'un Pod qui redémarre en boucle reste `Running`, quel que soit son `STATUS`, d'où le `--field-selector` :

```bash
POD=$(kubectl -n tshoot-lab get pods -l app=facturation --field-selector=status.phase=Running -o name | head -1)
kubectl -n tshoot-lab logs "$POD" -c app | grep ERREUR > ~/tshoot-lab/incident1.txt
cat ~/tshoot-lab/incident1.txt
# Attendu : ERREUR fichier /config/app.conf introuvable
```

Ici `kubectl logs` suffit dans tous les cas : le script meurt en une fraction de seconde, une instance qui vient de redémarrer a déjà écrit la même ligne.

**Corriger la seconde cause.** Le volume et le montage s'ajoutent au gabarit du Deployment :

```bash
kubectl -n tshoot-lab patch deployment facturation --type=json -p='[
  {"op":"add","path":"/spec/template/spec/volumes","value":[{"name":"config","configMap":{"name":"facturation-config"}}]},
  {"op":"add","path":"/spec/template/spec/containers/0/volumeMounts","value":[{"name":"config","mountPath":"/config"}]}
]'
# Attendu : deployment.apps/facturation patched
kubectl -n tshoot-lab rollout status deployment/facturation --timeout=90s
# Attendu : quelques lignes Waiting for deployment "facturation" rollout to finish, puis
# deployment "facturation" successfully rolled out
```

`kubectl edit deployment facturation` convient aussi, c'est souvent plus rapide à l'examen.

**Vérification.**

```bash
kubectl -n tshoot-lab get deploy,rs,pods -l app=facturation
# Attendu : deployment.apps/facturation 1/1, trois ReplicaSets dont un seul à 1,
# le nouveau Pod 1/1 Running avec RESTARTS 0. L'ancien Pod peut rester listé en Terminating quelques secondes.
kubectl -n tshoot-lab logs deploy/facturation -c app
# Attendu, la première ligne seulement si l'ancien Pod est encore là :
# Found 2 pods, using pod/facturation-<hash-3>-<id>
# demarrage facturation
# configuration chargee
# devise=DZD
# tva=19
cat ~/tshoot-lab/incident1.txt
# Attendu : ERREUR fichier /config/app.conf introuvable
```

`RESTARTS 0` sur le nouveau Pod, les anciens ReplicaSets à 0. Devant un Pod qui redémarre, l'ordre de lecture est : `describe` (état, `Last State`, events), puis les logs du conteneur mort, `kubectl logs` en `Error` ou `OOMKilled`, `kubectl logs --previous` s'il tourne de nouveau.

</details>

**Remise à zéro avant l'incident suivant.**

```bash
kubectl -n tshoot-lab delete deployment,configmap -l incident=1
# Attendu :
# deployment.apps "facturation" deleted from tshoot-lab namespace
# configmap "facturation-config" deleted from tshoot-lab namespace
```

La commande rend la main dès que le Deployment est supprimé, ses Pods partent ensuite. Le Pod `facturation` peut encore apparaître en `Terminating` au début de l'incident suivant.

## Partie 2. L'annuaire ne répond plus

**Contexte.** L'annuaire interne tourne en deux réplicas derrière le Service `annuaire`. Les postes clients reçoivent des erreurs de connexion, l'équipe applicative jure que nginx fonctionne. Plusieurs causes s'empilent : vous ne verrez la suivante qu'après avoir corrigé la précédente.

**Mise en panne.**

```bash
cat <<'EOF' > ~/tshoot-lab/incident2.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: annuaire
  namespace: tshoot-lab
  labels:
    app: annuaire
    incident: "2"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: annuaire
  template:
    metadata:
      labels:
        app: annuaire
        incident: "2"
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        readinessProbe:
          httpGet:
            path: /healthz
            port: 80
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: annuaire
  namespace: tshoot-lab
  labels:
    incident: "2"
spec:
  selector:
    app: annuaire-api
  ports:
  - port: 80
    targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: tshoot-lab
  labels:
    app: client
    incident: "2"
spec:
  containers:
  - name: client
    image: busybox:1.36
    command: ["sleep", "3600"]
EOF
kubectl apply -f ~/tshoot-lab/incident2.yaml
# Attendu :
# deployment.apps/annuaire created
# service/annuaire created
# pod/client created
kubectl -n tshoot-lab wait --for=condition=Ready pod/client --timeout=60s
# Attendu : pod/client condition met
sleep 20
```

**Symptôme.** Depuis un Pod du namespace, `http://annuaire` refuse la connexion.

**Tâche (12 min).**

1. Depuis le Pod `client`, `wget -qO- -T 3 http://annuaire` doit renvoyer la page d'accueil de nginx.
2. Corrigez les objets existants, sans supprimer ni recréer le Service ou le Deployment, et sans changer l'image.
3. Écrivez dans `~/tshoot-lab/incident2.txt` chaque cause trouvée, une par ligne, dans l'ordre où vous les avez trouvées.

<details>
<summary>Indice 1</summary>

Commencez par les Pods derrière le Service. Un Pod `Running` n'est pas forcément prêt : regardez la colonne `READY` et les events `Unhealthy`.

</details>

<details>
<summary>Indice 2</summary>

Un Service ne connaît ses Pods que par son sélecteur. `kubectl -n tshoot-lab get endpointslices -l kubernetes.io/service-name=annuaire` montre les adresses qu'il a réellement retenues.

</details>

<details>
<summary>Indice 3</summary>

Si les adresses sont là mais que la connexion est refusée, comparez le port vers lequel le Service envoie le trafic avec le port sur lequel le conteneur écoute. Testez aussi l'IP d'un Pod directement.

</details>

<details>
<summary>Solution</summary>

**Le symptôme.**

```bash
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 http://annuaire
# Attendu :
# wget: can't connect to remote host (10.x.y.z): Connection refused
# command terminated with exit code 1
```

Le nom se résout (le DNS donne la ClusterIP), la connexion est refusée tout de suite. Avec kube-proxy en mode iptables, un Service sans endpoint prêt répond par un refus (`REJECT`), pas par un délai.

**Cause 1, la readiness probe.** Lire l'état :

```bash
kubectl -n tshoot-lab get pods -l app=annuaire -o wide
# Attendu : deux Pods annuaire-<hash>-<id> 0/1 Running, RESTARTS 0, un sur chaque worker
kubectl -n tshoot-lab get events --field-selector reason=Unhealthy --sort-by=.lastTimestamp | tail -2
# Attendu :
# 2s          Warning   Unhealthy   pod/annuaire-<hash>-<id>   Readiness probe failed: HTTP probe failed with statuscode: 404
# 1s          Warning   Unhealthy   pod/annuaire-<hash>-<id>   Readiness probe failed: HTTP probe failed with statuscode: 404
```

`Running 0/1` sans redémarrage, c'est une readiness probe : une liveness ferait redémarrer le conteneur. La preuve que nginx répond sur `/` et pas sur `/healthz` :

```bash
IP=$(kubectl -n tshoot-lab get pod -l app=annuaire -o jsonpath='{.items[0].status.podIP}')
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 "http://$IP/healthz"
# Attendu :
# wget: server returned error: HTTP/1.1 404 Not Found
# command terminated with exit code 1
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 "http://$IP/" | grep -i '<title>'
# Attendu : <title>Welcome to nginx!</title>
```

Corriger une seule cause :

```bash
kubectl -n tshoot-lab patch deployment annuaire --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}]'
# Attendu : deployment.apps/annuaire patched
kubectl -n tshoot-lab rollout status deployment/annuaire --timeout=90s
# Attendu : quelques lignes Waiting for deployment "annuaire" rollout to finish, puis
# deployment "annuaire" successfully rolled out
kubectl -n tshoot-lab get pods -l app=annuaire
# Attendu : deux nouveaux Pods 1/1 Running, parfois un ancien encore 0/1 Terminating
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 http://annuaire
# Attendu :
# wget: can't connect to remote host (10.x.y.z): Connection refused
# command terminated with exit code 1
```

Les Pods sont prêts, le Service ne répond toujours pas. On remonte la chaîne.

**Cause 2, le sélecteur.**

```bash
kubectl -n tshoot-lab get endpointslices -l kubernetes.io/service-name=annuaire
# Attendu :
# NAME             ADDRESSTYPE   PORTS     ENDPOINTS   AGE
# annuaire-<id>    IPv4          <unset>   <unset>     30s
kubectl -n tshoot-lab get service annuaire -o jsonpath='{.spec.selector}{"\n"}'
# Attendu : {"app":"annuaire-api"}
kubectl -n tshoot-lab get pods --show-labels
# Attendu, plus parfois le Pod facturation en Terminating :
# NAME                        READY   STATUS    RESTARTS   AGE   LABELS
# annuaire-<hash>-<id>        1/1     Running   0          6s    app=annuaire,incident=2,pod-template-hash=<hash>
# annuaire-<hash>-<id>        1/1     Running   0          4s    app=annuaire,incident=2,pod-template-hash=<hash>
# client                      1/1     Running   0          30s   app=client,incident=2
kubectl -n tshoot-lab get pods -l app=annuaire-api
# Attendu : No resources found in tshoot-lab namespace.
```

L'EndpointSlice est vide : aucun Pod ne porte `app=annuaire-api`. `kubectl get endpoints annuaire` donnerait la même information avec un avertissement : l'API Endpoints est dépréciée depuis la v1.33, on lit les EndpointSlices. La correction, par un patch de fusion qui remplace la clé `app` :

```bash
kubectl -n tshoot-lab patch service annuaire -p '{"spec":{"selector":{"app":"annuaire"}}}'
# Attendu : service/annuaire patched
kubectl -n tshoot-lab get endpointslices -l kubernetes.io/service-name=annuaire
# Attendu :
# NAME             ADDRESSTYPE   PORTS   ENDPOINTS                     AGE
# annuaire-<id>    IPv4          8080    10.244.x.y,10.244.x.z         31s
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 http://annuaire
# Attendu :
# wget: can't connect to remote host (10.x.y.z): Connection refused
# command terminated with exit code 1
```

**Cause 3, le `targetPort`.** Les adresses sont là, mais sur le port `8080`. L'IP est relue : le rollout de la cause 1 a remplacé les Pods.

```bash
IP=$(kubectl -n tshoot-lab get pod -l app=annuaire -o jsonpath='{.items[0].status.podIP}')
kubectl -n tshoot-lab get service annuaire -o jsonpath='{.spec.ports[0].port} -> {.spec.ports[0].targetPort}{"\n"}'
# Attendu : 80 -> 8080
kubectl -n tshoot-lab get pods -l app=annuaire -o jsonpath='{.items[0].spec.containers[0].ports[0].containerPort}{"\n"}'
# Attendu : 80
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 "http://$IP:8080/"
# Attendu :
# wget: can't connect to remote host (10.244.x.y): Connection refused
# command terminated with exit code 1
```

Le Pod répond sur `80` et refuse sur `8080` : le Service envoie le trafic sur un port où rien n'écoute. La correction :

```bash
kubectl -n tshoot-lab patch service annuaire --type=json -p='[{"op":"replace","path":"/spec/ports/0/targetPort","value":80}]'
# Attendu : service/annuaire patched
```

**Vérification**, et la réponse de la tâche 3.

```bash
kubectl -n tshoot-lab describe service annuaire | grep -E 'Selector|TargetPort|Endpoints'
# Attendu :
# Selector:                 app=annuaire
# TargetPort:               80/TCP
# Endpoints:                10.244.x.y:80,10.244.x.z:80
kubectl -n tshoot-lab exec client -- wget -qO- -T 3 http://annuaire | grep -i '<title>'
# Attendu : <title>Welcome to nginx!</title>
printf '%s\n' "readiness probe sur /healthz, nginx repond 404" \
  "selecteur du Service app=annuaire-api, les Pods portent app=annuaire" \
  "targetPort 8080, le conteneur ecoute sur 80" > ~/tshoot-lab/incident2.txt
cat ~/tshoot-lab/incident2.txt
# Attendu : les trois lignes, dans cet ordre
```

Selon l'ordre de vos lectures, vous avez pu trouver le sélecteur avant la probe, c'est juste aussi. Ce qui compte : une cause corrigée et vérifiée à la fois. EndpointSlice vide, on regarde le sélecteur et la readiness. EndpointSlice remplie mais connexion refusée, on regarde le `targetPort` et le port d'écoute réel.

</details>

**Remise à zéro avant l'incident suivant.**

```bash
kubectl -n tshoot-lab delete deployment,service,pod -l incident=2
# Attendu, au bout d'une trentaine de secondes :
# deployment.apps "annuaire" deleted from tshoot-lab namespace
# service "annuaire" deleted from tshoot-lab namespace
# pod "annuaire-<hash>-<id>" deleted from tshoot-lab namespace
# pod "annuaire-<hash>-<id>" deleted from tshoot-lab namespace
# pod "client" deleted from tshoot-lab namespace
```

La suppression d'un Pod attend sa fin. `sleep` tourne en PID 1 dans `client` et ignore `SIGTERM` : le Pod attend ses 30 s de délai de grâce avant d'être tué.

## Partie 3. Plus aucun nom ne se résout

**Contexte.** Dans `tshoot-lab`, le front web n'arrive plus à joindre le service `catalogue`, et le Pod `rapport`, qui génère les états du soir, échoue aussi. L'équipe sécurité a déployé une NetworkPolicy la veille, l'équipe reporting a personnalisé la configuration DNS de son Pod. Les autres namespaces ne signalent rien. Le namespace `tshoot-lab-2`, vide, sert de témoin.

**Mise en panne.**

```bash
cat <<'EOF' > ~/tshoot-lab/incident3.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  namespace: tshoot-lab
  labels:
    app: catalogue
    incident: "3"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: catalogue
  template:
    metadata:
      labels:
        app: catalogue
        incident: "3"
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: catalogue
  namespace: tshoot-lab
  labels:
    incident: "3"
spec:
  selector:
    app: catalogue
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: front
  namespace: tshoot-lab
  labels:
    app: front
    incident: "3"
spec:
  containers:
  - name: front
    image: busybox:1.36
    command: ["sleep", "3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: rapport
  namespace: tshoot-lab
  labels:
    app: rapport
    incident: "3"
spec:
  dnsPolicy: "None"
  dnsConfig:
    nameservers:
    - 10.96.0.53
    searches:
    - tshoot-lab.svc.cluster.local
    - svc.cluster.local
    - cluster.local
    options:
    - name: ndots
      value: "5"
  containers:
  - name: rapport
    image: busybox:1.36
    command: ["sleep", "3600"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: trafic-front
  namespace: tshoot-lab
  labels:
    incident: "3"
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: catalogue
    ports:
    - protocol: TCP
      port: 80
EOF
kubectl apply -f ~/tshoot-lab/incident3.yaml
# Attendu :
# deployment.apps/catalogue created
# service/catalogue created
# pod/front created
# pod/rapport created
# networkpolicy.networking.k8s.io/trafic-front created
kubectl -n tshoot-lab wait --for=condition=Ready pod/front pod/rapport --timeout=60s
# Attendu :
# pod/front condition met
# pod/rapport condition met
kubectl -n tshoot-lab rollout status deployment/catalogue --timeout=60s
# Attendu : deployment "catalogue" successfully rolled out
```

**Symptôme.** `front` ne trouve plus `catalogue` par son nom, `rapport` non plus.

**Tâche (10 min).**

1. Depuis `front`, `wget -qO- -T 3 http://catalogue` doit renvoyer la page de nginx.
2. Depuis `rapport`, `nslookup catalogue` doit répondre avec la ClusterIP du Service.
3. Ne touchez ni à CoreDNS, ni à sa ConfigMap, ni à aucun objet de `kube-system`. Ne supprimez pas la NetworkPolicy : l'équipe sécurité veut garder la restriction de sortie, seul le strict nécessaire doit être ouvert.
4. Montrez que CoreDNS est sain avant de corriger quoi que ce soit dans `tshoot-lab`.

<details>
<summary>Indice 1</summary>

Comparez le même test DNS dans `tshoot-lab` et dans `tshoot-lab-2`. Si le témoin répond, la panne est locale au namespace, pas au cluster.

</details>

<details>
<summary>Indice 2</summary>

Une NetworkPolicy de type `Egress` interdit tout ce qu'elle n'autorise pas, y compris les requêtes vers les Pods CoreDNS du namespace `kube-system`, en UDP et en TCP sur le port 53.

</details>

<details>
<summary>Indice 3</summary>

Si un seul Pod échoue encore après la correction, lisez son `/etc/resolv.conf` et comparez-le à celui d'un Pod qui fonctionne. `dnsPolicy` est un champ immuable d'un Pod.

</details>

<details>
<summary>Solution</summary>

**Le symptôme.**

```bash
kubectl -n tshoot-lab exec front -- wget -qO- -T 3 http://catalogue
# Attendu :
# wget: bad address 'catalogue'
# command terminated with exit code 1
kubectl -n tshoot-lab exec front -- nslookup catalogue
# Attendu :
# ;; connection timed out; no servers could be reached
# command terminated with exit code 1
```

`bad address` et `connection timed out` : la requête DNS ne reçoit aucune réponse. Ce n'est pas un `NXDOMAIN`, qui voudrait dire que le serveur a répondu que le nom n'existe pas.

**Lire l'état, d'abord le DNS du cluster.** Le même test, lancé dans le témoin puis dans le namespace en panne :

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
# Attendu : deux Pods coredns-<hash>-<id> 1/1 Running
kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns
# Attendu :
# NAME             ADDRESSTYPE   PORTS        ENDPOINTS                       AGE
# kube-dns-<id>    IPv4          53,53,9153   10.244.x.y,10.244.x.z           4d3h
kubectl run -n tshoot-lab-2 -it --rm dnstest --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default.svc.cluster.local
# Attendu, entre des lignes d'information de kubectl :
# Server:		10.96.0.10
# Address:	10.96.0.10:53
#
# Name:	kubernetes.default.svc.cluster.local
# Address: 10.96.0.1
#
# pod "dnstest" deleted from tshoot-lab-2 namespace
kubectl -n tshoot-lab-2 delete pod dnstest --ignore-not-found --now
kubectl run -n tshoot-lab -it --rm dnstest --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default.svc.cluster.local
# Attendu :
# ;; connection timed out; no servers could be reached
#
# pod "dnstest" deleted from tshoot-lab namespace
# pod tshoot-lab/dnstest terminated (Error)
kubectl -n tshoot-lab delete pod dnstest --ignore-not-found --now
```

CoreDNS tourne, son Service a des endpoints, le témoin résout : la panne est dans `tshoot-lab`. Le test porte sur le nom complet : le `nslookup` de busybox n'applique pas la liste `search` à un nom qui contient un point, et `nslookup kubernetes.default` répond `NXDOMAIN` même sans aucune panne. Un nom court comme `catalogue` passe bien par la liste `search`.

Le conteneur `dnstest` finit en une seconde. Quand il a fini avant que `kubectl` s'y attache (message `warning: couldn't attach to pod/dnstest, falling back to streaming logs`), `--rm` peut laisser le Pod derrière lui : le `delete` qui suit le retire, sinon le `kubectl run` suivant échoue sur un Pod déjà existant. S'il n'y a plus rien à supprimer, il ne dit rien.

**Remonter la chaîne, ce qui filtre le namespace.**

```bash
kubectl -n tshoot-lab get networkpolicy
# Attendu :
# NAME           POD-SELECTOR   AGE
# trafic-front   <none>         40s
kubectl -n tshoot-lab describe networkpolicy trafic-front
# Attendu, à partir de la ligne Spec :
# Spec:
#   PodSelector:     <none> (Allowing the specific traffic to all pods in this namespace)
#   Not affecting ingress traffic
#   Allowing egress traffic:
#     To Port: 80/TCP
#     To:
#       PodSelector: app=catalogue
#   Policy Types: Egress
```

`PodSelector <none>` : la politique s'applique à tous les Pods du namespace, `dnstest` compris. Seule la sortie vers `app=catalogue` en TCP 80 est permise, le port 53 vers CoreDNS est donc bloqué. Calico applique la politique après la traduction de la ClusterIP `10.96.0.10` en IP de Pod : la règle doit viser les Pods CoreDNS et le port 53, pas l'adresse du Service.

**Corriger une seule cause.** On ajoute une règle, on ne supprime rien :

```bash
kubectl -n tshoot-lab patch networkpolicy trafic-front --type=json -p='[{"op":"add","path":"/spec/egress/-","value":{
  "to":[{"namespaceSelector":{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}},
         "podSelector":{"matchLabels":{"k8s-app":"kube-dns"}}}],
  "ports":[{"protocol":"UDP","port":53},{"protocol":"TCP","port":53}]}}]'
# Attendu : networkpolicy.networking.k8s.io/trafic-front patched
kubectl -n tshoot-lab exec front -- wget -qO- -T 3 http://catalogue | grep -i '<title>'
# Attendu : <title>Welcome to nginx!</title>
kubectl -n tshoot-lab exec rapport -- nslookup catalogue
# Attendu :
# ;; connection timed out; no servers could be reached
#
# command terminated with exit code 1
```

`namespaceSelector` et `podSelector` sont dans le **même** élément de `to` : « les Pods `kube-dns` du namespace `kube-system` ». Deux éléments séparés ouvriraient tout `kube-system`, plus tous les Pods `kube-dns` du namespace courant (lab 13). `front` fonctionne, `rapport` échoue encore : deuxième cause.

**Cause 2, la configuration DNS du Pod `rapport`.** Lire, dans le Pod :

```bash
kubectl -n tshoot-lab exec rapport -- cat /etc/resolv.conf
# Attendu :
# search tshoot-lab.svc.cluster.local svc.cluster.local cluster.local
# nameserver 10.96.0.53
# options ndots:5
kubectl -n tshoot-lab exec front -- cat /etc/resolv.conf
# Attendu :
# search tshoot-lab.svc.cluster.local svc.cluster.local cluster.local
# nameserver 10.96.0.10
# options ndots:5
kubectl -n tshoot-lab get pod rapport -o jsonpath='{.spec.dnsPolicy}{"\n"}{.spec.dnsConfig.nameservers}{"\n"}'
# Attendu :
# None
# ["10.96.0.53"]
kubectl -n kube-system get service kube-dns -o jsonpath='{.spec.clusterIP}{"\n"}'
# Attendu : 10.96.0.10
```

`dnsPolicy: None` remplace toute la configuration du kubelet par `dnsConfig`, et le serveur `10.96.0.53` n'existe pas. La NetworkPolicy n'y est pour rien : elle bloquerait aussi ce serveur, mais il n'y a personne derrière.

**Correction.** `dnsPolicy` et `dnsConfig` sont immuables, on recrée le Pod :

```bash
kubectl -n tshoot-lab delete pod rapport --now
# Attendu : pod "rapport" deleted from tshoot-lab namespace
cat <<'EOF' > ~/tshoot-lab/rapport.yaml
apiVersion: v1
kind: Pod
metadata:
  name: rapport
  namespace: tshoot-lab
  labels:
    app: rapport
    incident: "3"
spec:
  dnsPolicy: ClusterFirst
  containers:
  - name: rapport
    image: busybox:1.36
    command: ["sleep", "3600"]
EOF
kubectl apply -f ~/tshoot-lab/rapport.yaml
# Attendu : pod/rapport created
kubectl -n tshoot-lab wait --for=condition=Ready pod/rapport --timeout=60s
# Attendu : pod/rapport condition met
```

À l'examen, `kubectl edit` refuse la modification et enregistre une copie dans `/tmp/kubectl-edit-<id>.yaml` : `kubectl replace --force -f` de cette copie supprime et recrée le Pod en une commande.

**Vérification.**

```bash
kubectl -n tshoot-lab exec rapport -- nslookup catalogue
# Attendu, ordre des lignes variable :
# Server:		10.96.0.10
# Address:	10.96.0.10:53
#
# ** server can't find catalogue.cluster.local: NXDOMAIN
# ** server can't find catalogue.cluster.local: NXDOMAIN
#
# Name:	catalogue.tshoot-lab.svc.cluster.local
# Address: 10.x.y.z
#
# ** server can't find catalogue.svc.cluster.local: NXDOMAIN
# ** server can't find catalogue.svc.cluster.local: NXDOMAIN
#
# command terminated with exit code 1
kubectl -n tshoot-lab exec front -- wget -qO- -T 3 http://catalogue | grep -i '<title>'
# Attendu : <title>Welcome to nginx!</title>
kubectl -n tshoot-lab exec front -- wget -qO- -T 3 http://kubernetes.default.svc:443 2>&1 | tail -1
# Attendu, au bout de 3 s : command terminated with exit code 1
```

Le `nslookup` de busybox interroge chaque domaine de la liste `search`, en A et en AAAA, et affiche tout : les `NXDOMAIN` sur `catalogue.cluster.local` et `catalogue.svc.cluster.local` sont normaux, et ils donnent le code de sortie 1. La ligne qui compte est `Name: catalogue.tshoot-lab.svc.cluster.local` avec la ClusterIP du Service.

La dernière commande prouve que la restriction voulue par l'équipe sécurité tient toujours : le nom se résout, mais la sortie vers l'API expire au bout des 3 s de `-T 3`. Seuls le DNS et `catalogue` sont ouverts.

</details>

**Remise à zéro avant l'incident suivant.**

```bash
kubectl -n tshoot-lab delete networkpolicy,deployment,service,pod -l incident=3
# Attendu, au bout d'une trentaine de secondes : la NetworkPolicy, le Deployment, le Service
# et les Pods catalogue, front et rapport, deleted from tshoot-lab namespace
kubectl -n tshoot-lab get all,networkpolicy
# Attendu : No resources found in tshoot-lab namespace.
```

Aucune NetworkPolicy ne doit rester dans `tshoot-lab`, sinon elle fausserait les incidents suivants.

## Partie 4. Un worker passe NotReady

> **Un groupe à la fois.** Cet incident arrête le kubelet du vrai Node `k8s-worker-02`. Il se fait par un seul groupe à la fois, ou en démonstration par le formateur, jamais pendant un examen ni pendant une autre session. Pendant une démonstration, les participants ne lancent que les commandes de lecture de la solution et notent leurs réponses.

**Contexte.** La supervision signale que `k8s-worker-02` ne remonte plus. L'équipe d'exploitation a cordonné et drainé le Node avant de vous passer la main. Deux tickets se succèdent sur ce Node : d'abord un arrêt du service, puis, après sa réparation, une modification de configuration malheureuse.

### 4.1 Préparer le Node

**Vérification préalable, cordon et drain.**

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, aucun SchedulingDisabled
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 12 Pods 1/1 Running
kubectl cordon k8s-worker-02
# Attendu : node/k8s-worker-02 cordoned
kubectl drain k8s-worker-02 --ignore-daemonsets --delete-emptydir-data
# Attendu :
# node/k8s-worker-02 already cordoned
# Warning: ignoring DaemonSet-managed Pods: csi-nfs/csi-nfs-node-<id>, kube-system/calico-node-<id>, kube-system/kube-proxy-<id>, metallb-system/speaker-<id>
# puis une ligne evicting pod <namespace>/<pod> et une ligne pod/<pod> evicted par Pod à déplacer
# (traefik, headlamp, metrics-server, s'ils tournent sur ce Node), et pour finir :
# node/k8s-worker-02 drained
kubectl get pods -A -o wide --field-selector spec.nodeName=k8s-worker-02
# Attendu : seulement les Pods des DaemonSets, csi-nfs-node, calico-node, kube-proxy et speaker
sudo grep -e '--node-monitor-grace-period' /etc/kubernetes/manifests/kube-controller-manager.yaml \
  || echo "node-monitor-grace-period non fixe, valeur par defaut"
# Attendu : node-monitor-grace-period non fixe, valeur par defaut
```

Si `k8s-worker-02` est déjà `SchedulingDisabled` ou `NotReady` à la première commande, un autre groupe est dessus : arrêtez-vous. Les 5 Nodes doivent être `Ready` et les 12 Pods du control plane `Running` avant de commencer. La liste des DaemonSets dépend de ce qui est installé sur le cluster. Les Pods déplacés par le drain restent sur `k8s-worker-01` après le `uncordon` de fin d'incident : Kubernetes ne rééquilibre pas seul. Si `drain` refuse à cause d'un Pod nu, sans contrôleur (Deployment, ReplicaSet, Job...), c'est un reste d'un incident précédent ou d'un autre groupe : faites le point avec le formateur, n'ajoutez pas `--force` sans savoir à qui il appartient.

`--node-monitor-grace-period` n'est pas fixé, kube-controller-manager garde sa valeur par défaut : 50 s sans nouvelle du kubelet avant de passer le Node `NotReady`.

**Sauvegarde.** Sans `-p` : si le répertoire existe déjà, `mkdir` répond `mkdir: cannot create directory '/root/tshoot-backup': File exists` et rien d'autre ne s'exécute. Un autre groupe est sur l'incident, ou un nettoyage a été oublié : arrêtez-vous et appelez le formateur.

```bash
ssh k8s-worker-02 'sudo mkdir /root/tshoot-backup \
  && sudo cp -a /var/lib/kubelet/config.yaml /root/tshoot-backup/kubelet-config.yaml \
  && sudo cp -a /var/lib/kubelet/config.yaml /root/tshoot-backup/kubelet-config.yaml-$(date +%F-%H%M) \
  && systemctl is-enabled kubelet && systemctl is-active kubelet \
  && sudo ls -l /root/tshoot-backup/'
# Attendu :
# enabled
# active
# total 8
# -rw-r--r-- 1 root root 1151 <date du fichier> kubelet-config.yaml
# -rw-r--r-- 1 root root 1151 <date du fichier> kubelet-config.yaml-<date>-<heure>
```

**Restauration, à préparer maintenant et à jouer à la fin de l'incident.** Ne lancez pas ce bloc maintenant. Lisez-le, gardez-le ouvert : il remet la configuration sauvegardée, réactive et relance le kubelet, vérifie le retour à la normale, puis décordonne le Node. Il se joue une fois, en entier, à la fin de la variante b (section [4.4](#44-fin-de-lincident-4)), ou en secours à tout moment si le Node ne revient pas.

```bash
ssh k8s-worker-02 'sudo cp -a /root/tshoot-backup/kubelet-config.yaml /var/lib/kubelet/config.yaml \
  && sudo systemctl enable kubelet && sudo systemctl restart kubelet'
ssh k8s-worker-02 'systemctl is-enabled kubelet; systemctl is-active kubelet; \
  sudo cmp /root/tshoot-backup/kubelet-config.yaml /var/lib/kubelet/config.yaml && echo "config.yaml identique a la sauvegarde"'
# Attendu :
# enabled
# active
# config.yaml identique a la sauvegarde
kubectl wait --for=condition=Ready node/k8s-worker-02 --timeout=120s
# Attendu : node/k8s-worker-02 condition met
kubectl get nodes
# Attendu : k8s-worker-02 Ready,SchedulingDisabled, les 4 autres Ready
# Seulement à la fin de l'incident 4, après la variante b
kubectl uncordon k8s-worker-02
# Attendu : node/k8s-worker-02 uncordoned
kubectl get nodes
# Attendu : 5 nœuds Ready, plus aucun SchedulingDisabled
```

### 4.2 Variante a, le service kubelet

**Mise en panne**, par le groupe qui a la main ou par le formateur :

```bash
ssh k8s-worker-02 'sudo systemctl disable --now kubelet'
# Attendu : Removed '/etc/systemd/system/multi-user.target.wants/kubelet.service'.
sleep 60
```

**Symptôme.** `k8s-worker-02` apparaît `NotReady` dans `kubectl get nodes`.

**Tâche (6 min).**

1. `k8s-worker-02` doit redevenir `Ready` (il reste cordonné, c'est voulu).
2. La réparation doit survivre à un redémarrage du Node.
3. Notez dans `~/tshoot-lab/incident4.txt` la condition `Ready` lue dans `describe node`, et la cause.

<details>
<summary>Indice 1</summary>

`kubectl describe node` dit qui ne parle plus. Un message `Kubelet stopped posting node status.` désigne le kubelet, pas le réseau des Pods ni le runtime.

</details>

<details>
<summary>Indice 2</summary>

Sur le Node, `systemctl status kubelet` donne l'état du service, et sa ligne `Loaded` dit s'il démarre au boot.

</details>

<details>
<summary>Solution</summary>

**Lire l'état, depuis l'API.**

```bash
kubectl get nodes
# Attendu :
# NAME            STATUS                        ROLES           AGE    VERSION
# k8s-master-01   Ready                         control-plane   4d3h   v1.37.4
# k8s-master-02   Ready                         control-plane   4d3h   v1.37.4
# k8s-master-03   Ready                         control-plane   4d3h   v1.37.4
# k8s-worker-01   Ready                         worker          4d3h   v1.37.4
# k8s-worker-02   NotReady,SchedulingDisabled   worker          4d3h   v1.37.4
kubectl describe node k8s-worker-02 | grep -A8 '^Conditions'
# Attendu, dates variables :
# Conditions:
#   Type                 Status    LastHeartbeatTime                 LastTransitionTime                Reason              Message
#   ----                 ------    -----------------                 ------------------                ------              -------
#   NetworkUnavailable   False     Wed, 23 Dec 2026 21:16:15 +0000   Wed, 23 Dec 2026 21:16:15 +0000   CalicoIsUp          Calico is running on this node
#   MemoryPressure       Unknown   Wed, 23 Dec 2026 23:35:13 +0000   Wed, 23 Dec 2026 23:40:44 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
#   DiskPressure         Unknown   Wed, 23 Dec 2026 23:35:13 +0000   Wed, 23 Dec 2026 23:40:44 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
#   PIDPressure          Unknown   Wed, 23 Dec 2026 23:35:13 +0000   Wed, 23 Dec 2026 23:40:44 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
#   Ready                Unknown   Wed, 23 Dec 2026 23:35:13 +0000   Wed, 23 Dec 2026 23:40:44 +0000   NodeStatusUnknown   Kubelet stopped posting node status.
kubectl describe node k8s-worker-02 | grep -A3 '^Taints'
# Attendu :
# Taints:             node.kubernetes.io/unreachable:NoExecute
#                     node.kubernetes.io/unreachable:NoSchedule
#                     node.kubernetes.io/unschedulable:NoSchedule
# Unschedulable:      true
kubectl -n kube-node-lease get lease k8s-worker-02 -o jsonpath='{.spec.renewTime}{"\n"}'
# Attendu : l'heure de la panne, à quelques secondes près, par exemple 2026-12-23T23:39:51.802092Z
date -u +%FT%TZ
# Attendu : une minute plus tard, par exemple 2026-12-23T23:40:56Z
```

Le Node passe `NotReady` une cinquantaine de secondes après l'arrêt du kubelet. Si `kubectl get nodes` l'affiche encore `Ready`, relancez-le 10 s plus tard.

Les quatre conditions du kubelet passent à `Unknown` : ce n'est pas un problème de mémoire ou de disque, le kubelet ne répond plus du tout. `NetworkUnavailable` reste `False`, c'est Calico qui la pose, pas le kubelet. Les deux horloges ne disent pas la même chose : le kubelet renouvelle son Lease dans `kube-node-lease` toutes les 10 s, c'est le battement de cœur, et le Lease s'est arrêté à l'heure de la panne. Le statut complet du Node, lui, n'est republié que toutes les 5 minutes s'il ne change pas, d'où un `LastHeartbeatTime` plus ancien. Le taint `unreachable:NoExecute` évincerait après 300 s les Pods qui n'ont pas de toleration, ici il n'y en a plus, le Node a été drainé. Le taint `unschedulable` vient du cordon.

**Lire, sur le Node.**

```bash
ssh k8s-worker-02 'systemctl status kubelet --no-pager | head -4'
# Attendu :
# ○ kubelet.service - kubelet: The Kubernetes Node Agent
#      Loaded: loaded (/usr/lib/systemd/system/kubelet.service; disabled; preset: enabled)
#     Drop-In: /usr/lib/systemd/system/kubelet.service.d
#              └─10-kubeadm.conf
ssh k8s-worker-02 'systemctl is-enabled kubelet; systemctl is-active crio'
# Attendu :
# disabled
# active
ssh k8s-worker-02 'sudo journalctl -u kubelet -n 20 --no-pager | tail -3'
# Attendu :
# Dec 23 23:39:55 k8s-worker-02 systemd[1]: kubelet.service: Deactivated successfully.
# Dec 23 23:39:55 k8s-worker-02 systemd[1]: Stopped kubelet.service - kubelet: The Kubernetes Node Agent.
# Dec 23 23:39:55 k8s-worker-02 systemd[1]: kubelet.service: Consumed <durée> CPU time over <durée> wall clock time, <taille> memory peak.
```

Le rond vide `○` et `disabled` sur la ligne `Loaded` : le service est arrêté et ne démarrera pas au boot. Le journal montre un arrêt propre demandé à systemd, pas un crash. CRI-O tourne : les conteneurs `calico-node` et `kube-proxy` continuent de vivre sans kubelet, mais plus personne ne les surveille.

**Corriger.**

```bash
ssh k8s-worker-02 'sudo systemctl enable --now kubelet'
# Attendu : Created symlink '/etc/systemd/system/multi-user.target.wants/kubelet.service' → '/usr/lib/systemd/system/kubelet.service'.
```

`systemctl start` seul réparerait jusqu'au prochain redémarrage du Node : `enable` est la moitié de la réponse attendue à l'examen.

**Vérification**, et la réponse de la tâche 3.

```bash
kubectl wait --for=condition=Ready node/k8s-worker-02 --timeout=120s
# Attendu : node/k8s-worker-02 condition met
ssh k8s-worker-02 'systemctl is-enabled kubelet; systemctl is-active kubelet'
# Attendu :
# enabled
# active
kubectl get nodes
# Attendu : k8s-worker-02 Ready,SchedulingDisabled, les 4 autres Ready
printf '%s\n' "Ready Unknown, Kubelet stopped posting node status" \
  "kubelet arrete et desactive, corrige par systemctl enable --now kubelet" > ~/tshoot-lab/incident4.txt
```

Le kubelet republie son statut dès son démarrage, le Node revient `Ready` en quelques secondes. Juste après, `describe node` peut encore lister le taint `unreachable:NoExecute` quelques secondes, le temps que le contrôleur le retire.

</details>

### 4.3 Variante b, la configuration du kubelet

À lancer seulement après la variante a, Node revenu `Ready`. Le contrôle avant la panne, la ligne visée doit exister telle quelle :

```bash
kubectl get node k8s-worker-02
# Attendu :
# NAME            STATUS                     ROLES    AGE    VERSION
# k8s-worker-02   Ready,SchedulingDisabled   worker   4d3h   v1.37.4
ssh k8s-worker-02 'sudo grep -n clientCAFile /var/lib/kubelet/config.yaml'
# Attendu : 9:    clientCAFile: /etc/kubernetes/pki/ca.crt
```

Si le chemin affiché est différent, ne lancez pas la mise en panne : la commande `sed` ne changerait rien.

**Mise en panne**, par le groupe qui a la main ou par le formateur :

```bash
ssh k8s-worker-02 "sudo sed -i 's#clientCAFile: /etc/kubernetes/pki/ca.crt#clientCAFile: /etc/kubernetes/pki/ca.cert#' \
  /var/lib/kubelet/config.yaml && sudo systemctl restart kubelet"
sleep 60
```

**Symptôme.** `k8s-worker-02` repasse `NotReady`, alors que le service kubelet est bien activé.

**Tâche (6 min).**

1. `k8s-worker-02` doit redevenir `Ready`.
2. Trouvez dans les journaux du Node la ligne d'erreur exacte qui empêche le kubelet de démarrer, et ajoutez-la à `~/tshoot-lab/incident4.txt`.
3. Corrigez la cause, pas le symptôme. Ne recréez pas la configuration par `kubeadm`.

<details>
<summary>Indice 1</summary>

Cette fois le service est activé, mais il redémarre en boucle. `systemctl status` montre `activating (auto-restart)` et un code de sortie.

</details>

<details>
<summary>Indice 2</summary>

Les lignes d'erreur du kubelet commencent par `E` suivi du mois et du jour (`E1223` pour un 23 décembre). `systemctl cat kubelet` montre quel fichier de configuration il charge.

</details>

<details>
<summary>Solution</summary>

**Lire l'état.** Depuis l'API, les mêmes lectures que la variante a donnent le même résultat, `NotReady` et conditions `Unknown`, une cinquantaine de secondes après la panne. L'API ne fait pas la différence entre un kubelet arrêté et un kubelet qui ne démarre pas : il faut aller sur le Node.

**Lire les logs, sur le Node.** `grep -E ' E[0-9]{4} '` attrape les lignes d'erreur quel que soit le mois, un `grep ' E1'` ne trouverait que celles d'octobre à décembre.

```bash
ssh k8s-worker-02 'systemctl status kubelet --no-pager | sed -n 3,5p'
# Attendu :
#     Drop-In: /usr/lib/systemd/system/kubelet.service.d
#              └─10-kubeadm.conf
#      Active: activating (auto-restart) (Result: exit-code) since Wed 2026-12-23 23:41:52 UTC; 9s ago
ssh k8s-worker-02 'sudo journalctl -u kubelet -n 50 --no-pager | grep -E " E[0-9]{4} " | tail -2'
# Attendu :
# Dec 23 23:41:52 k8s-worker-02 kubelet[40932]: E1223 23:41:52.828573   40932 run.go:72] "command failed" err="failed to run Kubelet: open /etc/kubernetes/pki/ca.cert: no such file or directory"
ssh k8s-worker-02 'systemctl cat kubelet | grep -E "^# |config"'
# Attendu, parmi quelques lignes de commentaires du drop-in :
# # /usr/lib/systemd/system/kubelet.service
# # /usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf
# Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf"
# Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml"
ssh k8s-worker-02 'sudo grep -n clientCAFile /var/lib/kubelet/config.yaml; sudo ls /etc/kubernetes/pki/'
# Attendu :
# 9:    clientCAFile: /etc/kubernetes/pki/ca.cert
# ca.crt
```

Le kubelet sort en erreur dès le démarrage, systemd le relance toutes les 10 s (`Restart=always`, `RestartSec=10` dans l'unité). Le journal nomme le fichier absent, `systemctl cat` confirme le fichier de configuration chargé, et le répertoire `pki` du worker ne contient que `ca.crt`. Les autres causes classiques du même symptôme, swap actif avec `failSwapOn: true`, socket CRI-O absente, certificat client expiré, adresse d'API fausse dans `/etc/kubernetes/kubelet.conf`, se lisent toutes dans ces mêmes lignes `E`.

**Corriger.**

```bash
ssh k8s-worker-02 "sudo sed -i 's#clientCAFile: /etc/kubernetes/pki/ca.cert#clientCAFile: /etc/kubernetes/pki/ca.crt#' \
  /var/lib/kubelet/config.yaml && sudo systemctl restart kubelet"
```

Recopier la sauvegarde (`sudo cp -a /root/tshoot-backup/kubelet-config.yaml /var/lib/kubelet/config.yaml`) répare aussi, mais à l'examen il n'y a pas de sauvegarde : il faut lire l'erreur.

**Vérification**, et la réponse de la tâche 2.

```bash
kubectl wait --for=condition=Ready node/k8s-worker-02 --timeout=120s
# Attendu : node/k8s-worker-02 condition met
ssh k8s-worker-02 'systemctl is-active kubelet; \
  sudo cmp /root/tshoot-backup/kubelet-config.yaml /var/lib/kubelet/config.yaml && echo "config.yaml identique a la sauvegarde"'
# Attendu :
# active
# config.yaml identique a la sauvegarde
ssh k8s-worker-02 'sudo journalctl -u kubelet --since "-2min" --no-pager | grep "failed to run Kubelet" | tail -1' \
  >> ~/tshoot-lab/incident4.txt
# Attendu, dernière ligne de incident4.txt : ... kubelet[...]: E1223 ... run.go:72] "command failed" err="failed to run Kubelet: open /etc/kubernetes/pki/ca.cert: no such file or directory"
```

Le filtre vise le message de la panne, pas toutes les lignes `E` : le kubelet réparé écrit à son démarrage une erreur sans gravité (`eviction_manager.go:280] "eviction manager: failed to check if we have separate container filesystem. Ignoring."`), et un `grep -E " E[0-9]{4} " | tail -1` la prendrait à la place de la cause. Dans un journal, on filtre sur le message de la cause, pas sur la dernière ligne en erreur.

</details>

### 4.4 Fin de l'incident 4

Lancez maintenant, en entier, le bloc **Restauration** préparé en [4.1](#41-préparer-le-node), `uncordon` compris. Il doit finir sur 5 Nodes `Ready`, sans `SchedulingDisabled`. Gardez `/root/tshoot-backup` sur `k8s-worker-02` jusqu'au nettoyage : il sert au contrôle final.

## Partie 5. kubeconfig et control plane

### 5.1 Incident 5a, un kubeconfig cassé

**Contexte.** Un collègue a « bricolé » son kubeconfig pour pointer vers un nouvel environnement. Depuis, plus rien ne marche, et il vous envoie son fichier. Vous travaillez sur **une copie** de votre configuration, jamais sur `~/.kube/config` ni sur `/etc/kubernetes/admin.conf`. Cet incident se fait en parallèle sans risque.

**Mise en panne.** Le fichier est créé à partir de votre configuration, lue sans être modifiée, puis trois champs sont changés.

```bash
cd ~/tshoot-lab
kubectl -n tshoot-lab run temoin --image=nginx:1.27-alpine -l incident=5
# Attendu : pod/temoin created
kubectl config view --raw --minify --flatten > ~/tshoot-lab/kc-incident
chmod 600 ~/tshoot-lab/kc-incident
CL=$(kubectl --kubeconfig ~/tshoot-lab/kc-incident config view -o jsonpath='{.clusters[0].name}')
SRV=$(kubectl --kubeconfig ~/tshoot-lab/kc-incident config view -o jsonpath='{.clusters[0].cluster.server}')
kubectl --kubeconfig ~/tshoot-lab/kc-incident config set-cluster "$CL" --server="${SRV%:*}:6444"
# Attendu : Cluster "kubernetes" set.
sudo cat /etc/kubernetes/pki/front-proxy-ca.crt > ~/tshoot-lab/ca-bundle.crt
kubectl --kubeconfig ~/tshoot-lab/kc-incident config set-cluster "$CL" \
  --certificate-authority="$HOME/tshoot-lab/ca-bundle.crt" --embed-certs=true
# Attendu : Cluster "kubernetes" set.
kubectl --kubeconfig ~/tshoot-lab/kc-incident config set-context --current --namespace=tshoot-prod
# Attendu : Context "kubernetes-admin@kubernetes" modified.
rm -f ~/tshoot-lab/ca-bundle.crt
unset CL SRV
kubectl get nodes
# Attendu : 5 nœuds Ready
```

La dernière commande, avec votre configuration normale, doit toujours lister les 5 Nodes. Si elle échoue, arrêtez tout : `~/.kube/config` a été touché, prévenez le formateur.

**Symptôme.** Avec ce fichier, `kubectl get pods` échoue.

**Tâche (6 min).**

1. `KUBECONFIG=~/tshoot-lab/kc-incident kubectl get pods` doit lister le Pod `temoin` du namespace `tshoot-lab`.
2. Ne modifiez que `~/tshoot-lab/kc-incident`. N'utilisez pas `export KUBECONFIG`, préfixez chaque commande.
3. Écrivez dans `~/tshoot-lab/incident5a.txt` les trois erreurs rencontrées, une par ligne.

<details>
<summary>Indice 1</summary>

Chaque message d'erreur correspond à une couche : la connexion TCP, puis la confiance TLS, puis le contexte. Corrigez dans cet ordre, chaque correction révèle l'erreur suivante.

</details>

<details>
<summary>Indice 2</summary>

`kubectl config view --minify` affiche ce que `kubectl` utilise vraiment. Comparez-le, champ par champ, à la même commande sans `KUBECONFIG`.

</details>

<details>
<summary>Indice 3</summary>

Le certificat d'une autorité embarqué en base64 se lit avec `base64 -d | openssl x509 -noout -subject`. L'autorité de l'API d'un cluster kubeadm s'appelle `kubernetes`.

</details>

<details>
<summary>Solution</summary>

**Erreur 1, le port.**

```bash
KUBECONFIG=~/tshoot-lab/kc-incident kubectl get pods
# Attendu : cinq lignes E1223 ... memcache.go:381] "Couldn't get current server API group list"
# err="Get \"https://10.10.10.11:6444/api?timeout=32s\": dial tcp 10.10.10.11:6444: connect: connection refused", puis :
# The connection to the server 10.10.10.11:6444 was refused - did you specify the right host or port?
KUBECONFIG=~/tshoot-lab/kc-incident kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}'
# Attendu : https://10.10.10.11:6444
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}'
# Attendu : https://10.10.10.11:6443
```

`refused` : rien n'écoute sur `6444`, kube-apiserver écoute sur `6443`. Un `no such host` désignerait le nom, un délai dépassé une IP injoignable ou un pare-feu. La correction, avec l'adresse de la bonne configuration :

```bash
CL=$(KUBECONFIG=~/tshoot-lab/kc-incident kubectl config view -o jsonpath='{.clusters[0].name}')
KUBECONFIG=~/tshoot-lab/kc-incident kubectl config set-cluster "$CL" \
  --server="$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')"
# Attendu : Cluster "kubernetes" set.
KUBECONFIG=~/tshoot-lab/kc-incident kubectl get pods
# Attendu : Unable to connect to the server: tls: failed to verify certificate: x509: certificate signed by unknown authority
```

**Erreur 2, l'autorité de certification.** L'autorité embarquée, dans la copie puis dans la bonne configuration :

```bash
KUBECONFIG=~/tshoot-lab/kc-incident kubectl config view --raw --minify \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -subject
# Attendu : subject=CN=front-proxy-ca
kubectl config view --raw --minify \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -subject
# Attendu : subject=CN=kubernetes
```

La copie fait confiance à l'autorité de la couche d'agrégation, pas à celle qui a signé le certificat de kube-apiserver. La correction, avec l'autorité du cluster. `/etc/kubernetes/pki/ca.crt` est lisible par tous :

```bash
KUBECONFIG=~/tshoot-lab/kc-incident kubectl config set-cluster "$CL" \
  --certificate-authority=/etc/kubernetes/pki/ca.crt --embed-certs=true
# Attendu : Cluster "kubernetes" set.
KUBECONFIG=~/tshoot-lab/kc-incident kubectl get pods
# Attendu : No resources found in tshoot-prod namespace.
```

**Erreur 3, le namespace du contexte.** Plus d'erreur, mais pas de Pod. C'est le piège le plus discret : la connexion marche et la réponse est vide.

```bash
KUBECONFIG=~/tshoot-lab/kc-incident kubectl config get-contexts
# Attendu :
# CURRENT   NAME                          CLUSTER      AUTHINFO           NAMESPACE
# *         kubernetes-admin@kubernetes   kubernetes   kubernetes-admin   tshoot-prod
kubectl get namespace tshoot-prod
# Attendu : Error from server (NotFound): namespaces "tshoot-prod" not found
KUBECONFIG=~/tshoot-lab/kc-incident kubectl config set-context --current --namespace=tshoot-lab
# Attendu : Context "kubernetes-admin@kubernetes" modified.
```

**Vérification**, et la réponse de la tâche 3.

```bash
KUBECONFIG=~/tshoot-lab/kc-incident kubectl get pods
# Attendu :
# NAME     READY   STATUS    RESTARTS   AGE
# temoin   1/1     Running   0          4s
KUBECONFIG=~/tshoot-lab/kc-incident kubectl auth whoami
# Attendu :
# ATTRIBUTE                                           VALUE
# Username                                            kubernetes-admin
# Groups                                              [kubeadm:cluster-admins system:authenticated]
# Extra: authentication.kubernetes.io/credential-id   [X509SHA256=<empreinte du certificat>]
printf '%s\n' "connection refused, port 6444 au lieu de 6443" \
  "x509 certificate signed by unknown authority, CA front-proxy-ca au lieu de kubernetes" \
  "No resources found, namespace du contexte tshoot-prod au lieu de tshoot-lab" > ~/tshoot-lab/incident5a.txt
kubectl get nodes
# Attendu : 5 nœuds Ready, votre configuration normale n'a pas bougé
unset CL
```

Les autres messages classiques se lisent de la même façon, couche par couche : `Unauthorized` (certificat client refusé ou expiré), `no such host` (nom de serveur faux), `Forbidden` (authentifié mais pas autorisé, lab 18).

</details>

**Remise à zéro.**

```bash
kubectl -n tshoot-lab delete pod -l incident=5
# Attendu : pod "temoin" deleted from tshoot-lab namespace
rm -f ~/tshoot-lab/kc-incident
```

### 5.2 Incident 5b, préparer le master

> **Un groupe à la fois.** Cet incident modifie le manifeste d'un Static Pod du control plane, sur le vrai master `k8s-master-03`. Il se fait par un seul groupe à la fois, ou en démonstration par le formateur, jamais pendant un examen ni pendant une autre session. Jamais etcd, jamais kube-apiserver dans ce lab.

**Contexte.** L'équipe système a « nettoyé » des fichiers sur un master. Depuis, la supervision signale un composant du control plane qui redémarre. Le cluster semble fonctionner normalement.

**Vérification préalable, le master visé.** La panne vise `k8s-master-03`, sauf si votre `kubectl` passe par lui. Sur ce cluster, il passe par `k8s-master-01`, et les composants de `k8s-master-03` (kubelet, scheduler, controller-manager) parlent à leur propre API server, `https://10.10.10.13:6443`.

```bash
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}'
# Attendu : https://10.10.10.11:6443
M=k8s-master-03
# Si la ligne précédente affiche https://10.10.10.13:6443, utilisez M=k8s-master-02 à la place
echo "Master visé, $M"
# Attendu : Master visé, k8s-master-03
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 12 Pods 1/1 Running
kubectl -n kube-system get lease kube-scheduler -o jsonpath='{.spec.holderIdentity}{"\n"}'
# Attendu : k8s-master-0x_<uuid>, le scheduler leader
ssh "$M" 'sudo ls /etc/kubernetes/manifests'
# Attendu :
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
```

Les 12 Pods du control plane doivent être `Running`, le répertoire ne doit contenir que les 4 manifestes. Si `kube-scheduler-k8s-master-03` n'est pas `Running`, un autre groupe est dessus : arrêtez-vous. Si le leader est le scheduler du master visé, la panne provoquera une bascule vers un autre master en une quinzaine de secondes, sans conséquence. Gardez la variable `M` dans ce shell jusqu'à la fin de l'incident, le bloc de restauration s'en sert.

**Sauvegarde.** Sans `-p`, pour la même raison qu'à l'incident 4 : `File exists` veut dire qu'un autre groupe est sur l'incident ou qu'un nettoyage a été oublié, arrêtez-vous et appelez le formateur. La copie se fait **hors** de `/etc/kubernetes/manifests` : le kubelet lit tous les fichiers de ce répertoire.

```bash
ssh "$M" 'sudo mkdir /root/tshoot-backup \
  && sudo cp -a /etc/kubernetes/manifests /root/tshoot-backup/manifests-$(date +%F-%H%M) \
  && sudo cp -a /etc/kubernetes/manifests/kube-scheduler.yaml /root/tshoot-backup/kube-scheduler.yaml \
  && sudo ls -l /root/tshoot-backup/'
# Attendu :
# total 8
# -rw------- 1 root root 1726 <date du fichier> kube-scheduler.yaml
# drwxrwxr-x 2 root root 4096 <date du fichier> manifests-<date>-<heure>
```

**Restauration, à préparer maintenant et à jouer à la fin de l'incident.** Ne lancez pas ce bloc maintenant. Lisez-le, gardez-le ouvert : il se joue une fois, en entier, après la vérification de la solution (section [5.4](#54-fin-de-lincident-5b)), ou en secours à tout moment si le scheduler ne revient pas.

```bash
ssh "$M" 'sudo cp /root/tshoot-backup/kube-scheduler.yaml /etc/kubernetes/manifests/kube-scheduler.yaml'
sleep 30
ssh "$M" 'sudo ls /etc/kubernetes/manifests; \
  sudo cmp /root/tshoot-backup/kube-scheduler.yaml /etc/kubernetes/manifests/kube-scheduler.yaml && echo "manifeste identique a la sauvegarde"'
# Attendu :
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
# manifeste identique a la sauvegarde
kubectl -n kube-system wait --for=condition=Ready "pod/kube-scheduler-$M" --timeout=120s
# Attendu : pod/kube-scheduler-k8s-master-03 condition met
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 12 Pods 1/1 Running
```

### 5.3 Incident 5b, le kube-scheduler tombe

**Mise en panne**, par le groupe qui a la main ou par le formateur. Le contrôle de la ligne visée, puis la modification :

```bash
ssh "$M" "sudo grep -n -- '- --kubeconfig=' /etc/kubernetes/manifests/kube-scheduler.yaml"
# Attendu : 16:    - --kubeconfig=/etc/kubernetes/scheduler.conf
ssh "$M" "sudo sed -i 's#- --kubeconfig=/etc/kubernetes/scheduler.conf#- --kubeconfig=/etc/kubernetes/scheduler.cnf#' \
  /etc/kubernetes/manifests/kube-scheduler.yaml"
sleep 60
```

La première commande doit afficher une seule ligne, `- --kubeconfig=/etc/kubernetes/scheduler.conf`. Sinon, ne lancez pas la seconde.

**Symptôme.** Un Pod du control plane redémarre en boucle, les applications ne voient rien.

**Tâche (8 min).**

1. Trouvez le composant en panne, le master concerné et la cause exacte, en lisant au moins une fois les logs du conteneur avec `crictl` sur le master.
2. Réparez en corrigeant le manifeste, puis vérifiez que les 12 Pods du control plane sont `Running`.
3. Montrez que de nouveaux Pods sont planifiés malgré la panne, et répondez par écrit dans `~/tshoot-lab/incident5b.txt` à la question « que se passerait-il avec la même panne sur un cluster à un seul master ? ».

<details>
<summary>Indice 1</summary>

`kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName` range les 12 Pods par master. Cherchez celui qui n'est pas `Running` ou dont `RESTARTS` augmente.

</details>

<details>
<summary>Indice 2</summary>

Un composant du control plane kubeadm est un Static Pod. Son manifeste est dans `/etc/kubernetes/manifests` sur le master, ses conteneurs se lisent avec `sudo crictl ps -a` et `sudo crictl logs`.

</details>

<details>
<summary>Indice 3</summary>

Comparez chaque chemin de fichier passé en argument au composant avec les fichiers réellement présents dans `/etc/kubernetes`.

</details>

<details>
<summary>Solution</summary>

Les commandes sont écrites pour `k8s-master-03`. Si la vérification préalable a retenu `k8s-master-02`, remplacez le nom partout.

**Lire l'état.**

```bash
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 11 Pods 1/1 Running, et :
# kube-scheduler-k8s-master-03            0/1     CrashLoopBackOff   3 (8s ago)     46s    10.10.10.13   k8s-master-03   <none>           <none>
kubectl -n kube-system describe pod kube-scheduler-k8s-master-03 | grep -A6 'Last State'
# Attendu :
#     Last State:     Terminated
#       Reason:       Error
#       Exit Code:    1
#       Started:      <date>
#       Finished:     <date>
#     Ready:          False
#     Restart Count:  3
kubectl -n kube-system get lease kube-scheduler -o jsonpath='{.spec.holderIdentity}{"\n"}'
# Attendu : k8s-master-0x_<uuid>, un autre master que k8s-master-03
```

Un seul Pod en `CrashLoopBackOff`, `kube-scheduler-k8s-master-03`, sorti en code 1 : trois redémarrages en moins d'une minute. Le leader est sur un autre master, le cluster planifie toujours.

**Lire les logs, sur le master.**

```bash
ssh k8s-master-03 'sudo crictl ps -a --name kube-scheduler'
# Attendu :
# CONTAINER       IMAGE      CREATED          STATE     NAME             ATTEMPT   POD ID    POD                            NAMESPACE
# <id>            <image>    10 seconds ago   Exited    kube-scheduler   3         <pod>     kube-scheduler-k8s-master-03   kube-system
CID=$(ssh k8s-master-03 'sudo crictl ps -a --name kube-scheduler -q | head -1')
ssh k8s-master-03 "sudo crictl logs --tail 3 $CID"
# Attendu :
# I1223 23:43:12.087824       1 serving.go:411] Generated self-signed cert in-memory
# E1223 23:43:12.088281       1 run.go:72] "command failed" err="stat /etc/kubernetes/scheduler.cnf: no such file or directory"
ssh k8s-master-03 'sudo journalctl -u kubelet --since "-5min" --no-pager | grep kube-scheduler | tail -2'
# Attendu, deux fois :
# ... pod_workers.go:1338] "Error syncing pod, skipping" err="failed to \"StartContainer\" for \"kube-scheduler\" with CrashLoopBackOff: \"back-off 40s restarting failed container=kube-scheduler pod=kube-scheduler-k8s-master-03_kube-system(<uid>)\"" pod="kube-system/kube-scheduler-k8s-master-03" podUID="<uid>"
```

`crictl ps -a` montre aussi les conteneurs arrêtés, le plus récent en tête. Le message nomme le fichier absent. Ici l'API et le kubelet du master répondent, `kubectl logs` reste donc possible. `crictl` devient indispensable quand c'est kube-apiserver qui tombe. Les fichiers de `/var/log/pods/kube-system_kube-scheduler-k8s-master-03_*/kube-scheduler/` restent lisibles eux aussi.

**Remonter jusqu'au manifeste.**

```bash
ssh k8s-master-03 "sudo grep -n -- 'kubeconfig' /etc/kubernetes/manifests/kube-scheduler.yaml; sudo ls /etc/kubernetes/*.conf"
# Attendu :
# 13:    - --authentication-kubeconfig=/etc/kubernetes/scheduler.conf
# 14:    - --authorization-kubeconfig=/etc/kubernetes/scheduler.conf
# 16:    - --kubeconfig=/etc/kubernetes/scheduler.cnf
# 59:      name: kubeconfig
# 71:    name: kubeconfig
# /etc/kubernetes/admin.conf
# /etc/kubernetes/controller-manager.conf
# /etc/kubernetes/kubelet.conf
# /etc/kubernetes/scheduler.conf
```

Le fichier `scheduler.cnf` n'existe pas, le volume `hostPath` du manifeste monte `scheduler.conf`. `super-admin.conf` n'existe que sur le premier master initialisé, il manque ici, c'est normal.

**Corriger.** On édite le manifeste en place, jamais de copie `.bak` dans le répertoire :

```bash
ssh k8s-master-03 "sudo sed -i 's#- --kubeconfig=/etc/kubernetes/scheduler.cnf#- --kubeconfig=/etc/kubernetes/scheduler.conf#' \
  /etc/kubernetes/manifests/kube-scheduler.yaml"
```

À l'examen, `sudo vi /etc/kubernetes/manifests/kube-scheduler.yaml` fait la même chose. Le kubelet du master voit la modification et recrée le Static Pod, aucun `kubectl apply` n'est nécessaire (lab 08).

**Vérification**, et la preuve que la planification continue.

```bash
kubectl -n kube-system wait --for=condition=Ready pod/kube-scheduler-k8s-master-03 --timeout=120s
# Attendu : pod/kube-scheduler-k8s-master-03 condition met
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 12 Pods 1/1 Running, kube-scheduler-k8s-master-03 avec RESTARTS 0 et un AGE de quelques secondes
ssh k8s-master-03 'sudo cmp /root/tshoot-backup/kube-scheduler.yaml /etc/kubernetes/manifests/kube-scheduler.yaml && echo "manifeste identique a la sauvegarde"; sudo ls /etc/kubernetes/manifests'
# Attendu :
# manifeste identique a la sauvegarde
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
kubectl -n tshoot-lab run sonde --image=busybox:1.36 --restart=Never -- sleep 30
# Attendu : pod/sonde created
kubectl -n tshoot-lab get pod sonde -o wide
# Attendu : NODE renseigné, un worker, STATUS ContainerCreating ou Running
kubectl -n tshoot-lab delete pod sonde --now
# Attendu : pod "sonde" deleted from tshoot-lab namespace
```

Un Node dans la colonne `NODE` : un scheduler a placé `sonde`. La même commande lancée pendant la panne réussit aussi, c'est le point 3 de la tâche.

**La réponse à écrire dans `~/tshoot-lab/incident5b.txt`.** Ici, les deux autres schedulers assurent le service par élection de leader (Lease `kube-scheduler` dans `kube-system`), rien ne se voit côté applications. Sur un cluster à un seul master, comme souvent à l'examen, il n'y aurait plus aucun scheduler. Les Pods déjà placés continueraient de tourner, mais tout nouveau Pod resterait `Pending` **sans aucun event `FailedScheduling`**, puisque personne ne l'examine, et un rollout ou un remplacement de Pod resterait bloqué. Même diagnostic, même réparation : `crictl` et le manifeste. Si c'était kube-apiserver, `kubectl` répondrait `The connection to the server 10.10.10.x:6443 was refused`, et il ne resterait que le Node (`crictl`, `journalctl`, `/var/log/pods`).

</details>

### 5.4 Fin de l'incident 5b

Lancez maintenant, en entier, le bloc **Restauration** préparé en [5.2](#52-incident-5b-préparer-le-master). Si le manifeste est déjà identique à la sauvegarde, la copie ne change rien et le kubelet ne recrée pas le Pod : le bloc vérifie seulement. Il doit finir sur 12 Pods du control plane `Running`. Gardez `/root/tshoot-backup` sur `k8s-master-03` jusqu'au nettoyage.

## Partie 6. Le namespace manque de ressources

**Contexte.** Trois tickets arrivent ensemble de l'équipe batch. Le Pod `cache-tarifs`, qui charge en mémoire environ 70 Mo de tarifs, redémarre sans cesse. Le Pod `bilan-annuel` ne démarre jamais. Et l'un de leurs trois workers `tier=batch` « mange tout le CPU » : il faut dire lequel.

Si un groupe a cordonné `k8s-worker-02` pour l'incident 4, le message du scheduler compte ce Node à part, et les trois workers atterrissent tous sur `k8s-worker-01`. Le raisonnement reste le même.

**Mise en panne.** Les workers d'abord, pour que metrics-server ait le temps de les mesurer :

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker-a
  namespace: tshoot-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: worker-a
  template:
    metadata:
      labels:
        app: worker-a
        tier: batch
    spec:
      containers:
      - name: loop
        image: busybox:1.36
        command: ["sh", "-c", "while true; do :; done"]
        resources:
          requests:
            cpu: 50m
          limits:
            cpu: 50m
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker-b
  namespace: tshoot-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: worker-b
  template:
    metadata:
      labels:
        app: worker-b
        tier: batch
    spec:
      containers:
      - name: loop
        image: busybox:1.36
        command: ["sh", "-c", "while true; do :; done"]
        resources:
          requests:
            cpu: 50m
          limits:
            cpu: 300m
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker-c
  namespace: tshoot-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: worker-c
  template:
    metadata:
      labels:
        app: worker-c
        tier: batch
    spec:
      containers:
      - name: idle
        image: busybox:1.36
        command: ["sleep", "3600"]
EOF
# Attendu :
# deployment.apps/worker-a created
# deployment.apps/worker-b created
# deployment.apps/worker-c created
kubectl -n tshoot-lab wait --for=condition=Available deployment worker-a worker-b worker-c --timeout=90s
# Attendu :
# deployment.apps/worker-a condition met
# deployment.apps/worker-b condition met
# deployment.apps/worker-c condition met
```

Puis les deux Pods des autres tickets :

```bash
cat <<'EOF' > ~/tshoot-lab/incident6.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache-tarifs
  namespace: tshoot-lab
  labels:
    app: cache-tarifs
    incident: "6"
spec:
  containers:
  - name: cache
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo "chargement du cache"
      awk 'BEGIN { s = "x"; while (length(s) < 40000000) s = s s; print "cache charge", length(s); system("sleep 3600") }'
    resources:
      requests:
        memory: 32Mi
      limits:
        memory: 48Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: bilan-annuel
  namespace: tshoot-lab
  labels:
    app: bilan-annuel
    incident: "6"
spec:
  containers:
  - name: bilan
    image: busybox:1.36
    command: ["sleep", "3600"]
    resources:
      requests:
        cpu: "16"
        memory: 64Gi
EOF
kubectl apply -f ~/tshoot-lab/incident6.yaml
# Attendu :
# pod/cache-tarifs created
# pod/bilan-annuel created
sleep 75
kubectl -n tshoot-lab get pods -l tier=batch -o wide
# Attendu : worker-a, worker-b et worker-c 1/1 Running, placés sur un ou deux workers selon les cas
```

`sleep 75` laisse à metrics-server une ou deux mesures (résolution 15 s) avant que les Pods apparaissent dans `kubectl top`. Le script `awk` double une chaîne jusqu'à dépasser 40 millions de caractères : 64 Mio à la fin, davantage pendant la dernière copie.

**Symptôme.** `cache-tarifs` affiche des redémarrages, `bilan-annuel` reste `Pending`.

**Tâche (12 min).**

1. Le Pod `cache-tarifs` doit tourner sans redémarrer. Écrivez d'abord dans `~/tshoot-lab/oom.txt` la raison exacte du dernier arrêt de son conteneur, telle que la donne l'API. Corrigez ensuite avec une request de `128Mi` et une limite de `256Mi`.
2. Le Pod `bilan-annuel` doit être `Running`. Donnez la raison exacte du blocage, puis corrigez avec des requests de `100m` CPU et `64Mi` de mémoire.
3. Trouvez le Pod portant le label `tier=batch` du namespace `tshoot-lab` qui consomme le plus de CPU, et écrivez **uniquement son nom** dans `~/tshoot-lab/top-pod.txt`. Sur le Node qui le fait tourner, affichez la consommation de son conteneur avec les outils du runtime.

<details>
<summary>Indice 1</summary>

`RESTARTS` qui augmente et `Exit Code 137` : le conteneur a été tué par `SIGKILL`. La section `Last State` de `describe` dit par qui, et `-o jsonpath` sur `.status.containerStatuses[0].lastState.terminated.reason` le donne sans mise en forme.

</details>

<details>
<summary>Indice 2</summary>

Un Pod `Pending` sans Node se lit par l'event `FailedScheduling`, qui détaille pourquoi aucun Node ne convient. Comparez avec l'`allocatable` des Nodes. Les requests d'un Pod nu ne se modifient pas avec `kubectl edit`.

</details>

<details>
<summary>Indice 3</summary>

`kubectl top pods` accepte `-l`, `--sort-by=cpu` et `--no-headers`. Sur le Node, `crictl stats` filtre par label du Pod.

</details>

<details>
<summary>Solution</summary>

**Ticket 1, `cache-tarifs`. Lire l'état.**

```bash
kubectl -n tshoot-lab get pod cache-tarifs
# Attendu :
# NAME           READY   STATUS      RESTARTS      AGE
# cache-tarifs   0/1     OOMKilled   3 (60s ago)   76s
kubectl -n tshoot-lab describe pod cache-tarifs | grep -A8 'Last State'
# Attendu :
#     Last State:     Terminated
#       Reason:       OOMKilled
#       Exit Code:    137
#       Started:      <date>
#       Finished:     <date>
#     Ready:          False
#     Restart Count:  3
#     Limits:
#       memory:  48Mi
kubectl -n tshoot-lab get pod cache-tarifs -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}'
# Attendu : OOMKilled
kubectl -n tshoot-lab get pod cache-tarifs -o jsonpath='{.spec.containers[0].resources}{"\n"}'
# Attendu : {"limits":{"memory":"48Mi"},"requests":{"memory":"32Mi"}}
```

Entre deux redémarrages, `STATUS` affiche `OOMKilled`, la raison du dernier arrêt. `137` = 128 + 9 (`SIGKILL`), et `Reason: OOMKilled` dit que c'est le noyau qui a tué le conteneur pour dépassement de sa limite mémoire. Ce n'est ni une liveness probe (event `Liveness probe failed`), ni une erreur applicative (code 1).

**Lire les logs**, puis la réponse de la tâche. La règle de la partie 1 : `STATUS OOMKilled`, le conteneur courant est le conteneur mort, on lit `kubectl logs` sans `--previous`, qui répondrait `unable to retrieve container logs for cri-o://<id>`.

```bash
kubectl -n tshoot-lab logs cache-tarifs
# Attendu : chargement du cache
kubectl -n tshoot-lab get pod cache-tarifs \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}' > ~/tshoot-lab/oom.txt
cat ~/tshoot-lab/oom.txt; echo
# Attendu : OOMKilled
```

La ligne `cache charge` n'apparaît jamais : le processus est tué pendant le chargement, sans rien écrire. Un `OOMKilled` ne laisse en général aucune trace dans les logs de l'application, d'où l'importance de `Last State`. `kubectl top` n'aide pas non plus, il ne voit qu'un conteneur qui vient de redémarrer. Sans `{"\n"}` dans le jsonpath, `oom.txt` n'a pas de retour à la ligne final, d'où le `echo`.

**Corriger.** Les ressources d'un Pod nu se corrigent en le recréant. Le redimensionnement en place existe, on reste ici sur la méthode qui marche partout.

```bash
sed -i -e 's/memory: 32Mi/memory: 128Mi/' -e 's/memory: 48Mi/memory: 256Mi/' ~/tshoot-lab/incident6.yaml
grep -n -A6 'resources:' ~/tshoot-lab/incident6.yaml
# Attendu :
# 19:    resources:
# 20-      requests:
# 21-        memory: 128Mi
# 22-      limits:
# 23-        memory: 256Mi
# 24----
# 25-apiVersion: v1
# --
# 38:    resources:
# 39-      requests:
# 40-        cpu: "16"
# 41-        memory: 64Gi
kubectl -n tshoot-lab delete pod cache-tarifs --now
# Attendu : pod "cache-tarifs" deleted from tshoot-lab namespace
kubectl apply -f ~/tshoot-lab/incident6.yaml
# Attendu :
# pod/cache-tarifs created
# pod/bilan-annuel unchanged
```

`kubectl apply` recrée `cache-tarifs` et laisse `bilan-annuel` tel quel, sa partie du fichier n'a pas changé. À l'examen : `kubectl get pod -o yaml > fichier`, édition, puis `kubectl replace --force -f fichier`.

**Ticket 2, `bilan-annuel`. Lire l'état.**

```bash
kubectl -n tshoot-lab get pod bilan-annuel -o wide
# Attendu :
# NAME           READY   STATUS    RESTARTS   AGE   IP       NODE     NOMINATED NODE   READINESS GATES
# bilan-annuel   0/1     Pending   0          79s   <none>   <none>   <none>           <none>
kubectl -n tshoot-lab get events --field-selector involvedObject.name=bilan-annuel,reason=FailedScheduling \
  -o custom-columns=MESSAGE:.message
# Attendu :
# MESSAGE
# 0/5 nodes are available: 2 Insufficient cpu, 2 Insufficient memory, 3 node(s) had untolerated taint(s). preemption: 0/5 nodes are available: 5 Preemption is not helpful for scheduling.
kubectl get nodes -o custom-columns=NOEUD:.metadata.name,CPU:.status.allocatable.cpu,MEMOIRE:.status.allocatable.memory
# Attendu :
# NOEUD           CPU   MEMOIRE
# k8s-master-01   2     3328564Ki
# k8s-master-02   2     3328532Ki
# k8s-master-03   2     3328524Ki
# k8s-worker-01   2     3328548Ki
# k8s-worker-02   2     3328512Ki
kubectl describe node k8s-worker-01 | grep -A8 'Allocated resources'
# Attendu, valeurs variables :
# Allocated resources:
#   (Total limits may be over 100 percent, i.e., overcommitted.)
#   Resource           Requests     Limits
#   --------           --------     ------
#   cpu                640m (32%)   0 (0%)
#   memory             636Mi (19%)  2612Mi (80%)
#   ephemeral-storage  0 (0%)       0 (0%)
#   hugepages-1Gi      0 (0%)       0 (0%)
#   hugepages-2Mi      0 (0%)       0 (0%)
```

`NODE <none>` : le Pod n'a jamais été placé. L'event `FailedScheduling` vient du scheduler et compte les Nodes : les 3 masters sont exclus par leur taint, les 2 workers n'ont assez ni de CPU ni de mémoire. Chaque Node offre 2 CPU et environ 3,2 Gio : la **request** doit tenir dans l'allocatable moins ce qui est déjà réservé (`Allocated resources`), quelle que soit la consommation réelle. Un Pod `Pending` **sans aucun** event `FailedScheduling` désignerait au contraire un scheduler absent ou un `schedulerName` inconnu (incident 5b).

**Corriger.**

```bash
sed -i -e 's/cpu: "16"/cpu: 100m/' -e 's/memory: 64Gi/memory: 64Mi/' ~/tshoot-lab/incident6.yaml
kubectl -n tshoot-lab delete pod bilan-annuel --now
# Attendu : pod "bilan-annuel" deleted from tshoot-lab namespace
kubectl apply -f ~/tshoot-lab/incident6.yaml
# Attendu :
# pod/cache-tarifs unchanged
# pod/bilan-annuel created
kubectl -n tshoot-lab wait --for=condition=Ready pod/bilan-annuel pod/cache-tarifs --timeout=90s
# Attendu :
# pod/bilan-annuel condition met
# pod/cache-tarifs condition met
```

**Vérification des tickets 1 et 2.**

```bash
kubectl -n tshoot-lab get pods -l incident=6
# Attendu :
# NAME           READY   STATUS    RESTARTS   AGE
# bilan-annuel   1/1     Running   0          2s
# cache-tarifs   1/1     Running   0          4s
kubectl -n tshoot-lab logs cache-tarifs
# Attendu :
# chargement du cache
# cache charge 67108864
sleep 60
kubectl top pods -n tshoot-lab -l incident=6
# Attendu, mémoire variable :
# NAME           CPU(cores)   MEMORY(bytes)
# bilan-annuel   0m           0Mi
# cache-tarifs   0m           65Mi
```

`RESTARTS 0` et la ligne `cache charge` : le chargement va jusqu'au bout. La mémoire mesurée reste sous la limite de `256Mi`.

**Ticket 3, le worker.**

```bash
kubectl top pods -n tshoot-lab -l tier=batch --sort-by=cpu
# Attendu, noms et valeurs variables :
# NAME                       CPU(cores)   MEMORY(bytes)
# worker-b-<hash>-<id>       301m         0Mi
# worker-a-<hash>-<id>       50m          0Mi
# worker-c-<hash>-<id>       0m           0Mi

kubectl top pods -n tshoot-lab -l tier=batch --sort-by=cpu --no-headers \
  | head -1 | awk '{print $1}' > ~/tshoot-lab/top-pod.txt
```

La consommation sur le Node :

```bash
POD=$(cat ~/tshoot-lab/top-pod.txt)
NODE=$(kubectl -n tshoot-lab get pod "$POD" -o jsonpath='{.spec.nodeName}')
echo "$POD runs on $NODE"
# Attendu : worker-b-<hash>-<id> runs on k8s-worker-0x
ssh "$NODE" "sudo crictl stats --label io.kubernetes.pod.name=$POD"
# Attendu, après un effacement de l'écran :
# CONTAINER           NAME                CPU %               MEM                 DISK                INODES              SWAP
# <id>                loop                29.94               536.6kB             12B                 15                  0B
```

La limite CPU plafonne `worker-b` à 300m, soit 30 % d'un cœur dans `crictl stats`, et `worker-a` à 50m : les deux tournent en boucle, le noyau les bride. Une limite CPU ralentit (throttling), une limite mémoire tue (`OOMKilled`) : c'est toute la différence entre les tickets 1 et 3. `kubectl top` montre la consommation **réelle**, `Allocated resources` ce qui est **réservé** pour le scheduler (lab 05).

**Vérification du ticket 3.**

```bash
cat ~/tshoot-lab/top-pod.txt
# Attendu : worker-b-<hash>-<id>
kubectl -n tshoot-lab get pod "$(cat ~/tshoot-lab/top-pod.txt)" -o jsonpath='{.metadata.labels.app}{"\n"}'
# Attendu : worker-b
```

Le fichier ne contient que le nom, sans en-tête `NAME` ni colonne de mesure. À l'examen, c'est ce que vérifie le correcteur automatique.

</details>

**Remise à zéro.**

```bash
kubectl -n tshoot-lab delete pod -l incident=6
# Attendu, au bout d'une trentaine de secondes :
# pod "bilan-annuel" deleted from tshoot-lab namespace
# pod "cache-tarifs" deleted from tshoot-lab namespace
kubectl -n tshoot-lab delete deployment worker-a worker-b worker-c
# Attendu :
# deployment.apps "worker-a" deleted from tshoot-lab namespace
# deployment.apps "worker-b" deleted from tshoot-lab namespace
# deployment.apps "worker-c" deleted from tshoot-lab namespace
```

## Vérification finale

Montrez vos fichiers de réponse au formateur avant le nettoyage, ils disparaissent avec le répertoire.

```bash
cd ~/tshoot-lab && for f in *.txt; do echo "== $f"; cat "$f"; done
# Attendu :
# == incident1.txt
# ERREUR fichier /config/app.conf introuvable
# == incident2.txt
# readiness probe sur /healthz, nginx repond 404
# selecteur du Service app=annuaire-api, les Pods portent app=annuaire
# targetPort 8080, le conteneur ecoute sur 80
# == incident4.txt
# Ready Unknown, Kubelet stopped posting node status
# kubelet arrete et desactive, corrige par systemctl enable --now kubelet
# ... "command failed" err="failed to run Kubelet: open /etc/kubernetes/pki/ca.cert: no such file or directory"
# == incident5a.txt
# connection refused, port 6444 au lieu de 6443
# x509 certificate signed by unknown authority, CA front-proxy-ca au lieu de kubernetes
# No resources found, namespace du contexte tshoot-prod au lieu de tshoot-lab
# == incident5b.txt
# <votre réponse>
# == oom.txt
# OOMKilled== top-pod.txt
# worker-b-<hash>-<id>
```

`OOMKilled== top-pod.txt` sur une seule ligne est normal : `oom.txt` n'a pas de retour à la ligne final. `incident4.txt` et `incident5b.txt` n'existent que si vous avez fait ces incidents.

Barème indicatif, sur 100 points, seuil de réussite à 66 comme à l'examen CKA. Un incident corrigé mais sans vérification perd la moitié de ses points. Quand les incidents 4 et 5b sont faits en démonstration, ils sont notés sur les réponses écrites pendant la démonstration.

| Incident | Points | Critères |
|----------|--------|----------|
| 1        | 15     | Image corrigée dans le Deployment (4), message trouvé dans les logs du conteneur mort et écrit dans `incident1.txt` (5), ConfigMap montée et Pod `1/1` sans redémarrage (6) |
| 2        | 20     | Readiness corrigée (5), sélecteur corrigé (5), `targetPort` corrigé (5), `incident2.txt` dans l'ordre et réponse de nginx depuis `client` (5) |
| 3        | 15     | CoreDNS montré sain avant toute correction (3), NetworkPolicy complétée sans être supprimée, UDP et TCP 53 (6), `rapport` recréé en `ClusterFirst` (4), restriction de sortie toujours active (2) |
| 4        | 15     | Variante a : cause lue sur le Node et `enable --now` (7). Variante b : ligne `E` exacte et correction du chemin (8) |
| 5        | 15     | 5a : trois erreurs corrigées dans l'ordre et `incident5a.txt` (9). 5b : cause trouvée par `crictl logs` et réponse « un seul master » correcte (6) |
| 6        | 20     | `oom.txt` contient `OOMKilled` (4), `cache-tarifs` stable avec 128Mi et 256Mi (4), cause du `Pending` citée et Pod `Running` (6), `top-pod.txt` ne contient que le nom de `worker-b` (6) |

## Nettoyage

Les namespaces, le répertoire et le retour au namespace par défaut, pour tous ceux qui partagent le compte :

```bash
kubectl delete namespace tshoot-lab tshoot-lab-2 --ignore-not-found
# Attendu, au bout de 30 à 60 s :
# namespace "tshoot-lab" deleted
# namespace "tshoot-lab-2" deleted
kubectl config set-context --current --namespace=default
# Attendu : Context "kubernetes-admin@kubernetes" modified.
cd ~ && rm -rf ~/tshoot-lab
```

L'état du cluster :

```bash
kubectl get ns | grep tshoot
# Attendu : rien
kubectl get nodes
# Attendu : 5 nœuds Ready, aucun SchedulingDisabled
kubectl get node k8s-worker-02 -o jsonpath='{.spec.unschedulable}{"\n"}'
# Attendu : une ligne vide
kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName
# Attendu : 12 Pods 1/1 Running
kubectl get --raw='/readyz?verbose' | tail -4
# Attendu :
# [+]poststarthook/apiservice-openapi-controller ok
# [+]poststarthook/apiservice-openapiv3-controller ok
# [+]shutdown ok
# readyz check passed
kubectl -n kube-system get pods -l k8s-app=kube-dns
# Attendu : deux Pods coredns-<hash>-<id> 1/1 Running
```

Si les incidents 4 et 5b ont été faits, le contrôle des Nodes touchés contre les sauvegardes :

```bash
ssh k8s-worker-02 'systemctl is-enabled kubelet; systemctl is-active kubelet; \
  sudo cmp /root/tshoot-backup/kubelet-config.yaml /var/lib/kubelet/config.yaml && echo "kubelet conforme a la sauvegarde"'
# Attendu :
# enabled
# active
# kubelet conforme a la sauvegarde
ssh k8s-master-03 'sudo ls /etc/kubernetes/manifests; \
  sudo cmp /root/tshoot-backup/kube-scheduler.yaml /etc/kubernetes/manifests/kube-scheduler.yaml && echo "scheduler conforme a la sauvegarde"'
# Attendu :
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
# scheduler conforme a la sauvegarde
```

Si l'incident 5b a visé `k8s-master-02`, remplacez le nom dans la seconde commande. Une fois que le formateur a validé l'état du cluster, supprimez les sauvegardes sur chaque Node touché : tant qu'elles restent, le `mkdir` de l'incident suivant s'arrête sur `File exists`.

```bash
ssh k8s-worker-02 'sudo rm -rf /root/tshoot-backup'
ssh k8s-master-03 'sudo rm -rf /root/tshoot-backup'
```

## Si quelque chose ne marche pas

| Symptôme | Piste |
|----------|-------|
| `unable to retrieve container logs for cri-o://<id>` avec `--previous` | Le Pod est en `Error` ou `OOMKilled` : le conteneur courant est déjà le conteneur mort, lire `kubectl logs` sans `--previous` |
| `previous terminated container "app" in pod ... not found` | Pas encore de redémarrage : attendre quelques secondes |
| `incident1.txt` vide | `--previous` ajouté sur un Pod en `Error` : relancer les lignes `POD=...` et `kubectl logs` de la solution, sans `--previous` |
| `wget` de l'incident 2 répond par un délai au lieu d'un refus | IP de Pod relue avant le rollout : relire l'IP |
| `front` résout toujours mal après le patch de l'incident 3 | Règle écrite en deux éléments de `to`, ou label de namespace absent : `kubectl -n tshoot-lab get networkpolicy trafic-front -o yaml`, et `kubectl get ns kube-system --show-labels` |
| `nslookup kubernetes.default` répond `NXDOMAIN` dans le témoin | Le `nslookup` de busybox n'applique pas la liste `search` à un nom qui contient un point : tester `kubernetes.default.svc.cluster.local` |
| `Error from server (AlreadyExists): pods "dnstest" already exists` | Un `dnstest` précédent est resté : `kubectl -n <namespace> delete pod dnstest --now` |
| `mkdir: cannot create directory '/root/tshoot-backup': File exists` | Un autre groupe est sur l'incident 4 ou 5b, ou un nettoyage a été oublié : s'arrêter, appeler le formateur, ne rien supprimer |
| `drain` refuse un Pod sans contrôleur | Reste d'un incident précédent ou d'un autre groupe : remettre à zéro l'incident ou demander au formateur, pas de `--force` à l'aveugle |
| `k8s-worker-02` encore `Ready` après le `sleep 60` de la variante a | Le passage à `NotReady` prend une cinquantaine de secondes : relancer `kubectl get nodes` 10 s plus tard |
| `k8s-worker-02` reste `NotReady` après la restauration | `ssh k8s-worker-02 'systemctl is-active crio kubelet'`, puis `sudo journalctl -u kubelet -n 50 --no-pager`, puis `sudo cmp` avec la sauvegarde |
| `incident4.txt` finit sur une ligne `eviction_manager` | Le filtre `grep "failed to run Kubelet"` a été remplacé par un filtre sur toutes les lignes `E` : ligne sans gravité du kubelet réparé, relancer la commande de 4.3 telle quelle |
| `sudo cat /etc/kubernetes/pki/front-proxy-ca.crt` échoue | Fichier absent ou à un autre emplacement : prévenir le formateur, ne pas prendre une autre clé ou un autre certificat |
| `kubectl get nodes` échoue avec votre configuration normale | `~/.kube/config` a été modifié par erreur : ne rien réparer seul, prévenir le formateur |
| `kube-scheduler-k8s-master-03` reste en `CrashLoopBackOff` après la correction | Bloc de restauration de 5b, puis `sudo ls /etc/kubernetes/manifests` (aucun fichier en trop) et `sudo crictl logs` |
| `cache-tarifs` ne passe pas en `OOMKilled` | Comportement mémoire de `awk` différent selon la version de busybox : lire `kubectl top pods -n tshoot-lab`, prévenir le formateur |
| `bilan-annuel` démarre sans correction | Nodes de plus de 16 CPU et 64 Gio : remplacer par `cpu: "64"` et `memory: 512Gi` |
| `error: Metrics API not available` | `kubectl get apiservice v1beta1.metrics.k8s.io`, puis `kubectl -n kube-system get pods \| grep metrics-server` |
| `error: metrics not available yet` | Pods trop récents : attendre une minute |

## Questions de compréhension

1. Un Pod est en `ImagePullBackOff`. Le scheduler est-il en cause ? Où se lit la différence entre un tag absent et un problème de droits ?
2. Un Pod redémarre, `kubectl logs` ne montre que des lignes normales. Quelles commandes donnent la cause, et dans quel ordre ?
3. Un Pod affiche `STATUS Error` et `RESTARTS 3`. Pourquoi `kubectl logs --previous` répond-il `unable to retrieve container logs`, et que lancer à la place ?
4. Un Service ne répond pas. Que signifie une EndpointSlice vide, et une EndpointSlice remplie avec une connexion refusée ?
5. Pourquoi une NetworkPolicy `Egress` casse-t-elle la résolution de noms, et comment le prouver sans toucher à CoreDNS ?
6. Un Node est `NotReady` avec toutes ses conditions à `Unknown`. Qu'est-ce que cela dit, et que se passe-t-il pour ses Pods après 300 s ?
7. Pourquoi `systemctl start kubelet` est-il une réponse incomplète ?
8. Comment diagnostiquer un composant du control plane quand `kubectl` ne répond plus du tout ?
9. Un Pod est `Pending` sans aucun event. Que soupçonnez-vous ? Et avec un event `FailedScheduling` `Insufficient cpu` ?
10. Quelle différence entre un conteneur qui dépasse sa limite CPU et un conteneur qui dépasse sa limite mémoire ?

<details>
<summary>Réponses</summary>

1. Non : l'event `Scheduled` montre que le Pod a un Node, c'est le kubelet qui ne peut pas tirer l'image. Le message de l'event `Failed` le dit : `manifest unknown` pour un tag absent, `unauthorized` pour des droits, `no such host` pour un nom de registre faux.
2. `kubectl describe pod` (`Last State`, `Exit Code`, events), puis les logs du conteneur mort : `kubectl logs --previous` si le conteneur tourne de nouveau (`Running`, `RESTARTS` supérieur à 0), `kubectl logs` s'il est en `Error` ou `OOMKilled`. Le code de sortie oriente : 1 erreur applicative, 127 commande introuvable, 137 `SIGKILL` (OOM ou liveness).
3. Tant que le conteneur n'est pas relancé (`Error`, `OOMKilled`), le conteneur courant est le conteneur mort, et `--previous` vise celui d'avant, que le kubelet a déjà supprimé : il ne garde qu'un conteneur mort. On lance `kubectl logs` sans `--previous`.
4. Vide : aucun Pod prêt ne correspond au sélecteur, soit le sélecteur est faux, soit les Pods ne sont pas `Ready` (readiness probe). Remplie et refusée : le trafic arrive au Pod sur un port où rien n'écoute, `targetPort` faux.
5. Une politique `Egress` interdit tout ce qu'elle n'autorise pas, y compris le port 53 vers les Pods CoreDNS de `kube-system`. On le prouve en lançant le même `nslookup` dans un namespace témoin sans politique, et en montrant les Pods CoreDNS `Running` et l'EndpointSlice de `kube-dns` remplie.
6. Le kubelet ne renouvelle plus son Lease ni le statut du Node, l'API ne sait plus rien. Le Node reçoit le taint `node.kubernetes.io/unreachable`, et les Pods sans toleration sont évincés après 300 s (`tolerationSeconds` par défaut), puis recréés ailleurs par leurs contrôleurs. Les Pods nus ne reviennent pas.
7. Le service redémarre mais reste désactivé, il ne repartira pas au prochain démarrage du Node. Il faut `systemctl enable --now kubelet`.
8. Sur le master : `sudo crictl ps -a | grep kube-`, `sudo crictl logs <id>`, les fichiers de `/var/log/pods`, `journalctl -u kubelet`, puis le manifeste dans `/etc/kubernetes/manifests`. Le kubelet relance le Static Pod dès que le manifeste est corrigé.
9. Sans event, personne n'a examiné le Pod : scheduler absent (control plane à un seul master) ou `schedulerName` inconnu. Avec `Insufficient cpu`, les requests ne tiennent sur aucun Node : il faut les réduire ou ajouter de la capacité. La consommation réelle (`kubectl top`) n'y change rien.
10. Au-delà de sa limite CPU, le conteneur est ralenti (throttling), il continue de tourner. Au-delà de sa limite mémoire, le noyau le tue, `OOMKilled`, `Exit Code 137`, et le kubelet le redémarre.

</details>

## Aide-mémoire

La méthode, dans cet ordre :

1. État : `kubectl get` et `describe`, events triés par `.lastTimestamp`.
2. Logs : `kubectl logs` en `Error` ou `OOMKilled`, `kubectl logs --previous` en `Running` avec des redémarrages, puis sur le Node `journalctl -u kubelet`, `journalctl -u crio`, `crictl`.
3. Chaîne : Pod, ReplicaSet, Deployment, Service, EndpointSlice, kube-proxy, DNS.
4. Une correction à la fois, vérifiée avant la suivante.

| Commande | Utilité |
|----------|---------|
| `kubectl get events -n NS --sort-by=.lastTimestamp \| tail` | Ce que Kubernetes a fait, dans l'ordre (1 h de rétention) |
| `kubectl get events -n NS --field-selector type=Warning` | Seulement les avertissements |
| `kubectl events -n NS --for pod/POD` | Events d'un seul objet |
| `kubectl describe pod POD \| grep -A6 'Last State'` | `Reason` et `Exit Code` de l'instance morte |
| `kubectl logs POD -c C` | Pod en `Error` ou `OOMKilled` : le conteneur courant est le conteneur mort |
| `kubectl logs POD -c C --previous` | Pod `Running` avec `RESTARTS` supérieur à 0 : message de l'instance précédente |
| `kubectl set image deployment/D C=IMAGE` | Corriger une image dans le Deployment |
| `kubectl rollout status deployment/D` | Rollout bloqué ou terminé |
| `kubectl get endpointslices -n NS -l kubernetes.io/service-name=SVC` | Adresses retenues par un Service |
| `kubectl get svc SVC -o jsonpath='{.spec.selector}'` puis `kubectl get pods --show-labels` | Sélecteur contre labels |
| `kubectl exec POD -- wget -qO- -T 3 http://SVC` | Test HTTP depuis un Pod busybox |
| `kubectl run -n NS -it --rm dnstest --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default.svc.cluster.local` | Test DNS, dans le namespace en panne et dans un témoin, nom complet obligatoire avec busybox |
| `kubectl exec POD -- cat /etc/resolv.conf` | `nameserver` attendu : `10.96.0.10` |
| `kubectl get networkpolicy -n NS`, `kubectl describe networkpolicy NP` | Ce qui filtre un namespace |
| `kubectl describe node N \| grep -A8 '^Conditions'` | `Ready`, pressions, message du kubelet |
| `kubectl -n kube-node-lease get lease N -o jsonpath='{.spec.renewTime}'` | Dernier signe de vie du kubelet, toutes les 10 s |
| `kubectl cordon N` puis `kubectl drain N --ignore-daemonsets --delete-emptydir-data` | Vider un Node avant une intervention |
| `systemctl status kubelet`, `systemctl is-enabled kubelet` | État du service, démarrage au boot |
| `sudo journalctl -u kubelet -n 50 --no-pager \| grep -E ' E[0-9]{4} '` | Erreurs du kubelet |
| `systemctl cat kubelet` | Drop-in kubeadm et chemin de `config.yaml` |
| `sudo systemctl enable --now kubelet` | Réparer un kubelet arrêté et désactivé |
| `kubectl config view --minify`, `kubectl config get-contexts` | Serveur, contexte et namespace réellement utilisés |
| `... certificate-authority-data}' \| base64 -d \| openssl x509 -noout -subject` | Autorité embarquée dans un kubeconfig |
| `kubectl config set-cluster C --server=... --certificate-authority=... --embed-certs=true` | Réparer un kubeconfig |
| `kubectl -n kube-system get pods -l tier=control-plane -o wide --sort-by=.spec.nodeName` | Les 12 Pods du control plane, par master |
| `kubectl -n kube-system get lease kube-scheduler -o jsonpath='{.spec.holderIdentity}'` | Scheduler leader |
| `sudo crictl ps -a --name C`, `sudo crictl logs --tail 3 ID` | Conteneurs et logs sans passer par l'API |
| `sudo ls /etc/kubernetes/manifests` | Static Pods du master, aucun fichier en trop |
| `kubectl top pods -n NS -l L --sort-by=cpu --no-headers \| head -1 \| awk '{print $1}'` | Nom du Pod le plus gourmand, pour un fichier de réponse |
| `ssh NODE "sudo crictl stats --label io.kubernetes.pod.name=POD"` | Consommation d'un conteneur sur le Node |
| `kubectl get pod P -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'` | `OOMKilled`, `Error`, `Completed` |
| `kubectl get nodes -o custom-columns=NOEUD:.metadata.name,CPU:.status.allocatable.cpu` | Capacité allouable, à comparer aux requests |
| `kubectl replace --force -f FICHIER` | Recréer un Pod dont un champ est immuable |

| Symptôme | Où regarder d'abord |
|----------|---------------------|
| `ImagePullBackOff`, `ErrImagePull` | Events du Pod, nom et tag de l'image |
| `CrashLoopBackOff`, `Error` | `Exit Code`, puis `logs` (`Error`) ou `logs --previous` (`Running` après redémarrage) |
| `OOMKilled`, `137` | `Last State`, limite mémoire |
| `Running 0/1` | Readiness probe, events `Unhealthy` |
| `Pending` avec `FailedScheduling` | Requests, taints, affinités, `nodeSelector` |
| `Pending` sans event | Scheduler, `schedulerName` |
| `ContainerCreating` long | Events `FailedCreatePodSandBox`, CNI, volumes, ConfigMap ou Secret |
| `CreateContainerConfigError` | Clé de ConfigMap ou de Secret absente |
| Service sans réponse | EndpointSlice, sélecteur, `targetPort`, readiness |
| `bad address`, `connection timed out` en DNS | NetworkPolicy du namespace, `/etc/resolv.conf`, CoreDNS |
| Node `NotReady` | `describe node`, puis `systemctl` et `journalctl -u kubelet` sur le Node |
| `connection refused` sur `6443` | kube-apiserver, `crictl` sur le master |
| `x509`, `Unauthorized`, `No resources found` inattendu | kubeconfig, couche par couche |
