
# Architecture technique de SentinelIOps

## 1. Vue générale

SentinelIOps est développé dans un environnement local Kubernetes basé sur K3s.

L'architecture actuelle constitue la première base d'infrastructure et de monitoring du projet.

Elle comprend trois groupes fonctionnels :
- Application de démonstration : Nginx.
- Monitoring : Prometheus.
- Exportation des métriques système : Node Exporter.

Les autres composants représentent l'architecture cible AIOps et seront intégrés progressivement.

## 2. Architecture de l'environnement

L'environnement actuel est organisé comme suit :

```text
PC Windows 11
└── WSL2
    └── Ubuntu 26.04 LTS
        └── K3s / Kubernetes
            └── Cluster mono-nœud
                └── Node: hani5
                    ├── Role: control-plane
                    ├── Status: Ready
                    ├── Container Runtime: containerd
                    └── Namespace: sentinelops
```

### Informations techniques

| Élément | Configuration |
|---|---|
| Système hôte | Windows 11 |
| Environnement Linux | WSL2 |
| Distribution | Ubuntu 26.04 LTS |
| Kubernetes | K3s |
| Version observée | v1.37.3+k3s1 |
| Nœud | hani5 |
| Type de cluster | Mono-nœud |
| Runtime | containerd |
| Namespace applicatif | sentinelops |

## 3. Organisation du namespace sentinelops

Le namespace `sentinelops` regroupe les ressources Kubernetes des trois groupes fonctionnels.

```text
K3s Cluster
└── Node: hani5
    └── Namespace: sentinelops

        ├── A. Application de démonstration
        │   ├── Deployment: demo-app
        │   ├── ReplicaSet
        │   ├── Pod: demo-app-...
        │   │   └── Container: Nginx
        │   └── Service: demo-app-service
        │
        ├── B. Monitoring Prometheus
        │   ├── ConfigMap: prometheus-config
        │   ├── Deployment: prometheus
        │   ├── ReplicaSet
        │   ├── Pod: prometheus-...
        │   │   └── Container: Prometheus
        │   └── Service: prometheus-service
        │
        └── C. Exportation des métriques système
            ├── DaemonSet: node-exporter
            ├── Pod: node-exporter-...
            │   └── Container: Node Exporter
            └── Service: node-exporter-service
```

A, B et C sont des regroupements fonctionnels utilisés pour présenter l'architecture. Ils ne correspondent pas à trois namespaces distincts.

## 4. A — Application de démonstration Nginx

Nginx est notre première application de démonstration déployée dans Kubernetes.

### Ressources utilisées

| Ressource | Nom | Fonction |
|---|---|---|
| Deployment | demo-app | Déclare et gère le déploiement |
| ReplicaSet | Généré automatiquement | Maintient le nombre de Pods |
| Pod | demo-app-... | Héberge le conteneur |
| Container | nginx | Exécute le serveur Web |
| Service | demo-app-service | Expose l'application dans le cluster |

### Hiérarchie de gestion

```text
Deployment demo-app
    |
    v
ReplicaSet
    |
    v
Pod demo-app-...
    |
    v
Container Nginx
```

Le Deployment gère le ReplicaSet. Le ReplicaSet maintient le nombre de Pods souhaité. Le Pod contient réellement le conteneur Nginx.

Le Service est une ressource indépendante qui sélectionne le Pod grâce à ses labels.

### Configuration réseau

- Type de Service : ClusterIP
- Port : 80
- Accès local testé : http://localhost:8080

La page d'accueil Nginx a été testée avec un port-forward :

```bash
kubectl port-forward -n sentinelops service/demo-app-service 8080:80
```

Résultat observé : page « Welcome to nginx! ».

## 5. B — Monitoring Prometheus

Prometheus collecte les métriques exposées par les différentes cibles configurées.

### Ressources utilisées

| Ressource | Nom | Fonction |
|---|---|---|
| ConfigMap | prometheus-config | Stocke prometheus.yml |
| Deployment | prometheus | Gère le déploiement |
| ReplicaSet | Généré automatiquement | Maintient le Pod |
| Pod | prometheus-... | Héberge le conteneur |
| Container | prom/prometheus:v3.2.1 | Exécute Prometheus |
| Service | prometheus-service | Expose Prometheus |

### Hiérarchie de gestion

```text
Deployment prometheus
    |
    v
ReplicaSet
    |
    v
Pod Prometheus
    |
    v
Container Prometheus
```

Le ConfigMap et le Service sont des ressources indépendantes du Deployment.

Le ConfigMap contient le fichier de configuration `prometheus.yml`. Ce fichier est monté dans le Pod sous :

```text
/etc/prometheus/prometheus.yml
```

### Configuration actuelle

Fichier source :

`monitoring/prometheus/prometheus.yml`

Deux jobs sont configurés :

1. `prometheus` : auto-surveillance de Prometheus.
2. `node-exporter` : collecte des métriques de Node Exporter.

Intervalle global de collecte : 15 secondes.

Cible Node Exporter :

```text
node-exporter-service.sentinelops.svc.cluster.local:9100
```

### Stockage

Le Deployment utilise :
- Un volume emptyDir pour les données TSDB.
- Une rétention configurée à deux jours.
- Des ressources CPU et mémoire définies dans le manifeste.

Le volume emptyDir est temporaire : les données peuvent être perdues lors de la recréation du Pod.

### Accès local

Service : `prometheus-service`

Port : 9090

Commande :

```bash
kubectl port-forward -n sentinelops service/prometheus-service 9090:9090
```

Interface locale :

http://localhost:9090

## 6. C — Node Exporter

Node Exporter expose les métriques du système Linux sous un format compatible avec Prometheus.

### Ressources utilisées

| Ressource | Nom | Fonction |
|---|---|---|
| DaemonSet | node-exporter | Gère un Pod par nœud éligible |
| Pod | node-exporter-... | Héberge le conteneur |
| Container | prom/node-exporter:v1.13.1 | Expose les métriques |
| Service | node-exporter-service | Rend les métriques accessibles dans le cluster |

### Hiérarchie

```text
DaemonSet node-exporter
    |
    v
Pod node-exporter-...
    |
    v
Container Node Exporter
```

Contrairement à Nginx et Prometheus, le DaemonSet gère directement les Pods, sans passer par un ReplicaSet.

Notre cluster possède un seul nœud éligible : `hani5`. Un seul Pod Node Exporter est donc actuellement présent.

### Accès au système Linux

La configuration utilise notamment :

```yaml
hostNetwork: true
hostPID: true
```

Les chemins suivants du système hôte sont montés en lecture seule dans le conteneur :

- /proc
- /sys
- /

Node Exporter expose notamment les métriques CPU, mémoire, disque et réseau.

Dans notre environnement, ces données concernent le système Linux sous WSL2 et ne représentent pas directement l'ensemble des ressources Windows.

### Accès réseau

- Port d'écoute : 9100
- Service : node-exporter-service
- Type : ClusterIP

Commande de test local :

```bash
kubectl port-forward -n sentinelops service/node-exporter-service 19100:9100
```

Endpoint :

http://localhost:19100/metrics

Le port local 19100 est utilisé pour éviter un conflit avec le port 9100 déjà utilisé sur le réseau hôte.

## 7. Communication entre les composants

La chaîne de collecte actuellement validée est :

```text
Système Linux sous WSL2
        |
        v
Node Exporter
        |
        v
Service node-exporter-service
        |
        v
Prometheus
        |
        v
Stockage des séries temporelles
        |
        v
Requêtes PromQL
```

Prometheus collecte également ses propres métriques via `localhost:9090`.

Les trois ressources applicatives sont indépendantes : Nginx n'est pas un enfant de Prometheus et Node Exporter n'est pas un enfant de Prometheus.

Les Services permettent les communications réseau avec les Pods sélectionnés.

## 8. Vérifications réalisées

Les vérifications suivantes ont été effectuées :

### Kubernetes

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

### Node Exporter

L'endpoint `/metrics` a été testé.

Métriques observées :
- `node_cpu_seconds_total`
- `node_memory_MemAvailable_bytes`
- `node_filesystem_avail_bytes`
- `node_network_receive_bytes_total`

### Prometheus

La cible Node Exporter a été vérifiée avec :

```promql
up{job="node-exporter"}
```

Résultat observé : `1`.

La métrique RAM disponible a été interrogée avec :

```promql
node_memory_MemAvailable_bytes
```

La RAM utilisée a été calculée avec :

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

Résultat observé pendant le test : environ 19,46 %.

Le calcul CPU sur cinq minutes a également été préparé, mais son résultat reste à valider.

## 9. Architecture cible

Les composants ci-dessous sont prévus pour les prochaines phases. Ils ne sont pas encore déployés dans l'environnement actuel.

### Observabilité

- OpenTelemetry Demo
- OpenTelemetry Collector
- Grafana
- kube-state-metrics
- Métriques kubelet/cAdvisor
- Alertmanager
- Loki, selon les ressources disponibles

### Intelligence AIOps

- ML Detection Service
- Z-score et EWMA
- Isolation Forest optionnel
- Health Engine
- Incident Manager FastAPI
- PostgreSQL
- LangGraph
- Ollama et Qwen 2.5 3B
- MCP Server

### Agents et remédiation

Quatre rôles fonctionnels sont prévus :

1. Détecteur d'anomalies.
2. Diagnosticien.
3. Générateur de Runbook.
4. Exécuteur contrôlé.

La sécurité reposera sur un Policy Engine, Kubernetes RBAC, une validation humaine, un dry-run et un audit des actions.

La première action de remédiation prioritaire est `scale_deployment`.

## 10. État de l'architecture

| Composant | État |
|---|---|
| WSL2 et Ubuntu | Déployés |
| K3s | Opérationnel |
| Namespace sentinelops | Créé |
| Nginx | Déployé et testé |
| Prometheus | Déployé et testé |
| Node Exporter | Déployé et testé |
| Collecte Prometheus / Node Exporter | Validée |
| Grafana | À installer |
| OpenTelemetry Demo | À intégrer |
| ML Engine | À développer |
| Agents AIOps | À développer |
| Remédiation contrôlée | À développer |

---

Document décrivant l'état du projet SentinelIOps au 7 décembre 2026.
