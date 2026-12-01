# SentinelIOps
### Intelligent Observability & Supervised AIOps Platform

**Detect. Diagnose. Decide. Remediate.**

SentinelIOps is an intelligent AIOps platform designed to monitor Kubernetes infrastructure, detect abnormal behaviors, diagnose production incidents using Artificial Intelligence, and orchestrate supervised remediation actions.

The platform combines Infrastructure Observability, Machine Learning, Large Language Models (LLMs), and Agentic AI to improve infrastructure reliability and operational efficiency.

---

## 1. Project Overview

Modern IT infrastructures generate large volumes of metrics, logs, and events. Detecting incidents, identifying their root causes, and performing corrective actions can be complex and time-consuming.

SentinelIOps aims to address these challenges through an intelligent and supervised incident management workflow.

The platform follows five main stages:

1. **Monitor:** Collect infrastructure and application metrics.
2. **Detect:** Identify anomalies and abnormal behaviors.
3. **Diagnose:** Analyze incidents using AI agents and technical evidence.
4. **Remediate:** Propose and execute controlled corrective actions.
5. **Verify:** Validate service recovery and incident resolution.

## 2. Main Objectives

- Monitor Kubernetes infrastructure in real time.
- Detect abnormal resource consumption and application failures.
- Identify probable incident causes using a local LLM.
- Orchestrate specialized AI agents using LangGraph.
- Generate structured remediation plans.
- Apply deterministic security policies before execution.
- Require human approval for sensitive operations.
- Verify remediation results and maintain an audit trail.

## 3. System Architecture

```text
                 SENTINELOPS PLATFORM
                          |
                          v
              INFRASTRUCTURE MONITORING
             Prometheus / Grafana / Exporters
                          |
                          v
                DETECTION ENGINE
               ML Engine / Health Engine
                          |
                          v
                  INCIDENT MANAGER
                    FastAPI
                          |
                          v
                 LANGGRAPH WORKFLOW
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
      DIAGNOSIS         PLANNER         SECURITY
        AGENT            AGENT           AGENT
          |               |               |
          +---------------+---------------+
                          |
                          v
                 HUMAN APPROVAL
                          |
                          v
                MCP SERVER / TOOLS
                          |
                          v
               REMEDIATION EXECUTOR
                          |
                          v
                VERIFICATION AGENT
                          |
                          v
                 INCIDENT RESOLUTION
```

## 4. Technology Stack

| Component | Technology |
|---|---|
| Container Orchestration | Kubernetes / K3s |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Metrics Exporters | Node Exporter / kube-state-metrics |
| Machine Learning | Python / Scikit-learn |
| Anomaly Detection | Z-score / EWMA |
| Local LLM | Ollama |
| Language Model | Qwen 2.5 3B |
| AI Orchestration | LangGraph |
| AI Communication | Model Context Protocol (MCP) |
| Backend | FastAPI |
| Dashboard | Streamlit |
| Database | PostgreSQL |
| Testing | Pytest |
| Version Control | Git / GitHub |

## 5. AI Agents

SentinelIOps uses specialized agent roles:

### Diagnostic Agent
Analyzes incident evidence, metrics, logs, and Kubernetes events to identify probable causes.

### Planner Agent
Generates structured remediation plans based on the diagnosis.

### Security Agent
Evaluates proposed actions using deterministic policies, permissions, allowlists, and approval requirements.

### Remediation & Verification Agent
Executes authorized remediation actions and verifies whether the infrastructure has recovered.

**Important security principle:** The LLM proposes actions but never independently authorizes them. Execution is controlled by deterministic policies and Kubernetes RBAC.

## 6. Main Incident Scenarios

The MVP focuses on three scenarios:

| Scenario | Description | Priority |
|---|---|---|
| High CPU | Detect excessive CPU consumption and propose deployment scaling | High |
| CrashLoopBackOff | Diagnose repeated container failures | Medium |
| HTTP 500 | Detect application errors and investigate their causes | Medium |

The primary real remediation action in the MVP is `scale_deployment`.

## 7. Repository Structure

```text
sentinelops-ai/
│
├── infra/
│   └── Kubernetes infrastructure configuration
│
├── deploy/
│   └── Kubernetes manifests
│
├── app_demo/
│   └── Demonstration application
│
├── monitoring/
│   └── Prometheus and Grafana configuration
│
├── ml_engine/
│   └── Anomaly detection algorithms
│
├── health_engine/
│   └── Incident detection and management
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
│   ├── runbooks/
│   └── checkpoints/
│
├── .env.example
├── .gitignore
├── README.md
└── pyproject.toml
```

## 8. Development Team

This project is developed collaboratively by two developers.

### Developer A — Infrastructure, Data & Tools

Responsibilities:
- Kubernetes and K3s infrastructure.
- Prometheus, Grafana and exporters.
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
- AI agents development.
- FastAPI backend.
- Streamlit dashboard.
- AI workflow and API tests.

Both developers collaborate on shared contracts, schemas, integration tests, and technical documentation.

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
# Update local develop branch
git checkout develop
git pull origin develop

# Create a feature branch
git checkout -b feature/feature-name

# Stage changes
git add .

# Commit changes
git commit -m "feat: describe feature"

# Push branch
git push -u origin feature/feature-name
```

Every feature must be submitted through a Pull Request targeting `develop`.

Direct pushes to `main` are not allowed.

## 10. Security Principles

- Least-privilege Kubernetes RBAC.
- Restricted namespaces and resource allowlists.
- Human approval for sensitive remediation actions.
- No unrestricted shell execution by AI agents.
- No direct Kubernetes credentials for the LLM.
- Validation of all remediation parameters.
- Idempotency for execution operations.
- Audit logs for decisions and actions.
- Never commit credentials, tokens, kubeconfig files, or `.env` files.

## 11. Installation and Setup

The development environment is based on:

- Windows
- WSL2
- Ubuntu 22.04 LTS
- K3s
- Ollama running locally

Infrastructure installation and deployment instructions will be documented progressively in the `docs/` directory.

## 12. Project Status

**Current phase: Initial Environment Preparation**

- [x] GitHub repository initialized.
- [x] Main and develop branches created.
- [x] Initial project structure created.
- [x] WSL2 configured.
- [x] Ubuntu 22.04 LTS installed.
- [ ] Ubuntu preparation for K3s.
- [ ] K3s installation and validation.
- [ ] Demo application deployment.
- [ ] Prometheus and Grafana setup.
- [ ] Anomaly detection implementation.
- [ ] AI agents and LangGraph integration.
- [ ] Supervised remediation workflow.
- [ ] End-to-end testing.

## 13. Project Vision

SentinelIOps aims to demonstrate how Artificial Intelligence and intelligent automation can transform traditional infrastructure monitoring into a proactive, evidence-driven, and supervised incident remediation platform.

---

**SentinelIOps — Detect. Diagnose. Decide. Remediate.**