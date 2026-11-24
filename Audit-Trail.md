# Audit Trail

> **Value Proposition**
> **Enforce uncompromising data governance and zero-trust compliance with automated, high-fidelity audit tracking. Capture precise pre-mutation snapshots to maintain absolute visibility into agent operations, seamlessly balancing autonomous speed with strict organizational security. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

## ⚙️ Mandate Ironclad Compliance & Governance

Enforce strict data governance and streamline enterprise compliance with comprehensive, automated audit tracking. Maintain complete operational visibility across all AI interactions by capturing granular pre-mutation snapshots, seamlessly bridging AI autonomy with rigorous organizational security.

> [!NOTE]
> **Zero-Contention Observability Architecture:** Guarantees massive-scale agent operations achieve peak throughput without ever being bottlenecked by forensic logging I/O.

Configure by passing the following flags during server initialization:

- `--audit-log <path>`: Enables the audit log and specifies the file path (e.g., `--audit-log logs/mcp-audit.jsonl`). Set to `stderr` to stream directly to standard error.
- `--audit-backup`: Enables pre-mutation snapshots for destructive DDL changes.
- `--audit-reads`: Includes read-scope tool calls (like SELECTs) in the audit log.
- `--audit-redact`: Automatically redacts sensitive parameters from the JSONL output.
- `--audit-log-max-size`: Maximum size for the audit log file. Reaching this maximum triggers automatic log rotation (default: 10485760 bytes (10MB)).
- `--audit-backup-data`: Includes the original row data in pre-mutation snapshots (up to a configured byte limit via `--audit-backup-max-size`).
- `--audit-backup-max-size`: Maximum table size in bytes for data capture (default: 52428800 bytes (50MB)).

See the [Configuration](Configuration) guide for all audit options, including size limits and the redaction toggle.

### Exporter Split-Path Architecture

When running the Prometheus metrics exporter in Docker (using the local `mysql-mcp-exporter:1.0.0` build or the remote `writenotenow/mysql-mcp` image), the system enforces strict read/write separation to avoid lock contention. 

The primary IDE application writes continuously to `mcp-audit.jsonl`. The exporter container reads the IDE's audit log via a separate environment variable (`AUDIT_LOG_PATH`), while its internal logs are written to a distinct file (`exporter-audit.jsonl`):

| Variable / Flag | Value | Purpose |
|-----------------|-------|---------|
| `AUDIT_LOG_PATH` | `/var/log/mysql-mcp/mcp-audit.jsonl` | Read-only path to the IDE's live audit JSONL, mounted from your host's local log directory (e.g., `./logs` or `../../logs` depending on your deployment directory) |
| `--audit-log` | `/var/log/mysql-mcp/exporter-audit.jsonl` | Write path for the exporter's own audit events |
| `ALLOWED_HOSTS` | `mysql-mcp-exporter,localhost,127.0.0.1` | Allows Prometheus and Datadog Autodiscovery scrapes against the exporter's Docker service name |

This Exporter Split-Path Architecture separates the **read path** (`AUDIT_LOG_PATH` reading `mcp-audit.jsonl`) from the **write path** (`--audit-log` writing to `exporter-audit.jsonl` for the exporter's own AuditLogger), preventing log rotation race conditions.

### Integrate Observability Pipelines (Datadog & OpenTelemetry)

To integrate the audit log into centralized observability platforms:

- **Datadog Agent:** Configure the agent to tail `mcp-audit.jsonl` (note that WSL2 `9p` bind mounts do not reliably trigger `inotify` across Windows log rotation; restart the agent container if file handles freeze) and avoid duplicate autodiscovery.
- **OpenTelemetry:** Use the OTel Collector `filelog` receiver to ingest, parse, and forward the JSONL structured logs securely.

> [!WARNING]
> When using **Grafana Alloy** to forward audit logs to Loki (`mem_limit: 512m`, `GOMEMLIMIT=400MiB`), route strictly `mcp-audit.jsonl` (never `*` wildcards ingesting `exporter-audit.jsonl`) and configure `tail_from_end = true` with explicit `file_watch { min_poll_frequency = "1s" max_poll_frequency = "5s" }` on WSL2 `9p` bind mounts to prevent rotation re-read loops.

> [!NOTE]
> Each `mysql_execute_code` (Code Mode) invocation is audited as a top-level MCP tool call by `AuditInterceptor`; individual helper calls executed inside the V8 isolate do not emit separate per-helper audit entries.

- **[Resources](Resources)** — `mysql://audit` resource details
- **[Code Mode](Code-Mode)** — Native V8 isolate
- **[Tools](Tools)** — Curated Tool Showcase
- **[Configuration](Configuration)** — Configuration options
