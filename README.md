# SentinelIOps
### Intelligent Observability & Supervised AIOps Platform

**Detect. Diagnose. Decide. Remediate. Verify.**

SentinelIOps is an intelligent AIOps platform designed to monitor Kubernetes infrastructure, detect abnormal behaviors, diagnose incidents using Artificial Intelligence, and orchestrate supervised remediation actions.

The platform combines Infrastructure Observability, Machine Learning, Large Language Models (LLMs), and Agentic AI to improve infrastructure reliability, operational efficiency, and incident response.

---

## 1. Project Overview

Modern IT infrastructures generate large volumes of metrics, logs, events, and telemetry data. Detecting incidents, identifying their probable root causes, and performing corrective actions can be complex and time-consuming.

SentinelIOps aims to address these challenges through an intelligent, evidence-driven, and supervised incident management workflow.

The platform follows eight main stages:

1. **Observe:** Monitor Kubernetes infrastructure and application health.
2. **Collect:** Gather metrics, logs, events, and telemetry.
3. **Detect:** Identify anomalies and abnormal behaviors using Machine Learning.
4. **Diagnose:** Analyze incidents using AI agents and technical evidence.
5. **Plan:** Generate structured remediation plans based on runbooks.
6. **Validate:** Check proposed actions against security policies and approval requirements.
7. **Act:** Execute authorized remediation actions.
8. **Verify:** Validate service recovery and incident resolution.

## 2. Main Objectives

- Monitor Kubernetes infrastructure in real time.
- Collect infrastructure and application telemetry.
- Detect abnormal CPU, memory, and application behavior.
- Identify probable incident causes using a local LLM.
- Orchestrate specialized AI agents using LangGraph.
- Generate structured remediation plans from runbooks.
- Apply deterministic security policies before execution.
- Require human approval for sensitive operations.
- Execute controlled Kubernetes remediation actions.
- Verify remediation results and maintain an audit trail.

## 3. System Architecture

SentinelIOps separates anomaly detection, incident management, AI reasoning, security validation, and remediation execution.

```text
                   SENTINELOPS PLATFORM
                            |
                            v
                 KUBERNETES INFRASTRUCTURE
                       K3s / Demo App
                            |
                            v
                   OBSERVABILITY LAYER
              Prometheus / Exporters / Logs
                            |
                            v
                    ML DETECTION SERVICE
              Thresholds / Z-score / EWMA
                            |
                            v
                      HEALTH ENGINE
             Correlation / Persistence / Deduplication
                            |
                            v
                    INCIDENT MANAGER
                   FastAPI / PostgreSQL
                            |
                            v
                    LANGGRAPH WORKFLOW
                            |
           +----------------+----------------+
           |                |                |
           v                v                v
      DIAGNOSTIC         PLANNER          SECURITY
        AGENT            AGENT             AGENT
           |                |                |
           |                v                |
           |          RUNBOOK PLAN           |
           |                |                |
           +----------------+----------------+
                            |
                            v
                  POLICY VALIDATION
                            |
                            v
                    HUMAN APPROVAL
                 (when required by policy)
                            |
                            v
                       MCP SERVER
               Typed Kubernetes / Monitoring
                       Tools
                            |
                            v
                  REMEDIATION EXECUTOR
                            |
                            v
                REMEDIATION & VERIFICATION
                         AGENT
                            |
                            v
                   INCIDENT RESOLUTION
```

### Main architectural components

**Observability Layer**

Collects infrastructure and application telemetry through Prometheus, Node Exporter, and other monitoring integrations.

**ML Detection Service**

Processes monitoring data and detects abnormal behaviors using deterministic thresholds and statistical anomaly detection algorithms. It operates independently of the LangGraph agents.

**Health Engine**

Correlates detection events, evaluates persistence, removes duplicates, and generates structured incidents.

**Incident Manager**

Provides the central incident management API using FastAPI and PostgreSQL.

**LangGraph Workflow**

Coordinates specialized AI agents for diagnosis, planning, security validation, and controlled remediation.

**MCP Server**

Exposes typed tools that allow authorized agents and services to interact with Kubernetes, Prometheus, and log sources.

**Remediation Executor**

Executes approved and validated infrastructure operations through restricted Kubernetes permissions.

## 4. Technology Stack

| Component | Technology | Status |
|---|---|---|
| Container Orchestration | Kubernetes / K3s | Operational |
| Monitoring | Prometheus | Operational |
| Infrastructure Metrics | Node Exporter | Operational |
| Kubernetes Metrics | kube-state-metrics | Planned |
| Visualization | Grafana | Planned |
| Logs | Loki (optional) | Planned |
| Machine Learning | Python / Scikit-learn | Planned |
| Anomaly Detection | Thresholds / Z-score / EWMA | Planned |
| Local LLM Runtime | Ollama | Planned |
| Language Model | Qwen 2.5 3B | Planned |
| AI Orchestration | LangGraph | Planned |
| AI Tool Integration | Model Context Protocol (MCP) | Planned |
| Backend | FastAPI | Planned |
| Dashboard | Streamlit | Planned |
| Database | PostgreSQL | Planned |
| Testing | Pytest | Planned |
| Version Control | Git / GitHub | Operational |

*Status reflects the project implementation, not just the intended technology choices.*

## 5. AI Agents and Detection Roles

SentinelIOps distinguishes its Machine Learning detection service from its LangGraph-based AI agents.

### 5.1 ML Anomaly Detection Service

This component processes infrastructure metrics and identifies abnormal behavior.

The MVP detection methods include:

- Absolute thresholds.
- Z-score anomaly detection.
- Exponentially Weighted Moving Average (EWMA).

Isolation Forest may be evaluated as an optional extension.

The ML Detection Service generates detection events. It does not independently authorize remediation actions.

### 5.2 Diagnostic Agent

Analyzes incident evidence, metrics, logs, and Kubernetes events to identify probable causes and provide an evidence-based diagnosis.

### 5.3 Planner Agent

Generates structured remediation plans using predefined runbooks and the diagnostic results.

### 5.4 Security Agent

Evaluates proposed actions using deterministic policies, permissions, resource allowlists, validation rules, and approval requirements.

### 5.5 Remediation & Verification Agent

Coordinates the execution of authorized remediation actions and verifies whether the infrastructure and application have recovered.

**Important security principle:** The LLM may analyze incidents and propose actions, but it never independently authorizes or executes unrestricted operations. Execution is controlled by deterministic policies, Kubernetes RBAC, and human approval where required.

## 6. Main Incident Scenarios

The MVP focuses on three incident scenarios:

| Scenario | Description | Proposed Response | Priority |
|---|---|---|---|
| High CPU | Detect abnormal CPU consumption | Diagnose and propose deployment scaling | High |
| CrashLoopBackOff | Detect repeated container failures | Analyze Pod events and container logs | Medium |
| HTTP 500 | Detect application server errors | Investigate application health and logs | Medium |

The primary controlled remediation action targeted for the MVP is:

`scale_deployment`

Other remediation actions may be introduced after policy validation and testing.

## 7. Repository Structure

The repository contains the current infrastructure and monitoring implementation, together with directories reserved for future platform components.

```text
sentinelops-ai/
│
├── infra/
│   └── Infrastructure configuration
│
├── deploy/
│   ├── namespaces/
│   │   └── sentinelops.yaml
│   └── manifests/
│       └── demo-app.yaml
│
├── app_demo/
│   └── Demonstration application
│
├── monitoring/
│   ├── node-exporter/
│   │   └── kubernetes/
│   │       ├── daemonset.yaml
│   │       └── service.yaml
│   │
│   └── prometheus/
│       ├── prometheus.yml
│       └── kubernetes/
│           ├── configmap.yaml
│           ├── deployment.yaml
│           └── service.yaml
│
├── ml_engine/
│   └── Anomaly detection algorithms
│
├── health_engine/
│   └── Incident correlation and management
│
├── mcp_server/
│   └── MCP tools and integrations
│
├── remediation_executor/
│   └── Controlled remediation execution
│
├── ai_engine/
│   ├── llm/
│   │   └── Ollama and Qwen integration
│   ├── agents/
│   │   └── Specialized AI agents
│   └── graph/
│       └── LangGraph workflows
│
├── backend/
│   └── FastAPI application
│
├── frontend/
│   └── Streamlit dashboard
│
├── contracts/
│   └── Shared data contracts
│
├── schemas/
│   └── JSON and Pydantic schemas
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── architecture/
│   │   ├── architecture.md
│   │   ├── installation-wsl-k3s.md
│   │   └── monitoring-setup.md
│   ├── checkpoints/
│   │   └── progress-report.md
│   └── CHECKPOINT_SESSION_01.md
│
├── .gitignore
├── README.md
└── pyproject.toml
```

## 8. Development Team

The project is developed collaboratively by two developers.

### Developer A — Infrastructure, Data & Tools

Responsibilities:

- Kubernetes and K3s infrastructure.
- Prometheus, Grafana, and exporters.
- Machine Learning and anomaly detection.
- Health Engine.
- MCP Server and Kubernetes integrations.
- Remediation Executor.
- Infrastructure and integration tests.

### Developer B — AI, Backend & Application

Responsibilities:

- Ollama and Qwen integration.
- Prompt engineering.
- LangGraph orchestration.
- AI agent development.
- FastAPI backend.
- Streamlit dashboard.
- AI workflow and API tests.

Both developers collaborate on shared contracts, schemas, integration tests, security requirements, and technical documentation.

## 9. Git Workflow

The project follows a feature-based Git workflow.

| Branch | Purpose |
|---|---|
| `main` | Stable production-ready version |
| `develop` | Integration branch |
| `feature/*` | New features |
| `fix/*` | Bug fixes |

### Development workflow

```bash
# Update the local develop branch
git switch develop
git pull origin develop

# Create a feature branch
git switch -c feature/feature-name

# Stage changes
git add .

# Commit changes
git commit -m "feat: describe feature"

# Push the feature branch
git push -u origin feature/feature-name
```

Every feature must be submitted through a Pull Request targeting `develop`.

Direct pushes to `main` are not allowed.

## 10. Security Principles

SentinelIOps follows a supervised and least-privilege remediation approach.

- Least-privilege Kubernetes RBAC.
- Restricted namespaces and resource allowlists.
- Human approval for sensitive remediation actions.
- No unrestricted shell execution by AI agents.
- No direct Kubernetes credentials for the LLM.
- Validation of all remediation parameters.
- Dry-run validation where applicable.
- Idempotency for execution operations.
- Audit logs for decisions, approvals, and actions.
- Never commit credentials, tokens, kubeconfig files, or `.env` files.

## 11. Installation and Setup

### Development environment

The currently validated development environment is:

- Windows 11.
- Windows Subsystem for Linux 2 (WSL2).
- Ubuntu 26.04 LTS.
- K3s single-node cluster.
- Kubernetes namespace: `sentinelops`.

The current demonstration workload is an Nginx application deployed in the K3s cluster.

### Monitoring deployment

The monitoring foundation currently includes:

- Prometheus deployed inside the `sentinelops` namespace.
- Node Exporter deployed as a Kubernetes DaemonSet.
- A Kubernetes Service exposing Node Exporter metrics.
- Prometheus configured to scrape Node Exporter.

Prometheus connectivity and Node Exporter metric collection have been verified.

Detailed installation and configuration instructions are available in:

- `docs/architecture/installation-wsl-k3s.md`
- `docs/architecture/monitoring-setup.md`

The architecture is designed to support additional telemetry sources and more advanced observability integrations.

## 12. Project Status

**Current phase: Infrastructure Monitoring Foundation**

### Completed

- [x] GitHub repository initialized.
- [x] Main and develop branches created.
- [x] Initial project structure created.
- [x] WSL2 configured.
- [x] Ubuntu 26.04 LTS installed.
- [x] Ubuntu preparation for K3s.
- [x] K3s installation and validation.
- [x] SentinelIOps Kubernetes namespace created.
- [x] Demo Nginx application deployed.
- [x] Prometheus deployed and configured.
- [x] Node Exporter deployed as a DaemonSet.
- [x] Node Exporter Kubernetes Service created.
- [x] Prometheus configured to scrape Node Exporter.
- [x] Node Exporter metrics collection verified.
- [x] Infrastructure and monitoring documentation created.
- [x] Monitoring changes committed and published on a feature branch.

### In Progress / Pending

- [ ] Pull Request review and integration into develop.
- [ ] Grafana installation and dashboard configuration.
- [ ] kube-state-metrics integration.
- [ ] Additional Kubernetes and application telemetry.
- [ ] ML anomaly detection implementation.
- [ ] Health Engine implementation.
- [ ] Incident Manager implementation.
- [ ] Ollama and Qwen integration.
- [ ] AI agents and LangGraph integration.
- [ ] MCP Server implementation.
- [ ] Policy Engine and supervised remediation workflow.
- [ ] Remediation execution and verification.
- [ ] Streamlit dashboard.
- [ ] End-to-end testing.

## 13. Project Vision

SentinelIOps aims to demonstrate how Artificial Intelligence, Machine Learning, and controlled automation can transform traditional infrastructure monitoring into a proactive, evidence-driven, and supervised incident remediation platform.

The long-term objective is to build a system that not only detects infrastructure problems but also understands their probable causes, proposes safe corrective actions, and verifies recovery while keeping operators in control.

---

**SentinelIOps — Detect. Diagnose. Decide. Remediate. Verify.**
