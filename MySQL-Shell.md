# MySQL Shell

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Accelerate complex enterprise data migrations. mysql-mcp deeply integrates MySQL Shell directly into your AI-driven workflow, enabling parallel imports, rapid instance dumps, and robust script execution.** [Read the full value proposition](Home).

---
## Enterprise Prerequisites

- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match your MySQL Server version
> [!WARNING]
> **Version Mismatch**: Ensure your Shell version matches your server version.
---
## Browse Available Tools

*Includes, but is not limited to:*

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
## Validate Pre-flight Operational Requirements

| Tool | Requirements |
|------|--------------|
| `mysqlsh_import_json` | Requires X Protocol (typically port 33060) for collection imports. NDJSON format only |
| `mysqlsh_import_table` | Requires target tables to have a PRIMARY KEY when importing to InnoDB Cluster |
| `mysqlsh_load_dump` / `mysqlsh_import_table` | Requires `local_infile=ON` in MySQL Server config. Use `updateServerSettings` to auto-enable it. |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |
| `mysqlsh_run_script` | Operates under standard execution boundaries but explicitly requires the OAuth `admin` scope |
---
## Optimize Operational Readiness

### 1. Verify Installation
```bash
mysqlsh --version
# Expected: mysqlsh   Ver <version> for ...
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

> [!WARNING]
> If your shell operations are expected to exceed the default HTTP request timeout, increase `MCP_REQUEST_TIMEOUT` to prevent dropped connections. This applies specifically when using HTTP/SSE clients, not standard `stdio`. When running heavy HTTP migrations, explicitly align `MCP_REQUEST_TIMEOUT` with `MYSQLSH_TIMEOUT`.
>
> [!WARNING]
> **MySQL Shell commands execute as subprocesses.** Ensure proper file permissions. Configure `--allowed-io-roots` to permit sandbox access.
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
        "--allowed-io-roots", "C:/temp",
        "--allowed-io-roots", "/tmp"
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

* [Tools](Tools) - Complete tool list
* [Tool Filtering](Tool-Filtering) - Custom tool filtering
* [Configuration](Configuration) - MCP client configuration

## Ensure Safe Parsing

The `mysqlsh_*` tools use Zod for robust input validation, which supports the Standard Schema specification. Using `.safeParse()` improves error handling for unexpected parameters. Semantic validation still depends on the database engine.
