# MySQL Shell


> **Value Proposition**
> **Enhance AI agents with parallel imports and full instance dumps. Establish robust administrative boundaries and securely orchestrate complex database scripts with native MySQL Shell integration. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

---
## Prerequisites

- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match your MySQL Server version.

---
## Shell Management Capabilities

Empower your AI agents to seamlessly orchestrate complex database migrations, execute high-speed parallel imports, and securely manage comprehensive instance dumps. The server provides robust, enterprise-grade tools for MySQL Shell management. Leverage the native MCP discovery mechanism or use the `mysql_tool_index` prompt to dump the complete tool catalog and identify the available tools within your context. MySQL Shell tools are always registered (unless excluded via `--tool-filter`), and require either a local `mysqlsh` binary (`PATH` or `MYSQLSH_PATH`) or `MYSQLSH_DOCKER_CONTAINER` at execution time. (Note: MySQL Router tools operate via its REST API and do not require a local binary).

**Prominent Examples:**
- `mysqlsh_version`: Get MySQL Shell version and installation status.
- `mysqlsh_dump_instance`: Dump entire MySQL instance.
- `mysqlsh_load_dump`: Load MySQL Shell dump.

> [!TIP]
> Use the `mysql_setup_shell` prompt to securely configure and test MySQL Shell integrations. Ensure `mysqlsh` is available in `PATH`, configured via `MYSQLSH_PATH`, or backed by `MYSQLSH_DOCKER_CONTAINER`.

---
## Enforce Tool Requirements

| Tool | Requirements |
|------|--------------|
| `mysqlsh_import_json` | Requires X Protocol (typically port 33060) for collection imports. NDJSON format only |
| `mysqlsh_import_table` | Requires target tables to have a PRIMARY KEY when importing to InnoDB Cluster |
| `mysqlsh_load_dump` / `mysqlsh_import_table` | Requires `local_infile=ON` in MySQL Server config. Use `SET GLOBAL local_infile = 1;` or configure it in `my.cnf`. |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |
| `mysqlsh_*` | Operates under standard execution boundaries. When OAuth is enabled, `mysqlsh_version` and `mysqlsh_check_upgrade` require `read`, `mysqlsh_import_json` and `mysqlsh_import_table` require `write`, and dump/export/load/script tools require `admin`. |

---
## Establish Operational Baselines

Ensure execution of database migrations by verifying your environment against these operational baselines:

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
## Enforce Environment Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `MYSQLSH_PATH` | `mysqlsh` | Path to MySQL Shell binary |
| `MYSQLSH_HOST` | `MYSQL_HOST ?? "localhost"` | Default MySQL Shell host |
| `MYSQLSH_PORT` | `MYSQL_PORT ?? "3306"` | Default MySQL Shell classic port |
| `MYSQLSH_XPORT` | `33060` (or port-mapped) | X Protocol port (`MYSQLSH_XPORT ?? DEFAULT_XPORT_BY_PORT[port] ?? "33060"`, e.g. `3307→33061`, `6446→6448`) |
| `MYSQLSH_DOCKER_CONTAINER` | `-` | Docker container name if running shell in container |
| `MYSQLSH_WORK_DIR` | `process.cwd()` | Working directory for dump/load operations |
| `MYSQLSH_SCRATCH_DIR` | `-` | Host scratch directory for Docker volume mapping / large inline scripts |
| `MYSQLSH_TIMEOUT` | `300000` | Command timeout in milliseconds (5 min) |

> [!WARNING]
> **MySQL Shell commands execute as subprocesses.** Ensure proper file permissions. Note: `--allowed-io-roots` enforces filesystem boundaries at the MCP protocol level, which is completely distinct from the secure V8 code execution sandboxing utilized by the `codemode` tools.
> Furthermore, while `MYSQLSH_TIMEOUT` defaults to 5 minutes, this is only fully realizable over the `stdio` transport. When using the `http` transport, long-running shell commands will be subject to the server's configured HTTP connection timeout limit.

---
## Orchestrate Server Integration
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
        "/data"
      ],
      "env": {
        "MYSQLSH_PATH": "mysqlsh"
      }
    }
  }
}
```

> [!NOTE]
> Global install users can replace `"command": "npx"` with `"command": "mysql-mcp"` and remove the npx-related arguments ("-y", "@neverinfamous/mysql-mcp") from the "args" array.

---
## Enforce Workload Isolation

For environments requiring workload isolation:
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
        "/data",
        "--tool-filter",
        "shell,-codemode"
      ],
      "env": {}
    }
  }
}
```
This exposes only the MySQL Shell management tools.

> [!NOTE]
> OAuth requires the `http` transport. Desktop clients (such as Claude Desktop and Cursor) using `mcp.json` and `stdio` cannot natively use OAuth. See [Authorization & Identity Management](OAuth) for details.

---
## Enforce Validation & Safeguards

The MCP server automatically validates all tool parameters before execution using Zod for robust schema validation (via `.safeParse()` and `z.infer`) and safe parsing best practices. This ensures reliable operations and prevents invalid arguments from reaching MySQL Shell by gracefully rejecting hallucinated payloads.

---

## Explore Related Topics

- [Tools](Tools) - Curated overview of available tools
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
- [OAuth](OAuth) - Authorization & Identity Management
