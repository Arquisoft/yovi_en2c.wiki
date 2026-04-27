# Monitoring
 
This page explains how the monitoring stack works in our project, what it measures, and how to use it.
 
---
 
## Overview
 
We use **Prometheus** to scrape metrics from our services and **Grafana** to visualise them. Both run as Docker containers in the same `monitor-net` network as the rest of the services.
 
```
services → expose /metrics → Prometheus scrapes → Grafana visualises
```
 
---
 
## Architecture
 
| Component  | Image               | Port   | Purpose                        |
|------------|---------------------|--------|--------------------------------|
| Prometheus | `prom/prometheus`   | `9090` | Scrapes and stores metrics     |
| Grafana    | `grafana/grafana`   | `9091` | Dashboards and visualisation   |
 
Prometheus reads its config from `monitoring/prometheus.yml`.  
Grafana reads its provisioning (datasource + dashboards) from `monitoring/grafana/provisioning/`.
 
---
 
## Instrumented Services
 
### `users`, `gateway`, `authentication`, `multiplayer` (Node.js / Express)
 
All four use [`express-prom-bundle`](https://www.npmjs.com/package/express-prom-bundle), which automatically adds a `/metrics` endpoint and instruments every route with:
 
- `http_requests_total` — request counter, labelled by method, path, and status code.
- `http_request_duration_seconds` — histogram of response times.
The middleware is registered before any route:
 
```js
const metricsMiddleware = promBundle({
    includeMethod: true,
    includePath: true,
    includeStatusCode: true,
    normalizePath: [ /* path normalization rules */ ],
});
app.use(metricsMiddleware);
```
 
`normalizePath` is important — without it, dynamic routes like `/users/alice` and `/users/bob` would generate separate metric labels, polluting Prometheus.
 
### `gamey` (Rust / Axum)
 
Uses [`axum-prometheus`](https://crates.io/crates/axum-prometheus), which wraps the router with a Tower middleware layer.
 
Metrics exposed:
- `axum_http_requests_total`
- `axum_http_requests_duration_seconds`
- `axum_http_requests_pending`
---
 
## Prometheus Configuration
 
**File:** `monitoring/prometheus.yml`
 
```yaml
global:
  scrape_interval: 15s
 
scrape_configs:
  - job_name: 'users-service'
    static_configs:
      - targets: ['users:3000']
 
  - job_name: 'gateway-service'
    static_configs:
      - targets: ['gateway:8080']
 
  - job_name: 'authentication-service'
    static_configs:
      - targets: ['authentication:5000']
 
  - job_name: 'multiplayer-service'
    static_configs:
      - targets: ['multiplayer:7000']
 
  - job_name: 'gamey-service'
    static_configs:
      - targets: ['gamey:4000']
```
 
Service names are Docker Compose service names, resolved via `monitor-net`. The scrape interval of 15s is the standard production value.
 
---
 
## Grafana Provisioning
 
Grafana is provisioned automatically on startup — no manual setup needed.
 
**Datasource** (`datasources/datasource.yml`): points to `http://prometheus:9090`.  
**Dashboard provider** (`dashboards/dashboard.yml`): tells Grafana to load JSON dashboards from `/etc/grafana/provisioning/dashboards`.  
**Dashboard** (`dashboards/dashboard.json`): five panels covering all five services.
 
### Dashboard Panels
 
| Panel | Query | What it shows |
|-------|-------|---------------|
| Request Rate | `rate(http_requests_total[1m])` | Requests per second per service, labelled by method, path and status code |
| P95 Latency | `histogram_quantile(0.95, sum by(le) (rate(..._bucket[5m])))` | 95th percentile response time, one line per service |
| Error Rate | `rate(...{status_code=~"4\|5.."}[1m])` | 4xx and 5xx errors per second — empty means no errors |
| Total Requests Served | `sum(http_request_duration_seconds_count)` | Cumulative request count per Node.js service |
| Service Status | `up` | Shows UP (green) or DOWN (red) for every service in real time |
 
> Note: `gamey` uses `axum_http_requests_total` instead of `http_requests_total` because `axum-prometheus` uses its own metric prefix.  
> Note: the P95 query uses `sum by(le)` to aggregate all label combinations into a single line per service, avoiding duplicate legend entries in Grafana.
 
---
 
## How to Access
 
After `docker compose up --build`:
 
| URL | What |
|-----|------|
| `http://localhost:9090/targets` | Prometheus — verify all 5 targets are **UP** |
| `http://localhost:9090` | Prometheus — run PromQL queries manually |
| `http://localhost:9091` | Grafana — login with `admin / admin`, dashboard loads automatically |
 
---
 
## Folder Structure
 
```
monitoring/
├── prometheus.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── datasource.yml
        └── dashboards/
            ├── dashboard.yml
            └── dashboard.json
```This page explains how the monitoring stack works in our project, what it measures, and how to use it.
 
---
 
## Overview
 
We use **Prometheus** to scrape metrics from our services and **Grafana** to visualise them. Both run as Docker containers in the same `monitor-net` network as the rest of the services.
 
```
services → expose /metrics → Prometheus scrapes → Grafana visualises
```
 
---
 
## Architecture
 
| Component | Image | Port | Purpose |
|-----------|-------|------|---------|
| Prometheus | `prom/prometheus` | `9090` | Scrapes and stores metrics |
| Grafana | `grafana/grafana` | `9091` | Dashboards and visualisation |
 
Prometheus reads its config from `users/monitoring/prometheus/prometheus.yml`.  
Grafana reads its provisioning (datasource + dashboards) from `users/monitoring/grafana/provisioning/`.
 
---
 
## Instrumented Services
 
### `users` and `gateway` (Node.js / Express)
 
Both use [`express-prom-bundle`](https://www.npmjs.com/package/express-prom-bundle), which automatically adds a `/metrics` endpoint and instruments every route with:
 
- `http_requests_total` — request counter, labelled by method, path, and status code.
- `http_request_duration_seconds` — histogram of response times.
The middleware is registered before any route:
 
```js
const metricsMiddleware = promBundle({
    includeMethod: true,
    includePath: true,
    includeStatusCode: true,
    normalizePath: [ /* path normalization rules */ ],
});
app.use(metricsMiddleware);
```
 
`normalizePath` is important — without it, dynamic routes like `/users/alice` and `/users/bob` would generate separate metric labels, polluting Prometheus.
 
### `gamey` (Rust / Axum)
 
Uses [`axum-prometheus`](https://crates.io/crates/axum-prometheus), which wraps the router with a Tower middleware layer. The recorder is installed once via `OnceLock` to avoid a panic when tests call `create_router()` in parallel:
 
```rust
static PROMETHEUS_HANDLE: OnceLock<PrometheusHandle> = OnceLock::new();
 
fn prometheus_handle() -> &'static PrometheusHandle {
    PROMETHEUS_HANDLE.get_or_init(|| {
        PrometheusBuilder::new()
            .install_recorder()
            .expect("Failed to install Prometheus recorder")
    })
}
```
 
The `/metrics` route renders the handle:
 
```rust
.route("/metrics", axum::routing::get(|| async {
    prometheus_handle().render()
}))
```
 
Metrics exposed:
- `axum_http_requests_total`
- `axum_http_requests_duration_seconds`
- `axum_http_requests_pending`
---
 
## Prometheus Configuration
 
**File:** `users/monitoring/prometheus/prometheus.yml`
 
```yaml
global:
  scrape_interval: 15s
 
scrape_configs:
  - job_name: 'users-service'
    static_configs:
      - targets: ['users:3000']
 
  - job_name: 'gateway-service'
    static_configs:
      - targets: ['gateway:8080']
 
  - job_name: 'gamey-service'
    static_configs:
      - targets: ['gamey:4000']
```
 
Service names (`users`, `gateway`, `gamey`) are Docker Compose service names, resolved via `monitor-net`. The scrape interval of 15s is the standard production value.
 
---
 
## Grafana Provisioning
 
Grafana is provisioned automatically on startup — no manual setup needed.
 
**Datasource** (`datasources/datasource.yml`): points to `http://prometheus:9090`.  
**Dashboard provider** (`dashboards/dashboard.yml`): tells Grafana to load JSON dashboards from `/etc/grafana/provisioning/dashboards`.  
**Dashboard** (`dashboards/dashboard.json`): three panels, one per metric type, covering all three services.
 
### Dashboard Panels
 
| Panel | Query | What it shows |
|-------|-------|---------------|
| Request Rate | `rate(http_requests_total[1m])` | Requests per second per service |
| P95 Latency | `histogram_quantile(0.95, rate(..._bucket[5m]))` | 95th percentile response time |
| Error Rate | `rate(...{status_code=~"4\|5.."}[1m])` | 4xx and 5xx errors per second |
 
> Note: `gamey` uses `axum_http_requests_total` instead of `http_requests_total` because `axum-prometheus` uses its own metric prefix.
 
---
 
## How to Access
 
After `docker-compose up --build`:
 
| URL | What |
|-----|------|
| `http://localhost:9090/targets` | Prometheus — verify all 3 targets are **UP** |
| `http://localhost:9090` | Prometheus — run PromQL queries manually |
| `http://localhost:9091` | Grafana — login with `admin / admin`, dashboard loads automatically |
 
---
