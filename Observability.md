
# Enterprise Observability & Telemetry


> **Value Proposition**
> **Gain clear visibility into mission-critical AI operations with continuous real-time telemetry. Implement a robust dual-pillar observability architecture using observability platforms like Prometheus, Grafana, and Datadog for minimal-overhead metrics export and comprehensive diagnostic auditing to monitor, measure, and securely optimize agent actions at scale.** [Read the full value proposition](Home).



---

## Establish Visibility

Establish a comprehensive operational baseline to ensure peak reliability and transparent operations. Clearly distinguish between the two complementary pillars of the observability architecture:

- **MCP Resources:** These are robust database-specific endpoints seamlessly exposed to the AI agent. Examples include `mysql://schema`, `mysql://insights`, `mysql://performance`, and `mysql://metrics`. They also include `mysql://sysschema` for comprehensive wait events and I/O summaries. They empower the AI to proactively evaluate database state, performance metrics, and schema definitions with comprehensive clarity. See [Resources](Resources) for more details.
- **System Telemetry:** This refers to passive metrics and logs. The server exports these to external monitoring tools. Examples include Prometheus, Grafana, and Datadog. This page focuses on setting up and using System Telemetry.

---

## Configure Server Logging

The server outputs structured internal logs based on the configured log level. Set this via the `--log-level` flag or by using the `LOG_LEVEL` environment variable.

> [!NOTE]
> The `LOG_LEVEL` environment variable does not use the `MCP_` prefix. This is also true for other system configuration variables like `MYSQL_POOL_SIZE` and `PROXYSQL_HOST`.

Supported levels:
- `debug`: Verbose output, including payload serialization sizes and internal function traces.
- `info`: (Default) Standard operational logs, startup events, and significant connection lifecycle events.
- `warn`: Recoverable errors or deprecation warnings.
- `error`: Critical failures and unhandled exceptions.

> [!TIP]
> **Forensic Audit Logging**: Administrators may require complete forensic JSONL logging. This includes all queries, mutations, and Code Mode executions. If so, configure the Audit Subsystem. See [Audit Trail](Audit-Trail) for detailed setup instructions.

---

## Export Prometheus Metrics

The server exports Prometheus metrics via the `/metrics` endpoint. 

> [!IMPORTANT]
> **Transport Behavior**: The `/metrics` endpoint is natively exposed via the MCP streamable HTTP transport (`--transport http` / `NodeStreamableHTTPServerTransport`).

### 1. Native Export (Single Instance)

To enable the native metrics endpoint, pass the `--metrics-export prometheus` flag or set `MCP_METRICS_EXPORT=prometheus`. 

When running the MCP server directly, this enables native Prometheus metrics. The transport behavior dictates how this is exposed:
- **HTTP Transport**: The `/metrics` endpoint is natively exposed via the primary HTTP server port.
- **Stdio Transport**: Passing `--metrics-export prometheus` will automatically spin up a standalone background HTTP server on port 3000 strictly to expose these metrics.

### 2. Aggregated Export (Multi-Agent/Distributed)

When running multiple agents or distributed deployments, it is recommended to use the dedicated `mysql-mcp-exporter` container to aggregate telemetry and prevent port conflicts. Note: The metrics server and exporter share a single process. This consolidated architecture avoids port contention by multiplexing both services over a single port (3000). To prevent port 3000 contention, native metrics export (`--metrics-export`) must be explicitly disabled on the primary MCP server when running the standalone multiplexed exporter on the same host.

The container reads the live `mcp-audit.jsonl` written by the MCP server, and must be configured to output its own audit events to a separate file (e.g., `--audit-log /var/log/mysql-mcp/exporter-audit.jsonl`). Set `AUDIT_LOG_PATH=/var/log/mysql-mcp/mcp-audit.jsonl` so it knows where to find the live JSONL file, and set `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1` so Prometheus and Datadog Autodiscovery scrapes pass DNS-rebinding `Host` header validation (targeting `http://mysql-mcp-exporter:3000/metrics`, never `%%host%%`). For Datadog ingestion, ensure the volume containing this file is mounted into the Datadog agent and configured via a custom `conf.yaml` to tail the JSONL file.

Metrics exposed include:
- **Tool Invocations**: `mysql_mcp_tool_calls_total{tool}` (counter).
- **Tool Errors**: `mysql_mcp_tool_errors_total{tool,error_type}` and `mysql_mcp_tool_errors_by_category_total{tool,category}` (counters). *(Note: `error_type="historical"` aggregates pre-startup JSONL totals; exclude `error_type="historical"` when summing per-error-type series to avoid 2x counting.)*
- **Token Estimation (GenAI Semantic Conventions)**: `gen_ai_usage_prompt_tokens_total{tool}`, `gen_ai_usage_completion_tokens_total{tool}`, and `gen_ai_usage_prompt_tokens_per_call{tool}` (plus OTel instruments `gen_ai.server.request.duration`, `gen_ai.server.request.count`, and `gen_ai.server.token.usage`).
- **Latency Percentiles**: `mysql_mcp_tool_latency_ms_p50{tool}`, `mysql_mcp_tool_latency_ms_p95{tool}`, and `mysql_mcp_tool_latency_ms_p99{tool}` (gauges).
- **Connection Pool** *(emitted when pool slots or queries > 0)*: `mysql_mcp_pool_connections_total`, `mysql_mcp_pool_utilization_ratio`, `mysql_mcp_pool_connections_active`, `mysql_mcp_pool_connections_idle`, `mysql_mcp_pool_connections_waiting` (gauges), plus `mysql_mcp_pool_queries_total` and `mysql_mcp_pool_connection_errors_total` (counters).
- **Resource Reads**: `mysql_mcp_resource_reads_total{resource}` and `mysql_mcp_resource_read_bytes_total{resource}` (counters).
- **Cache Efficiency**: `mysql_mcp_cache_hits_total`, `mysql_mcp_cache_misses_total` (counters), `mysql_mcp_cache_items_total` (gauge), and `mysql_mcp_cache_evictions_total` (counter).
- **Redis Rate Limiter Health**: `mysql_mcp_redis_rate_limit_exceeded_total`, `mysql_mcp_redis_fallback_to_memory_total` (counters), `mysql_mcp_redis_connected`, and `mysql_mcp_redis_lua_eval_latency_p95_ms` (gauges).
- **Transport & Server Health**: `mysql_mcp_http_errors_total{status_code}`, `mysql_mcp_http_rx_bytes_total`, `mysql_mcp_http_tx_bytes_total` (counters), `mysql_mcp_uptime_seconds` (gauge), and Node.js runtime gauges (`nodejs_heap_size_used_bytes`, `nodejs_heap_size_total_bytes`, `nodejs_rss_bytes`, `nodejs_active_requests_total`, `nodejs_active_handles_total`).

To verify the exporter is running correctly, use the following healthcheck:
```yaml
test: ["CMD", "wget", "--spider", "-q", "http://127.0.0.1:3000/metrics"]
```

---

## Visualize with Grafana

Transform raw telemetry into actionable insights. The project's source repository includes pre-configured Grafana dashboards (`grafana/grafana:13.3.1`) for both metrics and logs.

- **Metrics**: Visualizes Prometheus (`prom/prometheus:v3.16.0`) metrics exposing `mysql-mcp` tool usage, `gen_ai.*` token consumption, latencies, and resource reads.
- **Logs**: The **MySQL-MCP Logs (Loki)** dashboard visualizes the structured `mcp-audit.jsonl` stream in Loki (`grafana/loki:3.7.10`), aggregated natively by **Grafana Alloy** (`grafana/alloy:v1.22.0`).
- **Location**: The JSON definitions for the dashboards are located in the `examples/full-observability-ecosystem/config/grafana/dashboards/` directory.
- **Access**: Run the full ecosystem via `docker compose up -d` from the `examples/full-observability-ecosystem` directory. Grafana is then available at `http://localhost:3001` (login: `admin` / `admin`). The dashboards are pre-loaded. *(Note: After upgrading Grafana container versions, perform a browser hard refresh `Ctrl+Shift+R` if cached SPA panel chunks return `Error loading: stat`.)*

## Token & Tool Metrics
![Grafana Core Dashboard](assets/grafana-dashboard.png)

## AI Efficiency
![Grafana AI Efficiency Dashboard](assets/grafana-ai-dashboard.png)

## MySQL-MCP Logs (Loki)
![Grafana Logs Dashboard](assets/grafana-logs.png)

## Grafana Alloy & Datadog Log Routing

When configuring Grafana Alloy and Datadog to collect logs, enforce strict routing separation and WSL2 `9p` hardening:
- **Grafana Alloy -> Loki**: Route `/var/log/mysql-mcp/mcp-audit.jsonl` strictly to Loki (do NOT use `*` wildcards that would also ingest `exporter-audit.jsonl`). Set `sync_period = "10s"`, `tail_from_end = true`, and explicit `file_watch { min_poll_frequency = "1s" max_poll_frequency = "5s" }` to avoid rotation re-read loops across `/mnt/c` bind mounts, and give Loki `mem_limit: 512m` + `GOMEMLIMIT=400MiB` (`healthcheck: { disable: true }`).
- **Datadog `mysql_mcp_logs.d`**: Mount `/var/log/mysql-mcp/` so Datadog tails `mcp-audit.jsonl` and `agent-issues.jsonl` with distinct `service`/`log_type` tags (omitting exporter self-audit noise).

---

## OpenTelemetry Guidelines

When implementing OpenTelemetry (OTel), adhere to the following tracing and instrumentation guidelines:
- **Semantic Conventions**: Use the standard `gen_ai.*` semantic conventions for all LLM and agentic tracing.
- **Trace Propagation**: Ensure standard `traceparent` and `tracestate` headers are propagated across all service boundaries.
- **OTLP Exporters**: Configure OTLP exporters over gRPC (4317) or HTTP (4318) using standard environment variables (e.g., `OTEL_TRACES_EXPORTER=otlp`) for optimal performance.
- **Batch Processors**: Always use batch span processors to aggregate telemetry data before export, reducing network overhead.

---

## Enable Datadog Telemetry

For observability, the project's source repository integrates with Datadog (`gcr.io/datadoghq/agent:7.86.0`). This includes:

- **Autodiscovery**: The Datadog Agent automatically discovers and monitors all containers.
- **eBPF System Probe**: Captures deep kernel-level network performance metrics.
- **APM Tracing**: Enabled for application containers to trace requests across boundaries.
- **Live Processes**: Tracks host and container processes.
- **Custom Dashboards**: Pre-configured dashboards for Token and Tool Metrics, AI Efficiency, MySQL Cluster Telemetry, Redis Telemetry, Agent Execution Telemetry, Infrastructure Telemetry, and Logs (including the live **MySQL-MCP Audit Log** stream) reside in the [`examples/dashboards/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/dashboards) directory.

> [!NOTE]
> **Audit Log Configuration**: The Audit Log widget dynamically queries `source:mysql_mcp log_type:mcp_audit` to capture detailed agent activity. By default, `mysql-mcp` intelligently omits `read` scope tool payloads (like `mysql_read_query`) to protect sensitive enterprise data and optimize bandwidth. To actively stream read queries into Datadog, simply append the `--audit-reads` argument to the server's args array in the MCP client configuration file.

> [!NOTE]
> **MySQL Shell Status Widget**: The `MySQL Shell Status` widget specifies `.fill(last)` behavior to ensure continuous visibility of the shell's operational state between discrete execution events.

> [!NOTE]
> **WSL2 UDP Routing**: To route UDP telemetry across the Windows-WSL boundary, use `wsl bash -c "nc -u ..."` to bridge the UDP packets.

## Datadog Configuration Hardening

To ensure a resilient and accurate Datadog deployment, apply the following configuration hardening measures:
- **CLI Authentication**: Use standard API/APP keys or the `pup` / `datadog-ci` CLI to securely authenticate Datadog without exposing raw keys in logs.
- **WSL2 Resource Limits**: In WSL2 environments, enforce strict container limits (`mem_limit: 1536m` for Datadog, `mem_limit: 512m` for Grafana, `mem_limit: 512m` + `GOMEMLIMIT=400MiB` for Loki, `stop_grace_period: 30s`, `timeout: 10` on OpenMetrics checks, `max_returned_metrics: 10000`, `metrics: ["mysql_mcp*", "gen_ai*", "nodejs*"]`).
- **Performance Metrics**: Set `DD_EXTRA_PERFORMANCE_METRICS: false` to avoid high ingestion overhead from deprecated system profiling metrics, and anchor `DD_CONTAINER_EXCLUDE` if co-located satellite stacks run on the same Docker daemon.
- **OpenMetrics Integrations**: Enable OpenMetrics v2 scraping against the stable Docker service URL (`http://mysql-mcp-exporter:3000/metrics`, paired with `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1`).
- **Inotify Log Tailing & WSL2 Warning**: While `inotify` is recommended for native Linux environments, volume bind-mounts from Windows to WSL2 do not trigger inotify events over the 9P filesystem. In mixed host environments, run the server inside WSL2 or restart the Datadog Agent container (`docker restart datadog-unified`) if file modification events freeze.
- **Duplicate Autodiscovery Anti-Pattern**: NEVER combine static `conf.yaml` check files with Docker Autodiscovery labels (`com.datadoghq.ad.*`) for containerized services; reserve static `conf.yaml` strictly for host-level checks to prevent duplicate check runs.

## Token & Tool Metrics
![Datadog Core Dashboard](assets/datadog-dashboard.png)

## AI Efficiency
![Datadog AI Efficiency Dashboard](assets/datadog-ai-dashboard.png)

## MySQL Cluster Telemetry
![Datadog MySQL Telemetry Dashboard](assets/datadog-mysql.png)

## Redis Telemetry
![Datadog Redis Telemetry Dashboard](assets/datadog-redis.png)

## Infrastructure Templates

Production-ready Docker Compose templates are provided in the [`examples/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples) directory of the repository. These templates include full Datadog observability out-of-the-box:

- **Basic Template:** A lightweight, single-node MySQL (`mysql:9.7.1`) setup with `mysql-mcp-exporter` and Datadog Agent (`7.86.0`).
- **Enterprise HA Template:** A highly-available InnoDB Cluster with MySQL Router (`9.7.1`), ProxySQL (`3.0.12`), `mysql-mcp-exporter`, and Datadog Agent (`7.86.0`).
- **Full Observability Ecosystem:** The complete open-source observability stack (Prometheus `v3.16.0`, Grafana `13.3.1`, Loki `3.7.10`, Alloy `v1.22.0`, Dozzle `v11.5.0`, Adminer `5.5.1`, Redis `8.12.0`) along with Datadog integrations and the enterprise MySQL architecture.

See the README files in those directories for quick start instructions.

## Stack Resilience

All observability containers (including Prometheus, Grafana Alloy, Exporter, and Datadog) are configured with `restart: unless-stopped` to gracefully survive host laptop reboots and Docker daemon restarts without manual intervention.

---

*Configuration*: End-users should start with the templates in the `examples/` directory. The internal development test server configures the `datadog-unified` agent via `docker-compose.yml` in the `test-server/infrastructure` directory.

## Monitor Logs with Dozzle

Streamline container log analysis and easily view and search container logs in real-time using Dozzle (`amir20/dozzle:v11.5.0`), included in the ecosystem with a persistent `dozzle-data:/data` volume so optional UI user/login settings survive container recreations.
- **Access**: When running the test infrastructure, Dozzle is available at `http://localhost:8080`.

---

## Explore Related Topics

- [Tools](Tools)
- [Resources](Resources)
- [Audit Trail](Audit-Trail)

