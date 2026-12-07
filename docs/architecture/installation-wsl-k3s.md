
# Guide d'installation — WSL2, Ubuntu et K3s

## 1. Objectif

Ce document décrit la préparation de l'environnement local utilisé pour développer SentinelIOps.

L'environnement permet d'exécuter un cluster Kubernetes mono-nœud avec K3s sous Ubuntu via WSL2.

## 2. Environnement utilisé

| Élément | Version / configuration |
|---|---|
| Système hôte | Windows 11 |
| Environnement Linux | WSL2 |
| Distribution | Ubuntu 26.04 LTS |
| Kubernetes | K3s |
| Version K3s observée | v1.37.3+k3s1 |
| Nœud | hani5 |
| Runtime conteneurs | containerd |

## 3. Démarrer Ubuntu depuis Windows

Ouvrir PowerShell ou Windows Terminal et exécuter :

```powershell
wsl -d Ubuntu
```

Cette commande démarre la distribution Ubuntu installée dans WSL2.

Vérifier que le terminal Ubuntu est disponible.

## 4. Vérifier systemd

Dans Ubuntu, exécuter :

```bash
systemctl is-system-running
```

Dans notre environnement, le résultat observé était :

```text
running
```

Vérifier également le statut du système :

```bash
systemctl status
```

systemd permet notamment de gérer le service K3s avec systemctl.

## 5. Installer K3s

K3s est une distribution légère de Kubernetes.

La commande utilisée pour l'installation était :

```bash
curl -sfL https://get.k3s.io | sudo sh -
```

Cette commande télécharge et exécute le script officiel d'installation de K3s.

Vérifier le service :

```bash
sudo systemctl status k3s --no-pager
```

Le résultat attendu contient :

```text
Active: active (running)
```

K3s utilise containerd comme runtime pour exécuter les conteneurs.

## 6. Configurer kubectl

kubectl est l'outil en ligne de commande permettant de communiquer avec le cluster Kubernetes.

Créer le dossier de configuration :

```bash
mkdir -p ~/.kube
```

Copier la configuration générée par K3s :

```bash
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
```

Attribuer le fichier à l'utilisateur courant :

```bash
sudo chown "$USER":"$USER" ~/.kube/config
```

Restreindre les permissions :

```bash
chmod 600 ~/.kube/config
```

Configurer la variable d'environnement dans le shell :

```bash
echo 'export KUBECONFIG="$HOME/.kube/config"' >> ~/.bashrc
source ~/.bashrc
```

Vérifier la configuration :

```bash
kubectl get nodes
```

Ne jamais publier le fichier `~/.kube/config` : il contient les informations d'accès au cluster.

## 7. Vérifier le cluster Kubernetes

Vérifier le nœud :

```bash
kubectl get nodes
```

Résultat observé dans notre environnement :

```text
NAME    STATUS   ROLES
hani5   Ready    control-plane
```

Vérifier les informations du cluster :

```bash
kubectl cluster-info
```

Le statut `Ready` indique que le nœud est disponible pour héberger les workloads Kubernetes.

## 8. Créer le namespace SentinelIOps

Créer un espace dédié au projet :

```bash
kubectl create namespace sentinelops
```

Vérifier sa présence :

```bash
kubectl get namespaces
```

Le namespace `sentinelops` regroupe les ressources Kubernetes de notre environnement de démonstration et de monitoring.

## 9. Vérifier les ressources du cluster

Vérifier les nœuds :

```bash
kubectl get nodes
```

Vérifier les Pods du projet :

```bash
kubectl get pods -n sentinelops
```

Vérifier les Services :

```bash
kubectl get services -n sentinelops
```

Vérifier les ressources principales :

```bash
kubectl get all -n sentinelops
```

## 10. Démarrage après un arrêt du PC

Après un arrêt de Windows, démarrer de nouveau Ubuntu :

```powershell
wsl -d Ubuntu
```

Dans Ubuntu, vérifier K3s :

```bash
sudo systemctl status k3s --no-pager
```

Vérifier le nœud :

```bash
kubectl get nodes
```

Vérifier les Pods :

```bash
kubectl get pods -n sentinelops
```

Le service K3s était configuré pour démarrer automatiquement avec systemd dans notre environnement.

## 11. Dossier de travail SentinelIOps

Le dossier local du projet utilisé pendant cette première phase est :

```text
/home/hania/sentinelops-lab
```

Pour y accéder :

```bash
cd ~/sentinelops-lab
```

## 12. Précautions de sécurité

- Ne jamais publier `~/.kube/config`.
- Ne jamais partager les certificats ou clés du cluster.
- Ne pas publier de mots de passe, tokens ou clés API.
- Vérifier les fichiers avant tout commit Git.
- Utiliser des permissions Kubernetes limitées pour les futurs composants de remédiation.

---

Document décrivant l'environnement local SentinelIOps au 7 décembre 2026.
