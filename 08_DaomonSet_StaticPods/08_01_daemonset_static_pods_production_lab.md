# Lab 08_01 Les agents de chaque nœud, et le Pod qui tourne sans control plane

## Sommaire

- [Objectifs](#objectifs)
- [Prérequis](#prérequis)
- [Partie 0. Initialisation](#partie-0-initialisation)
- [Partie 1. L'inventaire des agents du cluster](#partie-1-linventaire-des-agents-du-cluster)
- [Partie 2. Le collecteur de logs](#partie-2-le-collecteur-de-logs)
  - [2.1 Générer le manifeste](#21-générer-le-manifeste)
  - [2.2 Le refus de Pod Security](#22-le-refus-de-pod-security)
  - [2.3 Un namespace dédié aux agents](#23-un-namespace-dédié-aux-agents)
  - [2.4 Les masters aussi](#24-les-masters-aussi)
- [Partie 3. Joindre l'agent de son propre nœud](#partie-3-joindre-lagent-de-son-propre-nœud)
- [Partie 4. La sonde des disques rapides](#partie-4-la-sonde-des-disques-rapides)
- [Partie 5. Mettre à jour sans trou de collecte](#partie-5-mettre-à-jour-sans-trou-de-collecte)
  - [5.1 RollingUpdate et retour arrière](#51-rollingupdate-et-retour-arrière)
  - [5.2 L'image qui n'existe pas](#52-limage-qui-nexiste-pas)
  - [5.3 maxSurge, jamais un nœud sans collecteur](#53-maxsurge-jamais-un-nœud-sans-collecteur)
  - [5.4 L'exporteur sur le port du nœud](#54-lexporteur-sur-le-port-du-nœud)
  - [5.5 OnDelete et le nœud pilote](#55-ondelete-et-le-nœud-pilote)
- [Partie 6. La maintenance d'un nœud](#partie-6-la-maintenance-dun-nœud)
- [Partie 7. Dépannage, trois DaemonSets en panne](#partie-7-dépannage-trois-daemonsets-en-panne)
  - [7.1 Les symptômes](#71-les-symptômes)
  - [7.2 Les causes et les corrections](#72-les-causes-et-les-corrections)
- [Partie 8. Changer un sélecteur sans couper l'agent](#partie-8-changer-un-sélecteur-sans-couper-lagent)
- [Partie 9. La page de diagnostic en static Pod](#partie-9-la-page-de-diagnostic-en-static-pod)
  - [9.1 Trouver le répertoire](#91-trouver-le-répertoire)
  - [9.2 Déposer le manifeste](#92-déposer-le-manifeste)
  - [9.3 Le mirror Pod n'est qu'un reflet](#93-le-mirror-pod-nest-quun-reflet)
  - [9.4 Modifier sans perdre la main](#94-modifier-sans-perdre-la-main)
  - [9.5 Trois pannes de manifeste](#95-trois-pannes-de-manifeste)
  - [9.6 Supprimer un static Pod dont on ne connaît que le nom](#96-supprimer-un-static-pod-dont-on-ne-connaît-que-le-nom)
- [Partie 10. Lire le control plane](#partie-10-lire-le-control-plane)
- [Partie 11. Simulation d'examen](#partie-11-simulation-dexamen)
- [Vérification finale](#vérification-finale)
- [Nettoyage](#nettoyage)

## Objectifs

À la fin du lab, vous savez :

- écrire un DaemonSet à partir d'un Deployment généré, et expliquer la valeur de `DESIRED` par les taints et les labels des nœuds ;
- héberger des agents qui lisent le nœud dans un namespace dédié, sans ouvrir Pod Security au reste du cluster ;
- placer un agent sur les masters, sur des nœuds marqués, ou par une affinité ;
- faire parler une application avec l'agent de son propre nœud, et savoir ce qui se passe quand cet agent manque ;
- mettre à jour un agent nœud par nœud, avec `maxUnavailable`, `maxSurge` ou `OnDelete`, et revenir en arrière ;
- diagnostiquer un DaemonSet incomplet, bloqué ou refusé, et changer un sélecteur sans coupure ;
- créer, modifier, dépanner et supprimer un static Pod sur un nœud, et lire le control plane qui en est fait.

## Prérequis

| Élément               | Valeur                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Poste de travail      | `k8s-master-01` (`ssh ubuntu@10.10.10.11`), `sudo` sans mot de passe sur `k8s-master-01` et `k8s-worker-01` |
| Kubernetes            | v1.37.4, kubeadm, CRI-O, Calico, kube-proxy en mode iptables             |
| Nœuds                 | `k8s-master-01` à `03` (`10.10.10.11` à `13`, taint `control-plane:NoSchedule`), `k8s-worker-01` et `02` (`10.10.10.21` et `22`) |
| Namespaces du lab     | `daemonset-lab`, `staticpod-lab`, puis `exam-08`                         |
| Clés posées sur les nœuds | labels `daemonset-lab/relais`, `daemonset-lab/disque`, taint `daemonset-lab/maintenance` sur `k8s-master-02` |
| Fichier sur un nœud   | `/etc/kubernetes/manifests/l08-lab.yaml` sur `k8s-worker-01`, un seul, retiré au nettoyage |
| Répertoire de travail | `~/lab-08` sur `k8s-master-01`                                           |
| Images                | `busybox:1.36`, `busybox:1.37`                                           |
| Durée                 | 150 minutes environ                                                      |

Le cluster est partagé et les noms sont fixes : un participant à la fois. Les parties 2 à 8 posent des labels sur les nœuds et un taint `NoSchedule` sur `k8s-master-02`, la partie 9 dépose un fichier sur `k8s-worker-01`. Ne lancez ni `kubectl cordon`, ni `kubectl drain`, ni taint `NoExecute` : ils déplaceraient les Pods des autres. Le nettoyage remet les nœuds dans leur état de départ et le vérifie.

Parcours court, pour un créneau de 30 minutes : parties 0, 2, 5.1, 5.2, 9.1 à 9.3, 9.6 et 11, puis le nettoyage.

Scénario : une enseigne fait tourner sa plateforme de paiement sur ce cluster. L'équipe exploitation installe ses agents de nœud, puis une page de diagnostic réseau qui doit répondre même pendant une panne du control plane.

| Exigence                                                                  | Réponse Kubernetes                                  | Partie |
|---------------------------------------------------------------------------|-----------------------------------------------------|--------|
| Collecter les logs de chaque nœud, masters compris, sans rien écrire sur le nœud | DaemonSet, `hostPath` en lecture seule, tolérance `control-plane` | 2 |
| Les agents ont accès au nœud, les applications non                         | Pod Security par namespace                          | 2      |
| Chaque application envoie ses métriques à l'agent de son nœud              | `internalTrafficPolicy: Local`, Downward API        | 3      |
| La sonde de performance ne tourne que sur les nœuds SSD ou NVMe            | `nodeAffinity` requise, opérateur `In`              | 4      |
| Mettre à jour un agent sans laisser un nœud sans collecte, revenir vite    | `RollingUpdate`, `maxSurge`, `rollout undo`         | 5      |
| L'exporteur de métriques écoute sur le port du nœud                        | `hostNetwork`, `maxUnavailable`                     | 5      |
| L'agent critique change de version nœud par nœud                           | `OnDelete`, nœud pilote                             | 5      |
| Une maintenance ne coupe pas les agents                                   | tolérances automatiques, `misscheduled`             | 6      |
| La page de diagnostic tourne sans API server                              | static Pod                                          | 9      |

## Partie 0. Initialisation

```bash
ssh ubuntu@10.10.10.11
```

```bash
kubectl get nodes
# Attendu : 5 nœuds Ready, VERSION v1.37.4
kubectl get ns daemonset-lab staticpod-lab staticpod-absent exam-08
# Attendu : quatre lignes Error from server (NotFound)
ssh k8s-worker-01 "sudo whoami"
# Attendu : root
```

L'état des nœuds avant le lab : leurs labels et leurs taints, et le contenu du répertoire des static Pods de `k8s-worker-01`. Le nettoyage les compare à la fin.

```bash
mkdir -p ~/lab-08 && cd ~/lab-08
kubectl get nodes -o custom-columns=NOM:.metadata.name,LABELS:.metadata.labels,TAINTS:.spec.taints --no-headers > noeuds-avant.txt
ssh k8s-worker-01 "sudo ls -A /etc/kubernetes/manifests" > manifests-avant.txt
cat manifests-avant.txt
# Attendu : .kubelet-keep
```

Le répertoire n'est pas vide : `.kubelet-keep` est un fichier caché, posé par le paquet. Le kubelet ignore les fichiers dont le nom commence par un point, la partie 9 y revient.

Le namespace des agents, en `baseline` comme tout namespace applicatif bien tenu :

```bash
kubectl create namespace daemonset-lab
kubectl label namespace daemonset-lab formation=lab-08 pod-security.kubernetes.io/enforce=baseline
```

## Partie 1. L'inventaire des agents du cluster

Avant d'en ajouter un, on regarde ceux qui tournent déjà. Le réseau, les Services, les annonces d'adresses et les volumes du cluster tiennent sur des DaemonSets.

```bash
kubectl get ds -A
kubectl get ds -A -o custom-columns='NOM:.metadata.name,DESIRED:.status.desiredNumberScheduled,OPERATEURS:.spec.template.spec.tolerations[*].operator,CLES:.spec.template.spec.tolerations[*].key,PRIORITE:.spec.template.spec.priorityClassName'
# Attendu :
# NOM            DESIRED   OPERATEURS             CLES                                                                   PRIORITE
# csi-nfs-node   5         Exists                 <none>                                                                 system-cluster-critical
# calico-node    5         Exists,Exists,Exists   CriticalAddonsOnly                                                     system-node-critical
# kube-proxy     5         Exists                 <none>                                                                 system-node-critical
# speaker        5         Exists,Exists          node-role.kubernetes.io/master,node-role.kubernetes.io/control-plane   <none>
kubectl describe nodes | grep -E '^Name:|^Taints:'
# Attendu : node-role.kubernetes.io/control-plane:NoSchedule sur les trois masters, <none> sur les deux workers
```

Lecture : les quatre agents ont `DESIRED 5` alors que les trois masters portent le taint `node-role.kubernetes.io/control-plane:NoSchedule`. `kube-proxy` et `csi-nfs-node` déclarent une tolérance `Exists` sans clé, qui accepte tous les taints. `calico-node` tolère `Exists` en `NoSchedule` et en `NoExecute`. `speaker`, l'agent de MetalLB, ne tolère que les taints des masters : c'est la tolérance que vous écrirez en 2.4. Le réseau a la priorité `system-node-critical`, le stockage `system-cluster-critical`.

| Question                                                     | Réponse                                                            |
|--------------------------------------------------------------|--------------------------------------------------------------------|
| D'où vient `DESIRED`, puisqu'il n'y a pas de `replicas` ?      | du nombre de nœuds éligibles : sélecteur, affinité, taints tolérés  |
| Que perd un nœud si son `kube-proxy` disparaît ?              | les règles des Services sur ce nœud                                 |
| Quel agent un taint de maintenance `NoExecute` évincerait-il ? | `speaker`, qui ne tolère que les taints des masters. Un `NoSchedule` l'empêcherait seulement d'arriver |

## Partie 2. Le collecteur de logs

L'équipe exploitation veut un collecteur sur chaque nœud. Il lit les journaux des Pods dans `/var/log/pods`, où CRI-O les écrit, et ne doit rien pouvoir écrire sur le nœud. Un Deployment à cinq réplicas ne conviendrait pas : le scheduler peut en mettre deux sur un nœud et aucun sur un autre, et il faudrait changer le nombre à chaque ajout de nœud.

### 2.1 Générer le manifeste

Il n'existe pas de `kubectl create daemonset`. On génère un Deployment, puis on change `kind` et on retire `replicas`, `strategy` et `status` :

```bash
kubectl create deployment collecteur -n daemonset-lab --image=busybox:1.36 --dry-run=client -o yaml -- sleep 3600 > deploy-collecteur.yaml
grep -nE '^kind|replicas|strategy|^status' deploy-collecteur.yaml
# Attendu :
# 2:kind: Deployment
# 9:  replicas: 1
# 13:  strategy: {}
# 26:status: {}
```

Après les quatre modifications, on complète le conteneur : la commande du collecteur, le nom du nœud par la Downward API, des requests et une limite, une sonde de readiness, et le montage de `/var/log` en lecture seule. Le fichier complet :

```bash
cat > collecteur.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  labels:
    app: collecteur
  name: collecteur
  namespace: daemonset-lab
spec:
  selector:
    matchLabels:
      app: collecteur
  template:
    metadata:
      labels:
        app: collecteur
    spec:
      containers:
      - name: busybox
        image: busybox:1.36
        command:
        - sh
        - -c
        - |
          trap 'exit 0' TERM
          while true; do
            echo "$(date -u +%H:%M:%S) $NODE_NAME $(ls /hostlog/pods | wc -l) Pods journalisés"
            sleep 30 & wait $!
          done
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        resources:
          requests: {cpu: 10m, memory: 16Mi}
          limits: {memory: 32Mi}
        readinessProbe:
          exec:
            command: ["test", "-d", "/hostlog/pods"]
          periodSeconds: 10
        volumeMounts:
        - name: varlog
          mountPath: /hostlog
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
          type: Directory
EOF
```

Le `trap` n'est pas décoratif : un `sleep` en PID 1 ignore `SIGTERM`, et chaque remplacement d'un Pod attendrait les 30 secondes du délai de grâce. Sur cinq nœuds, une mise à jour prendrait deux minutes et demie de plus.

### 2.2 Le refus de Pod Security

```bash
kubectl apply -f collecteur.yaml
# Attendu : Warning: would violate PodSecurity "baseline:latest": hostPath volumes (volume "varlog"), puis daemonset.apps/collecteur created
sleep 5
kubectl get ds collecteur -n daemonset-lab
# Attendu : DESIRED 2, CURRENT 0, READY 0
kubectl get events -n daemonset-lab --field-selector reason=FailedCreate -o jsonpath='{.items[0].message}{"\n"}'
# Attendu : Error creating: pods "collecteur-<suffixe>" is forbidden: violates PodSecurity "baseline:latest": hostPath volumes (volume "varlog")
```

Le DaemonSet est accepté avec un avertissement, ses Pods sont refusés : Pod Security bloque les Pods, et ne fait qu'avertir pour l'objet qui les crée. `DESIRED 2` : les deux workers, les masters sont écartés par leur taint. Passé l'avertissement, le seul signe est dans les événements du DaemonSet : `kubectl get pods` ne montre rien.

### 2.3 Un namespace dédié aux agents

On ne baisse pas le niveau des namespaces applicatifs. Les agents de nœud vivent dans un namespace à eux, en `privileged`, et `warn=baseline` rappelle à chaque `apply` ce qui y est accordé :

```bash
kubectl label namespace daemonset-lab pod-security.kubernetes.io/enforce=privileged pod-security.kubernetes.io/warn=baseline --overwrite
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=180s
kubectl get pods -n daemonset-lab -l app=collecteur -o wide
# Attendu : deux Pods Running, un sur k8s-worker-01, un sur k8s-worker-02
kubectl logs -n daemonset-lab -l app=collecteur --prefix --tail=1
# Attendu : une ligne par Pod, avec le nom de son nœud et le nombre de Pods journalisés sur ce nœud
```

Le contrôleur DaemonSet retente seul la création, personne n'a relancé le DaemonSet. Chaque collecteur ne voit que les journaux de son nœud.

### 2.4 Les masters aussi

« Sur chaque nœud » veut dire masters compris. Le taint `node-role.kubernetes.io/control-plane:NoSchedule` les écarte, il n'est pas dans les tolérances que le contrôleur ajoute. On l'écrit dans le template, au même niveau que `containers` :

```yaml
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
```

Ajoutez le bloc à la main dans `collecteur.yaml`, ou avec cette commande, qui l'insère sous le `spec:` du template :

```bash
sed -i '/^    spec:$/a\      tolerations:\n      - key: node-role.kubernetes.io/control-plane\n        operator: Exists\n        effect: NoSchedule' collecteur.yaml
kubectl apply -f collecteur.yaml
# Attendu : Warning: would violate PodSecurity "baseline:latest": hostPath volumes (volume "varlog"), puis daemonset.apps/collecteur configured. L'avertissement revient à chaque modification du DaemonSet, c'est le rôle de warn=baseline
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=180s
kubectl get ds collecteur -n daemonset-lab
# Attendu : DESIRED 5, CURRENT 5, READY 5, UP-TO-DATE 5, AVAILABLE 5
kubectl get pods -n daemonset-lab -l app=collecteur -o wide --no-headers | awk '{print $7}' | sort
# Attendu : k8s-master-01, k8s-master-02, k8s-master-03, k8s-worker-01, k8s-worker-02
```

Le template a changé : les deux Pods des workers ont été remplacés, un nœud à la fois. Ce que le contrôleur écrit dans chaque Pod :

```bash
P=$(kubectl get pods -n daemonset-lab -l app=collecteur --field-selector spec.nodeName=k8s-master-03 -o jsonpath='{.items[0].metadata.name}')
kubectl get pod $P -n daemonset-lab -o jsonpath='{.spec.affinity.nodeAffinity}{"\n"}'
# Attendu : {"requiredDuringSchedulingIgnoredDuringExecution":{"nodeSelectorTerms":[{"matchFields":[{"key":"metadata.name","operator":"In","values":["k8s-master-03"]}]}]}}
kubectl get pod $P -n daemonset-lab -o jsonpath='{range .spec.tolerations[*]}{.key}:{.effect} {end}{"\n"}'
# Attendu : node-role.kubernetes.io/control-plane:NoSchedule node.kubernetes.io/not-ready:NoExecute node.kubernetes.io/unreachable:NoExecute node.kubernetes.io/disk-pressure:NoSchedule node.kubernetes.io/memory-pressure:NoSchedule node.kubernetes.io/pid-pressure:NoSchedule node.kubernetes.io/unschedulable:NoSchedule
```

Le contrôleur désigne le nœud par une affinité sur `metadata.name`, puis le scheduler fait le binding : taints, ressources et ports s'appliquent comme pour tout Pod. Une tolérance écrite, six ajoutées : l'agent reste sur un nœud `NotReady`, sous pression ou cordonné.

Le coût réel se multiplie par le nombre de nœuds :

```bash
kubectl get pods -n daemonset-lab -l app=collecteur -o jsonpath='{range .items[*]}{.spec.containers[0].resources.requests.cpu} {end}{"\n"}'
# Attendu : 10m 10m 10m 10m 10m
cp collecteur.yaml collecteur-v1.yaml
```

Cinq fois 10m de CPU et 16 Mio de mémoire réservés. Un agent à 500m réserverait 2,5 CPU sur ce cluster, plus qu'un nœud entier. `collecteur-v1.yaml` garde la version qui marche, à l'abri des modifications de la partie 5.

## Partie 3. Joindre l'agent de son propre nœud

Les applications envoient leurs métriques à un relais local, sur leur nœud, qui les agrège avant de les pousser. Le relais répond par le nom de son nœud. On le place sur les nœuds qui portent le label `daemonset-lab/relais=oui`, les deux workers. Son sélecteur contient un label `version`, une erreur de conception que la partie 8 corrigera.

```bash
kubectl label node k8s-worker-01 k8s-worker-02 daemonset-lab/relais=oui
cat > relais.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: relais
  namespace: daemonset-lab
spec:
  selector:
    matchLabels:
      app: relais
      version: "1"
  template:
    metadata:
      labels:
        app: relais
        version: "1"
    spec:
      nodeSelector:
        daemonset-lab/relais: "oui"
      containers:
      - name: relais
        image: busybox:1.37
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        command:
        - sh
        - -c
        - |
          trap 'exit 0' TERM
          mkdir -p /www
          echo "relais de $NODE_NAME" > /www/index.html
          httpd -f -p 8125 -h /www &
          wait
        ports:
        - containerPort: 8125
        readinessProbe:
          httpGet:
            path: /
            port: 8125
        resources:
          requests: {cpu: 10m, memory: 16Mi}
          limits: {memory: 32Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: relais
  namespace: daemonset-lab
spec:
  selector:
    app: relais
  internalTrafficPolicy: Local
  ports:
  - port: 8125
    targetPort: 8125
EOF
kubectl apply -f relais.yaml
kubectl rollout status ds/relais -n daemonset-lab --timeout=120s
kubectl get ds relais -n daemonset-lab
# Attendu : DESIRED 2, NODE SELECTOR daemonset-lab/relais=oui
```

`internalTrafficPolicy: Local` : `kube-proxy` de chaque nœud n'inscrit, pour ce Service, que les Pods de son propre nœud. Deux clients, un par worker, interrogent le relais. Ils lisent l'adresse du Service dans `RELAIS_SERVICE_HOST`, que le kubelet injecte dans tout Pod créé après le Service : le nom `relais` donne la même adresse, mais sans DNS dans la boucle, le résultat ne dépend que de `kube-proxy`.

```bash
clients() {   # un client par worker, quatre requêtes chacun
  for n in k8s-worker-01 k8s-worker-02; do
    kubectl run client-${n#k8s-} -n daemonset-lab --image=busybox:1.37 --restart=Never \
      --overrides="{\"apiVersion\":\"v1\",\"spec\":{\"nodeName\":\"$n\"}}" \
      -- sh -c "for i in 1 2 3 4; do echo \"client sur $n : \$(wget -qO- -T 2 http://\$RELAIS_SERVICE_HOST:8125 2>/dev/null || echo pas de réponse)\"; done"
  done
  for n in worker-01 worker-02; do
    kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/client-$n -n daemonset-lab --timeout=60s >/dev/null
    kubectl logs client-$n -n daemonset-lab | sort | uniq -c
  done
  kubectl delete pod client-worker-01 client-worker-02 -n daemonset-lab >/dev/null
}
clients
# Attendu :
#       4 client sur k8s-worker-01 : relais de k8s-worker-01
#       4 client sur k8s-worker-02 : relais de k8s-worker-02
```

Chaque client parle au relais de son nœud, jamais à l'autre. Un Service ClusterIP ordinaire, avec la politique par défaut `Cluster`, aurait réparti les requêtes au hasard entre les deux relais.

La maintenance du relais de `k8s-worker-01` : on retire le label du nœud.

```bash
kubectl label node k8s-worker-01 daemonset-lab/relais-
kubectl wait --for=delete pod -n daemonset-lab -l app=relais --field-selector spec.nodeName=k8s-worker-01 --timeout=60s
clients
# Attendu :
#       4 client sur k8s-worker-01 : pas de réponse
#       4 client sur k8s-worker-02 : relais de k8s-worker-02
kubectl label node k8s-worker-01 daemonset-lab/relais=oui
kubectl rollout status ds/relais -n daemonset-lab --timeout=60s
```

Avec `Local`, pas de repli vers un autre nœud : le paquet est abandonné, le client attend jusqu'à son délai. Retirer un label a suffi à couper l'agent du nœud, sans toucher au DaemonSet. En production, les labels des nœuds font partie de la configuration des agents, et le client d'un agent local tolère son absence.

## Partie 4. La sonde des disques rapides

La sonde de performance ne doit tourner que sur les nœuds équipés de disques SSD ou NVMe. Un `nodeSelector` ne sait faire que l'égalité, il faut une affinité requise avec l'opérateur `In`. `k8s-worker-02` porte des SSD, `k8s-master-01` des NVMe :

```bash
kubectl label node k8s-worker-02 daemonset-lab/disque=ssd
kubectl label node k8s-master-01 daemonset-lab/disque=nvme
kubectl get nodes -L daemonset-lab/disque
cat > sonde-disque.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: sonde-disque
  namespace: daemonset-lab
spec:
  selector:
    matchLabels:
      app: sonde-disque
  template:
    metadata:
      labels:
        app: sonde-disque
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: daemonset-lab/disque
                operator: In
                values: ["ssd", "nvme"]
      containers:
      - name: sonde
        image: busybox:1.37
        command: ["sh", "-c", "trap 'exit 0' TERM; sleep 3600 & wait"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
EOF
kubectl apply -f sonde-disque.yaml
kubectl rollout status ds/sonde-disque -n daemonset-lab --timeout=60s
kubectl get ds sonde-disque -n daemonset-lab
# Attendu : DESIRED 1
kubectl get pods -n daemonset-lab -l app=sonde-disque -o wide
# Attendu : un seul Pod, sur k8s-worker-02
```

Deux nœuds ont le bon label, un seul est éligible : `k8s-master-01` passe le filtre des labels, puis échoue sur le taint `control-plane`, que la sonde ne tolère pas. Les deux filtres s'additionnent. Dans le Pod, le contrôleur a remplacé votre affinité par la sienne :

```bash
kubectl get pods -n daemonset-lab -l app=sonde-disque -o jsonpath='{.items[0].spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms}{"\n"}'
# Attendu : [{"matchFields":[{"key":"metadata.name","operator":"In","values":["k8s-worker-02"]}]}]
kubectl delete ds sonde-disque -n daemonset-lab
```

Votre `matchExpressions` a disparu du Pod : le contrôleur l'a déjà évaluée pour choisir les nœuds, il ne laisse au scheduler que le nom du nœud. Votre règle reste dans le template du DaemonSet, celui de `sonde-disque.yaml`.

## Partie 5. Mettre à jour sans trou de collecte

### 5.1 RollingUpdate et retour arrière

La stratégie par défaut, et le passage en `busybox:1.37`. Dans un second terminal : `kubectl get pods -n daemonset-lab -l app=collecteur -o wide -w`.

```bash
kubectl get ds collecteur -n daemonset-lab -o jsonpath='{.spec.updateStrategy} {.spec.revisionHistoryLimit}{"\n"}'
# Attendu : {"rollingUpdate":{"maxSurge":0,"maxUnavailable":1},"type":"RollingUpdate"} 10
kubectl annotate ds/collecteur -n daemonset-lab kubernetes.io/change-cause="busybox 1.37"
kubectl set image ds/collecteur -n daemonset-lab busybox=busybox:1.37
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=180s
kubectl rollout history ds/collecteur -n daemonset-lab
# Attendu :
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         <none>
# 3         busybox 1.37
kubectl get controllerrevisions -n daemonset-lab -l app=collecteur
kubectl get pods -n daemonset-lab -l app=collecteur -L controller-revision-hash
# Attendu : cinq Pods, le même hash, celui de la révision 3
```

Un nœud à la fois : l'ancien Pod part, le nouveau démarre sur le même nœud, puis le nœud suivant. Pendant chaque remplacement, ce nœud n'a pas de collecteur. L'historique est gardé dans des ControllerRevisions, pas dans des ReplicaSets. Les révisions 1 et 2 sont celles de 2.2 et de 2.4. L'annotation passe avant `set image` : le contrôleur copie les annotations du DaemonSet dans la révision au moment où il la crée, posée après elle n'apparaîtrait pas. Ce qui n'existe pas pour un DaemonSet :

```bash
kubectl rollout pause ds/collecteur -n daemonset-lab
# Attendu : error: daemonsets.apps "collecteur" pausing is not supported
```

### 5.2 L'image qui n'existe pas

Une faute de frappe dans le tag, comme en vrai. La cause d'abord, sinon la révision cassée hériterait de « busybox 1.37 », restée sur le DaemonSet :

```bash
kubectl annotate ds/collecteur -n daemonset-lab kubernetes.io/change-cause="busybox 1.377" --overwrite
kubectl set image ds/collecteur -n daemonset-lab busybox=busybox:1.377
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=45s
# Attendu : Waiting for daemon set "collecteur" rollout to finish: 1 out of 5 new pods have been updated..., puis error: timed out waiting for the condition
kubectl get ds collecteur -n daemonset-lab
# Attendu : DESIRED 5, CURRENT 5, READY 4, UP-TO-DATE 1, AVAILABLE 4
kubectl get pods -n daemonset-lab -l app=collecteur | grep -v Running
# Attendu : l'en-tête, puis un seul Pod en ErrImagePull ou ImagePullBackOff
```

Le rollout s'arrête au premier nœud : `maxUnavailable 1` est atteint. Les quatre autres gardent l'ancienne version, mais ce nœud-là n'a plus de collecteur. Un DaemonSet n'a pas de `progressDeadlineSeconds` : sans `--timeout`, `rollout status` attendrait sans fin, et un pipeline de déploiement resterait bloqué. On revient :

```bash
kubectl rollout undo ds/collecteur -n daemonset-lab
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=180s
kubectl get ds collecteur -n daemonset-lab -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
# Attendu : busybox:1.37
kubectl rollout history ds/collecteur -n daemonset-lab
# Attendu :
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         <none>
# 4         busybox 1.377
# 5         busybox 1.37
```

`undo` réécrit le template avec la révision précédente : la révision 3 revient en tête sous le numéro 5, avec sa cause. L'annotation du DaemonSet, elle, dit toujours « busybox 1.377 » : `undo` ne touche que le template, et `kubectl rollout undo` prévient aussi que `last-applied-configuration` n'est pas mis à jour. Le fichier `collecteur.yaml` et l'annotation sont à remettre d'accord avec le cluster.

### 5.3 maxSurge, jamais un nœud sans collecteur

L'équipe ne veut plus perdre une ligne pendant les mises à jour. Avec `maxSurge: 1` et `maxUnavailable: 0`, le nouveau Pod démarre à côté de l'ancien, qui ne part qu'une fois le nouveau prêt. `minReadySeconds` impose au nouveau Pod de rester prêt dix secondes avant d'être compté disponible : un agent qui démarre puis plante n'arrête pas l'ancien.

```bash
kubectl patch ds collecteur -n daemonset-lab --type merge \
  -p '{"spec":{"minReadySeconds":10,"updateStrategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0}}}}'
kubectl set image ds/collecteur -n daemonset-lab busybox=busybox:1.36
sleep 6
kubectl get pods -n daemonset-lab -l app=collecteur -o wide --sort-by=.spec.nodeName
# Attendu : six Pods, deux sur le même nœud, parfois sept : voir ci-dessous
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=240s
kubectl get ds collecteur -n daemonset-lab
# Attendu : DESIRED 5, READY 5, UP-TO-DATE 5
```

Sur un nœud, l'ancien Pod tourne à côté du nouveau. Si vous enchaînez juste après 5.2, deux nœuds peuvent être doublés : le Pod que l'`undo` vient de remplacer est prêt depuis moins de dix secondes, il ne compte pas comme disponible, et le contrôleur remplace un Pod indisponible sans l'imputer à `maxSurge`.

Les deux valeurs ne peuvent pas être nulles en même temps, l'API le refuse :

```bash
kubectl patch ds collecteur -n daemonset-lab --type merge --dry-run=server \
  -p '{"spec":{"updateStrategy":{"rollingUpdate":{"maxSurge":0,"maxUnavailable":0}}}}'
# Attendu : The DaemonSet "collecteur" is invalid: spec.updateStrategy.rollingUpdate.maxUnavailable: Required value: cannot be 0 when maxSurge is 0
```

### 5.4 L'exporteur sur le port du nœud

L'exporteur de métriques des nœuds écoute sur l'adresse du nœud, en `hostNetwork`, port 19100 : le Prometheus de l'équipe interroge chaque nœud à son adresse. Il tourne sur les workers. L'équipe applique la stratégie qui a si bien marché pour le collecteur.

```bash
cat > exporteur.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: exporteur
  namespace: daemonset-lab
spec:
  selector:
    matchLabels:
      app: exporteur
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: exporteur
    spec:
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet
      containers:
      - name: exporteur
        image: busybox:1.36
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        command:
        - sh
        - -c
        - |
          trap 'exit 0' TERM
          mkdir -p /www
          echo "noeud_info{noeud=\"$NODE_NAME\"} 1" > /www/metrics
          httpd -f -p 19100 -h /www &
          wait
        ports:
        - containerPort: 19100
        readinessProbe:
          httpGet:
            path: /metrics
            port: 19100
        resources:
          requests: {cpu: 10m, memory: 16Mi}
          limits: {memory: 32Mi}
EOF
kubectl apply -f exporteur.yaml
kubectl rollout status ds/exporteur -n daemonset-lab --timeout=120s
kubectl get pods -n daemonset-lab -l app=exporteur -o wide
# Attendu : deux Pods, IP 10.10.10.21 et 10.10.10.22 : en hostNetwork, l'IP du Pod est celle du nœud
curl -s http://10.10.10.21:19100/metrics
# Attendu : noeud_info{noeud="k8s-worker-01"} 1
```

La mise à jour :

```bash
ANCIENS=$(kubectl get pods -n daemonset-lab -l app=exporteur -o name)
kubectl set image ds/exporteur -n daemonset-lab exporteur=busybox:1.37
sleep 10
kubectl get pods -n daemonset-lab -l app=exporteur -o wide
# Attendu : les deux anciens Pods Running, et un nouveau Pending, NODE <none>
PP=$(kubectl get pods -n daemonset-lab -l app=exporteur --field-selector status.phase=Pending -o jsonpath='{.items[0].metadata.name}')
kubectl get events -n daemonset-lab --field-selector involvedObject.name=$PP,reason=FailedScheduling -o jsonpath='{.items[0].message}{"\n"}'
# Attendu : 0/5 nodes are available: 1 node(s) didn't have free ports for the requested pod ports, 4 node(s) didn't satisfy plugin(s) [NodeAffinity]. preemption: 0/5 nodes are available: 1 No preemption victims found for incoming pod, 4 Preemption is not helpful for scheduling.
```

En `hostNetwork`, le port du conteneur est un port du nœud. L'ancien Pod le tient, le nouveau ne peut pas être placé à côté : avec `maxUnavailable: 0`, l'ancien ne partira jamais. Le rollout est bloqué pour toujours, sans erreur côté DaemonSet. Pour un agent qui prend un port du nœud, la seule stratégie est de libérer le nœud d'abord :

```bash
kubectl patch ds exporteur -n daemonset-lab --type merge \
  -p '{"spec":{"updateStrategy":{"rollingUpdate":{"maxSurge":0,"maxUnavailable":1}}}}'
kubectl rollout status ds/exporteur -n daemonset-lab --timeout=120s
kubectl wait --for=delete $ANCIENS -n daemonset-lab --timeout=60s
# Attendu : rien, ou pod/exporteur-<suffixe> condition met pour un ancien Pod qui finissait de s'arrêter
kubectl get pods -n daemonset-lab -l app=exporteur -o jsonpath='{range .items[*]}{.spec.nodeName} {.spec.containers[0].image}{"\n"}{end}'
# Attendu : k8s-worker-01 busybox:1.37 et k8s-worker-02 busybox:1.37
```

Le prix : quelques secondes sans exporteur sur chaque nœud, que Prometheus verra comme un trou. `rollout status` rend la main dès que les nouveaux Pods sont disponibles : l'ancien Pod du dernier nœud mis à jour peut encore être listé quelques secondes, d'où le `wait`.

### 5.5 OnDelete et le nœud pilote

Pour un agent critique, CNI ou stockage, on ne laisse pas le contrôleur choisir l'ordre. On passe en `OnDelete`, on change l'image, on remplace l'agent d'un seul nœud, le pilote, on vérifie, puis on généralise.

```bash
kubectl patch ds collecteur -n daemonset-lab --type merge \
  -p '{"spec":{"minReadySeconds":0,"updateStrategy":{"type":"OnDelete","rollingUpdate":null}}}'
kubectl set image ds/collecteur -n daemonset-lab busybox=busybox:1.37
kubectl get ds collecteur -n daemonset-lab
# Attendu : UP-TO-DATE 0, rien ne bouge
kubectl delete pod -n daemonset-lab -l app=collecteur --field-selector spec.nodeName=k8s-worker-01
sleep 3
kubectl wait --for=condition=Ready pod -n daemonset-lab -l app=collecteur --field-selector spec.nodeName=k8s-worker-01 --timeout=60s
kubectl get pods -n daemonset-lab -l app=collecteur -o wide -L controller-revision-hash
# Attendu : seul le Pod de k8s-worker-01 porte le nouveau hash
```

La vérification du pilote : le collecteur de `k8s-worker-01` produit-il ses lignes ?

```bash
PILOTE=$(kubectl get pods -n daemonset-lab -l app=collecteur --field-selector spec.nodeName=k8s-worker-01 -o jsonpath='{.items[0].metadata.name}')
kubectl get pod $PILOTE -n daemonset-lab -o jsonpath='{.spec.containers[0].image}{"\n"}'
# Attendu : busybox:1.37
kubectl logs $PILOTE -n daemonset-lab
# Attendu : <heure> k8s-worker-01 <n> Pods journalisés
```

Le pilote marche, on généralise. En `OnDelete`, il faudrait supprimer chaque Pod à la main, masters en dernier. On repasse plutôt en `RollingUpdate`, qui remplace les quatre autres :

```bash
kubectl patch ds collecteur -n daemonset-lab --type merge \
  -p '{"spec":{"updateStrategy":{"type":"RollingUpdate","rollingUpdate":{"maxUnavailable":1,"maxSurge":0}}}}'
kubectl rollout status ds/collecteur -n daemonset-lab --timeout=180s
kubectl get ds collecteur -n daemonset-lab
# Attendu : UP-TO-DATE 5
```

## Partie 6. La maintenance d'un nœud

Les tolérances automatiques de 2.4 disent ce que devient l'agent pendant une maintenance. `kubectl cordon` pose le taint `node.kubernetes.io/unschedulable:NoSchedule`, toléré : le collecteur reste sur le nœud cordonné. `kubectl drain` refuse de continuer tant qu'il trouve des Pods de DaemonSet, sauf avec `--ignore-daemonsets`, qui les laisse en place : le contrôleur les recréerait aussitôt. Ne les lancez pas ici, ils videraient le nœud des Pods des autres.

Un taint `NoSchedule` posé après coup, lui, se joue. La maintenance porte sur `k8s-master-02`, où ne tourne aucune application. Regardez d'abord `speaker`, l'agent de MetalLB, qui ne tolère que les taints des masters :

```bash
kubectl taint node k8s-master-02 daemonset-lab/maintenance=oui:NoSchedule
sleep 5
kubectl get ds speaker -n metallb-system -o jsonpath='speaker : DESIRED {.status.desiredNumberScheduled}, misscheduled {.status.numberMisscheduled}{"\n"}'
# Attendu : speaker : DESIRED 5, misscheduled 0
```

Le taint n'est pas toléré, et `DESIRED` reste à 5 : sur ce cluster, poser un taint `NoSchedule` ne fait pas recalculer le statut des DaemonSets. Le chiffre reste faux jusqu'à la prochaine synchronisation du DaemonSet, une modification ou un événement sur un de ses Pods. Une annotation qui documente la maintenance la provoque pour le collecteur :

```bash
kubectl annotate ds collecteur -n daemonset-lab daemonset-lab/maintenance=k8s-master-02 --overwrite
sleep 3
kubectl get ds collecteur -n daemonset-lab -o jsonpath='DESIRED {.status.desiredNumberScheduled}, CURRENT {.status.currentNumberScheduled}, misscheduled {.status.numberMisscheduled}{"\n"}'
# Attendu : DESIRED 4, CURRENT 4, misscheduled 1
kubectl get pods -n daemonset-lab -l app=collecteur -o wide --field-selector spec.nodeName=k8s-master-02
# Attendu : le collecteur de k8s-master-02, toujours Running
```

Le Pod reste : un taint `NoSchedule` empêche d'arriver, pas de rester. Le nœud sort de `DESIRED` et le Pod est compté mal placé, un champ sans colonne dans `kubectl get ds`. Un taint `NoExecute` non toléré l'aurait évincé, sans le recréer. Pendant une maintenance, on ne se fie donc pas à `DESIRED` juste après un taint : on regarde les Pods et les taints des nœuds. Le nœud de retour :

```bash
kubectl taint node k8s-master-02 daemonset-lab/maintenance-
kubectl annotate ds collecteur -n daemonset-lab daemonset-lab/maintenance-
sleep 5
kubectl get ds collecteur -n daemonset-lab -o jsonpath='DESIRED {.status.desiredNumberScheduled}, misscheduled {.status.numberMisscheduled}{"\n"}'
# Attendu : DESIRED 5, misscheduled 0
```

## Partie 7. Dépannage, trois DaemonSets en panne

### 7.1 Les symptômes

Trois collègues ont livré trois agents, un fichier chacun. L'énoncé : `veilleur` et `garde` tournent sur les cinq nœuds, `gourmand` sur les deux workers. Lancez la préparation sans la relire :

```bash
for nom in veilleur garde gourmand; do
cat > $nom.yaml <<EOF
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: $nom
  namespace: daemonset-lab
spec:
  selector:
    matchLabels:
      app: $nom
  template:
    metadata:
      labels:
        app: $nom
    spec:
      containers:
      - name: $nom
        image: busybox:1.37
        command: ["sh", "-c", "trap 'exit 0' TERM; sleep 3600 & wait"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
EOF
done
sed -i 's/^      app: veilleur$/      app: veille/' veilleur.yaml
sed -i 's/memory: 16Mi/memory: 6Gi/' gourmand.yaml
kubectl apply -f veilleur.yaml -f garde.yaml -f gourmand.yaml
sleep 10
kubectl get ds veilleur garde gourmand -n daemonset-lab
```

Trois symptômes :

| DaemonSet  | Ce que vous voyez                                                    |
|------------|----------------------------------------------------------------------|
| `veilleur` | `apply` refusé, `NotFound` dans `kubectl get ds`                     |
| `garde`    | `DESIRED 2`, `READY 2`, sur un cluster de cinq nœuds                 |
| `gourmand` | `DESIRED 2`, `READY 0`, deux Pods `Pending`                          |

La méthode : on part de `kubectl get ds`, puis on suit la colonne fautive. DESIRED trop bas, ce sont les nœuds : taints, labels, sélecteur. READY trop bas, ce sont les Pods : événements, logs. UP-TO-DATE bloqué, c'est le rollout.

```bash
kubectl describe nodes | grep -E '^Name:|^Taints:'
PG=$(kubectl get pods -n daemonset-lab -l app=gourmand -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod $PG -n daemonset-lab | sed -n '/^Events:/,$p'
# Attendu : Warning  FailedScheduling  ...  default-scheduler  0/5 nodes are available: 1 Insufficient memory, 4 node(s) didn't satisfy plugin(s) [NodeAffinity]. preemption: 0/5 nodes are available: 5 Preemption is not helpful for scheduling.
kubectl describe node k8s-worker-01 | grep -A6 'Allocated resources'
```

### 7.2 Les causes et les corrections

`veilleur` : le message d'`apply` le dit, le sélecteur ne correspond pas aux labels du template. Le sélecteur cherche `app: veille`, le template porte `app: veilleur`. Il manque aussi la tolérance des masters : le second défaut se cache derrière le premier.

`garde` : `DESIRED 2`, le taint `control-plane` des masters n'est pas toléré. Ce n'est pas une panne du DaemonSet, c'est sa définition d'éligible.

`gourmand` : 6 Gio de requests sur des nœuds qui en ont 3,2 allouables. Les quatre refus `NodeAffinity` de l'événement sont normaux, le `matchFields` du contrôleur vise un seul nœud : le motif utile est `Insufficient memory`. `DESIRED` ne baisse pas pour autant, le nœud reste éligible.

Les corrections se font dans les fichiers, qui restent la source. Un `kubectl patch` corrigerait le cluster et laisserait un fichier faux, que le prochain `apply` remettrait en place :

```bash
sed -i 's/^      app: veille$/      app: veilleur/' veilleur.yaml
for nom in veilleur garde; do
  sed -i '/^      containers:$/i\      tolerations:\n      - key: node-role.kubernetes.io/control-plane\n        operator: Exists\n        effect: NoSchedule' $nom.yaml
done
sed -i 's/memory: 6Gi/memory: 16Mi/' gourmand.yaml
kubectl apply -f veilleur.yaml -f garde.yaml -f gourmand.yaml
kubectl rollout status ds/veilleur -n daemonset-lab --timeout=120s
kubectl rollout status ds/garde -n daemonset-lab --timeout=120s
kubectl rollout status ds/gourmand -n daemonset-lab --timeout=120s
kubectl get ds veilleur garde gourmand -n daemonset-lab
# Attendu : veilleur 5 et 5, garde 5 et 5, gourmand 2 et 2
kubectl delete ds veilleur garde gourmand -n daemonset-lab
```

## Partie 8. Changer un sélecteur sans couper l'agent

Le sélecteur du relais contient `version: "1"`. L'équipe veut passer le label `version` à `"2"` : impossible, le sélecteur est immuable.

```bash
kubectl patch ds relais -n daemonset-lab --type merge --dry-run=server \
  -p '{"spec":{"selector":{"matchLabels":{"version":"2"}}}}'
# Attendu :
# The DaemonSet "relais" is invalid:
# * spec.selector: Invalid value: {"matchLabels":{"app":"relais","version":"2"}}: field is immutable
# * spec.template.metadata.labels: Invalid value: {"app":"relais","version":"1"}: `selector` does not match template `labels`
```

Supprimer le DaemonSet couperait les deux relais. On le supprime en laissant ses Pods, puis on le recrée avec un sélecteur qui couvre les anciens Pods, `app: relais` seul :

```bash
kubectl get pods -n daemonset-lab -l app=relais -o custom-columns=NOM:.metadata.name,NOEUD:.spec.nodeName,PROPRIETAIRE:.metadata.ownerReferences[0].name
kubectl delete ds relais -n daemonset-lab --cascade=orphan
kubectl get pods -n daemonset-lab -l app=relais -o custom-columns=NOM:.metadata.name,NOEUD:.spec.nodeName,PROPRIETAIRE:.metadata.ownerReferences[0].name
# Attendu : les deux mêmes Pods, Running, PROPRIETAIRE <none>
sed -e '/^      version: "1"$/d' -e 's/^        version: "1"$/        version: "2"/' relais.yaml > relais-v2.yaml
diff relais.yaml relais-v2.yaml
kubectl apply -f relais-v2.yaml
kubectl rollout status ds/relais -n daemonset-lab --timeout=120s
kubectl get pods -n daemonset-lab -l app=relais -o custom-columns=NOM:.metadata.name,PROPRIETAIRE:.metadata.ownerReferences[0].name,VERSION:.metadata.labels.version,GENERATION:.metadata.labels.pod-template-generation
# Attendu : les deux mêmes Pods, PROPRIETAIRE relais, VERSION 1, GENERATION 1
kubectl get ds relais -n daemonset-lab -o jsonpath='{.metadata.generation}{"\n"}'
# Attendu : 1
```

Le nouveau DaemonSet a adopté les deux Pods orphelins, et `rollout status` dit que tout est à jour, alors que les Pods portent encore `version: 1`. Le contrôleur tient un Pod pour à jour si son `controller-revision-hash` correspond au template, ou si son label `pod-template-generation` est égal à la génération du DaemonSet : une règle de compatibilité avec les anciennes versions. Le DaemonSet recréé est en génération 1, comme l'était l'ancien quand il a créé ces Pods : ils passent pour à jour, le template v2 n'est jamais appliqué. `rollout restart` change le template, la génération passe à 2, les Pods sont remplacés un nœud à la fois :

```bash
kubectl rollout restart ds/relais -n daemonset-lab
kubectl rollout status ds/relais -n daemonset-lab --timeout=120s
kubectl get pods -n daemonset-lab -l app=relais -L version
# Attendu : deux nouveaux Pods relais, VERSION 2, un par worker
clients
# Attendu : chaque client reçoit toujours le relais de son nœud
```

Des relais ont répondu pendant toute l'opération. Si le nouveau sélecteur n'avait pas couvert les anciens Pods, ils seraient restés orphelins, sans propriétaire, à supprimer à la main. Le Service, lui, n'a jamais changé : son sélecteur `app: relais` couvre les deux versions. Après un changement de sélecteur par `--cascade=orphan`, on vérifie toujours les labels des Pods, pas seulement `rollout status`.

## Partie 9. La page de diagnostic en static Pod

L'équipe réseau veut une page de diagnostic servie depuis `k8s-worker-01`, qui réponde même si les trois API servers tombent, pendant une maintenance des masters par exemple. Un Deployment ou un DaemonSet ne convient pas : sans API, sans scheduler et sans controller-manager, personne ne le recrée. Le kubelet, lui, sait démarrer un Pod à partir d'un fichier du nœud, sans rien demander à personne : c'est ainsi que tournent l'API server, etcd, le scheduler et le controller-manager du cluster.

En production, un static Pod reste réservé au control plane et à ce qui doit démarrer avant lui. La page de diagnostic est le cas d'école, pas une habitude à prendre.

### 9.1 Trouver le répertoire

Ne supposez jamais `/etc/kubernetes/manifests` : le chemin est un choix de kubeadm, une tâche d'examen peut l'avoir changé. On part du processus kubelet du nœud, on lit son fichier de configuration, puis `staticPodPath` :

```bash
ssh k8s-worker-01 "ps -ef | grep '[k]ubelet '" | grep -o -- '--config=[^ ]*'
# Attendu : --config=/var/lib/kubelet/config.yaml
ssh k8s-worker-01 "systemctl cat kubelet" | grep -E '^# /|KUBELET_CONFIG_ARGS='
ssh k8s-worker-01 "sudo grep -E 'staticPodPath|fileCheckFrequency' /var/lib/kubelet/config.yaml"
# Attendu :
# fileCheckFrequency: 0s
# staticPodPath: /etc/kubernetes/manifests
```

`0s` veut dire la valeur par défaut, une relecture toutes les 20 secondes. Le kubelet réagit aussi tout de suite aux écritures, par inotify. Les static Pods du cluster, reconnus à leur propriétaire, l'objet Node :

```bash
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,NOM:.metadata.name,PROPRIETAIRE:.metadata.ownerReferences[0].kind,NOEUD:.spec.nodeName | awk 'NR==1 || $3=="Node"'
kubectl get pods -A -o custom-columns=PROPRIETAIRE:.metadata.ownerReferences[0].kind --no-headers | grep -c '^Node$'
# Attendu : 12, les quatre composants du control plane sur chacun des trois masters
```

### 9.2 Déposer le manifeste

Le namespace du reflet doit exister avant le dépôt. Le manifeste se génère avec `kubectl run`, comme à l'examen, puis on y ajoute le namespace :

```bash
kubectl create namespace staticpod-lab
kubectl label namespace staticpod-lab formation=lab-08
kubectl run diag-reseau --image=busybox:1.36 --labels=app=diag-reseau --dry-run=client -o yaml --command -- \
  sh -c 'trap "exit 0" TERM; mkdir -p /www; echo "diag-reseau v1 sur $(hostname)" > /www/index.html; httpd -f -p 8080 -h /www & wait $!' > diag.yaml
sed -i 's/^  name: diag-reseau$/  name: diag-reseau\n  namespace: staticpod-lab/' diag.yaml
cat diag.yaml
```

Le `sed` travaille sur le master et ne vise que le `name` de `metadata`, indenté de deux espaces. Le dépôt se fait en une fois, avec `tee` : le kubelet ne doit jamais lire un fichier à moitié écrit. Le fichier s'appelle `l08-lab.yaml`, le Pod `diag-reseau` : c'est `metadata.name` qui compte.

```bash
ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" < diag.yaml > /dev/null
kubectl wait --for=create pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=condition=Ready pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
ssh k8s-worker-01 "sudo crictl ps --name diag-reseau"
# Attendu : un conteneur diag-reseau Running, ATTEMPT 0, POD diag-reseau-k8s-worker-01
kubectl get pods -n staticpod-lab -o wide
# Attendu : diag-reseau-k8s-worker-01   1/1   Running   0   ...   k8s-worker-01
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name} {.metadata.annotations.kubernetes\.io/config\.source}{"\n"}'
# Attendu : Node/k8s-worker-01 file
IP=$(kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.status.podIP}')
curl -s http://$IP:8080
# Attendu : diag-reseau v1 sur diag-reseau-k8s-worker-01
```

Le nom dans l'API est `metadata.name`, un tiret, le nom du nœud. Le propriétaire est le Node, la source un fichier. Le Pod a une IP du réseau Calico, joignable comme celle de n'importe quel Pod.

### 9.3 Le mirror Pod n'est qu'un reflet

L'objet de l'API est un reflet que publie le kubelet. Lire fonctionne, `logs`, `exec`, `describe`, parce que l'API server passe par le kubelet du nœud. Supprimer ne sert à rien :

```bash
kubectl describe pod diag-reseau-k8s-worker-01 -n staticpod-lab | grep -E '^Controlled By:'
# Attendu : Controlled By:  Node/k8s-worker-01
CID=$(ssh k8s-worker-01 "sudo crictl ps --name diag-reseau -q")
UID_AVANT=$(kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.metadata.uid}')
kubectl delete pod diag-reseau-k8s-worker-01 -n staticpod-lab --wait=false
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=180s
kubectl wait --for=condition=Ready pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
echo "conteneur avant $CID, après $(ssh k8s-worker-01 "sudo crictl ps --name diag-reseau -q")"
echo "UID avant $UID_AVANT, après $(kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.metadata.uid}')"
# Attendu : le même conteneur, un autre UID
ssh k8s-worker-01 "sudo journalctl -u kubelet --since '-5min' --no-pager" | grep -i 'mirror pod' | grep diag-reseau | cut -d']' -f2-
# Attendu :
# : I1224 <heure> ... kubelet.go:3579] "Creating a mirror pod for static pod" pod="staticpod-lab/diag-reseau-k8s-worker-01"
# : I1224 <heure> ... kubelet.go:3568] "Deleted mirror pod as it didn't match the static Pod" pod="staticpod-lab/diag-reseau-k8s-worker-01"
# : I1224 <heure> ... kubelet.go:3579] "Creating a mirror pod for static pod" pod="staticpod-lab/diag-reseau-k8s-worker-01"
```

Le conteneur n'a jamais été arrêté. `--wait=false` évite que `kubectl delete` bloque pendant toute l'attente. Un label ajouté au reflet ne serait pas écrit dans le fichier, il disparaîtrait à la prochaine recréation : on lit par l'API, on agit par le fichier.

### 9.4 Modifier sans perdre la main

La page passe en v2, sur `busybox:1.37`. La procédure : la sauvegarde et la copie de travail restent sur le master, hors du répertoire surveillé ; on édite la copie, l'API la valide sans rien créer, on compare, on dépose en une fois, on observe. La restauration est prête avant le changement.

```bash
cp diag.yaml diag.sauvegarde.yaml
sed -e 's/busybox:1.36/busybox:1.37/' -e 's/diag-reseau v1/diag-reseau v2/' diag.yaml > diag.edit.yaml
kubectl create --dry-run=server -f diag.edit.yaml
# Attendu : pod/diag-reseau created (server dry run)
diff diag.sauvegarde.yaml diag.edit.yaml
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.metadata.annotations.kubernetes\.io/config\.hash} {.status.podIP}{"\n"}'
ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" < diag.edit.yaml > /dev/null
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=condition=Ready pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.metadata.annotations.kubernetes\.io/config\.hash} {.status.podIP} {.spec.containers[0].image}{"\n"}'
# Attendu : un autre hash, souvent une autre IP, busybox:1.37
IP=$(kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.status.podIP}')
curl -s http://$IP:8080
# Attendu : diag-reseau v2 sur diag-reseau-k8s-worker-01
```

Un nouveau contenu donne un nouveau hash : le kubelet arrête l'ancien Pod et démarre le nouveau. Pas de rolling update, une coupure courte, `RESTARTS` à 0, `ATTEMPT 0` dans `crictl` : c'est un autre Pod, pas un redémarrage. La même chose arrive à `kube-apiserver` quand on ajoute une option à son manifeste, d'où la règle d'un master à la fois.

### 9.5 Trois pannes de manifeste

Panne 1. Un collègue a corrigé le manifeste directement sur le nœud. La page ne répond plus :

```bash
sed 's/^    image: busybox/    imagee: busybox/' diag.edit.yaml | ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" > /dev/null
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl get pods -n staticpod-lab
# Attendu : No resources found in staticpod-lab namespace.
kubectl get events -n staticpod-lab --sort-by=.lastTimestamp | tail -3
```

Le Pod a disparu, et les événements ne disent pas pourquoi. Le manifeste n'a jamais atteint l'API : seul le kubelet sait.

```bash
ssh k8s-worker-01 "sudo journalctl -u kubelet --since '-2min' --no-pager" | grep 'Could not process manifest file' | tail -1 | cut -d']' -f2-
# Attendu : "Could not process manifest file" err="invalid pod: [spec.containers[0].image: Required value]" path="/etc/kubernetes/manifests/l08-lab.yaml"
ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" < diag.edit.yaml > /dev/null
kubectl wait --for=create pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=condition=Ready pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
```

`imagee` est un champ inconnu, ignoré au décodage : l'image manque, la validation du kubelet rejette le fichier et arrête le Pod qu'il en avait tiré.

Panne 2. Le même collègue a déplacé la page dans un namespace qui n'existe pas :

```bash
sed 's/^  namespace: staticpod-lab$/  namespace: staticpod-absent/' diag.edit.yaml | ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" > /dev/null
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
sleep 15
kubectl get pods -A | grep -c diag-reseau
# Attendu : 0
ssh k8s-worker-01 "sudo crictl ps --name diag-reseau"
# Attendu : l'en-tête seul, aucun conteneur
ssh k8s-worker-01 "sudo journalctl -u kubelet --since '-1min' --no-pager" | grep staticpod-absent | grep -oE 'Failed creating a mirror pod|CreatePodSandbox for pod failed' | sort | uniq -c
# Attendu : deux lignes, <n> CreatePodSandbox for pod failed et <n> Failed creating a mirror pod
ssh k8s-worker-01 "sudo journalctl -u kubelet --since '-1min' --no-pager" | grep -o 'plugin type=[^:]*: namespaces [^ ]* not found' | head -1
# Attendu : plugin type=\"calico\" failed (add): namespaces \"staticpod-absent\" not found
```

Rien dans l'API, rien dans `crictl`. Le journal donne deux refus. L'API refuse le reflet dans un namespace absent ; puis le plugin CNI de Calico, qui demande le namespace à l'API pour câbler le réseau du Pod, refuse le sandbox : le conteneur ne démarre pas. Un static Pod en `hostNetwork`, comme ceux du control plane, n'a pas besoin du CNI : il tournerait, sans reflet. Avant de conclure qu'un static Pod n'existe pas, on regarde donc `crictl` et le journal du kubelet sur le nœud. Deux corrections possibles : créer le namespace, et le kubelet réussit à sa tentative suivante, ou corriger le fichier. Le namespace voulu est `staticpod-lab` :

```bash
ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" < diag.edit.yaml > /dev/null
kubectl wait --for=create pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=condition=Ready pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
ssh k8s-worker-01 "sudo crictl pods --name diag-reseau --state ready"
# Attendu : l'en-tête, puis un seul Pod diag-reseau-k8s-worker-01 Ready, NAMESPACE staticpod-lab
```

Panne 3. Le collègue a aussi « simplifié » la commande. Le manifeste est valide, le Pod existe, mais il ne reste pas en place :

```bash
sed 's/httpd -f/httpdd -f/' diag.edit.yaml | ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" > /dev/null
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=create pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=jsonpath='{.status.containerStatuses[0].restartCount}'=2 pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=90s
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab
# Attendu : RESTARTS 2 ou plus, STATUS Running, Error ou CrashLoopBackOff selon l'instant
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'
# Attendu : 127
kubectl logs diag-reseau-k8s-worker-01 -n staticpod-lab --previous
# Attendu : sh: httpdd: not found
ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" < diag.edit.yaml > /dev/null
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl wait --for=condition=Ready pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab
# Attendu : 1/1 Running, RESTARTS 0
```

Le code 127 veut dire commande introuvable. La règle des trois pannes : un manifeste invalide laisse sa trace dans le journal du kubelet, et seulement là ; un manifeste valide qui échoue se lit dans `kubectl`, comme pour tout Pod. Quand l'API ne répond plus du tout, `crictl ps -a`, `crictl logs` et `/var/log/pods` sur le nœud donnent la même information.

### 9.6 Supprimer un static Pod dont on ne connaît que le nom

Tâche classique : « le Pod `diag-reseau-k8s-worker-01` revient après chaque suppression, faites-le disparaître ». Le nœud est dans `spec.nodeName`, le fichier se cherche par son contenu, son nom ne dit rien :

```bash
kubectl get pod diag-reseau-k8s-worker-01 -n staticpod-lab -o jsonpath='{.spec.nodeName} {.metadata.ownerReferences[0].kind}{"\n"}'
# Attendu : k8s-worker-01 Node
ssh k8s-worker-01 "sudo grep -rl '^  name: diag-reseau$' /etc/kubernetes/manifests"
# Attendu : /etc/kubernetes/manifests/l08-lab.yaml
ssh k8s-worker-01 "sudo rm /etc/kubernetes/manifests/l08-lab.yaml"
kubectl wait --for=delete pod/diag-reseau-k8s-worker-01 -n staticpod-lab --timeout=60s
ssh k8s-worker-01 "sudo crictl ps --name diag-reseau -q | wc -l"
# Attendu : 0
ssh k8s-worker-01 "sudo ls -A /etc/kubernetes/manifests" | diff manifests-avant.txt - && echo "répertoire identique"
# Attendu : répertoire identique
```

La copie de travail reste sur le master : remettre la page, c'est un `tee`. En dehors de ce lab, on déplace plutôt le fichier vers un répertoire de sauvegarde du nœud, jamais à l'intérieur du répertoire surveillé : un `l08-lab.yaml.bak` laissé là serait lu comme un second manifeste, quelle que soit son extension.

## Partie 10. Lire le control plane

Le control plane de ce cluster, ce sont quatre static Pods sur chaque master. À l'examen, on vous demande de lire ces manifestes pour répondre ou pour réparer. Ici, on ne fait que lire : sur un cluster partagé, on ne touche jamais aux manifestes des masters. Les réponses sont sous chaque question.

Quels sont les quatre manifestes, et qu'ont-ils en commun ?

```bash
sudo ls /etc/kubernetes/manifests/
sudo grep -E 'hostNetwork|priorityClassName' /etc/kubernetes/manifests/*.yaml
# Attendu : hostNetwork: true et priorityClassName: system-node-critical dans les quatre fichiers
```

Quelle plage d'adresses reçoivent les Services, et où l'API server trouve-t-il etcd ?

```bash
sudo grep -E -- '--service-cluster-ip-range|--etcd-servers' /etc/kubernetes/manifests/kube-apiserver.yaml
# Attendu :
#     - --etcd-servers=https://127.0.0.1:2379
#     - --service-cluster-ip-range=10.96.0.0/12
```

Sur quelles adresses etcd écoute-t-il ses clients, et où sont ses données ?

```bash
sudo grep -E -- '--listen-client-urls|--data-dir' /etc/kubernetes/manifests/etcd.yaml
# Attendu :
#     - --data-dir=/var/lib/etcd
#     - --listen-client-urls=https://127.0.0.1:2379,https://10.10.10.11:2379
```

Comment l'API server lit-il ses certificats, puisqu'un static Pod ne peut pas monter de Secret ?

```bash
kubectl get pod kube-apiserver-k8s-master-01 -n kube-system -o jsonpath='{range .spec.volumes[*]}{.name} {.hostPath.path}{"\n"}{end}' | grep -E 'k8s-certs|ca-certs'
# Attendu :
# ca-certs /etc/ssl/certs
# k8s-certs /etc/kubernetes/pki
```

Quel master travaille vraiment pour le scheduler et le controller-manager ?

```bash
kubectl get lease -n kube-system kube-scheduler kube-controller-manager -o custom-columns=NOM:.metadata.name,DETENTEUR:.spec.holderIdentity
```

Les trois API servers servent en même temps, un seul scheduler et un seul controller-manager travaillent : celui qui tient la Lease. Si le manifeste du scheduler d'un master est cassé, un autre prend la Lease et le cluster continue de placer des Pods. Si `kubectl` répond `connection refused`, on travaille sur le nœud : `sudo crictl ps -a --name kube-apiserver`, `sudo crictl logs <id>`, `sudo journalctl -u kubelet`. On compare avec une sauvegarde prise hors du répertoire, jamais avec le fichier d'un autre master : `--advertise-address` et les URL d'etcd sont propres à chacun.

## Partie 11. Simulation d'examen

Huit minutes, chronomètre lancé. La préparation n'est pas comptée :

```bash
kubectl create namespace exam-08
kubectl label namespace exam-08 formation=lab-08
```

Énoncé :

1. Créez dans le namespace `exam-08` le DaemonSet `node-agent`, image `busybox:1.37`, commande `sleep 3600`, présent sur tous les nœuds du cluster.
2. Créez le static Pod `sp-cka`, image `busybox:1.37`, commande `sleep 3600`, dans le namespace `exam-08`, sur le nœud `k8s-worker-01`. Le fichier s'appelle `l08-lab.yaml`.

Solution de la tâche 1, à partir d'un Deployment généré :

```bash
kubectl create deployment node-agent -n exam-08 --image=busybox:1.37 --dry-run=client -o yaml -- sleep 3600 \
  | sed -e 's/^kind: Deployment$/kind: DaemonSet/' -e '/^  replicas:/d' -e '/^  strategy: {}$/d' -e '/^status: {}$/d' \
        -e '/^    spec:$/a\      tolerations:\n      - key: node-role.kubernetes.io/control-plane\n        operator: Exists\n        effect: NoSchedule' > node-agent.yaml
kubectl apply -f node-agent.yaml
kubectl rollout status ds/node-agent -n exam-08 --timeout=120s
kubectl get ds node-agent -n exam-08
# Attendu : DESIRED 5, CURRENT 5, READY 5
```

« Tous les nœuds » veut dire masters compris : sans la tolérance, `DESIRED 2`.

Solution de la tâche 2. Le répertoire se lit d'abord, sur le bon nœud :

```bash
ssh k8s-worker-01 "sudo grep staticPodPath /var/lib/kubelet/config.yaml"
# Attendu : staticPodPath: /etc/kubernetes/manifests
kubectl run sp-cka --image=busybox:1.37 --restart=Always --dry-run=client -o yaml --command -- sleep 3600 \
  | sed 's/^  name: sp-cka$/  name: sp-cka\n  namespace: exam-08/' > sp-cka.yaml
ssh k8s-worker-01 "sudo tee /etc/kubernetes/manifests/l08-lab.yaml" < sp-cka.yaml > /dev/null
kubectl wait --for=create pod/sp-cka-k8s-worker-01 -n exam-08 --timeout=60s
kubectl wait --for=condition=Ready pod/sp-cka-k8s-worker-01 -n exam-08 --timeout=60s
kubectl get pod sp-cka-k8s-worker-01 -n exam-08 -o wide
# Attendu : 1/1 Running, NODE k8s-worker-01
```

Sans `--command`, `sleep 3600` deviendrait `args` et non `command` : avec `busybox`, les deux marchent, mais l'énoncé dit « commande ». Le contrôle, un banc qui vérifie chaque point de l'énoncé :

```bash
verifier() {
  local ok=0 total=0
  controle() {
    total=$((total+1))
    if [ "$2" = "$3" ]; then ok=$((ok+1)); echo "PASS  $1"; else echo "ECHEC $1 : attendu $3, obtenu $2"; fi
  }
  controle "node-agent sur 5 nœuds" "$(kubectl get ds node-agent -n exam-08 -o jsonpath='{.status.desiredNumberScheduled}/{.status.numberReady}')" "5/5"
  controle "node-agent image"       "$(kubectl get ds node-agent -n exam-08 -o jsonpath='{.spec.template.spec.containers[0].image}')" "busybox:1.37"
  controle "node-agent commande"    "$(kubectl get ds node-agent -n exam-08 -o jsonpath='{.spec.template.spec.containers[0].command}')" '["sleep","3600"]'
  controle "sp-cka static Pod"      "$(kubectl get pod sp-cka-k8s-worker-01 -n exam-08 -o jsonpath='{.metadata.ownerReferences[0].kind}/{.spec.nodeName}')" "Node/k8s-worker-01"
  controle "sp-cka image"           "$(kubectl get pod sp-cka-k8s-worker-01 -n exam-08 -o jsonpath='{.spec.containers[0].image}')" "busybox:1.37"
  controle "sp-cka commande"        "$(kubectl get pod sp-cka-k8s-worker-01 -n exam-08 -o jsonpath='{.spec.containers[0].command}')" '["sleep","3600"]'
  controle "sp-cka prêt"            "$(kubectl get pod sp-cka-k8s-worker-01 -n exam-08 -o jsonpath='{.status.containerStatuses[0].ready}')" "true"
  echo "$ok PASS sur $total"
}
verifier
# Attendu : 7 lignes PASS, puis 7 PASS sur 7
```

À l'examen : le contexte de l'énoncé d'abord, `ssh` vers le nœud demandé, `sudo`, et retour sur le poste de départ avant la question suivante.

## Vérification finale

```bash
verifier
# Attendu : 7 PASS sur 7
kubectl get ds -n daemonset-lab
# Attendu : collecteur 5/5, exporteur 2/2, relais 2/2
kubectl get ds collecteur -n daemonset-lab -o jsonpath='{.spec.template.spec.containers[0].image} {.spec.updateStrategy.type}{"\n"}'
# Attendu : busybox:1.37 RollingUpdate
kubectl get nodes -L daemonset-lab/relais,daemonset-lab/disque
ls ~/lab-08
```

Le répertoire `~/lab-08` est ce qu'on livrerait à l'équipe : les manifestes des agents, la version qui marche du collecteur, et la page de diagnostic avec sa sauvegarde.

## Nettoyage

Le fichier du nœud d'abord, puis les labels et le taint, que la suppression d'un namespace n'emporte pas, puis les namespaces. On compare à l'état de départ.

```bash
cd ~/lab-08
ssh k8s-worker-01 "sudo rm -f /etc/kubernetes/manifests/l08-lab.yaml"
kubectl wait --for=delete pod/sp-cka-k8s-worker-01 -n exam-08 --timeout=90s 2>/dev/null
for k in relais disque; do kubectl label node -l daemonset-lab/$k daemonset-lab/$k-; done
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name} {.spec.taints[*].key}{"\n"}{end}' | grep -w daemonset-lab/maintenance | cut -d' ' -f1 \
  | xargs -r -I{} kubectl taint node {} daemonset-lab/maintenance-
kubectl delete namespace -l formation=lab-08 --timeout=180s
kubectl delete namespace staticpod-absent --ignore-not-found
kubectl get nodes -o custom-columns=NOM:.metadata.name,LABELS:.metadata.labels,TAINTS:.spec.taints --no-headers | diff noeuds-avant.txt - && echo "nœuds identiques"
# Attendu : nœuds identiques
ssh k8s-worker-01 "sudo ls -A /etc/kubernetes/manifests" | diff manifests-avant.txt - && echo "répertoire du nœud identique"
# Attendu : répertoire du nœud identique
ssh k8s-worker-01 "sudo crictl pods --name 'diag-reseau|sp-cka' --state ready -q | wc -l"
# Attendu : 0
kubectl get ns daemonset-lab staticpod-lab staticpod-absent exam-08 2>&1 | grep -c NotFound
# Attendu : 4
cd ~ && rm -rf ~/lab-08
unset -f clients verifier
unset P PP PG PILOTE IP CID UID_AVANT
```

Un static Pod en `hostNetwork` peut tourner sans reflet, et la panne 2 a montré que l'API ne dit pas tout : le contrôle final regarde aussi `crictl` sur le nœud. Les labels et le taint ne sont retirés que des nœuds qui les portent, même si vous vous êtes arrêté en route.
