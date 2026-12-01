# SentinelIOps — Checkpoint Session 01

## Objectif de la session
Initialisation du repository et préparation de l'environnement local pour Kubernetes K3s.

## Réalisations
- Repository GitHub : sentinelops-ai
- Branches main et develop créées.
- Architecture initiale du projet créée.
- Git configuré et premier commit effectué.
- WSL2 installé et fonctionnel.
- Ubuntu 22.04.5 LTS installé.
- Virtualisation Windows activée.

## Configuration matérielle
- Windows
- Intel Core i5 8e génération
- RAM : 12 Go
- Virtualisation : activée
- WSL2 : version 2

## État actuel
Ubuntu fonctionne correctement sous WSL2.

K3s n'est pas encore installé.

## Prochaine session
1. Vérifier systemd.
2. Vérifier mémoire et cgroups.
3. Vérifier WSL.
4. Préparer les ressources WSL2.
5. Installer K3s.
6. Vérifier le cluster avec kubectl.

## Règle
Ne pas commencer le déploiement de Prometheus et Grafana avant d'avoir validé le fonctionnement du cluster K3s.