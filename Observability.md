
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

The container reads the live `mcp-audit.jsonl` written by the MCP server, and must be configured to output its own audit events to a separate file (e.g., `--audit-log /var/log/mysql-mcp/exporter-audit.jsonl`). The `AUDIT_LOG_PATH` environment variable must also be explicitly set in the container (`/var/log/mysql-mcp/mcp-audit.jsonl`) so it knows where to find the MCP server's live JSONL file. For Datadog ingestion, ensure the volume containing this file is mounted into the Datadog agent and configured via a custom `conf.yaml` to tail the JSONL file.

Metrics exposed include:
- **Tool Invocations**: `mysql_mcp_tool_calls_total{tool}` (counter).
- **Tool Errors**: `mysql_mcp_tool_errors_total{tool,error_type}` and `mysql_mcp_errors_by_category_total{category}` (counters).
- **Token Estimation (GenAI Semantic Conventions)**: `gen_ai_usage_prompt_tokens_total{tool}`, `gen_ai_usage_completion_tokens_total{tool}`, and `gen_ai_usage_prompt_tokens_per_call{tool}` (plus OTel instruments `gen_ai.server.request.duration`, `gen_ai.server.request.count`, and `gen_ai.server.token.usage`).
- **Latency Percentiles**: `mysql_mcp_tool_latency_ms_p50{tool}`, `mysql_mcp_tool_latency_ms_p95{tool}`, and `mysql_mcp_tool_latency_ms_p99{tool}` (gauges).
- **Connection Pool**: `mysql_mcp_pool_total_connections`, `mysql_mcp_pool_active_connections`, `mysql_mcp_pool_idle_connections`, and `mysql_mcp_pool_waiting_requests`.
- **Resource Reads**: `mysql_mcp_resource_reads_total{uri}` (counter).
- **Cache Efficiency**: `mysql_mcp_cache_hits_total`, `mysql_mcp_cache_misses_total`, `mysql_mcp_cache_size`, and `mysql_mcp_cache_invalidations_total`.
- **Rate Limiter Health**: `mysql_mcp_rate_limit_allowed_total`, `mysql_mcp_rate_limit_rejected_total`, and `mysql_mcp_rate_limit_redis_errors_total`.
- **Transport & Server Health**: `mysql_mcp_http_errors_total{status}`, `mysql_mcp_uptime_seconds`, and Node.js heap/RSS gauges.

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

When configuring Grafana Alloy and Datadog to collect logs, enforce strict routing separation:
- **Grafana Alloy -> Loki**: Route `/var/log/mysql-mcp/mcp-audit.jsonl` strictly to Loki (do NOT use `*` wildcards that would also ingest `exporter-audit.jsonl`).
- **Datadog `mysql_mcp_logs.d`**: Mount `/var/log/mysql-mcp/` so Datadog tails `mcp-audit.jsonl`, `exporter-audit.jsonl`, and `agent-issues.jsonl` with distinct `service`/`log_type` tags.

---

## OpenTelemetry Guidelines

When implementing OpenTelemetry (OTel), adhere to the following tracing and instrumentation guidelines:
- **Semantic Conventions**: Use the standard `gen_ai.*` semantic conventions for all LLM and agentic tracing.
- **Trace Propagation**: Ensure standard `traceparent` and `tracestate` headers are propagated across all service boundaries.
- **OTLP Exporters**: Configure OTLP exporters over gRPC (4317) or HTTP (4318) using standard environment variables (e.g., `OTEL_TRACES_EXPORTER=otlp`) for optimal performance.
- **Batch Processors**: Always use batch span processors to aggregate telemetry data before export, reducing network overhead.

---

## Enable Datadog Telemetry

For observability, the project's source repository integrates with Datadog (`gcr.io/datadoghq/agent:7.85.5`). This includes:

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
- **WSL2 Resource Limits**: In WSL2 environments, enforce strict container limits (e.g., `mem_limit: 1536m`, `stop_grace_period: 30s`, `timeout: 10s` for healthchecks).
- **Performance Metrics**: Set `DD_EXTRA_PERFORMANCE_METRICS: false` to avoid high ingestion overhead from deprecated system profiling metrics.
- **OpenMetrics Integrations**: Enable OpenMetrics scraping for Prometheus endpoints to seamlessly ingest custom telemetry.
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

- **Basic Template:** A lightweight, single-node MySQL (`mysql:9.7.1`) setup with `mysql-mcp-exporter` and Datadog Agent (`7.85.5`).
- **Enterprise HA Template:** A highly-available InnoDB Cluster with MySQL Router (`9.7.1`), ProxySQL (`3.0.12`), `mysql-mcp-exporter`, and Datadog Agent.
- **Full Observability Ecosystem:** The complete open-source observability stack (Prometheus `v3.16.0`, Grafana `13.3.1`, Loki `3.7.10`, Alloy `v1.22.0`, Dozzle `v11.4.3`, Adminer `5.5.1`, Redis `7.4.12`) along with Datadog integrations and the enterprise MySQL architecture.

See the README files in those directories for quick start instructions.

## Stack Resilience

All observability containers (including Prometheus, Grafana Alloy, Exporter, and Datadog) are configured with `restart: unless-stopped` to gracefully survive host laptop reboots and Docker daemon restarts without manual intervention.

---

*Configuration*: End-users should start with the templates in the `examples/` directory. The internal development test server configures the `datadog-unified` agent via `docker-compose.yml` in the `test-server/infrastructure` directory.

## Monitor Logs with Dozzle

Streamline container log analysis and easily view and search container logs in real-time using Dozzle (`amir20/dozzle:v11.4.3`), included in the ecosystem with a persistent `dozzle-data:/data` volume so optional UI user/login settings survive container recreations.
- **Access**: When running the test infrastructure, Dozzle is available at `http://localhost:8080`.

---

## Explore Related Topics

- [Tools](Tools)
- [Resources](Resources)
- [Audit Trail](Audit-Trail)

