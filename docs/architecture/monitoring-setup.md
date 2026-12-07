
# Guide de configuration du monitoring — SentinelIOps

## 1. Objectif

Ce document décrit l'installation et la configuration des composants de monitoring
actuellement déployés dans le namespace `sentinelops`.

Les composants principaux sont :

- Prometheus : collecte et stockage des métriques.
- Node Exporter : exposition des métriques du système Linux.
- Services Kubernetes : communication réseau entre les composants.

## 2. Architecture du monitoring

```text
Namespace: sentinelops
│
├── Prometheus
│   ├── ConfigMap: prometheus-config
│   ├── Deployment: prometheus
│   ├── ReplicaSet
│   ├── Pod Prometheus
│   ├── Container: prom/prometheus:v3.2.1
│   └── Service: prometheus-service
│
└── Node Exporter
    ├── DaemonSet: node-exporter
    ├── Pod Node Exporter
    ├── Container: prom/node-exporter:v1.13.1
    └── Service: node-exporter-service
```

## 3. Prometheus

Prometheus est utilisé pour collecter et stocker les séries temporelles.

### 3.1 Configuration

Le fichier principal est :

`monitoring/prometheus/prometheus.yml`

Configuration actuelle :

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "node-exporter-service.sentinelops.svc.cluster.local:9100"
```

Explications :

- `scrape_interval: 15s` : collecte toutes les 15 secondes.
- `evaluation_interval: 15s` : évaluation des règles toutes les 15 secondes.
- `prometheus` : cible d'auto-surveillance.
- `node-exporter` : cible d'exportation des métriques Linux.

### 3.2 ConfigMap

Le ConfigMap `prometheus-config` stocke le fichier `prometheus.yml`.

Il est monté dans le conteneur Prometheus sous :

`/etc/prometheus/prometheus.yml`

Fichier Kubernetes :

`monitoring/prometheus/kubernetes/configmap.yaml`

### 3.3 Deployment

Le Deployment `prometheus` utilise l'image :

`prom/prometheus:v3.2.1`

Configuration actuelle :

- Une réplique.
- Port 9090.
- Demande CPU : 100m.
- Limite CPU : 300m.
- Demande mémoire : 256Mi.
- Limite mémoire : 512Mi.
- Rétention TSDB : deux jours.
- Stockage temporaire avec emptyDir.

Le volume `emptyDir` ne garantit pas la conservation des données après la recréation du Pod.

### 3.4 Service

Le Service `prometheus-service` est de type ClusterIP.

Il expose Prometheus sur le port 9090 dans le cluster.

Fichier :

`monitoring/prometheus/kubernetes/service.yaml`

## 4. Node Exporter

Node Exporter expose les métriques du système Linux au format Prometheus.

### 4.1 Déploiement

Il est installé sous forme de DaemonSet.

Fichier :

`monitoring/node-exporter/kubernetes/daemonset.yaml`

Image utilisée :

`prom/node-exporter:v1.13.1`

Le DaemonSet crée un Pod sur chaque nœud éligible.

Notre cluster étant mono-nœud, un seul Pod Node Exporter est présent.

### 4.2 Accès au système hôte

La configuration utilise :

```yaml
hostNetwork: true
hostPID: true
```

Les chemins suivants sont montés en lecture seule :

- `/proc`
- `/sys`
- `/`

Node Exporter peut ainsi exposer des informations sur le système Linux sous WSL2.

### 4.3 Métriques exposées

| Métrique | Description |
|---|---|
| `node_cpu_seconds_total` | Temps CPU cumulé par mode |
| `node_memory_MemAvailable_bytes` | Mémoire disponible |
| `node_filesystem_avail_bytes` | Espace disque disponible |
| `node_network_receive_bytes_total` | Données réseau reçues |

Endpoint :

`http://localhost:19100/metrics`

Le port 19100 est un port local temporaire utilisé pour éviter le conflit avec le port 9100 de Node Exporter sur le réseau hôte.

## 5. Service Node Exporter

Le Service `node-exporter-service` est de type ClusterIP.

Il expose le port 9100 et sélectionne le Pod avec le label :

`app: node-exporter`

Fichier :

`monitoring/node-exporter/kubernetes/service.yaml`

La cible utilisée par Prometheus est :

`node-exporter-service.sentinelops.svc.cluster.local:9100`

## 6. Connexion Prometheus et Node Exporter

La connexion a été configurée avec un job dédié dans `prometheus.yml`.

Après mise à jour de la configuration, le ConfigMap a été synchronisé et Prometheus redémarré.

Commande de génération du ConfigMap :

```bash
kubectl create configmap prometheus-config \
  --from-file=prometheus.yml=monitoring/prometheus/prometheus.yml \
  -n sentinelops --dry-run=client -o yaml \
  > monitoring/prometheus/kubernetes/configmap.yaml
```

Application du ConfigMap :

```bash
kubectl apply -f monitoring/prometheus/kubernetes/configmap.yaml
```

Redémarrage de Prometheus :

```bash
kubectl rollout restart deployment/prometheus -n sentinelops
kubectl rollout status deployment/prometheus -n sentinelops
```

## 7. Tests de validation réalisés

### 7.1 Vérifier Node Exporter

```bash
kubectl port-forward -n sentinelops service/node-exporter-service 19100:9100
```

Dans un autre terminal :

```bash
curl -s http://localhost:19100/metrics | head -n 20
```

Résultat observé : Node Exporter expose bien des métriques au format Prometheus.

### 7.2 Vérifier la cible dans Prometheus

Ouvrir :

`http://localhost:9090`

Exécuter la requête :

```promql
up{job="node-exporter"}
```

Résultat observé :

`1`

Cela confirme que Prometheus arrive à collecter la cible Node Exporter.

### 7.3 Vérifier la mémoire disponible

```promql
node_memory_MemAvailable_bytes
```

Valeur observée pendant le test :

`6549303296` octets.

### 7.4 Calculer le pourcentage de RAM utilisée

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

Résultat observé pendant le test : environ 19,46 %.

### 7.5 Calculer l'utilisation CPU

La requête suivante permet de calculer le pourcentage moyen d'utilisation CPU :

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{job="node-exporter", mode="idle"}[5m])
))
```

Le résultat de cette requête reste à vérifier dans l'environnement.

## 8. Accès aux interfaces

Prometheus :

```bash
kubectl port-forward -n sentinelops service/prometheus-service 9090:9090
```

Node Exporter :

```bash
kubectl port-forward -n sentinelops service/node-exporter-service 19100:9100
```

Chaque port-forward doit être lancé dans un terminal séparé et reste actif tant que le processus fonctionne.

## 9. État actuel

| Élément | État |
|---|---|
| Prometheus | Déployé |
| ConfigMap Prometheus | Synchronisé |
| Node Exporter | Déployé |
| Service Node Exporter | Créé |
| Scraping Prometheus → Node Exporter | Validé |
| Métriques CPU | Exposées |
| Métriques RAM | Exposées et interrogées |
| Métriques disque | Exposées |
| Métriques réseau | Exposées |
| Grafana | Pas encore installé |
| Alertmanager | Pas encore installé |
| kube-state-metrics | Pas encore installé |
| OpenTelemetry Collector | Pas encore installé |

## 10. Prochaines étapes

- Installer Grafana.
- Intégrer kube-state-metrics.
- Configurer les métriques kubelet/cAdvisor.
- Installer Alertmanager.
- Évaluer l'intégration de Loki.
- Intégrer OpenTelemetry Demo et OpenTelemetry Collector.
- Préparer les données pour le moteur de détection d'anomalies Z-score et EWMA.

---

Document de monitoring SentinelIOps — état au 7 décembre 2026.
