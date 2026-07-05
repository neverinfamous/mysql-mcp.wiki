# MySQL Shell Configuration

MySQL Shell tools provide **Enterprise-grade** advanced data operations using MySQL Shell 8.0+. This integration empowers AI agents with native, high-performance capabilities for massive data manipulation and seamless schema management.

---

## Prerequisites

- **MySQL Shell 8.0+** installed
- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match or be newer than your MySQL Server version

> ⚠️ **Version Mismatch**: MySQL Shell 8.0.x has limited compatibility with MySQL Server 9.x. For best results, ensure your MySQL Shell version matches your server version.

---

## Available Tools (10)

| Tool | Description |
|------|-------------|
| `mysqlsh_version` | Get MySQL Shell version and installation status |
| `mysqlsh_check_upgrade` | Check server upgrade compatibility |
| `mysqlsh_export_table` | Export table to file (CSV, TSV) |
| `mysqlsh_import_table` | Parallel table import from file. **v2.1:** `updateServerSettings` auto-enables `local_infile` |
| `mysqlsh_import_json` | Import JSON documents to collection or table |
| `mysqlsh_dump_instance` | Dump entire MySQL instance |
| `mysqlsh_dump_schemas` | Dump selected schemas. **v2.1:** `ddlOnly` dumps only DDL |
| `mysqlsh_dump_tables` | Dump specific tables. **v2.1:** `all` controls trigger inclusion |
| `mysqlsh_load_dump` | Load MySQL Shell dump. **v2.1:** `updateServerSettings` auto-enables `local_infile` |
| `mysqlsh_run_script` | Execute JS/Python/SQL script via MySQL Shell |

---

## Tool-Specific Requirements

| Tool | Requirements |
|------|--------------| 
| `mysqlsh_import_json` | Requires X Protocol (port 33060) for collection imports. **v3.0:** NDJSON format only |
| `mysqlsh_load_dump` | Requires `local_infile=ON` in MySQL Server config |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |

---

## Setting Up MySQL Shell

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

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MYSQLSH_PATH` | `mysqlsh` | Path to MySQL Shell binary |
| `MYSQLSH_WORK_DIR` | Current directory | Working directory for dump/load operations |
| `MYSQLSH_TIMEOUT` | `300000` | Command timeout in milliseconds (5 min) |
| `MYSQL_XPORT` | `33060` | X Protocol port (for `mysqlsh_import_json` and docstore tools) |

> ⚠️ **MySQL Shell commands execute as subprocesses.** Ensure proper file system permissions for dump/load operations, and configure `--allowed-io-roots` to permit sandbox access to your target directories.

---

## MCP Configuration

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
        "--transport", "stdio",
        "--mysql", "mysql://user:password@localhost:3306/database",
        "--allowed-io-roots", "/tmp/dumps"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "root",
        "MYSQL_PASSWORD": "your_password",
        "MYSQL_DATABASE": "production",
        "MYSQLSH_PATH": "mysqlsh"
      }
    }
  }
}
```

---

## Shell-Only Configuration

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

## See Also

- [[Tool-Reference]] - Complete tool list
- [[Tool-Filtering]] - Custom tool filtering
- [[Configuration]] - General configuration

---

## Version History

### v3.2.2 Updates
- **Code Mode Enhancements**: Code Mode test suites heavily improved to provide robust MySQL Shell integrations.
- **Enterprise Security**: Recent implementation of OAuth 2.1 validator middleware to secure powerful Shell operations.

### v3.0.2 Changes
- **Graceful error handling** — All 10 shell tools now return `{ success: false, error, code, category, suggestion, recoverable }` for operational failures instead of raw exceptions. Privilege, `local_infile`, and X Protocol errors include a `suggestion` field with remediation guidance.
- **`mysqlsh_check_upgrade`** — Now returns structured results (`errorCount`, `warningCount`, `noticeCount`, `checksPerformed`, `serverVersion`, `targetVersion`) instead of `{ success: true }`.
- **`mysqlsh_run_script`** — SQL scripts with comments now execute correctly (uses `--file` instead of `-e`).
- **`mysqlsh_export_table`** — JSON format removed; only CSV and TSV are supported by MySQL Shell's `util.exportTable()`.
- **`mysqlsh_import_json`** — Requires NDJSON format (one JSON object per line), not JSON arrays.
- **`mysqlsh_import_table`** — Target tables must have a PRIMARY KEY when importing to InnoDB Cluster environments.
