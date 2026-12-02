# Development Journal

Project: Intelligent Infrastructure Operations Platform (IIOP)

Repository: https://github.com/SamPPK/aiops-infrastructure-monitoring

This journal records implementation progress, technical decisions, validation evidence, issues, and next steps.

---

## 2026-11-09 — Development Environment and Application Foundation

### Objective

Establish the local development environment and build the first containerized application service.

### Environment

- Operating system: Windows with WSL2 Ubuntu
- Container runtime: Docker Desktop with WSL2 integration
- CPU: Intel Core i7-12700H
- Memory: 16 GB system RAM
- Project directory: `~/projects/aiops-infrastructure-monitoring`

### Work completed

- Verified Docker CLI and Docker Compose availability in WSL2.
- Confirmed Docker Engine connectivity.
- Successfully executed the Docker `hello-world` test container.
- Created the initial project directory structure.
- Implemented a FastAPI application.
- Added `/`, `/health`, and `/metrics` endpoints.
- Instrumented HTTP requests with a Prometheus counter.
- Instrumented request duration with a Prometheus histogram.
- Created a Dockerfile for the FastAPI service.
- Configured the application service in Docker Compose.
- Added a container health check.

### Validation evidence

The application returned HTTP 200 from its health endpoint.

The metrics endpoint exposed the request counter:

```text
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{endpoint="/health",method="GET",status_code="200"} 13.0
http_requests_total{endpoint="/",method="GET",status_code="200"} 1.0
```

Docker Compose reported the `aiops-api` service as:

```text
Up (healthy)
```

### Result

**Application containerization milestone: completed and verified.**

The application is running inside Docker and exposes metrics that can be collected by a monitoring system.

---

## 2026-11-09 onward — Prometheus Integration

### Objective

Introduce Prometheus as a separate service and configure it to scrape metrics from the FastAPI application.

### Work completed

- Added the Prometheus service to Docker Compose.
- Selected `prom/prometheus:v3.5.0`.
- Added a persistent volume for Prometheus time-series data.
- Created `prometheus/prometheus.yml`.
- Configured a scrape job named `aiops-api`.
- Configured the target as `aiops-api:8000`.
- Set the scrape and evaluation intervals to 15 seconds.
- Corrected configuration indentation and YAML hierarchy errors.
- Validated the configuration using `promtool check config`.

### Technical decision

The Prometheus target uses:

```yaml
static_configs:
  - targets:
      - "aiops-api:8000"
```

The target uses the Docker Compose service name rather than `localhost`.

This allows Prometheus to resolve the application through Docker Compose's internal service networking.

### Validation status

- Configuration syntax: validated.
- Prometheus runtime startup: requires confirmation.
- Target health (`UP`): pending verification.
- Metric queries in Prometheus: pending verification.

### Outstanding issue

A successful configuration syntax check does not prove that Prometheus can reach the application. Runtime scraping must be verified through the Prometheus Targets page and metric queries.

---

## 2026-11-13 — GitHub Repository and Version Control

### Objective

Publish the project to GitHub and establish version control for future milestones.

### Work completed

- Initialized the local Git repository.
- Created the `main` branch.
- Created the initial project commit.
- Configured the GitHub remote.
- Resolved GitHub authentication and repository permission issues.
- Integrated the remote repository history with the local repository.
- Successfully pushed the local `main` branch.

### Technical issues encountered

1. GitHub HTTPS password authentication was rejected.
2. The authenticated GitHub account initially did not have write permission to the original repository location.
3. The remote repository reported that it had moved to the `SamPPK` account.
4. The local and remote branches contained unrelated initial histories.
5. Git required an explicit merge strategy for divergent branches.

### Resolution

- Authenticated with an account that had repository write access.
- Used a merge with `--allow-unrelated-histories` to integrate the independent histories.
- Completed the merge commit.
- Successfully pushed `main` to GitHub.

The GitHub server confirmed:

```text
main -> main
branch 'main' set up to track 'origin/main'
```

### Repository

https://github.com/SamPPK/aiops-infrastructure-monitoring

### Follow-up

Update the local remote URL to the canonical repository location:

```bash
git remote set-url origin \
  https://github.com/SamPPK/aiops-infrastructure-monitoring.git
```

---

## Current Project State

### Verified

- Docker environment operational.
- FastAPI application running in a container.
- Application health endpoint responding successfully.
- Prometheus-compatible application metrics exposed.
- Application Docker Compose health check passing.
- Prometheus configuration syntax validated.
- GitHub repository created and initial project history pushed.

### Awaiting verification

- Prometheus container running successfully.
- Prometheus `aiops-api` scrape target reporting `UP`.
- Prometheus queries returning application metrics.

### Not yet implemented

- Grafana dashboards.
- Node Exporter.
- Alertmanager.
- OpenTelemetry integration.
- ML-based anomaly detection.
- Incident classification and root-cause analysis.
- Controlled remediation.
- Recovery verification.

---

## Next Development Tasks

1. Confirm both API and Prometheus containers are running.
2. Verify the `aiops-api` target is `UP` in Prometheus.
3. Query `up{job="aiops-api"}` and `http_requests_total`.
4. Complete the Prometheus integration milestone.
5. Integrate Grafana with Prometheus.
6. Build the first application monitoring dashboard.


## 2026-11-18 — Grafana Integration and Initial Dashboard

### Objective
Integrate Grafana into the Docker-based monitoring platform, connect it to Prometheus, and create an initial API monitoring dashboard.

### Implementation

**1. Grafana deployment**
- Added Grafana OSS to `docker-compose.yml`.
- Exposed Grafana on port `3000`.
- Configured persistent storage using the `grafana-data` Docker volume.
- Configured Grafana to start after the Prometheus service.
- Validated the Compose configuration using `docker compose config`.

**2. Grafana health verification**
- Started the Grafana container successfully.
- Verified that the container was running.
- Queried the Grafana health endpoint.

Health verification:
- Database status: `ok`
- Grafana version: `13.0.2`
- Container status: Running

**3. Prometheus data source integration**
- Added Prometheus as a Grafana data source.
- Configured the internal Docker network URL: `http://prometheus:9090`.
- Used Grafana's Save & Test operation to verify connectivity.
- Data source connection: Successful.

**4. Initial dashboard**
- Created the dashboard: `AIOps Infrastructure Monitoring`.
- Added an initial HTTP Request Rate visualization.
- Used the PromQL expression:

```promql
sum by (endpoint) (
  rate(http_requests_total[5m])
)
```

- Configured the visualization as a time-series panel.
- Used endpoint labels to distinguish API traffic.

### Verification Evidence

| Component | Result |
|---|---|
| FastAPI container | Healthy |
| Prometheus container | Running |
| Grafana container | Running |
| Grafana health endpoint | Database OK |
| Prometheus data source | Connection successful |
| Initial monitoring dashboard | Created |
| HTTP request-rate panel | Created |

### Technical Decisions and Learnings

- Grafana accesses Prometheus through Docker service DNS rather than `localhost`.
- Prometheus remains responsible for metric collection and storage.
- Grafana provides the visualization layer.
- Prometheus counters should be transformed with `rate()` when monitoring request throughput.
- Persistent Grafana storage is necessary to retain dashboard configuration across container recreation.

### Known Issues and Observations

- Grafana logs reported a permission error while attempting to update its bundled Elasticsearch plugin.
- Grafana health checks and Prometheus integration succeeded despite this warning.
- The Elasticsearch plugin warning remains unresolved and has not been confirmed to affect functionality.

### Next Steps

1. Add a total HTTP request panel.
2. Add an HTTP request latency panel using the existing histogram metric.
3. Improve dashboard layout and operational readability.
4. Introduce Node Exporter for infrastructure-level metrics.
5. Continue with the next roadmap milestone after Roadmap 4.

----


---

## Roadmap 4 — Grafana Monitoring Dashboard

### Objective

Connect Grafana to Prometheus and build an application monitoring dashboard for request volume and latency.

### Implementation steps recorded

1. Added Grafana OSS to the Docker Compose monitoring environment and exposed port `3000`.
2. Configured persistent Grafana storage.
3. Verified the Grafana health endpoint: database status `ok`, version `13.0.2`, container running.
4. Added Prometheus as a Grafana data source with internal URL `http://prometheus:9090`; Save & Test succeeded.
5. Created the `AIOps Infrastructure Monitoring` dashboard.
6. Created the HTTP request-rate panel using:

```promql
sum by (endpoint) (
  rate(http_requests_total[5m])
)
```

7. Created a total-request panel; the recorded value was **18**.
8. Inspected the request-duration histogram: **234 observations**, all in bucket `le="0.005"`.
9. Verified the p95 latency query result: `0.004750000000000001` seconds (approximately **4.75 ms**). Histogram quantiles are estimates based on bucket data; this result is consistent with all observations falling in the 5 ms bucket.

The Roadmap 4 log does not confirm whether the p95 visualization was saved as a dashboard panel. Keep that status distinct from the verified query result.

### Commands recorded

The development journal preserves these commands from the project environment:

```bash
docker compose config
promtool check config prometheus/prometheus.yml
docker compose up -d --build
docker compose ps
docker compose down
docker compose down -v
```

Grafana setup and dashboard work also used the browser UI: add the Prometheus data source, run Save & Test, create the dashboard and panels, and inspect Prometheus metrics. The Roadmap 4 chat does not preserve additional exact shell commands or the exact PromQL used for the total-request and p95 panels; those are not reconstructed here.

### Decisions and observations

- Grafana queries Prometheus through Docker service DNS at `http://prometheus:9090`.
- Prometheus collects and stores metrics; Grafana visualizes them.
- The request-rate panel applies `rate()` to the cumulative counter and groups results by endpoint.
- A Grafana log showed a non-blocking permission warning while updating its bundled Elasticsearch plugin. Grafana health and Prometheus integration still passed.
- Alerting and failure simulation are not part of this Roadmap 4 milestone.

### Result and next step

**Roadmap 4: Grafana integration and the initial monitoring dashboard implemented.** The next milestone recorded in the project chat is **Milestone 5: WSL2 infrastructure monitoring with Node Exporter**.
