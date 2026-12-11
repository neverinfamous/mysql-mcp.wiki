# Observability & Telemetry

`mysql-mcp` includes an end-to-end enterprise observability subsystem (`src/observability/`) designed for real-time database monitoring, AI token cost accounting, tail-latency profiling, connection-pool telemetry, and distributed rate-limiter health. It combines in-memory streaming aggregators (`MetricsRegistry`), SQLite `SystemDb` and JSONL persistence, a Prometheus `/metrics` endpoint (in both single-instance and Split-Path exporter deployments), optional `@opentelemetry/api` instrumentation, and native MCP observability resources.

---

## 🏗️ Architecture Overview

```
                          ┌────────────────────────────┐
                          │      AI Agent / IDE        │
                          └─────────────┬──────────────┘
                                        │ Tool Calls / Resource Reads
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ mysql-mcp Server                                                             │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ MetricsRegistry (In-Memory Streaming Aggregator)                       │  │
│  │  • Counters: tool calls, errors (by type/category), prompt/completion  │  │
│  │    tokens, resource reads/bytes, cache hits/misses/evictions, Redis,   │  │
│  │    HTTP RX/TX & status errors, mysql2 pool slot/query counters         │  │
│  │  • Latency percentiles (P50 / P95 / P99 per tool)                      │  │
│  │  • OpenTelemetry API Meter (@opentelemetry/api — scope "mysql-mcp")    │  │
│  └────────────▲─────────────────────────────────────┬─────────────────────┘  │
│               │ 5m Snapshots + JSONL Delta Sync     │ Format-time Exposition │
│               ▼                                     ▼                        │
│  ┌────────────────────────────────┐   ┌───────────────────────────────────┐  │
│  │ SystemDb Sidecar & JSONL Audit │   │ Prometheus /metrics Endpoint      │  │
│  │ • SQLite WAL (audit_logs,      │   │ • Native HTTP /metrics (:3000)    │  │
│  │   metrics/cache/resource       │   │ • Stdio Standalone /metrics       │  │
│  │   snapshots; 5m auto-prune)    │   │ • Containerized mysql-mcp-exporter│  │
│  │ • mcp-audit.jsonl Split-Path   │   └─────────────────┬─────────────────┘  │
│  └────────────┬───────────────────┘                     │                    │
│               │                                         │                    │
│  ┌────────────▼──────────────────────────────────┐      │                    │
│  │ MCP Observability Resources                   │      │                    │
│  │ • mysql://metrics, mysql://audit (admin),     │      │                    │
│  │   mysql://health (subscribable),              │      │                    │
│  │   mysql://pool, mysql://status,               │      │                    │
│  │   mysql://performance                         │      │                    │
│  └────────────┬──────────────────────────────────┘      │                    │
└───────────────┼─────────────────────────────────────────┼────────────────────┘
                │                                         │
                ▼                                         ▼
        MCP Client / Agent              Prometheus / Grafana / Loki + Alloy /
       (stdio & HTTP modes)             Datadog OpenMetrics v2 / OTel / Dozzle
```

The observability pipeline consists of five coordinated layers:

1. **`MetricsRegistry`** (`src/observability/metrics/registry.ts`): Pre-registers all known tools (`TOOL_GROUPS`) and 24 known `mysql://*` resource URIs at startup so Prometheus and Datadog `monotonic_diff` calculations capture the very first `0 -> 1` increment cleanly.
2. **Persistence & Split-Path Aggregation**: Pairs the WAL-mode SQLite `SystemDb` sidecar (`src/observability/system-db.ts`) with historical/delta loading (`src/observability/metrics/historical/`) over `mcp-audit.jsonl`, enabling zero-contention telemetry across desktop `stdio` sessions and containerized exporters.
3. **Prometheus `/metrics` Exposition** (`src/observability/metrics/prometheus.ts`): Exports up to 35 metric families in Prometheus exposition format over HTTP or the dedicated `mysql-mcp-exporter` container (`http://mysql-mcp-exporter:3000/metrics`).
4. **OpenTelemetry API (`gen_ai.*` & opt-in MCP SDK `mcp.*`)** (`src/observability/tracing.ts`, `otel-instruments.ts`, `src/server/mcp-server/sdk-options.ts`): Registers `gen_ai.server.request.duration`, `gen_ai.server.request.count`, and `gen_ai.server.token.usage` via `@opentelemetry/api` (zero-overhead no-ops until your host registers a `MeterProvider`). Passing `--opentelemetry` (`MCP_OPENTELEMETRY=true` or `openTelemetry: true`, default `false`) additionally opts into experimental `@modelcontextprotocol/server` spans, `mcp.server.operation.duration` histograms, and `_meta` trace-context propagation.
5. **MCP Diagnostic Resources**: Exposes live JSON telemetry directly to AI agents via `mysql://metrics`, `mysql://audit`, `mysql://health`, `mysql://pool`, `mysql://status`, and `mysql://performance`.

---

## 🚦 Transport & Collection Modes

| Collection Mode | Endpoint / Target | Architecture Behavior | Best For |
|---|---|---|---|
| **HTTP Transport `GET /metrics`** | `http://<host>:3000/metrics` | Mounted natively on `NodeStreamableHTTPServerTransport` when `--metrics-export prometheus` (`MCP_METRICS_EXPORT=prometheus`) is set | Standalone Streamable HTTP & OAuth 2.1 deployments |
| **Stdio + Standalone `/metrics`** | `http://127.0.0.1:3000/metrics` | Passing `--metrics-export prometheus` under `--transport stdio` spawns a background HTTP listener on port `3000` | Single-agent local `stdio` setups |
| **Containerized `mysql-mcp-exporter` (Split-Path)** | `http://mysql-mcp-exporter:3000/metrics` | Primary IDE writes `--audit-log mcp-audit.jsonl` (with `--metrics-export` omitted/disabled to avoid port conflicts); exporter mounts the file read-only via `AUDIT_LOG_PATH` and writes its own log to `exporter-audit.jsonl` | Multi-agent IDE workflows + Docker observability stacks |
| **MCP Resources (Any Transport)** | `mysql://metrics`, `mysql://health`, `mysql://audit` | Accessible over any MCP transport (`stdio` or `http`); `mysql://audit` requires `admin` scope when OAuth is active | Active AI agent self-diagnostics |

> [!IMPORTANT]
> **Exporter Split-Path Rule:** When running the Docker `mysql-mcp-exporter` service on port `3000`, disable native `--metrics-export` on your primary `stdio` instance if both bind host port `3000`, set `AUDIT_LOG_PATH=/var/log/mysql-mcp/mcp-audit.jsonl` strictly on the exporter container, set `--audit-log /var/log/mysql-mcp/exporter-audit.jsonl` for the exporter's own log, set `MCP_ALLOW_UNAUTHENTICATED_HTTP=1` for containerized non-loopback `0.0.0.0` unauthenticated scrapes, and configure `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1` so `Host` header validation accepts Docker service-name scrapes. Verify health via `wget --spider -q http://127.0.0.1:3000/metrics`.

---

## 📊 Prometheus Metrics Reference

All 35 metric families rendered by `formatPrometheus()` (`src/observability/metrics/prometheus.ts`):

> [!WARNING]
> **Preventing 2x Error Double-Counting:** Pre-startup historical JSONL counts are emitted in `mysql_mcp_tool_errors_total` with `error_type="historical"` alongside live runtime error-type buckets. Filter or exclude `error_type="historical"` when summing live error series if your query combines historical hydration with live breakdowns.

### Tools, Errors, Latency & AI Tokens (9)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `mysql_mcp_tool_calls_total` | counter | `tool` | Total tool calls per MCP tool |
| `mysql_mcp_tool_errors_total` | counter | `tool`, `error_type` | Total tool errors partitioned by tool and error classification (`historical` for hydrated totals) |
| `mysql_mcp_tool_errors_by_category_total` | counter | `tool`, `category` | Total tool errors partitioned by error category |
| `gen_ai_usage_prompt_tokens_total` | counter | `tool` | Total estimated prompt/input tokens per tool |
| `gen_ai_usage_completion_tokens_total` | counter | `tool` | Total estimated completion/output tokens per tool |
| `gen_ai_usage_prompt_tokens_per_call` | gauge | `tool` | Average estimated input tokens per tool call |
| `mysql_mcp_tool_latency_ms_p50` | gauge | `tool` | P50 (median) execution latency in milliseconds |
| `mysql_mcp_tool_latency_ms_p95` | gauge | `tool` | P95 execution latency in milliseconds |
| `mysql_mcp_tool_latency_ms_p99` | gauge | `tool` | P99 execution latency in milliseconds |

### Resources & Schema Cache (6)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `mysql_mcp_resource_reads_total` | counter | `resource` | Total read count per `mysql://*` resource URI |
| `mysql_mcp_resource_read_bytes_total` | counter | `resource` | Cumulative bytes served per `mysql://*` resource URI |
| `mysql_mcp_cache_hits_total` | counter | — | Total schema/metadata cache hits |
| `mysql_mcp_cache_misses_total` | counter | — | Total schema/metadata cache misses |
| `mysql_mcp_cache_items_total` | gauge | — | Current number of cached schema/metadata items |
| `mysql_mcp_cache_evictions_total` | counter | — | Total schema/metadata cache evictions |

### Redis Distributed Rate Limiter (4)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `mysql_mcp_redis_rate_limit_exceeded_total` | counter | — | Code Mode rate-limit rejections enforced by Redis |
| `mysql_mcp_redis_fallback_to_memory_total` | counter | — | Fallback events from Redis to in-memory rate limiting |
| `mysql_mcp_redis_connected` | gauge | — | Whether Redis rate-limiter connection is active (`1` connected, `0` disconnected) |
| `mysql_mcp_redis_lua_eval_latency_p95_ms` | gauge | — | P95 latency of Redis Lua rate-limit script evaluation in milliseconds |

### MySQL Connection Pool (7 — Conditional)

Emitted dynamically whenever `totalSlots > 0 || totalQueries > 0` (live `mysql2` pool or JSONL-hydrated worker pools):

| Metric | Type | Labels | Description |
|---|---|---|---|
| `mysql_mcp_pool_connections_total` | gauge | — | Total connection slots in the MySQL pool |
| `mysql_mcp_pool_utilization_ratio` | gauge | — | Connection pool utilization ratio (`0.0` to `1.0`) |
| `mysql_mcp_pool_connections_active` | gauge | — | Currently active (in-use) connections |
| `mysql_mcp_pool_connections_idle` | gauge | — | Available idle connections |
| `mysql_mcp_pool_connections_waiting` | gauge | — | Queries currently waiting for a pool connection |
| `mysql_mcp_pool_queries_total` | counter | — | Cumulative queries executed through the pool |
| `mysql_mcp_pool_connection_errors_total` | counter | — | Cumulative pool connection errors |

### HTTP Transport & Node.js Runtime (9)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `mysql_mcp_http_errors_total` | counter | `status_code` | HTTP-level error responses before tool dispatch (`401`, `413`, `429`, etc.) |
| `mysql_mcp_http_rx_bytes_total` | counter | — | Cumulative HTTP transport bytes received |
| `mysql_mcp_http_tx_bytes_total` | counter | — | Cumulative HTTP transport bytes sent |
| `nodejs_heap_size_used_bytes` | gauge | — | V8 heap memory currently used in bytes |
| `nodejs_heap_size_total_bytes` | gauge | — | Total V8 heap memory allocated in bytes |
| `nodejs_rss_bytes` | gauge | — | Node.js process Resident Set Size (RSS) in bytes |
| `nodejs_active_requests_total` | gauge | — | Number of active libuv requests (`_getActiveRequests`) |
| `nodejs_active_handles_total` | gauge | — | Number of active libuv handles (`_getActiveHandles`) |
| `mysql_mcp_uptime_seconds` | gauge | — | Server uptime in seconds |

---

## 🤖 OpenTelemetry (`gen_ai.*`), Tokens & `SystemDb` Persistence

### OpenTelemetry API Instrumentation (`tracing.ts` & `otel-instruments.ts`)

`mysql-mcp` imports only `@opentelemetry/api` (scope `"mysql-mcp"`, `src/observability/tracing.ts`) and initializes three `gen_ai.*` instruments in `src/observability/metrics/otel-instruments.ts`:

| Instrument | OTel Type | Unit | Description |
|---|---|---|---|
| `gen_ai.server.request.duration` | Histogram | `s` | MCP tool execution duration (buckets: `0.005`s – `10`s) |
| `gen_ai.server.request.count` | Counter | `{call}` | Total MCP tool call count |
| `gen_ai.server.token.usage` | Counter | `{token}` | Total estimated token usage across MCP tool calls |

When no global `MeterProvider` is registered (for example in default CLI/exporter runs), every OTel call executes as a zero-overhead no-op. Registering an OpenTelemetry Node.js SDK exports all instruments via OTLP (`:4318` HTTP or `:4317` gRPC) using batch processors and W3C `traceparent` / `tracestate` context propagation across HTTP boundaries.

### Token Estimation & `SystemDb` Sidecar

- **Token Estimation**: Input and output payloads use a ~4 bytes/token heuristic recorded into Prometheus (`gen_ai_usage_*`), OpenTelemetry (`gen_ai.server.token.usage`), `mysql://metrics`, and `AuditEntry` (`tokenEstimate`, `completionTokens`).
- **`SystemDb` SQLite Sidecar** (`src/observability/system-db.ts`): Persists durable tables alongside the audit log (`audit_logs`, `metrics_snapshots`, `cache_metrics_snapshots`, `resource_metrics_snapshots`) with an automated **5-minute prune cycle**, working alongside the JSONL incremental delta loader (`src/observability/metrics/historical/`).

---

## 🔍 MCP Observability Resources

Agents can read real-time server diagnostics natively over `stdio` or `http` (see [Resources](Resources)):

| URI | MIME Type | Scope Required | Description |
|---|---|---|---|
| `mysql://metrics` | `application/json` | Public / Read | In-memory summary of tool counts, errors, latency P50/P95/P99, and token usage |
| `mysql://audit` | `application/json` | `admin` (under OAuth) | Last 100 audit entries with token summary, top tools, and backup snapshot stats |
| `mysql://health` | `application/json` | Public / Read | Subscribable health resource (polled every 60s for `resources/subscribe`) |
| `mysql://pool` | `application/json` | Public / Read | Live `mysql2` connection pool slot and queue statistics |
| `mysql://status` | `application/json` | Public / Read | MySQL server global status variables |
| `mysql://performance` | `application/json` | Public / Read | Query latency and `performance_schema` metrics |

Example `mysql://metrics` read flow:

```text
Agent reads mysql://metrics  ──▶  MetricsRegistry.getSummary()  ──▶  JSON payload (calls, p50/p95/p99, tokens)
```

---

## 🔌 Integration Guides

Turnkey, production-ready Docker Compose and dashboard templates live in the repository under [`examples/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples):

- **Basic Single-Node**: [`examples/basic-mysql-datadog/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/basic-mysql-datadog) — Single MySQL + `mysql-mcp-exporter` + Datadog Agent
- **Enterprise HA Cluster**: [`examples/enterprise-ha-mysql/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/enterprise-ha-mysql) — 3-node InnoDB Cluster + MySQL Router + ProxySQL + `mysql-mcp-exporter` + Datadog Agent
- **Full Observability Ecosystem**: [`examples/full-observability-ecosystem/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/full-observability-ecosystem) — Full HA MySQL stack + Prometheus + Grafana + Loki + Grafana Alloy + Dozzle + Adminer + Redis + Datadog
- **Portable Datadog Dashboards**: [`examples/dashboards/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/dashboards) — Importable JSON dashboards for AI Efficiency, Tool Performance, Infrastructure, MySQL Telemetry, Redis Telemetry, Logs, and Server Overview

### Prometheus

`examples/full-observability-ecosystem/config/prometheus/prometheus.yml` scrapes `mysql-mcp-exporter:3000/metrics` (Prometheus on `:9090`; see `examples/full-observability-ecosystem/docker-compose.yml` for pinned image tags). Ensure the target matches `ALLOWED_HOSTS` (`mysql-mcp-exporter,localhost,127.0.0.1`):

```yaml
scrape_configs:
  - job_name: 'mysql-mcp'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['mysql-mcp-exporter:3000']
```

### Grafana

`examples/full-observability-ecosystem/` runs Grafana (`mem_limit: 512m`) on `http://localhost:3001` (`admin` / `admin`) with Prometheus and Loki datasources and **three auto-provisioned dashboards** (`config/grafana/dashboards/`):

- `grafana-dashboard.json` (**MySQL-MCP Token & Tool Metrics**)
- `grafana-ai-dashboard.json` (**MySQL-MCP AI Efficiency**)
- `grafana-logs.json` (**MySQL-MCP Logs (Loki)**)

> [!TIP]
> After upgrading Grafana container versions, perform a hard browser refresh (`Ctrl+Shift+R`) if cached SPA panel chunks show `"Error loading: stat"`.

### Loki & Grafana Alloy (`9p` / WSL2 Hardening)

Grafana Alloy forwards `/var/log/mysql-mcp/mcp-audit.jsonl` to Loki:

- **Strict File Targeting**: Route only `/var/log/mysql-mcp/mcp-audit.jsonl`—never use `*` wildcards that ingest `exporter-audit.jsonl` self-audit noise, and never point external log tailers at `AUDIT_LOG_PATH`.
- **WSL2 `9p` File Watch**: Configure `sync_period = "10s"`, `tail_from_end = true`, and `file_watch { min_poll_frequency = "1s" max_poll_frequency = "5s" }` in `alloy-config.alloy` to prevent rotation re-read loops on `/mnt/c` bind mounts.
- **Loki Memory Caps**: Constrain Loki with `mem_limit: 512m` and `GOMEMLIMIT=400MiB`.

### Datadog (OpenMetrics v2 & Log Ingestion)

The [`examples/dashboards/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/dashboards) directory includes portable JSON templates ready for Datadog UI, API, or `pup` import:
`datadog-dashboard.json`, `datadog-ai-efficiency.json`, `datadog-tool-performance.json`, `datadog-infrastructure.json`, `datadog-logs.json`, `datadog-mysql.json`, and `datadog-redis.json`.

**Datadog Hardening Best Practices:**
- **Single Scrape Source**: Use Docker Autodiscovery v2 labels (`com.datadoghq.ad.*`) OR static `conf.d` files—**never** configure both on the same containerized service.
- **OpenMetrics Settings**: Scrape `http://mysql-mcp-exporter:3000/metrics` (with `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1`), setting integer `timeout: 10`, `max_returned_metrics: 10000`, and `metrics: ["mysql_mcp*", "gen_ai*", "nodejs*"]`.
- **Log Integration**: Tail the physical file path (`/var/log/mysql-mcp/mcp-audit.jsonl` and `agent-issues.jsonl`) via `conf.d/mysql_mcp_logs.d/conf.yaml` (never `AUDIT_LOG_PATH`). Note that `read` tools (e.g., `mysql_read_query`) appear in audit streams only when `--audit-reads` is enabled. On WSL2 `/mnt/c` bind mounts without native Linux `inotify`, restart `datadog-unified` or keep JSONL files inside the WSL2 filesystem if tail handles freeze across rotation.
- **Container & Host Settings**: Set `DD_EXTRA_PERFORMANCE_METRICS: false`, `pid: host`, `cgroup: host` (not `cgroupns_mode: host`), `mem_limit: 1536m`, and `stop_grace_period: 30s` on MySQL Router and ProxySQL containers.
- **MySQL Shell & Counter Suffixes**: Configure `.fill(last)` for discrete status widgets, and query `.count` in Datadog for Prometheus `_total` counters.

### Dozzle & OpenTelemetry Collector

- **Dozzle**: Real-time container log UI (`http://localhost:8080`) configured with a persistent `dozzle-data:/data` volume so UI users and settings survive container recreations.
- **OpenTelemetry Collector**: Accepts OTLP HTTP (`:4318`) from sidecars such as `mysql-router-telemetry` (Bun sidecar polling Router REST `:8443`) and processes `gen_ai.*` metrics with batch processors and W3C `traceparent` headers.

---

## ⚙️ Configuration Reference

| Flag / Setting | Environment Variable | Default | Description |
|---|---|---|---|
| `--metrics-export prometheus` | `MCP_METRICS_EXPORT` | _disabled_ | Enables Prometheus `/metrics` on HTTP transport or standalone stdio listener (`:3000`) |
| `--audit-log <path>` | `AUDIT_LOG_PATH` *(exporter reader only)* | _disabled_ | Write target for JSONL audit + `SystemDb` sidecar (or read path when passed via `AUDIT_LOG_PATH` to `mysql-mcp-exporter`) |
| — | `ALLOWED_HOSTS` | Loopback | Comma-separated Host header allowlist (e.g., `mysql-mcp-exporter,localhost,127.0.0.1`) |
| — | `MCP_ALLOW_UNAUTHENTICATED_HTTP` | `false` (unset) | Opt-in (`1`) required when binding HTTP transport to non-loopback `0.0.0.0` without `--auth-token`/`--oauth-enabled` (e.g., containerized `mysql-mcp-exporter`) |
| `--audit-reads` | — | `false` | Include read-scoped tool calls in the audit trail |
| `--audit-redact` | — | `false` | Redact sensitive input arguments from audit entries |
| `--audit-backup` | — | `false` | Capture pre-mutation DDL snapshots before destructive schema operations |
| `--audit-backup-data` | — | `false` | Include up to `100` sample rows in snapshots (up to `50 MB` limit) |
| `--log-level <level>` | `LOG_LEVEL` | `info` | Runtime log verbosity (`debug`, `info`, `notice`, `warning` / `warn`, `error`, `critical`, `alert`, `emergency`) |
| `--pool-size <n>` | `MYSQL_POOL_SIZE` | `10` | `mysql2` connection pool size reported by pool gauges |
| — | `REDIS_URL` | _disabled_ | Redis endpoint for distributed rate limiting (`mysql_mcp_redis_*` metrics) |
| — | `DD_AGENT_HOST` | — | Datadog Agent host target (e.g., `host.docker.internal` or `datadog-unified`) |

See [Configuration](Configuration) for the complete server reference.

---

## 🔍 Troubleshooting & FAQ

### Why does OpenMetrics fail with `403 Forbidden` when scraping `mysql-mcp-exporter`?
The server rejects unrecognized HTTP `Host` headers to prevent DNS-rebinding attacks. Add the Docker service name to `ALLOWED_HOSTS` (e.g., `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1`).

### Why are my error graphs showing 2x expected counts?
Check whether your query sums all `mysql_mcp_tool_errors_total` series without filtering `error_type`. Historical pre-startup totals re-hydrated from JSONL carry `error_type="historical"`; filter or exclude `error_type="historical"` when aggregating live error categories.

### Why are `mysql_mcp_pool_*` metrics absent at startup?
`formatPrometheus()` emits the 7 connection-pool metrics only once `totalSlots > 0 || totalQueries > 0` (either after the `mysql2` pool initializes/receives traffic or after worker pool stats are loaded from JSONL).

### Why does Loki fill memory or re-read logs on WSL2?
Ensure Grafana Alloy tails strictly `/var/log/mysql-mcp/mcp-audit.jsonl` (not `*`), enable `tail_from_end = true` + `sync_period = "10s"` + `file_watch` (`1s`–`5s`), and constrain Loki with `mem_limit: 512m` and `GOMEMLIMIT=400MiB`.

---

## 🔗 Related Pages

- **[Audit Trail](Audit-Trail)** — 15-field JSONL schema, Split-Path exporter, `SystemDb`, and 8 DDL snapshot tools
- **[Resources](Resources)** — `mysql://metrics`, `mysql://audit`, `mysql://health`, and subscription details
- **[Configuration](Configuration)** — Full CLI flags and environment variable reference
- **[HTTP Transport](HTTP-Transport)** — HTTP endpoints, SSE streaming, and Docker templates
- **[Test Ecosystem](Test-Ecosystem)** — Full multi-node HA MySQL + observability test stack
- **[Capacity Planning](Capacity-Planning)** — Memory sizing, connection pooling, and token budgets
- **[Performance Tuning](Performance-Tuning)** — Query, pool, and caching optimization
