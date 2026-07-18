# MySQL Shell

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)
> **Value Proposition**
> **Empower your AI agents to perform high-speed parallel imports and full instance dumps. Establish robust administrative boundaries and seamlessly orchestrate complex database scripts with enterprise-grade security.** [Read the full value proposition](Home)

---
## Verify Enterprise Prerequisites

- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match your MySQL Server version.
---
## Orchestrate Enterprise Shell Capabilities

The server provides a comprehensive suite of tools engineered for advanced MySQL Shell management. Direct users to the native MCP discovery mechanism or the `mysql_tool_index` prompt to explore the complete list of capabilities. Ecosystem tools (Router, Shell) are conditionally loaded only when their respective binaries and credentials are detected.

**Prominent Examples:**
- `mysqlsh_version`: Get MySQL Shell version and installation status.
- `mysqlsh_dump_instance`: Dump entire MySQL instance.
- `mysqlsh_load_dump`: Load MySQL Shell dump.
---
## Proactively Enforce Pre-Flight Readiness

| Tool | Requirements |
|------|--------------|
| `mysqlsh_import_json` | Requires X Protocol (typically port 33060) for collection imports. NDJSON format only |
| `mysqlsh_import_table` | Requires target tables to have a PRIMARY KEY when importing to InnoDB Cluster |
| `mysqlsh_load_dump` / `mysqlsh_import_table` | Requires `local_infile=ON` in MySQL Server config. Use `SET GLOBAL local_infile = 1;` or configure it in `my.cnf`. |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |
| `mysqlsh_*` | Operates under standard execution boundaries. When OAuth is enabled, the shell tools require the `admin` scope. |
---
## Proactively Streamline Enterprise Operations

Ensure seamless execution of complex database migrations by rapidly verifying your environment against these critical operational baselines:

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

| Configuration | CLI Flag | Environment Variable | Default | Description |
|---------------|----------|----------------------|---------|-------------|
| `MYSQLSH_PATH` | `mysqlsh` | Path to MySQL Shell binary |
| `MYSQLSH_WORK_DIR` | Current directory | Working directory for dump/load operations |
| `MYSQLSH_TIMEOUT` | `300000` | Command timeout in milliseconds (5 min) |
| `MYSQL_XPORT` | `33060` | X Protocol port (for `mysqlsh_import_json`). Intentionally used instead of the standard `MYSQLX_PORT`. |

> [!WARNING]
> Shell operations may exceed default HTTP timeouts. Increase `MCP_REQUEST_TIMEOUT` to prevent dropped connections. This applies specifically to HTTP/SSE clients, not standard `stdio`. When running heavy HTTP migrations, explicitly align `MCP_REQUEST_TIMEOUT` with `MYSQLSH_TIMEOUT`.

> [!WARNING]
> **MySQL Shell commands execute as subprocesses.** Ensure proper file permissions. Configure `--allowed-io-roots` to permit sandbox access.
---
## Integrate Server Configuration
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--mysql",
        "mysql://user:password@localhost:3306/database",
        "--allowed-io-roots",
        "C:/temp,/tmp"
      ],
      "env": {
        "MYSQLSH_PATH": "mysqlsh"
      }
    }
  }
}
```

> [!NOTE]
> Global install users can substitute `npx -y @neverinfamous/mysql-mcp` with `mysql-mcp`.

---
## Enforce Zero-Trust Workload Isolation

For environments demanding strict workload segregation:
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--mysql",
        "mysql://user:password@localhost:3306/database",
        "--allowed-io-roots",
        "C:/temp,/tmp",
        "--tool-filter",
        "shell"
      ]
    }
  }
}
```
This exposes only the MySQL Shell management tools.

> [!NOTE]
> OAuth requires the `http` transport. See [OAuth Configuration](OAuth) for details.
---
## Enforce Operational Safeguards

The MCP server automatically validates all tool parameters before execution using Zod for Standard Schema validation and safe parsing best practices. This ensures reliable operations and prevents invalid arguments from reaching MySQL Shell by gracefully rejecting hallucinated payloads.

---

## Explore Related Topics

- [Tools](Tools) - Complete tool list
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
