# Audit Trail

`mysql-mcp` includes a production-grade, non-blocking JSONL and SQLite audit logging subsystem (`src/audit/`, `src/observability/system-db.ts`) with optional pre-mutation DDL + sample-data snapshots for destructive MySQL operations. Write, admin, authentication, and DDL tools are always audited when enabled, while `read`-scoped tools are opt-in via `--audit-reads`.

---

## ⚡ Overview & Quick Start

Enable audit logging and optional pre-mutation backups using CLI flags or environment variables:

```bash
# Enable JSONL + SystemDb audit logging
mysql-mcp --audit-log ./logs/mcp-audit.jsonl --mysql mysql://user:pass@localhost:3306/app

# Enable pre-mutation DDL snapshots and include up to 100 sample rows (50 MB max)
mysql-mcp --audit-log ./logs/mcp-audit.jsonl --audit-backup --audit-backup-data

# Also log read-scoped tools (e.g., mysql_read_query) and include unredacted args
mysql-mcp --audit-log ./logs/mcp-audit.jsonl --audit-reads
```

### CLI Flags & Environment Variables

| CLI Flag | Default | Description |
|---|---|---|
| `--audit-log <path>` | _disabled_ | JSONL audit log path (also creates a local `SystemDb` SQLite sidecar), or `stderr` for container streaming |
| `--audit-reads` | `false` | Include read-scoped tool calls in the audit trail |
| `--audit-redact` | `false` | Automatically sanitize/omit sensitive parameters from entries |
| `--audit-log-max-size <bytes>` | `10485760` (10 MB) | Max JSONL log file size before automatic rotation (`0` disables rotation); `AuditLogger` enforces `O_NOFOLLOW`/`lstat` symlink checks and a `48 KiB` JSONL line cap (`32 KiB` args cap) strictly below `TAIL_READ_BYTES` (`64 KiB`) |
| `--audit-backup` | `false` | Capture `.snapshot.json.gz` DDL backups before destructive DDL operations |
| `--audit-backup-data` | `false` | Capture up to `100` sample rows alongside DDL in snapshots |
| `--audit-backup-max-size <bytes>` | `52428800` (50 MB) | Max table size eligible for data capture (oversized tables receive DDL-only snapshots) |

### Container Mode (`--audit-log stderr`)

For Docker and Kubernetes log drivers (Fluentbit, CloudWatch `awslogs`, Splunk), pass `--audit-log stderr` so JSONL events stream directly to standard error without maintaining container disk logs, or mount a shared volume (`-v ./logs:/var/log/mysql-mcp`) when using the Split-Path `mysql-mcp-exporter`.

---

## 📋 Log Entry Schema

Each JSONL line matches the `AuditEntry` interface (`src/audit/types.ts`):

```json
{
  "timestamp": "2026-05-30T14:22:10.412Z",
  "requestId": "75e9f60f-aad0-4519-81db-e0a79a57dd0e",
  "tool": "mysql_drop_table",
  "category": "admin",
  "scope": "admin",
  "user": "dba@example.com",
  "scopes": ["read", "write", "admin"],
  "durationMs": 18,
  "success": true,
  "status": "info",
  "backup": "snapshots/orders_2026-05-30T14-22-10.snapshot.json.gz",
  "tokenEstimate": 14,
  "completionTokens": 68
}
```

### Field Reference (15 Fields)

| Field | Type | Description |
|---|---|---|
| `timestamp` | `string` | ISO 8601 UTC timestamp of the tool execution |
| `requestId` | `string` | Correlation ID from `RequestContext.requestId` |
| `tool` | `string` | MCP tool name (e.g., `mysql_write_query`, `mysql_execute_code`) |
| `category` | `'read' \| 'write' \| 'admin' \| 'auth' \| 'error' \| 'resource'` | Category of the audited operation |
| `scope` | `string` | OAuth scope required for this tool |
| `user` | `string \| null` | Authenticated OAuth `sub` claim, or `null` when OAuth is unconfigured |
| `scopes` | `string[]` | Granted OAuth scopes on the caller token |
| `durationMs` | `number` | Execution duration in milliseconds |
| `success` | `boolean` | Whether execution succeeded |
| `status` | `'error' \| 'info' \| undefined` | Severity mapping field for Datadog log pipelines |
| `error` | `string?` | Sanitized error message when `success === false` |
| `args` | `object?` | Sanitized tool input arguments (omitted when `redact: true`) |
| `backup` | `string?` | Relative path to `.snapshot.json.gz` pre-mutation backup (when `--audit-backup` is enabled) |
| `tokenEstimate` | `number?` | Estimated prompt/input tokens (~4 bytes per token) |
| `completionTokens` | `number?` | Estimated completion/output tokens (~4 bytes per token) |

---

## 🎯 Scope Logging Matrix

| Operation / Scope | Examples | Logged? | Notes |
|---|---|---|---|
| **`write`** | `mysql_write_query`, `mysql_conditional_update`, `mysql_json_insert`, `mysql_json_update`, data mutations | ✅ Always | Always captured with timing, identity, and tokens |
| **`admin`** | `mysql_drop_table`, `mysql_drop_schema`, `mysql_repair_table`, `mysql_audit_restore_backup` | ✅ Always | Destructive DDL operations also trigger pre-mutation snapshots when `--audit-backup` is enabled |
| **`auth` / `error`** | Auth failures and server errors | ✅ Always | Recorded with sanitized error context and `status: "error"` |
| **`codemode`** | `mysql_execute_code` | ✅ Top-level + helpers | Each `mysql_execute_code` call and every underlying `mysql.<group>.<method>()` helper call inside the V8 isolate flows through `AuditInterceptor` with effective resolved scope |
| **`read`** | `mysql_read_query`, `mysql_explain`, read resources | ⚡ Opt-in (`--audit-reads`) | Disabled by default to keep audit logs focused and compact |

---

## 🔎 Inspecting Audit Logs

### 1. `mysql://audit` MCP Resource

When audit logging is active, agents with the `admin` scope (under OAuth) can read `mysql://audit` (`application/json`). It returns the **100 most recent entries**, top-5 tools, aggregate error/token counts, and backup snapshot statistics:

```json
{
  "summary": {
    "entries": 42,
    "errors": 1,
    "tokenEstimate": 4820,
    "topTools": [{ "name": "mysql_write_query", "count": 18 }]
  },
  "recent": []
}
```

### 2. `mysql_audit_search` Tool

Query and filter historical audit entries directly via the `mysql_audit_search` tool (in the `admin` tool group; requires at least one filter parameter):

| Parameter | Type | Default | Description |
|---|---|---|---|
| `search` (aliases: `query`, `sql`) | `string` | — | Fuzzy text search across `tool`, `category`, `error`, and `args` |
| `tool` | `string` | — | Filter by exact MCP tool name |
| `category` | `string` | — | Filter by category (`read`, `write`, `admin`, etc.) |
| `success` | `boolean` | — | Filter by execution outcome |
| `requestId` | `string` | — | Filter by exact `requestId` |
| `fromTimestamp` / `toTimestamp` | ISO 8601 string | — | Time-window bounds |
| `limit` | `integer` (`1`–`100`) | `5` | Maximum results to return |
| `offset` | `integer` (`>= 0`) | `0` | Pagination offset |

---

## 💾 Storage, Rotation & Split-Path Exporter Architecture

`AuditLogger` (`src/audit/logger.ts`) uses an async-buffered writer (`50`-entry high-water mark, `100ms` flush interval, `64 KB` bounded tail-read) paired with an isolated SQLite retry queue (`MAX_SQLITE_RETRY_LINES = 500`):

- **Size-Based JSONL Rotation**: Automatically rotates when the JSONL log reaches `10 MB` (`DEFAULT_AUDIT_LOG_MAX_SIZE_BYTES`, configurable via `--audit-log-max-size`).
- **`SystemDb` Sidecar** (`src/observability/system-db.ts`): Persists structured rows into SQLite `audit_logs` alongside `metrics_snapshots`, `cache_metrics_snapshots`, and `resource_metrics_snapshots` with an automated 5-minute prune cycle.
- **Exporter Split-Path Architecture**: Separates host/IDE write I/O from Docker Prometheus export to prevent file-lock and log-rotation race conditions:

| Variable / Flag | Value | Purpose |
|---|---|---|
| `AUDIT_LOG_PATH` | `/var/log/mysql-mcp/mcp-audit.jsonl` | Read-only path to the primary server's live audit JSONL mounted into `mysql-mcp-exporter` |
| `--audit-log` (on exporter) | `/var/log/mysql-mcp/exporter-audit.jsonl` | Separate write path for the exporter's own audit events |
| `ALLOWED_HOSTS` | `mysql-mcp-exporter,localhost,127.0.0.1` | Permits Prometheus & Datadog Autodiscovery scrapes against the exporter's Docker service name |

> [!WARNING]
> Never use `AUDIT_LOG_PATH` to configure Datadog, Grafana Alloy, or OpenTelemetry log tailing—point external log collectors strictly at the physical file path (`/var/log/mysql-mcp/mcp-audit.jsonl`). On Grafana Alloy + WSL2 `/mnt/c` (`9p`), avoid `*` wildcards and set `sync_period = "10s"`, `tail_from_end = true`, and `file_watch { min_poll_frequency = "1s" max_poll_frequency = "5s" }` (`mem_limit: 512m`, `GOMEMLIMIT=400MiB` on Loki).

---

## 🛡️ Pre-Mutation DDL Snapshots & Recovery

When `--audit-backup` is enabled, `BackupManager` automatically captures compressed `.snapshot.json.gz` schema backups (legacy `.snapshot.json` also supported) before destructive tools execute. Adding `--audit-backup-data` also exports up to **`100` sample rows** (`MAX_SAMPLE_ROWS`) unless the table exceeds **`50 MB`** (`DEFAULT_MAX_DATA_SIZE_BYTES`), in which case a DDL-only snapshot is stored with `dataSkipped: true`. Default retention limits clean snapshots beyond **`30` days** or **`1,000` files**.

### Snapshotted DDL Tools (8)

| Tool | Target Captured | Backup Scope |
|---|---|---|
| `mysql_drop_table` | Table `CREATE TABLE` DDL (+ optional sample rows) | `table` / `database` |
| `mysql_optimize_table` | Table `CREATE TABLE` DDL (+ optional sample rows) | `table` / `database` |
| `mysql_repair_table` | Table `CREATE TABLE` DDL (+ optional sample rows) | `table` / `database` |
| `mysql_import_data` | Destination table DDL (+ pre-import sample rows) | `table` / `database` |
| `mysql_drop_schema` | Schema definition and database objects | `schema` / `database` |
| `mysql_drop_view` | View `CREATE VIEW` DDL | `view` / `schema` |
| `mysql_drop_partition` | Partitioned table DDL (+ sample rows) | `table` / `database` |
| `mysql_doc_drop_collection` | Document Store collection table DDL (+ sample docs) | `collection` / `database` |

### Audit & Backup Management Tools (4)

| Tool | Required Scope | Group | Description |
|---|---|---|---|
| `mysql_audit_search` | `admin` | `admin` | Search and filter structured audit history (default `limit: 5`) |
| `mysql_audit_list_backups` | `read` | `backup` | List up to latest snapshots (filter optionally by `table`) |
| `mysql_audit_diff_backup` | `read` | `backup` | Compare a snapshot against live database DDL (requires `.snapshot.json.gz` `filename`) |
| `mysql_audit_restore_backup` | `admin` | `backup` | Restore DDL (and optional `includeData: true`) from `filename`; supports `dryRun: true` preview |

---

## 🚀 Log Shipping & Audit Identity

### Log Shipping Integrations

| Platform | Collection Method | Notes |
|---|---|---|
| **Datadog** | Custom file integration (`conf.d/mysql_mcp_logs.d/conf.yaml`) or `com.datadoghq.ad.logs` | Point directly to `/var/log/mysql-mcp/mcp-audit.jsonl`; restart Datadog container if WSL2 `9p` handles freeze on rotation; avoid duplicate AD |
| **Grafana Loki** | Grafana Alloy (`examples/full-observability-ecosystem/config/alloy/alloy-config.alloy`) | Configure `tail_from_end = true` + `file_watch` and match strictly `mcp-audit.jsonl` |
| **OpenTelemetry** | OTel Collector `filelog` receiver | Ingest JSONL directly from physical path |
| **Elastic / ELK** | Filebeat JSONL input | Parse ISO `timestamp`, `tool`, `status`, and `durationMs` |
| **Splunk / CloudWatch / Fluentd** | HEC, `awslogs` (`stderr`), or `tail` + `json` parser | Native structured JSON ingestion |

### OAuth 2.1 Identity Attribution

When OAuth 2.1 is active (see [OAuth 2.1](OAuth)), every `AuditEntry` records the caller's `user` (`claims.sub`) and granted `scopes` array alongside `requestId`, giving teams a tamper-evident identity trail across direct tools and Code Mode executions.

---

## 🔗 Related Pages

- **[Observability & Telemetry](Observability)** — Full 35-metric Prometheus reference, OTel, Grafana, Loki, and Datadog setup
- **[OAuth 2.1](OAuth)** — Scope definitions (`read`, `write`, `admin`) and token enforcement
- **[Resources](Resources)** — `mysql://audit`, `mysql://metrics`, and `mysql://health` details
- **[Configuration](Configuration)** — Complete CLI flags and environment variables
- **[HTTP Transport](HTTP-Transport)** — Container HTTP deployment and `/metrics`
- **[Code Mode](Code-Mode)** — V8 isolate architecture and audit boundary
