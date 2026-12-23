# Lab 16_01 Stockage persistant en production

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation](#partie-0-initialisation)
- [Partie 1. Le cache qui disparaît](#partie-1-le-cache-qui-disparaît)
- [Partie 2. Les archives existantes, un PV statique](#partie-2-les-archives-existantes-un-pv-statique)
  - [2.1 Préparer le dossier sur le serveur NFS](#21-préparer-le-dossier-sur-le-serveur-nfs)
  - [2.2 Le PV et le PVC](#22-le-pv-et-le-pvc)
  - [2.3 Lire les archives en lecture seule](#23-lire-les-archives-en-lecture-seule)
  - [2.4 Le cycle Retain](#24-le-cycle-retain)
- [Partie 3. Le driver CSI NFS](#partie-3-le-driver-csi-nfs)
- [Partie 4. Les classes de stockage et les documents partagés](#partie-4-les-classes-de-stockage-et-les-documents-partagés)
  - [4.1 Deux classes, deux niveaux de service](#41-deux-classes-deux-niveaux-de-service)
  - [4.2 Les documents, un PVC RWX](#42-les-documents-un-pvc-rwx)
  - [4.3 Deux serveurs web sur deux workers](#43-deux-serveurs-web-sur-deux-workers)
  - [4.4 Supprimer un PVC dynamique](#44-supprimer-un-pvc-dynamique)
- [Partie 5. La file de traitement, un seul écrivain](#partie-5-la-file-de-traitement-un-seul-écrivain)
  - [5.1 RWO n'est pas un verrou sur NFS](#51-rwo-nest-pas-un-verrou-sur-nfs)
  - [5.2 Redis sur un volume RWOP en Retain](#52-redis-sur-un-volume-rwop-en-retain)
  - [5.3 Un rolling update qui ne finit jamais](#53-un-rolling-update-qui-ne-finit-jamais)
  - [5.4 La suppression accidentelle du PVC](#54-la-suppression-accidentelle-du-pvc)
- [Partie 6. Agrandir un volume](#partie-6-agrandir-un-volume)
- [Partie 7. Snapshot, restauration et clone](#partie-7-snapshot-restauration-et-clone)
  - [7.1 Le snapshot avant la migration](#71-le-snapshot-avant-la-migration)
  - [7.2 La migration ratée](#72-la-migration-ratée)
  - [7.3 Restaurer, cloner, réparer](#73-restaurer-cloner-réparer)
- [Partie 8. Un disque local pour l'index](#partie-8-un-disque-local-pour-lindex)
- [Partie 9. Le budget de stockage du namespace](#partie-9-le-budget-de-stockage-du-namespace)
- [Partie 10. Diagnostic, quatre pannes de stockage](#partie-10-diagnostic-quatre-pannes-de-stockage)
  - [10.1 Les symptômes](#101-les-symptômes)
  - [10.2 Les causes et les corrections](#102-les-causes-et-les-corrections)
  - [10.3 La méthode](#103-la-méthode)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)
  - [Les objets du lab](#les-objets-du-lab)
  - [Le driver CSI](#le-driver-csi)

## Objectifs

À la fin du lab, vous savez :

- dire ce qui survit à un redémarrage de conteneur, à la suppression d'un Pod et à la suppression d'un PVC ;
- déclarer un PV statique sur un export NFS existant, le lier à un PVC et le réutiliser après un `Released` ;
- installer un driver CSI avec Helm, en version figée, et lire ce qu'il ajoute au cluster ;
- écrire des StorageClass qui portent un niveau de service : classe par défaut, `Retain`, extension, archivage ;
- choisir entre RWX, RWO et RWOP, et savoir ce que le stockage garantit vraiment ;
- éviter le rolling update bloqué d'une application à volume unique ;
- récupérer les données d'un PVC supprimé par erreur ;
- agrandir un volume à chaud, prendre un snapshot, restaurer et cloner ;
- utiliser un volume local avec `WaitForFirstConsumer` ;
- plafonner le stockage d'un namespace ;
- diagnostiquer un PVC `Pending`, un montage en échec et un PVC qui reste `Terminating`.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`)                              |
| Kubernetes            | v1.37.4, runtime CRI-O                                                  |
| Nœuds                 | `k8s-master-01` à `03` en `10.10.10.11` à `13`, `k8s-worker-01` et `02` en `10.10.10.21` et `22` |
| Serveur NFS           | `k8s-master-01`, export `/srv/nfs/k8s` ouvert à `10.10.10.0/24`          |
| Helm                  | v3.22 sur `k8s-master-01`                                               |
| Driver CSI            | `csi-driver-nfs` 4.13.6, installé dans ce lab, namespace `csi-nfs`       |
| Namespace du lab      | `ged`, Pod Security `restricted`                                         |
| Répertoire de travail | `~/ged`                                                                  |
| Images                | `busybox:1.36`, `nginxinc/nginx-unprivileged:1.27-alpine`, `redis:7.4-alpine` |
| Durée                 | 120 minutes environ                                                     |

Le serveur NFS est le master sur lequel vous travaillez : les commandes « côté serveur » se tapent dans le même terminal, avec `sudo`.

Le lab installe un composant pour tout le cluster : le driver, ses CRDs de snapshot, une classe de stockage par défaut. Tant que `nfs-csi` est la classe par défaut, tout PVC créé sans classe dans n'importe quel namespace atterrit sur le NFS. Un seul participant à la fois sur ce cluster. Si le formateur a déjà installé le driver pendant la démo, la partie 3 le met simplement à jour.

Scénario : la banque numérise ses dossiers clients. La GED (gestion électronique des documents) tourne sur Kubernetes et l'équipe infrastructure doit lui fournir du stockage.

| Exigence                                                            | Réponse Kubernetes                               | Partie |
|---------------------------------------------------------------------|--------------------------------------------------|--------|
| Le cache des vignettes se reconstruit, inutile de le garder         | `emptyDir` avec `sizeLimit`                      | 1      |
| Les archives 2023 et 2024 existent déjà sur le NFS, en lecture seule | PV statique `ReadOnlyMany`, `Retain`            | 2      |
| Les équipes créent leurs volumes sans ticket                        | driver CSI, StorageClass par défaut              | 3, 4   |
| Les documents scannés sont servis par deux Pods sur deux workers    | PVC `ReadWriteMany`                              | 4      |
| La file de traitement n'a jamais deux écrivains et ne perd rien     | `ReadWriteOncePod`, classe `Retain`, `Recreate`  | 5      |
| Le volume des documents grossit                                     | `allowVolumeExpansion`                           | 6      |
| Un point de retour avant chaque migration                           | VolumeSnapshot, restauration, clone              | 7      |
| L'index de recherche veut un disque local rapide                    | PV local, `WaitForFirstConsumer`                 | 8      |
| La GED ne consomme pas tout le serveur NFS                          | ResourceQuota et LimitRange de stockage          | 9      |

## Partie 0. Initialisation

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4

kubectl get storageclass,csidrivers
# Attendu : No resources found. Après kubeadm, un cluster n'a aucune classe de stockage.

helm version --short
# Attendu : v3.22.x

showmount -e 10.10.10.11
# Attendu :
# Export list for 10.10.10.11:
# /srv/nfs/k8s 10.10.10.0/24

grep -v '^#' /etc/exports
# Attendu : /srv/nfs/k8s 10.10.10.0/24(rw,sync,no_subtree_check,no_root_squash)

ls /srv/nfs/k8s
# Attendu : demo-partage  demo-releves. Ces dossiers ne sont pas à vous, on n'y touche pas.
```

`no_root_squash` laisse le root des nœuds agir en root sur l'export : le driver en a besoin pour créer et supprimer les sous-dossiers. En production, l'export n'est ouvert qu'au réseau des nœuds, jamais aux postes.

Chaque nœud qui monte un volume NFS a besoin du client NFS :

```bash
for n in k8s-worker-01 k8s-worker-02; do ssh $n 'hostname; dpkg -s nfs-common | grep ^Status'; done
# Attendu, pour chaque worker :
# k8s-worker-0x
# Status: install ok installed
```

Le répertoire de travail, l'état du cluster et de l'export avant le lab, puis le namespace :

```bash
mkdir -p ~/ged && cd ~/ged
kubectl get sc,pv,csidrivers,crd,clusterrole,clusterrolebinding -o name | sort > cluster-avant.txt
ls /srv/nfs/k8s > nfs-avant.txt

cat > 00-namespace.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: ged
  labels:
    # Pas de root, pas de privilège : les volumes doivent fonctionner quand même
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
EOF
kubectl apply -f 00-namespace.yaml
kubectl config set-context --current --namespace=ged
kubectl config view --minify -o jsonpath='{..namespace}{"\n"}'
# Attendu : ged
```

## Partie 1. Le cache qui disparaît

Le service des vignettes garde ses miniatures dans un `emptyDir`. Le volume naît avec le Pod et meurt avec lui.

```bash
cat > 01-vignettes.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vignettes
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vignettes
  template:
    metadata:
      labels:
        app: vignettes
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 2000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: vignettes
          image: busybox:1.36
          # Le conteneur s'arrête dès que /tmp/stop existe : on simule un crash
          command: ["sh", "-c", "trap 'exit 0' TERM; rm -f /tmp/stop; while [ ! -f /tmp/stop ]; do sleep 1; done"]
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              cpu: 50m
              memory: 32Mi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: cache
              mountPath: /cache
      volumes:
        - name: cache
          emptyDir:
            # Au-delà, le kubelet évince le Pod : un cache ne remplit pas le disque du nœud
            sizeLimit: 64Mi
EOF
kubectl apply -f 01-vignettes.yaml
kubectl rollout status deployment vignettes --timeout=60s

kubectl exec deploy/vignettes -- sh -c 'echo vignette-1042 > /cache/v1042.txt; echo temporaire > /tmp/t.txt'
```

Le processus principal s'arrête. Le kubelet redémarre le conteneur dans le même Pod :

```bash
kubectl exec deploy/vignettes -- touch /tmp/stop
kubectl wait pod -l app=vignettes --for=jsonpath='{.status.containerStatuses[0].restartCount}'=1 --timeout=60s
kubectl wait pod -l app=vignettes --for=condition=Ready --timeout=60s
kubectl get pods -l app=vignettes
# Attendu : READY 1/1, RESTARTS 1

kubectl exec deploy/vignettes -- cat /cache/v1042.txt
# Attendu : vignette-1042

kubectl exec deploy/vignettes -- cat /tmp/t.txt
# Attendu : cat: can't open '/tmp/t.txt': No such file or directory
```

Le système de fichiers du conteneur est neuf, l'`emptyDir` est intact. Maintenant on supprime le Pod :

```bash
kubectl delete pod -l app=vignettes
kubectl wait pod -l app=vignettes --for=condition=Ready --timeout=60s
kubectl exec deploy/vignettes -- cat /cache/v1042.txt
# Attendu : cat: can't open '/cache/v1042.txt': No such file or directory
```

| Ce qui arrive                        | Système de fichiers du conteneur | `emptyDir` | PVC   |
|--------------------------------------|----------------------------------|------------|-------|
| Le conteneur redémarre               | perdu                            | gardé      | gardé |
| Le Pod est supprimé ou replanifié    | perdu                            | perdu      | gardé |
| Le PVC est supprimé                  | -                                | -          | selon la politique du PV |

Pour un cache, c'est le bon choix. Pour une donnée métier, il faut un volume dont la vie ne dépend pas du Pod.

```bash
kubectl delete -f 01-vignettes.yaml
```

## Partie 2. Les archives existantes, un PV statique

Les relevés 2023 et 2024 sont déjà sur le serveur NFS. Personne ne doit les modifier. On ne crée pas de stockage, on déclare celui qui existe : c'est le provisionnement statique.

### 2.1 Préparer le dossier sur le serveur NFS

```bash
sudo mkdir -p /srv/nfs/k8s/ged-archives
echo "Relevés 2023 - dossier 1042" | sudo tee /srv/nfs/k8s/ged-archives/releves-2023.txt
echo "Relevés 2024 - dossier 1042" | sudo tee /srv/nfs/k8s/ged-archives/releves-2024.txt
ls -ln /srv/nfs/k8s/ged-archives
# Attendu : deux fichiers, propriétaire 0 0, droits -rw-r--r--
```

### 2.2 Le PV et le PVC

Le PV est l'objet de l'administrateur. Il n'a pas de namespace.

```bash
cat > 02-pv-archives.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ged-archives
  labels:
    contenu: ged-archives       # le PVC cible ce PV par ce label
spec:
  capacity:
    storage: 2Gi
  volumeMode: Filesystem
  accessModes:
    - ReadOnlyMany
  persistentVolumeReclaimPolicy: Retain   # supprimer le PVC ne touche pas aux fichiers
  storageClassName: ""                    # aucune classe : la classe par défaut ne s'en mêle pas
  mountOptions:
    - nfsvers=4.1
  nfs:
    server: 10.10.10.11
    path: /srv/nfs/k8s/ged-archives
EOF
kubectl apply -f 02-pv-archives.yaml
kubectl get pv ged-archives
# Attendu : CAPACITY 2Gi, ACCESS MODES ROX, RECLAIM POLICY Retain, STATUS Available, CLAIM vide
```

Le PVC est la demande de l'équipe applicative, dans son namespace :

```bash
cat > 02-pvc-archives.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: archives
spec:
  storageClassName: ""
  accessModes:
    - ReadOnlyMany
  resources:
    requests:
      storage: 1Gi
  selector:
    matchLabels:
      contenu: ged-archives
EOF
kubectl apply -f 02-pvc-archives.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/archives --timeout=60s
kubectl get pv,pvc
# Attendu :
# persistentvolume/ged-archives   2Gi   ROX   Retain   Bound   ged/archives
# persistentvolumeclaim/archives   Bound   ged-archives   2Gi   ROX
```

Le PVC demandait 1Gi, il reçoit 2Gi : un PV n'est lié qu'à un seul PVC, l'excédent est perdu. La liaison vérifie la classe, le mode d'accès, la taille, le `volumeMode` et le selector. Un seul critère faux et le PVC attend :

```bash
sed 's/name: archives$/name: archives-3g/; s/storage: 1Gi/storage: 3Gi/' 02-pvc-archives.yaml | kubectl apply -f -
sleep 20
kubectl get pvc archives-3g
# Attendu : STATUS Pending

kubectl describe pvc archives-3g | sed -n '/^Events/,$p'
# Attendu : Normal  FailedBinding ... no persistent volumes available for this claim and no storage class is set

kubectl delete pvc archives-3g
```

Le contrôleur des PV repasse toutes les 15 secondes : d'où l'attente avant de lire les événements. `Normal` et pas `Warning` : pour Kubernetes, un PVC qui attend un PV n'est pas une erreur, l'administrateur peut le créer plus tard.

### 2.3 Lire les archives en lecture seule

```bash
cat > 02-consultation.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: consultation
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 2000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: consultation
      image: busybox:1.36
      command: ["sh", "-c", "trap 'exit 0' TERM; while true; do sleep 1; done"]
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          cpu: 50m
          memory: 32Mi
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: archives
          mountPath: /archives
          readOnly: true
  volumes:
    - name: archives
      persistentVolumeClaim:
        claimName: archives
        readOnly: true
EOF
kubectl apply -f 02-consultation.yaml
kubectl wait --for=condition=Ready pod/consultation --timeout=60s

kubectl exec consultation -- cat /archives/releves-2024.txt
# Attendu : Relevés 2024 - dossier 1042

kubectl exec consultation -- sh -c 'echo test > /archives/essai.txt'
# Attendu : sh: can't create /archives/essai.txt: Read-only file system

kubectl exec consultation -- mount | grep archives
# Attendu : 10.10.10.11:/srv/nfs/k8s/ged-archives on /archives type nfs4 (ro,...,vers=4.1,...)

kubectl exec consultation -- ls -ldn /archives
# Attendu : drwxr-xr-x ... 0  0 ... /archives
```

`ReadOnlyMany` décrit ce que le volume accepte. Ce qui protège vraiment les fichiers, c'est `readOnly: true` dans le Pod : le montage est en `ro`. Le dossier appartient toujours à root malgré `fsGroup: 2000` : un PV `nfs:` statique ne gère pas les propriétaires. C'est à l'administrateur de régler les droits sur le serveur. La partie 4 montre la différence avec un volume CSI.

### 2.4 Le cycle Retain

On supprime le PVC alors que le Pod l'utilise :

```bash
kubectl delete pvc archives --wait=false
kubectl get pvc archives
# Attendu : STATUS Terminating

kubectl get pvc archives -o jsonpath='{.metadata.finalizers}{"\n"}'
# Attendu : ["kubernetes.io/pvc-protection"]
```

Le finalizer `pvc-protection` retient le PVC tant qu'un Pod le monte. Il part avec le Pod :

```bash
kubectl delete pod consultation
kubectl wait --for=delete pvc/archives --timeout=60s

kubectl get pv ged-archives
# Attendu : STATUS Released, CLAIM ged/archives

ls /srv/nfs/k8s/ged-archives
# Attendu : releves-2023.txt  releves-2024.txt
```

Les fichiers sont intacts, c'est le rôle de `Retain`. Mais le PV n'est pas réutilisable en l'état :

```bash
kubectl apply -f 02-pvc-archives.yaml
sleep 20
kubectl get pvc archives
# Attendu : STATUS Pending

kubectl get pv ged-archives -o jsonpath='{.spec.claimRef.name} {.spec.claimRef.uid}{"\n"}'
# Attendu : archives <uid de l'ancien PVC>
```

Le PV garde le `claimRef` de l'ancien PVC, avec son uid. Le nouveau PVC porte le même nom mais un autre uid. Après vérification des données, l'administrateur libère le PV :

```bash
kubectl patch pv ged-archives --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/archives --timeout=60s
kubectl get pv ged-archives
# Attendu : STATUS Bound, CLAIM ged/archives
```

`Retain` protège les données, mais il faut une intervention humaine pour s'en resservir. C'est voulu : personne ne récupère par accident les données d'un autre.

## Partie 3. Le driver CSI NFS

Le statique ne tient pas à l'échelle : un ticket et un PV écrit à la main par volume. Le provisionnement dynamique confie ce travail à un driver CSI. `csi-driver-nfs` crée un sous-dossier de l'export pour chaque PVC.

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm repo update csi-driver-nfs
helm search repo csi-driver-nfs/csi-driver-nfs --versions | head -3
# Attendu : 4.13.6 en tête

helm upgrade --install csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --namespace csi-nfs --create-namespace \
  --version 4.13.6 \
  --set externalSnapshotter.enabled=true \
  --wait --timeout 5m
# Attendu : Release "csi-driver-nfs" does not exist. Installing it now.
#           STATUS: deployed, REVISION: 1
# (si le formateur l'a déjà installé : has been upgraded, REVISION: 2)
```

`upgrade --install` installe ou met à jour : la même commande sert à la création et aux mises à jour, et un pipeline peut la rejouer. `externalSnapshotter.enabled=true` ajoute le contrôleur de snapshots et ses CRDs, utilisés en partie 7.

Le driver a son namespace, comme MetalLB et Traefik : on ne mélange pas un composant tiers avec `kube-system`.

```bash
kubectl -n csi-nfs get pods -o wide
# Attendu :
# csi-nfs-controller-...    5/5   Running   sur un worker
# csi-nfs-node-...          3/3   Running   un par nœud, 5 au total
# snapshot-controller-...   1/1   Running

kubectl -n csi-nfs get pod -l app=csi-nfs-controller -o jsonpath='{.items[0].spec.containers[*].name}{"\n"}'
# Attendu : csi-provisioner csi-resizer csi-snapshotter liveness-probe nfs

kubectl get csidrivers
# Attendu : nfs.csi.k8s.io   ATTACHREQUIRED false   ...   MODES Persistent

kubectl get crd | grep snapshot.storage.k8s.io
# Attendu : volumesnapshotclasses, volumesnapshotcontents, volumesnapshots

kubectl get ns csi-nfs --show-labels
# Attendu : kubernetes.io/metadata.name=csi-nfs,name=csi-nfs, aucun label pod-security
```

Les sidecars du contrôleur sont ceux du schéma CSI : `csi-provisioner` crée et supprime les volumes, `csi-resizer` les agrandit, `csi-snapshotter` gère les snapshots. Il n'y a pas d'`external-attacher` : `ATTACHREQUIRED false`, un partage NFS se monte directement, sans attachement préalable d'un disque à un nœud. Le DaemonSet `csi-nfs-node` tourne sur chaque nœud, privilégié, en réseau hôte : c'est lui qui fait le `mount`. Ce namespace reste donc sans politique `restricted`, un driver de stockage ne peut pas s'en passer.

## Partie 4. Les classes de stockage et les documents partagés

### 4.1 Deux classes, deux niveaux de service

```bash
cat > 04-storageclasses.yaml <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
  annotations:
    # Classe par défaut : un PVC sans storageClassName la reçoit
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: nfs.csi.k8s.io
parameters:
  server: 10.10.10.11
  share: /srv/nfs/k8s
  # Un sous-dossier lisible par PVC, au lieu du nom du PV
  subDir: ${pvc.metadata.namespace}-${pvc.metadata.name}
  # À la suppression, le dossier est renommé archived-..., pas effacé
  onDelete: archive
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-critique
provisioner: nfs.csi.k8s.io
parameters:
  server: 10.10.10.11
  share: /srv/nfs/k8s
  subDir: ${pvc.metadata.namespace}-${pvc.metadata.name}
# Le PV survit à son PVC : les données critiques ne partent jamais avec un kubectl delete
reclaimPolicy: Retain
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
EOF
kubectl apply -f 04-storageclasses.yaml
kubectl get storageclass
# Attendu :
# nfs-critique        nfs.csi.k8s.io   Retain   Immediate   true
# nfs-csi (default)   nfs.csi.k8s.io   Delete   Immediate   true
```

Une StorageClass est immuable : pour changer un paramètre, on la supprime et on la recrée. Les PV existants gardent les paramètres de leur création. Le nom de la classe est un contrat avec les équipes applicatives : `nfs-critique` dit ce qu'on obtient, pas comment.

`Immediate` convient à NFS : tous les nœuds joignent le serveur, le volume peut naître avant le Pod. Pour un disque attaché à un nœud ou à une zone, on prend `WaitForFirstConsumer` (partie 8).

### 4.2 Les documents, un PVC RWX

Le PVC des documents ne nomme aucune classe :

```bash
cat > 04-pvc-documents.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: documents
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f 04-pvc-documents.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/documents --timeout=60s
kubectl get pvc documents
# Attendu : Bound, VOLUME pvc-<uid>, 1Gi, RWX, STORAGECLASS nfs-csi

kubectl get pvc documents -o jsonpath='{.spec.storageClassName}{"\n"}'
# Attendu : nfs-csi, posée par l'admission à la création

kubectl get pv $(kubectl get pvc documents -o jsonpath='{.spec.volumeName}') -o jsonpath='{.spec.csi.volumeHandle}{"\n"}'
# Attendu : 10.10.10.11#srv/nfs/k8s#ged-documents#pvc-<uid>#archive

ls -ln /srv/nfs/k8s | grep ged-
# Attendu : ged-archives, et ged-documents créé par le driver
```

Personne n'a écrit de PV : le provisioner l'a créé, avec la politique et les options de montage de la classe. Le `volumeHandle` contient tout ce dont le driver aura besoin pour supprimer le volume : serveur, partage, sous-dossier et comportement `onDelete`.

### 4.3 Deux serveurs web sur deux workers

```bash
cat > 04-ged-web.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ged-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ged-web
  template:
    metadata:
      labels:
        app: ged-web
    spec:
      # Un Pod par worker : la perte d'un nœud ne coupe pas la consultation
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app: ged-web
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        runAsGroup: 2000
        fsGroup: 2000            # le kubelet donne le volume au groupe 2000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:1.27-alpine
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            tcpSocket:
              port: http
            periodSeconds: 5
          resources:
            requests:
              cpu: 25m
              memory: 32Mi
            limits:
              cpu: 200m
              memory: 64Mi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: documents
              mountPath: /usr/share/nginx/html
      volumes:
        - name: documents
          persistentVolumeClaim:
            claimName: documents
EOF
kubectl apply -f 04-ged-web.yaml
kubectl rollout status deployment ged-web --timeout=120s
kubectl get pods -l app=ged-web -o wide
# Attendu : 2 Pods Running, un sur k8s-worker-01, un sur k8s-worker-02
```

Un Pod écrit, l'autre lit, chacun sur son nœud :

```bash
P1=$(kubectl get pod -l app=ged-web -o jsonpath='{.items[0].metadata.name}')
P2=$(kubectl get pod -l app=ged-web -o jsonpath='{.items[1].metadata.name}')

kubectl exec $P1 -- sh -c 'echo "Dossier 1042 - contrat signé" > /usr/share/nginx/html/doc-1042.txt'
kubectl exec $P1 -- sh -c 'echo "Dossier 1043 - pièce d identité" > /usr/share/nginx/html/doc-1043.txt'

kubectl exec $P2 -- wget -qO- http://127.0.0.1:8080/doc-1042.txt
# Attendu : Dossier 1042 - contrat signé

kubectl exec $P2 -- mount | grep nginx/html
# Attendu : 10.10.10.11:/srv/nfs/k8s/ged-documents on /usr/share/nginx/html type nfs4 (rw,...,vers=4.1,...)

ls -ln /srv/nfs/k8s/ged-documents
# Attendu : doc-1042.txt et doc-1043.txt, propriétaire 101, groupe 2000

ls -ldn /srv/nfs/k8s/ged-documents
# Attendu : drwxrwsr-x ... 0 2000 ... /srv/nfs/k8s/ged-documents
```

Le dossier appartient maintenant au groupe 2000, avec le bit `s` : le CSIDriver déclare `fsGroupPolicy: File`, le kubelet applique le `fsGroup` du Pod au volume. Un Pod non root écrit sans qu'on touche au serveur. Comparez avec les archives de la partie 2.

RWX permet l'écriture depuis plusieurs nœuds. Ce n'est pas un verrou : deux Pods qui écrivent le même fichier en même temps se marchent dessus. Ici chaque document est un fichier distinct, écrit une fois.

### 4.4 Supprimer un PVC dynamique

Un PVC jetable, pour voir ce que fait `Delete` avec `onDelete: archive` :

```bash
sed 's/name: documents/name: brouillon/; s/storage: 1Gi/storage: 100Mi/' 04-pvc-documents.yaml | kubectl apply -f -
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/brouillon --timeout=60s
PVB=$(kubectl get pvc brouillon -o jsonpath='{.spec.volumeName}')
ls /srv/nfs/k8s | grep brouillon
# Attendu : ged-brouillon

kubectl delete pvc brouillon
kubectl wait --for=delete pv/$PVB --timeout=60s
ls /srv/nfs/k8s | grep brouillon
# Attendu : archived-ged-brouillon
```

Côté Kubernetes, `Delete` a supprimé le PV. Côté serveur, le driver a renommé le dossier au lieu de l'effacer : une suppression par erreur se rattrape. Sans `onDelete`, le dossier disparaît.

Le ménage des archives n'est pas optionnel. Leur nom est fixe : si un PVC du même nom est recréé puis supprimé (application réinstallée, StatefulSet réduit puis agrandi), le renommage bute sur l'ancienne archive. Le PV reste `Released` avec l'événement `VolumeFailedDelete ... failed with rename ...: file exists`, jusqu'à la purge de l'archive. En production, une tâche planifiée purge les `archived-*` au-delà de la durée de rétention. Ici, l'administrateur fait le ménage après vérification :

```bash
sudo rm -rf /srv/nfs/k8s/archived-ged-brouillon
```

## Partie 5. La file de traitement, un seul écrivain

La file des dossiers à traiter tourne dans Redis, avec persistance AOF. Deux Redis sur les mêmes fichiers corrompraient la file.

### 5.1 RWO n'est pas un verrou sur NFS

La documentation dit : `ReadWriteOnce`, un seul nœud. On vérifie avec deux Pods répartis sur les deux workers :

```bash
cat > 05-essai-rwo.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: essai-rwo
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: essai-rwo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: essai-rwo
  template:
    metadata:
      labels:
        app: essai-rwo
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor
          labelSelector:
            matchLabels:
              app: essai-rwo
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 2000
        fsGroup: 2000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: ecrivain
          image: busybox:1.36
          command: ["sh", "-c", "trap 'exit 0' TERM; while true; do echo \"$(hostname) sur $NOEUD\" >> /data/qui.txt; sleep 2; done"]
          env:
            - name: NOEUD
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              cpu: 50m
              memory: 32Mi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: essai-rwo
EOF
kubectl apply -f 05-essai-rwo.yaml
kubectl rollout status deployment essai-rwo --timeout=90s
kubectl get pods -l app=essai-rwo -o wide
# Attendu : 2 Pods Running, un sur chaque worker

sleep 5
sort -u /srv/nfs/k8s/ged-essai-rwo/qui.txt
# Attendu : deux lignes, essai-rwo-... sur k8s-worker-01 et essai-rwo-... sur k8s-worker-02
```

Deux nœuds écrivent dans un volume RWO. Kubernetes fait respecter RWO au moment de l'attachement du disque au nœud. NFS n'a pas d'attachement (`ATTACHREQUIRED false`) : rien n'empêche un second nœud de monter le partage. Sur un disque bloc (Ceph RBD, disque cloud), le second Pod resterait bloqué en `ContainerCreating`.

Le mode `ReadWriteOncePod` est vérifié par le scheduler, quel que soit le stockage :

```bash
sed 's/essai-rwo/essai-rwop/g; s/- ReadWriteOnce$/- ReadWriteOncePod/' 05-essai-rwo.yaml | kubectl apply -f -
kubectl wait --for=jsonpath='{.status.readyReplicas}'=1 deployment/essai-rwop --timeout=90s
sleep 5
kubectl get pods -l app=essai-rwop -o wide
# Attendu : un Pod Running, l'autre Pending

kubectl get events --field-selector reason=FailedScheduling -o custom-columns=MESSAGE:.message | grep ReadWriteOncePod | tail -1
# Attendu : 0/5 nodes are available: 2 node(s) unavailable due to PersistentVolumeClaim with
#           ReadWriteOncePod access mode already in-use by another pod, 3 node(s) had untolerated taint(s). ...
```

Un seul Pod dans tout le cluster, même sur le même nœud. C'est le mode d'une base ou d'une file à écrivain unique.

```bash
PVS=$(kubectl get pvc essai-rwo essai-rwop -o jsonpath='{range .items[*]}pv/{.spec.volumeName} {end}')
kubectl delete -f 05-essai-rwo.yaml
sed 's/essai-rwo/essai-rwop/g; s/- ReadWriteOnce$/- ReadWriteOncePod/' 05-essai-rwo.yaml | kubectl delete -f -
kubectl wait --for=delete $PVS --timeout=60s
ls /srv/nfs/k8s | grep essai
# Attendu : archived-ged-essai-rwo  archived-ged-essai-rwop

sudo rm -rf /srv/nfs/k8s/archived-ged-essai-rwo /srv/nfs/k8s/archived-ged-essai-rwop
```

### 5.2 Redis sur un volume RWOP en Retain

Le PVC et le Deployment sont dans deux fichiers : un PVC ne se modifie presque plus après sa création, il ne doit pas être réappliqué à chaque livraison.

```bash
cat > 05-pvc-file-traitement.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: file-traitement
spec:
  storageClassName: nfs-critique     # Retain
  accessModes:
    - ReadWriteOncePod               # un seul Redis, toujours
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f 05-pvc-file-traitement.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/file-traitement --timeout=60s
kubectl get pv $(kubectl get pvc file-traitement -o jsonpath='{.spec.volumeName}')
# Attendu : RWOP, RECLAIM POLICY Retain, Bound, CLAIM ged/file-traitement, STORAGECLASS nfs-critique
```

Le Deployment reprend la stratégie standard de l'équipe web, celle du lab 04 :

```bash
cat > 05-file-traitement.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: file-traitement
spec:
  replicas: 1
  progressDeadlineSeconds: 60
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: file-traitement
  template:
    metadata:
      labels:
        app: file-traitement
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999               # l'utilisateur redis de l'image
        runAsGroup: 2000
        fsGroup: 2000
        # Le kubelet ne repasse pas tout le volume à chaque démarrage
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: redis
          image: redis:7.4-alpine
          args: ["--appendonly", "yes", "--dir", "/data"]
          ports:
            - name: redis
              containerPort: 6379
          readinessProbe:
            exec:
              command: ["redis-cli", "ping"]
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: redis
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: file-traitement
EOF
kubectl apply -f 05-file-traitement.yaml
kubectl rollout status deployment file-traitement --timeout=180s

kubectl exec deploy/file-traitement -- redis-cli RPUSH traitements dossier-1042 dossier-1043 dossier-1044
# Attendu : 3

sudo ls -ln /srv/nfs/k8s/ged-file-traitement/appendonlydir
# Attendu : appendonly.aof.1.base.rdb, appendonly.aof.1.incr.aof, appendonly.aof.manifest, propriétaire 999
```

`fsGroupChangePolicy: OnRootMismatch` : par défaut (`Always`), le kubelet refait un `chown` récursif de tout le volume à chaque démarrage du Pod. Sur un gros volume, le démarrage prend des minutes. Avec `OnRootMismatch`, il ne le fait que si la racine du volume n'a pas déjà le bon groupe.

### 5.3 Un rolling update qui ne finit jamais

Une livraison de routine :

```bash
kubectl rollout restart deployment file-traitement
kubectl rollout status deployment file-traitement --timeout=90s
# Attendu : error: deployment "file-traitement" exceeded its progress deadline

kubectl get pods -l app=file-traitement
# Attendu : l'ancien Pod Running 1/1, le nouveau Pending

kubectl get events --field-selector reason=FailedScheduling -o custom-columns=MESSAGE:.message | grep ReadWriteOncePod | tail -1
# Attendu : ... unavailable due to PersistentVolumeClaim with ReadWriteOncePod access mode already in-use by another pod ...

kubectl get deployment file-traitement -o jsonpath='{range .status.conditions[*]}{.type} {.status} {.reason}{"\n"}{end}'
# Attendu :
# Available True MinimumReplicasAvailable
# Progressing False ProgressDeadlineExceeded
```

`maxUnavailable: 0` exige que le nouveau Pod soit prêt avant d'arrêter l'ancien. RWOP interdit au nouveau Pod de démarrer tant que l'ancien tient le volume. Chacun attend l'autre, pour toujours. Le service tourne encore, mais plus aucune livraison ne passe. Avec RWO sur NFS, le rolling update aurait réussi, avec deux Redis sur les mêmes fichiers pendant quelques secondes : pire.

Une application à volume unique se livre en `Recreate` : l'ancien Pod s'arrête, puis le nouveau démarre. On accepte quelques secondes de coupure.

```bash
sed -i '/^  strategy:/,/^      maxUnavailable: 0/c\  strategy:\n    type: Recreate' 05-file-traitement.yaml
grep -A1 '^  strategy:' 05-file-traitement.yaml
# Attendu :
#   strategy:
#     type: Recreate

kubectl apply -f 05-file-traitement.yaml
kubectl rollout status deployment file-traitement --timeout=120s
# Attendu : deployment "file-traitement" successfully rolled out

kubectl get pods -l app=file-traitement
# Attendu : un seul Pod, Running 1/1

kubectl exec deploy/file-traitement -- redis-cli LRANGE traitements 0 -1
# Attendu : dossier-1042, dossier-1043, dossier-1044
```

`maxSurge: 0` et `maxUnavailable: 1` donnent le même résultat pour un réplica. `Recreate` dit l'intention.

### 5.4 La suppression accidentelle du PVC

Un `helm uninstall` ou un `kubectl delete -f` sur le mauvais dossier, et le PVC part :

```bash
PV=$(kubectl get pvc file-traitement -o jsonpath='{.spec.volumeName}')
echo $PV
kubectl delete -f 05-file-traitement.yaml
kubectl delete -f 05-pvc-file-traitement.yaml

kubectl get pv $PV
# Attendu : STATUS Released, CLAIM ged/file-traitement, RECLAIM POLICY Retain

sudo ls /srv/nfs/k8s/ged-file-traitement/appendonlydir
# Attendu : les trois fichiers AOF sont toujours là
```

Avec la classe `nfs-csi`, le PV et les fichiers seraient partis. Avec `nfs-critique`, on recrée un PVC qui vise ce PV précis par `volumeName` :

```bash
cat > 05-pvc-reprise.yaml <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: file-traitement
spec:
  storageClassName: nfs-critique
  volumeName: $PV
  accessModes:
    - ReadWriteOncePod
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f 05-pvc-reprise.yaml
sleep 5
kubectl get pvc file-traitement
# Attendu : STATUS Pending, VOLUME déjà renseigné

kubectl patch pv $PV --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/file-traitement --timeout=60s

kubectl apply -f 05-file-traitement.yaml
kubectl rollout status deployment file-traitement --timeout=120s
kubectl exec deploy/file-traitement -- redis-cli LRANGE traitements 0 -1
# Attendu : dossier-1042, dossier-1043, dossier-1044
```

Comme en partie 2, le PV reste réservé à l'ancien PVC jusqu'à ce qu'on retire son `claimRef`. `volumeName` garantit que le PVC prend ce PV et pas un autre, ni un nouveau volume vide. Gardez `05-pvc-reprise.yaml` : c'est maintenant le manifeste du PVC.

## Partie 6. Agrandir un volume

Les documents scannés approchent du gigaoctet :

```bash
kubectl patch pvc documents -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
kubectl wait --for=jsonpath='{.status.capacity.storage}'=2Gi pvc/documents --timeout=60s
kubectl get pvc documents
# Attendu : CAPACITY 2Gi

kubectl get pods -l app=ged-web
# Attendu : les deux mêmes Pods, RESTARTS 0 : l'extension s'est faite à chaud

kubectl exec deploy/ged-web -- df -h /usr/share/nginx/html
# Attendu : Size 27.5G environ, la taille de tout le disque du serveur
```

L'objet dit 2Gi, le Pod voit tout l'export. NFS n'a pas de quota par sous-dossier : la taille d'un PVC NFS est une déclaration, pas une limite. Un PVC de 1Gi peut remplir le serveur. Sur un disque bloc (Ceph RBD, vSphere, disque cloud), l'extension est réelle et le kubelet agrandit le système de fichiers. Sur NFS, la limite se pose ailleurs : quota du serveur, ou budget de namespace (partie 9).

Reportez la nouvelle taille dans le fichier, sinon le prochain `apply` tentera de réduire le volume :

```bash
sed -i 's/storage: 1Gi/storage: 2Gi/' 04-pvc-documents.yaml
kubectl patch pvc documents -p '{"spec":{"resources":{"requests":{"storage":"1Gi"}}}}'
# Attendu : The PersistentVolumeClaim "documents" is invalid: spec.resources.requests.storage:
#           Forbidden: field can not be less than status.capacity

kubectl patch pvc archives -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
# Attendu : Error from server (Forbidden): persistentvolumeclaims "archives" is forbidden: only dynamically
#           provisioned pvc can be resized and the storageclass that provisions the pvc must support resize
```

On ne réduit jamais un PVC. Et seul un PVC dynamique, dont la classe a `allowVolumeExpansion: true`, s'agrandit.

## Partie 7. Snapshot, restauration et clone

Ce soir, un script migre le format des documents. On prend un point de retour avant.

### 7.1 Le snapshot avant la migration

```bash
cat > 07-snapshot.yaml <<'EOF'
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: nfs-snap
driver: nfs.csi.k8s.io
deletionPolicy: Delete       # supprimer le VolumeSnapshot supprime l'archive sur le serveur
---
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: documents-avant-migration
spec:
  volumeSnapshotClassName: nfs-snap
  source:
    persistentVolumeClaimName: documents
EOF
kubectl apply -f 07-snapshot.yaml
kubectl wait --for=jsonpath='{.status.readyToUse}'=true volumesnapshot/documents-avant-migration --timeout=90s
kubectl get volumesnapshot
# Attendu : READYTOUSE true, SOURCEPVC documents, RESTORESIZE en octets, SNAPSHOTCLASS nfs-snap

kubectl get volumesnapshotcontent
# Attendu : un snapcontent-<uid>, DELETIONPOLICY Delete, DRIVER nfs.csi.k8s.io

sudo find /srv/nfs/k8s -maxdepth 2 -name '*.tar.gz'
# Attendu : /srv/nfs/k8s/snapshot-<uid>/pvc-<uid>.tar.gz
```

Avec ce driver, un snapshot est une archive `tar.gz` du dossier, rangée sur le même serveur. Si le serveur NFS brûle, le snapshot brûle avec lui. Un snapshot est un point de retour rapide, pas une sauvegarde : la sauvegarde part sur un autre site (Velero, sauvegarde applicative), et se teste en restauration.

### 7.2 La migration ratée

```bash
kubectl exec deploy/ged-web -- sh -c 'echo "%%CORROMPU%%" > /usr/share/nginx/html/doc-1042.txt; rm /usr/share/nginx/html/doc-1043.txt'
kubectl exec deploy/ged-web -- ls /usr/share/nginx/html
# Attendu : doc-1042.txt seulement
```

### 7.3 Restaurer, cloner, réparer

On ne restaure jamais par-dessus la source : on restaure dans un nouveau PVC, on vérifie, puis on répare ou on bascule. Le clone copie l'état actuel d'un PVC, sans snapshot : utile pour analyser un incident sans toucher à la production.

```bash
cat > 07-restauration.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: documents-restaure
spec:
  storageClassName: nfs-csi
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 2Gi
  dataSource:
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: documents-avant-migration
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: documents-incident
spec:
  storageClassName: nfs-csi
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 2Gi        # au moins la taille de la source
  dataSource:
    kind: PersistentVolumeClaim
    name: documents
EOF
kubectl apply -f 07-restauration.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/documents-restaure pvc/documents-incident --timeout=90s
kubectl get pvc documents-restaure documents-incident
# Attendu : les deux Bound, 2Gi, nfs-csi
```

Un Pod de réparation monte les trois volumes :

```bash
cat > 07-reparation.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: reparation
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 2000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: outil
      image: busybox:1.36
      command: ["sh", "-c", "trap 'exit 0' TERM; while true; do sleep 1; done"]
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          cpu: 50m
          memory: 32Mi
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: production
          mountPath: /production
        - name: restaure
          mountPath: /restaure
          readOnly: true
        - name: incident
          mountPath: /incident
          readOnly: true
  volumes:
    - name: production
      persistentVolumeClaim:
        claimName: documents
    - name: restaure
      persistentVolumeClaim:
        claimName: documents-restaure
    - name: incident
      persistentVolumeClaim:
        claimName: documents-incident
EOF
kubectl apply -f 07-reparation.yaml
kubectl wait --for=condition=Ready pod/reparation --timeout=90s

kubectl exec reparation -- sh -c 'cat /restaure/doc-1042.txt; ls /restaure'
# Attendu : Dossier 1042 - contrat signé, puis doc-1042.txt doc-1043.txt

kubectl exec reparation -- sh -c 'cat /incident/doc-1042.txt; ls /incident'
# Attendu : %%CORROMPU%%, puis doc-1042.txt : le clone a copié l'état cassé
```

La restauration est bonne. On remet les deux documents en production, sans arrêter les serveurs web :

```bash
kubectl exec reparation -- cp /restaure/doc-1042.txt /restaure/doc-1043.txt /production/
kubectl exec reparation -- ls -l /production
# Attendu : doc-1042.txt et doc-1043.txt

for i in $(seq 1 20); do
  kubectl exec deploy/ged-web -- wget -qO- http://127.0.0.1:8080/doc-1043.txt 2>/dev/null && break
  echo "pas encore visible ($((i*5)) s)"; sleep 5
done
# Attendu : de zéro à une dizaine de lignes « pas encore visible », puis Dossier 1043 - pièce d identité
```

Le fichier est sur le serveur, et le Pod web peut répondre 404 pendant quelques dizaines de secondes. Le client NFS de chaque nœud garde en cache le contenu des dossiers. Ce Pod a supprimé `doc-1043.txt` en 7.2 : si le Pod `reparation` tourne sur l'autre nœud, le client du Pod web croit encore le fichier absent. Il ne revalide le dossier qu'après `acdirmin`, 30 secondes par défaut, au plus `acdirmax`, 60 secondes. Sur un volume RWX, un fichier écrit depuis un nœud n'est pas visible immédiatement depuis les autres. Une application qui se coordonne par fichiers doit en tenir compte, ou monter avec `lookupcache=positive` au prix de plus d'appels au serveur.

Le PVC restauré et le clone ont servi. On les supprime, le snapshot reste jusqu'à la fin du lab :

```bash
PVS=$(kubectl get pvc documents-restaure documents-incident -o jsonpath='{range .items[*]}pv/{.spec.volumeName} {end}')
kubectl delete -f 07-reparation.yaml
kubectl delete -f 07-restauration.yaml
kubectl wait --for=delete $PVS --timeout=60s
ls /srv/nfs/k8s | grep -E 'restaure|incident'
# Attendu : archived-ged-documents-incident  archived-ged-documents-restaure

sudo rm -rf /srv/nfs/k8s/archived-ged-documents-incident /srv/nfs/k8s/archived-ged-documents-restaure
```

## Partie 8. Un disque local pour l'index

Le moteur de recherche veut un disque local, sans réseau entre lui et ses fichiers. Un volume local appartient à un nœud : le Pod doit aller où est le disque. En production, c'est un disque monté. Ici, un dossier sur `k8s-worker-01` :

```bash
ssh k8s-worker-01 'sudo mkdir -p /mnt/ged-index && sudo chmod 0770 /mnt/ged-index && ls -ldn /mnt/ged-index'
# Attendu : drwxrwx--- ... 0 0 ... /mnt/ged-index

cat > 08-index.yaml <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-ssd
provisioner: kubernetes.io/no-provisioner   # pas de création automatique
volumeBindingMode: WaitForFirstConsumer     # obligatoire pour un volume local
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ged-index
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-ssd
  local:
    path: /mnt/ged-index
  nodeAffinity:                 # le PV n'existe que sur ce nœud
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - k8s-worker-01
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: index
spec:
  storageClassName: local-ssd
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
EOF
kubectl apply -f 08-index.yaml
sleep 20
kubectl get pvc index
# Attendu : STATUS Pending

kubectl describe pvc index | sed -n '/^Events/,$p'
# Attendu : Normal  WaitForFirstConsumer ... waiting for first consumer to be created before binding
```

`Pending` est normal ici : la liaison attend le Pod. Avec `Immediate`, le PV serait lié tout de suite, et un Pod contraint ailleurs (ressources, affinité, taint) ne pourrait plus jamais démarrer. Avec `WaitForFirstConsumer`, le scheduler choisit le nœud en tenant compte du PV, puis la liaison se fait.

```bash
cat > 08-indexeur.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: indexeur
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 2000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: indexeur
      image: busybox:1.36
      command: ["sh", "-c", "trap 'exit 0' TERM; echo 'index des dossiers 1042-1044' > /index/catalogue.idx; while true; do sleep 1; done"]
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          cpu: 50m
          memory: 32Mi
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: index
          mountPath: /index
  volumes:
    - name: index
      persistentVolumeClaim:
        claimName: index
EOF
kubectl apply -f 08-indexeur.yaml
kubectl wait --for=condition=Ready pod/indexeur --timeout=60s
kubectl get pod indexeur -o wide
# Attendu : NODE k8s-worker-01, sans nodeSelector dans le Pod

kubectl get pvc index
# Attendu : Bound, ged-index, 5Gi

ssh k8s-worker-01 'sudo ls -ldn /mnt/ged-index; sudo ls -ln /mnt/ged-index; sudo cat /mnt/ged-index/catalogue.idx'
# Attendu :
# drwxrws--- ... 0 2000 ... /mnt/ged-index
# -rw-r--r-- ... 1000 2000 ... catalogue.idx
# index des dossiers 1042-1044
```

Le kubelet a donné le dossier au groupe 2000 : un volume local gère le `fsGroup`, comme un volume CSI. L'utilisateur `ubuntu` du worker n'est pas dans ce groupe, d'où le `sudo`.

Le prix du disque local : si `k8s-worker-01` tombe, l'index est inaccessible. On force un Pod vers l'autre worker pour le voir :

```bash
sed 's/name: indexeur$/name: indexeur-w2/; s/^spec:$/spec:\n  nodeSelector:\n    kubernetes.io\/hostname: k8s-worker-02/' 08-indexeur.yaml | kubectl apply -f -
sleep 5
kubectl get pod indexeur-w2
# Attendu : Pending

kubectl get events --field-selector involvedObject.name=indexeur-w2 -o custom-columns=MESSAGE:.message | tail -1
# Attendu : 0/5 nodes are available: 1 node(s) didn't match PersistentVolume's node affinity,
#           1 node(s) didn't match Pod's node affinity/selector, 3 node(s) had untolerated taint(s). ...

kubectl delete pod indexeur-w2
```

Un volume local se réserve aux applications qui répliquent elles-mêmes leurs données entre nœuds (Kafka, Elasticsearch, bases en cluster). Un index se reconstruit : on accepte le risque.

## Partie 9. Le budget de stockage du namespace

Sur NFS, rien n'empêche la GED de demander 500Gi. Le budget se pose sur le namespace :

```bash
cat > 09-budget.yaml <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: budget-stockage
spec:
  hard:
    persistentvolumeclaims: "10"
    requests.storage: 12Gi
    # Le niveau Retain coûte plus cher : budget séparé
    nfs-critique.storageclass.storage.k8s.io/requests.storage: 2Gi
---
apiVersion: v1
kind: LimitRange
metadata:
  name: taille-pvc
spec:
  limits:
    - type: PersistentVolumeClaim
      min:
        storage: 100Mi
      max:
        storage: 5Gi
EOF
kubectl apply -f 09-budget.yaml
kubectl describe resourcequota budget-stockage
# Attendu :
# persistentvolumeclaims                                     4    10
# requests.storage                                           9Gi  12Gi
# nfs-critique.storageclass.storage.k8s.io/requests.storage  1Gi  2Gi
```

Le quota compte les demandes des PVC existants : `archives` 1Gi, `documents` 2Gi, `file-traitement` 1Gi, `index` 5Gi. Quatre demandes qui ne passent pas, chacune pour une raison :

```bash
pvc() {
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: $1
spec:
  storageClassName: $2
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: $3
EOF
}

pvc test-enorme nfs-csi 10Gi
# Attendu : ... is forbidden: maximum storage usage per PersistentVolumeClaim is 5Gi, but request is 10Gi

pvc test-minuscule nfs-csi 50Mi
# Attendu : ... is forbidden: minimum storage usage per PersistentVolumeClaim is 100Mi, but request is 50Mi

pvc test-critique nfs-critique 2Gi
# Attendu : ... is forbidden: exceeded quota: budget-stockage,
#           requested: nfs-critique.storageclass.storage.k8s.io/requests.storage=2Gi,
#           used: nfs-critique.storageclass.storage.k8s.io/requests.storage=1Gi, limited: ...=2Gi

pvc test-total nfs-csi 4Gi
# Attendu : ... is forbidden: exceeded quota: budget-stockage, requested: requests.storage=4Gi,
#           used: requests.storage=9Gi, limited: requests.storage=12Gi

kubectl get pvc
# Attendu : toujours 4 PVC, aucun test-*
```

Le LimitRange refuse un PVC trop grand ou trop petit, le quota refuse ce qui dépasse le budget. Les deux agissent à l'admission : rien n'est créé, l'erreur revient à celui qui applique. Le quota vaut aussi pour les agrandissements : la partie 6 aurait échoué si le budget avait été atteint.

## Partie 10. Diagnostic, quatre pannes de stockage

### 10.1 Les symptômes

L'équipe GED déploie quatre nouveautés. Appliquez le fichier sans le lire, puis cherchez.

```bash
cat > 10-pannes.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: scan-entrant
spec:
  storageClassName: nfs-rapide
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ged-export
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  claimRef:
    namespace: ged
    name: export-compta
  mountOptions:
    - nfsvers=4.1
  nfs:
    server: 10.10.10.11
    path: /srv/nfs/k8s/ged-export
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: export-compta
spec:
  storageClassName: ""
  volumeName: ged-export
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: export-compta
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: export
      image: busybox:1.36
      command: ["sh", "-c", "trap 'exit 0' TERM; date > /export/compta.csv; while true; do sleep 1; done"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: export
          mountPath: /export
  volumes:
    - name: export
      persistentVolumeClaim:
        claimName: export-compta
---
apiVersion: v1
kind: Pod
metadata:
  name: audit
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: audit
      image: busybox:1.36
      command: ["sh", "-c", "trap 'exit 0' TERM; ls -l /data; while true; do sleep 1; done"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: data
          mountPath: /data
          readOnly: true
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: file-traitement
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: brouillons
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: editeur
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 2000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: editeur
      image: busybox:1.36
      command: ["sh", "-c", "trap 'exit 0' TERM; while true; do sleep 1; done"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: brouillons
          mountPath: /brouillons
  volumes:
    - name: brouillons
      persistentVolumeClaim:
        claimName: brouillons
EOF
kubectl apply -f 10-pannes.yaml
kubectl wait --for=condition=Ready pod/editeur --timeout=60s
# L'équipe décide que les brouillons ne servent plus
kubectl delete pvc brouillons --wait=false
sleep 30
```

```bash
kubectl get pvc
# Attendu, entre autres :
# brouillons      Terminating   pvc-...      100Mi   RWX   nfs-csi
# export-compta   Bound         ged-export   1Gi     RWX
# scan-entrant    Pending                                  nfs-rapide

kubectl get pods
# Attendu, entre autres :
# audit           0/1   Pending
# editeur         1/1   Running
# export-compta   0/1   ContainerCreating
```

| Objet           | Symptôme                       |
|-----------------|--------------------------------|
| `scan-entrant`  | PVC `Pending`                  |
| `export-compta` | Pod `ContainerCreating`, son PVC est pourtant `Bound` |
| `audit`         | Pod `Pending`                  |
| `brouillons`    | PVC `Terminating` qui ne part pas |

Cherchez chaque cause avant de lire la suite.

### 10.2 Les causes et les corrections

**scan-entrant.**

```bash
kubectl describe pvc scan-entrant | sed -n '/^Events/,$p'
# Attendu : Warning  ProvisioningFailed ... storageclass.storage.k8s.io "nfs-rapide" not found

kubectl get storageclass
# Attendu : local-ssd, nfs-critique, nfs-csi (default), pas de nfs-rapide
```

La classe n'existe pas. `storageClassName` ne se modifie pas sur un PVC : on le supprime et on le recrée.

```bash
kubectl delete pvc scan-entrant
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: scan-entrant
spec:
  storageClassName: nfs-csi
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
EOF
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/scan-entrant --timeout=60s
```

Si la classe avait été omise et qu'aucune classe par défaut n'existait, le PVC aurait attendu avec `no persistent volumes available for this claim and no storage class is set`. Il aurait reçu la classe par défaut dès sa création, sans être recréé : Kubernetes affecte rétroactivement la classe par défaut aux PVC en attente sans classe.

**export-compta.**

```bash
kubectl describe pod export-compta | sed -n '/^Events/,$p'
# Attendu, après un éventuel FailedScheduling « pod has unbound immediate PersistentVolumeClaims » du début :
#           Warning  FailedMount ... MountVolume.SetUp failed for volume "ged-export" : mount failed: exit status 32
#           ... mount.nfs: mounting 10.10.10.11:/srv/nfs/k8s/ged-export failed, reason given by server: No such file or directory

ls -d /srv/nfs/k8s/ged-export
# Attendu : ls: cannot access '/srv/nfs/k8s/ged-export': No such file or directory
```

Le PVC est `Bound` : la liaison ne regarde que l'objet PV, pas le serveur. Le montage échoue sur le nœud, et c'est le kubelet qui le dit, dans les événements du Pod. Le dossier n'a jamais été créé. Un PV `nfs:` statique ne gère pas les droits : on crée le dossier avec le groupe de l'application.

```bash
sudo install -d -m 2775 -g 2000 /srv/nfs/k8s/ged-export
kubectl wait --for=condition=Ready pod/export-compta --timeout=180s
kubectl exec export-compta -- cat /export/compta.csv
# Attendu : la date d'écriture
```

Le kubelet réessaie le montage avec un délai croissant : jusqu'à deux minutes d'attente, sans recréer le Pod.

**audit.**

```bash
kubectl get events --field-selector involvedObject.name=audit -o custom-columns=MESSAGE:.message | tail -1
# Attendu : ... unavailable due to PersistentVolumeClaim with ReadWriteOncePod access mode already in-use by another pod ...
```

Ce n'est pas une panne, c'est la règle de la partie 5 qui fait son travail. Un audit lit la file par Redis, pas par le volume :

```bash
kubectl delete pod audit
kubectl exec deploy/file-traitement -- redis-cli LLEN traitements
# Attendu : 3
```

**brouillons.**

```bash
kubectl get pvc brouillons -o jsonpath='{.metadata.finalizers}{"\n"}'
# Attendu : ["kubernetes.io/pvc-protection"]

kubectl describe pvc brouillons | grep '^Used By'
# Attendu : Used By:       editeur

PVB=$(kubectl get pvc brouillons -o jsonpath='{.spec.volumeName}')
kubectl delete pod editeur
kubectl wait --for=delete pvc/brouillons pv/$PVB --timeout=60s
sudo rm -rf /srv/nfs/k8s/archived-ged-brouillons
```

Un PVC `Terminating` attend toujours un Pod, même `Completed` ou `Error`. On ne retire jamais le finalizer à la main : on trouve le Pod.

### 10.3 La méthode

| Question                                   | Commande                                                   |
|--------------------------------------------|------------------------------------------------------------|
| Le PVC est-il lié ?                        | `kubectl get pvc`, puis `kubectl describe pvc <nom>`, section Events |
| La classe existe-t-elle, laquelle est par défaut ? | `kubectl get storageclass`                          |
| Un PV correspond-il (statique) ?           | `kubectl get pv`, comparer classe, mode, taille, labels, `claimRef` |
| Le provisioner répond-il (dynamique) ?     | `kubectl -n csi-nfs logs deploy/csi-nfs-controller -c csi-provisioner --tail=20` |
| Le PVC est lié, le Pod ne démarre pas      | `kubectl describe pod <nom>`, événements `FailedMount` du kubelet |
| Le Pod est `Pending`                       | événements `FailedScheduling` : RWOP, affinité de PV, ressources |
| Le PVC ne part pas                         | `kubectl describe pvc <nom> \| grep 'Used By'`             |
| Le serveur, vu du nœud                     | `showmount -e 10.10.10.11`, `ls` côté serveur              |

L'ordre compte : objet PVC, puis classe et PV, puis Pod et nœud. Les événements donnent presque toujours la cause en une ligne. Ils expirent au bout d'une heure : lisez-les tout de suite.

## Vérification finale

```bash
kubectl get pvc
# Attendu : archives, documents, export-compta, file-traitement, index, scan-entrant, toutes Bound

kubectl get pods
# Attendu : export-compta, file-traitement-..., ged-web-... (2), indexeur, tous Running

kubectl describe resourcequota budget-stockage | grep -E 'persistentvolumeclaims|^requests.storage'
# Attendu : persistentvolumeclaims 6/10, requests.storage 11Gi/12Gi

kubectl get volumesnapshot
# Attendu : documents-avant-migration, READYTOUSE true

kubectl exec deploy/ged-web -- wget -qO- http://127.0.0.1:8080/doc-1042.txt
# Attendu : Dossier 1042 - contrat signé

kubectl exec deploy/file-traitement -- redis-cli LRANGE traitements 0 -1
# Attendu : dossier-1042, dossier-1043, dossier-1044
```

## Nettoyage

### Les objets du lab

Le namespace part avec ses Pods, ses PVC et le snapshot. Les PV en `Retain` restent, avec leurs fichiers :

```bash
cd ~/ged
kubectl config set-context --current --namespace=default
kubectl delete namespace ged --timeout=180s
sleep 10

kubectl get pv -o custom-columns=NOM:.metadata.name,POLITIQUE:.spec.persistentVolumeReclaimPolicy,STATUT:.status.phase,NAMESPACE:.spec.claimRef.namespace
# Attendu : ged-archives, ged-export, ged-index et le PV de file-traitement, Retain, Released, ged
```

```bash
kubectl delete pv $(kubectl get pv -o jsonpath='{range .items[?(@.spec.claimRef.namespace=="ged")]}{.metadata.name}{" "}{end}')
kubectl delete storageclass local-ssd
kubectl delete volumesnapshotclass nfs-snap
ssh k8s-worker-01 'sudo rm -rf /mnt/ged-index'

ls /srv/nfs/k8s
# Attendu : vos dossiers ged-... et archived-ged-..., plus demo-partage et demo-releves

for d in $(ls /srv/nfs/k8s | grep -E '^(archived-)?ged-'); do sudo rm -rf "/srv/nfs/k8s/$d"; done
ls /srv/nfs/k8s | diff nfs-avant.txt - && echo "export NFS identique"
# Attendu : export NFS identique
```

Le filtre ne prend que les dossiers du lab : jamais de `rm` avec un joker sur la racine d'un export partagé.

### Le driver CSI

Si vous enchaînez avec le lab 17 StatefulSet, gardez le driver et la classe `nfs-csi`, et arrêtez-vous ici. Sinon :

```bash
kubectl delete storageclass nfs-csi nfs-critique
helm uninstall csi-driver-nfs -n csi-nfs --wait
# Attendu : These resources were kept due to the resource policy: les 3 CRDs de snapshot
#           release "csi-driver-nfs" uninstalled

kubectl delete crd volumesnapshotclasses.snapshot.storage.k8s.io volumesnapshotcontents.snapshot.storage.k8s.io volumesnapshots.snapshot.storage.k8s.io
kubectl delete namespace csi-nfs
helm repo remove csi-driver-nfs

kubectl get sc,pv,csidrivers,crd,clusterrole,clusterrolebinding -o name | sort | diff cluster-avant.txt - && echo "cluster identique"
# Attendu : cluster identique

cd ~ && rm -rf ~/ged
```

Le chart marque ses CRDs `helm.sh/resource-policy: keep` : `helm uninstall` ne les supprime pas, pour ne pas effacer les snapshots d'autres équipes. On ne les supprime que lorsqu'aucun VolumeSnapshot ne reste dans le cluster. Supprimez toujours les PVC et les snapshots avant le driver : sans lui, plus personne n'efface les volumes, et les objets restent bloqués sur leurs finalizers.
