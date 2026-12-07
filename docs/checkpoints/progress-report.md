
# SentinelIOps — Rapport de progression

**Date :** 7 décembre 2026
**Environnement :** Windows 11 / WSL2 / Ubuntu / K3s
**Namespace :** sentinelops

## 1. Objectif du projet

SentinelIOps vise à développer une plateforme AIOps capable de superviser une infrastructure Kubernetes, détecter les anomalies, diagnostiquer les incidents et proposer des actions correctives avec validation humaine.

Le workflow cible est :

Observer → Collecter → Détecter → Diagnostiquer → Planifier → Valider → Agir → Vérifier.

## 2. Travail réalisé

### 2.1 Préparation de l'environnement

- WSL2 utilisé sous Windows 11.
- Ubuntu 26.04 LTS démarré et configuré.
- systemd opérationnel.
- K3s installé et démarré.
- kubectl configuré.
- Cluster Kubernetes mono-nœud disponible.
- Nœud hani5 en état Ready.
- Namespace sentinelops créé.

### 2.2 Application de démonstration

Nginx a été déployé dans Kubernetes.

Ressources créées :
- Deployment demo-app.
- ReplicaSet créé automatiquement.
- Pod Nginx.
- Service demo-app-service de type ClusterIP.

L'accès à la page Nginx a été vérifié avec un port-forward sur localhost:8080.

### 2.3 Déploiement de Prometheus

Prometheus a été déployé avec l'image :

`prom/prometheus:v3.2.1`

Ressources créées :
- ConfigMap prometheus-config.
- Deployment prometheus.
- ReplicaSet.
- Pod Prometheus.
- Service prometheus-service.

La configuration Prometheus est stockée dans :

`monitoring/prometheus/prometheus.yml`

Le ConfigMap est monté dans le Pod sous `/etc/prometheus`.

### 2.4 Déploiement de Node Exporter

Node Exporter a été déployé avec l'image :

`prom/node-exporter:v1.13.1`

Ressources créées :
- DaemonSet node-exporter.
- Pod Node Exporter.
- Service node-exporter-service.

Le Pod utilise le réseau hôte avec `hostNetwork: true` et expose les métriques sur le port 9100.

Un problème de démarrage lié à `mountPropagation: HostToContainer` a été résolu en retirant cette option du manifeste.

### 2.5 Connexion Prometheus et Node Exporter

Le fichier `prometheus.yml` a été modifié pour ajouter le job `node-exporter`.

La cible configurée est :

`node-exporter-service.sentinelops.svc.cluster.local:9100`

Les étapes suivantes ont été réalisées :
- Mise à jour du fichier prometheus.yml.
- Synchronisation du ConfigMap Kubernetes.
- Redémarrage du Deployment Prometheus.
- Vérification du redémarrage réussi.

## 3. Tests réalisés

### 3.1 État Kubernetes

Les vérifications suivantes ont été effectuées :

```bash
kubectl get nodes
kubectl get pods -n sentinelops -o wide
kubectl get services -n sentinelops
kubectl get endpoints -n sentinelops
```

Résultats observés :
- Nœud hani5 : Ready.
- Pod Nginx : 1/1 Running.
- Pod Prometheus : 1/1 Running.
- Pod Node Exporter : 1/1 Running.
- Les trois Services possèdent des Endpoints associés.

### 3.2 Test Node Exporter

L'accès à l'endpoint `/metrics` a été testé avec :

```bash
curl -s http://localhost:19100/metrics | head -n 20
```

Les métriques suivantes ont été observées :

- `node_cpu_seconds_total`
- `node_memory_MemAvailable_bytes`
- `node_filesystem_avail_bytes`
- `node_network_receive_bytes_total`

### 3.3 Validation de la collecte Prometheus

Dans l'interface Prometheus, la requête suivante a été exécutée :

```promql
up{job="node-exporter"}
```

Résultat observé : `1`.

Cela confirme que Prometheus arrive à interroger Node Exporter.

La métrique RAM disponible a également été interrogée :

```promql
node_memory_MemAvailable_bytes
```

Une valeur d'environ 6,55 milliards d'octets a été observée pendant le test.

Le pourcentage de RAM utilisée a été calculé avec :

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

Résultat observé pendant le test : environ 19,46 %.

La requête de calcul CPU sur cinq minutes a été préparée ; son résultat reste à confirmer.

## 4. État actuel

| Élément | État |
|---|---|
| WSL2 et Ubuntu | Opérationnels |
| K3s | Opérationnel |
| Namespace sentinelops | Créé |
| Nginx | Déployé et testé |
| Prometheus | Déployé et testé |
| Node Exporter | Déployé et testé |
| Service Node Exporter | Créé et vérifié |
| Scraping Node Exporter par Prometheus | Validé |
| Métriques système | Exposées et interrogées |
| Grafana | À installer |
| OpenTelemetry Demo | À intégrer |
| Moteur ML | À développer |
| Agents AIOps | À développer |
| Remédiation supervisée | À développer |

## 5. Travail restant

### Observabilité
- Installer Grafana.
- Intégrer OpenTelemetry Demo.
- Déployer OpenTelemetry Collector.
- Configurer kube-state-metrics.
- Vérifier les métriques kubelet/cAdvisor.
- Installer Alertmanager.
- Évaluer Loki selon les ressources disponibles.

### Détection et gestion des incidents
- Développer le ML Detection Service.
- Implémenter les seuils absolus.
- Implémenter Z-score et EWMA.
- Développer le Health Engine.
- Développer Incident Manager avec FastAPI.
- Configurer PostgreSQL.

### Intelligence artificielle
- Installer Ollama avec Qwen 2.5 3B.
- Développer l'orchestration LangGraph.
- Développer le Diagnosticien.
- Développer le Générateur de Runbook.
- Développer l'Exécuteur contrôlé.
- Intégrer MCP Server et les outils Kubernetes/Prometheus.

### Sécurité et remédiation
- Développer le Policy Engine.
- Configurer Kubernetes RBAC et un ServiceAccount à privilèges minimaux.
- Mettre en place le dry-run.
- Ajouter l'approbation humaine.
- Implémenter l'action prioritaire `scale_deployment`.
- Vérifier l'état après remédiation.
- Conserver une trace d'audit.

### Interface
- Développer le Streamlit Dashboard.
- Afficher les incidents, diagnostics, plans, approbations et résultats.

## 6. Prochaine étape immédiate

Compléter la stack de monitoring, notamment Grafana, puis intégrer OpenTelemetry Demo comme application de démonstration pour disposer de métriques, traces et logs synthétiques.

---

Rapport de progression SentinelIOps — 7 décembre 2026.
