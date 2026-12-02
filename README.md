# AIOps-Infrastructure-Monitoring Project

A containerized infrastructure monitoring and AIOps engineering project focused on observing application and infrastructure health, detecting abnormal behavior, analyzing incidents, and performing controlled remediation.

## Project Overview

The AIOps-Infrastructure-Monitoring Project is an engineering portfolio project designed to explore how monitoring, observability, machine learning, and automation can work together to improve infrastructure operations.

The platform follows this operational lifecycle:

**Observe → Detect → Analyze → Remediate → Verify**

The initial implementation uses Docker Compose to simulate a small service environment. The platform will progressively incorporate metrics collection, visualization, alerting, anomaly detection, incident analysis, and controlled recovery workflows.

## Objectives

- Build a reproducible, containerized monitoring environment.
- Instrument application services and collect operational metrics.
- Monitor infrastructure and application health.
- Visualize metrics and operational trends.
- Detect abnormal system behavior using statistical and machine-learning techniques.
- Investigate incidents and identify likely root causes.
- Implement controlled remediation with post-action verification.

## Technology Stack

| Area | Technologies |
|---|---|
| Containerization | Docker, Docker Compose |
| Application | Python, FastAPI |
| Metrics instrumentation | Prometheus Client |
| Metrics collection | Prometheus |
| Visualization | Grafana (planned) |
| Infrastructure metrics | Node Exporter (planned) |
| Alerting | Alertmanager (planned) |
| Observability | OpenTelemetry (planned) |
| Anomaly detection | Python, scikit-learn (planned) |
| Testing | pytest and integration tests (planned) |

## Architecture

### Current architecture

```text
                 ┌─────────────────────┐
                 │      Client         │
                 └──────────┬──────────┘
                            │ HTTP
                            ▼
                 ┌─────────────────────┐
                 │     FastAPI         │
                 │    aiops-api        │
                 │                     │
                 │  /                  │
                 │  /health            │
                 │  /metrics           │
                 └──────────┬──────────┘
                            │
                            │ Prometheus metrics
                            ▼
                 ┌─────────────────────┐
                 │     Prometheus      │
                 │   aiops-prometheus  │
                 └─────────────────────┘
```

The application exposes HTTP request counters and request-duration histograms. Prometheus is configured to scrape the application metrics endpoint over the Docker Compose network. Successful scraping is pending runtime verification.

### Planned architecture

The system will progressively expand to include:

- Grafana dashboards for operational visibility.
- Node Exporter for host-level infrastructure metrics.
- Alertmanager for alert routing and notification.
- OpenTelemetry for additional observability instrumentation.
- An ML pipeline for anomaly detection.
- Incident classification and root-cause analysis.
- Controlled remediation and recovery verification.

## Repository Structure

```text
aiops-infrastructure-monitoring/
├── app/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       └── dashboards/
├── tests/
├── docs/
│   └── dev-journal.md
├── docker-compose.yml
├── .gitignore
└── README.md
```

Directories for future components will be added as those components are implemented.

## Getting Started

### Prerequisites

- Docker Desktop with WSL2 integration, or a Linux Docker Engine installation.
- Docker Compose.
- Git.

### Clone the repository

```bash
git clone https://github.com/SamPPK/aiops-infrastructure-monitoring.git
cd aiops-infrastructure-monitoring
```

### Start the services

```bash
docker compose up -d --build
```

### Check service status

```bash
docker compose ps
```

### Access the application

| Endpoint | Purpose |
|---|---|
| http://localhost:8000/ | Application root |
| http://localhost:8000/health | Application health check |
| http://localhost:8000/metrics | Prometheus metrics |
| http://localhost:9090/ | Prometheus interface |
| http://localhost:9090/targets | Prometheus scrape target status |
| http://localhost:3000 | Grafana interface |

### Stop the services

```bash
docker compose down
```

To remove the Prometheus data volume as well:

```bash
docker compose down -v
```

**Warning:** `docker compose down -v` deletes persisted Prometheus data.

## Implementation Status

| Component | Status |
|---|---|
| Docker environment | Implemented and verified |
| FastAPI application | Implemented and verified |
| Health endpoint | Verified |
| HTTP request counter | Verified |
| HTTP request latency histogram | Instrumented |
| Docker Compose API service | Verified healthy |
| Prometheus configuration | Validated |
| Prometheus service | Running |
| Prometheus target discovery | Verified |
| Prometheus scraping | Verified |
| Application metrics ingestion | Verified |
| Grafana service | Running and verified |
| Grafana persistent volume | Configured |
| Grafana–Prometheus integration | Verified |
| Initial Grafana dashboard | Created |
| HTTP request-rate panel | Created |
| Total request panel | Planned |
| Request latency panel | Planned |
| Node Exporter | Planned |
| Alerting and failure simulation (Roadmap 4) | Implemented and completed (per project owner) |
| OpenTelemetry | Planned |
| ML anomaly detection | Planned |
| Incident analysis and remediation | Planned |



## Roadmap 4 — Alerting and Failure Simulation

**Status: completed.** The project owner confirmed that all Roadmap 4 steps have been completed. This milestone covers alerting and controlled failure simulation. The current repository snapshot and earlier journal entries do not preserve the exact alert rules, simulation steps, commands, dataset or metric values, so those implementation specifics are not reconstructed here.

The documented metrics flow is application HTTP requests → Prometheus counters and histograms → Prometheus scraping → Grafana queries and dashboards. The existing request-rate query is:

```promql
sum by (endpoint) (
  rate(http_requests_total[5m])
)
```

The journal contains these previously recorded environment and validation commands:

```bash
docker compose config
promtool check config prometheus/prometheus.yml
docker compose up -d --build
docker compose ps
docker compose down
docker compose down -v
```

`docker compose down -v` removes persisted Prometheus data. Roadmap 4 execution details should be added to the journal when its exact command and data notes are available.

## Development Approach

Development is organized into incremental milestones:

1. Containerized application and foundational infrastructure.
2. Metrics collection and observability.
3. Infrastructure monitoring and visualization.
4. Alerting and failure simulation.
5. Machine-learning-based anomaly detection.
6. Incident analysis and root-cause investigation.
7. Controlled remediation and recovery verification.
8. Integration, testing, and documentation.

Each milestone should include implementation evidence, validation results, and documentation.

## Engineering Principles

- Reproducibility: environments and configurations should be easy to recreate.
- Observability: operational behavior should be measurable and explainable.
- Reliability: components should have appropriate health checks and failure handling.
- Safety: remediation actions should be controlled and verified.
- Evidence-based development: implementation status should reflect actual test results.
- Incremental delivery: each milestone should leave the project in a working, documented state.

## Development Journal

Engineering progress, troubleshooting notes, implementation decisions, and milestone records are maintained in [`docs/dev-journal.md`](docs/dev-journal.md).

## Project Status

This project is under active development. Roadmap 4 (alerting and failure simulation) has been completed; subsequent milestones remain in progress.

More capabilities will be documented as they are implemented and verified.
