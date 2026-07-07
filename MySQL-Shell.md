# MySQL Shell

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)

![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)

![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)

![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 💎 Enterprise-Grade Value Proposition

- **Maximize AI Context Windows**: Transform complex database workflows via Code Mode, unlocking up to 90% token efficiency.
- **Accelerate Agent Deployments**: Build autonomous AI integrations instantly with zero-trust telemetry and strict boundaries.
- **Unleash Autonomous Operations**: Equip intelligent agents with granular, schema-enforced database capabilities.
- **Scale Without Bottlenecks**: Sustain high-throughput agent swarms with robust, enterprise-grade connection pooling.
- **Secure Every Transaction**: Fortify your infrastructure with native OAuth 2.1 authentication and sandboxed execution.

---
## Check Prerequisites

- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match your MySQL Server version
> ⚠️
 **Version Mismatch**: Ensure your Shell version matches your server version.
---
## Browse Available Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `mysqlsh_version` | Get MySQL Shell version and installation status | `summary`, `limit`, `compact` |
| `mysqlsh_check_upgrade` | Check server upgrade compatibility | `targetVersion`, `summary`, `limit`, `compact` |
| `mysqlsh_export_table` | Export table to file (CSV, TSV) | `schema`, `table`, `file`, `summary`, `limit`, `compact` |
| `mysqlsh_import_table` | Parallel table import from file. | `file`, `schema`, `table`, `updateServerSettings`, `summary`, `limit`, `compact` |
| `mysqlsh_import_json` | Import JSON documents to collection or table | `file`, `schema`, `collection`, `summary`, `limit`, `compact` |
| `mysqlsh_dump_instance` | Dump entire MySQL instance | `outputDir`, `ddlOnly`, `summary`, `limit`, `compact` |
| `mysqlsh_dump_schemas` | Dump selected schemas. `ddlOnly` dumps only DDL | `schemas`, `outputDir`, `ddlOnly`, `summary`, `limit`, `compact` |
| `mysqlsh_dump_tables` | Dump specific tables. `all` controls trigger inclusion | `schema`, `tables`, `outputDir`, `all`, `summary`, `limit`, `compact` |
| `mysqlsh_load_dump` | Load MySQL Shell dump. | `dumpDir`, `updateServerSettings`, `summary`, `limit`, `compact` |
| `mysqlsh_run_script` | Execute JS/Python/SQL script via MySQL Shell | `code`, `language`, `summary`, `limit`, `compact` |

💡 **All tools support token-optimized payloads via optional `summary`, `limit`, and `compact` flags.**
---
## Review Pre-flight Requirements

| Tool | Requirements |
|------|--------------|
| `mysqlsh_import_json` | Requires X Protocol (port 33060) for collection imports. NDJSON format only |
| `mysqlsh_import_table` | Requires target tables to have a PRIMARY KEY when importing to InnoDB Cluster |
| `mysqlsh_load_dump` / `mysqlsh_import_table` | Requires `local_infile=ON` in MySQL Server config. Use `updateServerSettings` to auto-enable it. |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |
---
## Optimize Your Setup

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
| `MYSQL_X_PORT` | `33060` | X Protocol port (for `mysqlsh_import_json` and docstore tools) |

> ⚠️ **MySQL Shell commands execute as subprocesses.** Ensure proper file permissions. Configure `--allowed-io-roots` to permit sandbox access.
---
## Integrate the Server
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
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
## Isolate Your Workloads

If you only want MySQL Shell tools (e.g., for a dedicated migration agent):
```json
{
  "args": [
    "--transport", "stdio",
    "--tool-filter", "shell"
  ]
}
```
This exposes only the MySQL Shell management tools.
---
## Explore Related Topics

- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Custom tool filtering
- [[Configuration]] - MCP client configuration

## Ensure Safe Parsing

The `mysqlsh_*` tools use Zod's `safeParse()` for robust input validation. This enforces strict Standard Schema boundaries. It improves error handling for unexpected parameters. Semantic validation still depends on the database engine.

## Review Version History

### v3.2.2 Updates
- **Enterprise Security**: Implemented OAuth 2.1 validator middleware to secure Shell operations.

- **Token Optimization**: Added optional flags across tools for reduced token usage.

### v3.0.2 Changes
- **Graceful error handling** — All errors extend `MySQLMcpError` and return an enriched `ErrorResponse`. We secure error payloads with Zod boundaries. This ensures Standard Schema compliance for predictable parsing.
- **`mysqlsh_check_upgrade`** — Now returns structured results instead of `{ success: true }`.
- **`mysqlsh_run_script`** — SQL scripts with comments now execute correctly.
- **`mysqlsh_export_table`** — JSON format removed; only CSV and TSV remain supported.
- **`mysqlsh_import_json`** — Requires NDJSON format, not JSON arrays.
- **`mysqlsh_import_table`** — Target tables must have a PRIMARY KEY when importing to InnoDB Cluster.
