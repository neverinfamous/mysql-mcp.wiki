# MySQL Shell Configuration

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


## 🚀 Value Proposition
Unlock the full potential of your database with our Enterprise-grade MySQL Shell integration. Execute blazing-fast migrations and zero-downtime operations directly from the AI agent. Empower your AI agents with native capabilities to execute complex data operations seamlessly, command your infrastructure securely, enjoy seamless schema management, and access all 241 specialized tools. Maximize efficiency with immense token savings while maintaining a zero-trust architecture.

---

## Accelerate Deployment (Prerequisites)

- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match or be newer than your MySQL Server version

> ⚠️ **Version Mismatch**: MySQL Shell 8.0.x has limited compatibility with MySQL Server 9.x. For best results, ensure your MySQL Shell version matches your server version.

---

## Command Your Shell: Available Tools (10)

| Tool | Description | Parameters |
|------|-------------|------------|
| `mysqlsh_version` | Get MySQL Shell version and installation status | `summary`, `limit`, `compact` |
| `mysqlsh_check_upgrade` | Check server upgrade compatibility | `targetVersion`, `summary`, `limit`, `compact` |
| `mysqlsh_export_table` | Export table to file (CSV, TSV) | `schema`, `table`, `file`, `summary`, `limit`, `compact` |
| `mysqlsh_import_table` | Parallel table import from file. **v2.1:** `updateServerSettings` auto-enables `local_infile` | `file`, `schema`, `table`, `summary`, `limit`, `compact` |
| `mysqlsh_import_json` | Import JSON documents to collection or table | `file`, `schema`, `collection`, `summary`, `limit`, `compact` |
| `mysqlsh_dump_instance` | Dump entire MySQL instance | `outputDir`, `summary`, `limit`, `compact` |
| `mysqlsh_dump_schemas` | Dump selected schemas. **v2.1:** `ddlOnly` dumps only DDL | `schemas`, `outputDir`, `summary`, `limit`, `compact` |
| `mysqlsh_dump_tables` | Dump specific tables. **v2.1:** `all` controls trigger inclusion | `schema`, `tables`, `outputDir`, `summary`, `limit`, `compact` |
| `mysqlsh_load_dump` | Load MySQL Shell dump. **v2.1:** `updateServerSettings` auto-enables `local_infile` | `dumpDir`, `summary`, `limit`, `compact` |
| `mysqlsh_run_script` | Execute JS/Python/SQL script via MySQL Shell | `code`, `language`, `summary`, `limit`, `compact` |

💡 **All tools support token-optimized payloads via optional `summary`, `limit`, and `compact` flags.**

---

## Command Unrestricted Access: Pre-flight Requirements

| Tool | Requirements |
|------|--------------| 
| `mysqlsh_import_json` | Requires X Protocol (port 33060) for collection imports. **v3.0:** NDJSON format only |
| `mysqlsh_load_dump` | Requires `local_infile=ON` in MySQL Server config. Use `updateServerSettings` to auto-enable it for a zero-friction developer experience. |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |

---

## Optimize Your Setup: Setting Up MySQL Shell

### 1. Verify Installation

```bash
mysqlsh --version
# Expected: mysqlsh   Ver 8.0.x for ...
```

### 2. Enable local_infile (for mysqlsh_load_dump)

```sql
SET GLOBAL local_infile = 1;
```

Or add to `my.cnf`:
```ini
[mysqld]
local_infile=ON
```

### 3. Verify X Protocol (for mysqlsh_import_json)

```bash
mysqlsh --uri root@localhost:33060 --sql -e "SELECT 1"
```

---

## Configure Your Environment

| Variable | Default | Description |
|----------|---------|-------------|
| `MYSQLSH_PATH` | `mysqlsh` | Path to MySQL Shell binary |
| `MYSQLSH_WORK_DIR` | Current directory | Working directory for dump/load operations |
| `MYSQLSH_TIMEOUT` | `300000` | Command timeout in milliseconds (5 min) |
| `MYSQL_XPORT` | `33060` | X Protocol port (for `mysqlsh_import_json` and docstore tools) |

> ⚠️ **MySQL Shell commands execute as subprocesses.** Ensure proper file system permissions for dump/load operations, and configure `--allowed-io-roots` to permit sandbox access to your target directories.

---

## Integrate with MCP Configuration

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
        "--transport", "stdio",
        "--mysql", "mysql://user:password@localhost:3306/database",
        "--allowed-io-roots", "C:/temp,/tmp"
      ],
      "env": {
        "MYSQLSH_PATH": "mysqlsh"
      }
    }
  }
}
```

---

## Isolate Workloads: Shell-Only Configuration

If you only want MySQL Shell tools (e.g., for a dedicated backup/migration agent):

```json
{
  "args": [
    "--transport", "stdio",
    "--tool-filter", "shell"
  ]
}
```

This exposes only the 10 MySQL Shell management tools.

---

## Expand Your Knowledge (See Also)

- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Custom tool filtering
- [[Configuration]] - General configuration

---

## Track Innovations (Version History)

### v3.2.2 Updates
- **Enterprise Security**: Implemented OAuth 2.1 validator middleware to secure powerful Shell operations.
- **Improved Testing**: Strengthened anti-hallucination guardrails across coordinator workflows (including strict list_dir requirements and task.md checklists).
- **Token Optimization**: Added `summary`, `limit`, and `compact` flags across tools for reduced token usage.

### v3.0.2 Changes
- **Graceful error handling** — All errors extend `MySQLMcpError` (9 categories) and return an enriched `ErrorResponse` via `formatHandlerError()` (including success, error, code, category, suggestion, and recoverable fields). Never raw MCP exceptions. Errors include a `suggestion` field with remediation guidance and a `recoverable` flag for autonomous healing. These enriched error payloads are strictly enforced by Standard Schema compliant Zod 4 validation boundaries. The result is a Deterministic ErrorResponse Schema (powered by Standard Schema).
- **`mysqlsh_check_upgrade`** — Now returns structured results (`errorCount`, `warningCount`, `noticeCount`, `checksPerformed`, `serverVersion`, `targetVersion`) instead of `{ success: true }`.
- **`mysqlsh_run_script`** — SQL scripts with comments now execute correctly (uses `--file` instead of `-e`).
- **`mysqlsh_export_table`** — JSON format removed; only CSV and TSV are supported by MySQL Shell's `util.exportTable()`.
- **`mysqlsh_import_json`** — Requires NDJSON format (one JSON object per line), not JSON arrays.
- **`mysqlsh_import_table`** — Target tables must have a PRIMARY KEY when importing to InnoDB Cluster environments.
