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
| Visualization | Grafana OSS (implemented; dashboard created) |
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

The application exposes HTTP request counters and request-duration histograms. Prometheus is configured to scrape the application metrics endpoint over the Docker Compose network. Prometheus scraping and metric queries have been verified. Grafana connects to Prometheus and presents application metrics in dashboards.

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
| Grafana service | Running and verified (v13.0.2) |
| Grafana persistent volume | Configured |
| Grafana–Prometheus integration | Verified |
| Initial Grafana dashboard | Created |
| HTTP request-rate panel | Created |
| Total request panel | Created; last recorded value: 18 |
| Histogram observations | Verified; 234 observations (all in the 5 ms bucket) |\n| p95 latency query | Verified; 0.00475 s (4.75 ms) |\n| Saved p95 dashboard panel | Not confirmed in the Roadmap 4 log |
| Node Exporter | Planned |
| Alertmanager | Planned (not part of Roadmap 4) |
| OpenTelemetry | Planned |
| ML anomaly detection | Planned |
| Incident analysis and remediation | Planned |



## Roadmap 4 — Grafana Monitoring Dashboard

**Status: Grafana integration and the initial application dashboard were implemented.** Roadmap 4 connected Grafana to Prometheus and added request monitoring panels. The Roadmap 4 chat records Grafana OSS version 13.0.2, a successful Grafana health check (database status `ok`), and a successful Prometheus data-source check using `http://prometheus:9090`.

### Work and data steps recorded

1. Prometheus continued scraping the FastAPI `/metrics` endpoint and storing the request counter and duration histogram.
2. Grafana was configured to use Prometheus at `http://prometheus:9090`.
3. The `AIOps Infrastructure Monitoring` dashboard was created.
4. An HTTP request-rate panel used:

```promql
sum by (endpoint) (
  rate(http_requests_total[5m])
)
```

5. A total-request panel was created; its last recorded value was **18**.
6. The duration histogram was inspected: **234 observations**, all in the `le="0.005"` (5 ms) bucket.
7. The p95 query returned **0.004750000000000001 seconds**, approximately **4.75 ms**. This is a histogram-based estimate. The Roadmap 4 log does not confirm that the p95 panel was saved to the dashboard.

The next project milestone recorded in the roadmap chat is **Milestone 5: WSL2 infrastructure monitoring with Node Exporter**. Alerting and failure simulation are not Roadmap 4.

Commands preserved in the project journal for this monitoring environment include:

```bash
docker compose config
promtool check config prometheus/prometheus.yml
docker compose up -d --build
docker compose ps
docker compose down
docker compose down -v
```

The Roadmap 4 log also records Grafana UI actions (configure the Prometheus data source and use Save & Test; create the dashboard and panels). It does not preserve a fuller shell-command transcript for those UI steps.

## Development Approach

Development is organized into incremental milestones:

1. Containerized application and foundational infrastructure.
2. Metrics collection and observability.
3. Service monitoring foundation with FastAPI and Prometheus.
4. Grafana monitoring dashboard (completed).
5. WSL2 infrastructure monitoring with Node Exporter (next).
6. Machine-learning-based anomaly detection.
7. Incident analysis and root-cause investigation.
8. Controlled remediation, recovery verification, integration, testing, and documentation.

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

This project is under active development. Roadmap 4 (Grafana monitoring dashboard) is implemented; the next recorded milestone is WSL2 monitoring with Node Exporter.

More capabilities will be documented as they are implemented and verified.
