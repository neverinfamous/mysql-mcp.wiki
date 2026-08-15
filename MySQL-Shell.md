# MySQL Shell


> **Value Proposition**
> **Enable AI agents to perform parallel imports and full instance dumps. Establish robust administrative boundaries and securely orchestrate complex database scripts.** [Read the full value proposition](Home).

---
## Establish Prerequisites

- MySQL Shell binary accessible (in PATH or via environment variable)
- **Version Compatibility**: MySQL Shell version should match your MySQL Server version.

---
## Shell Management Capabilities

Harness the full power of advanced database administration. Empower your AI agents to seamlessly orchestrate complex database migrations, execute high-speed parallel imports, and manage comprehensive instance dumps. The server provides intuitive tools for MySQL Shell management. Direct users to the native MCP discovery mechanism or use the `mysql_tool_index` prompt to dump the complete tool catalog and identify the available tools within your context. Ecosystem tools (Router, Shell) are conditionally loaded only when their respective binaries (`mysqlsh`) and configurations are locally accessible.

**Prominent Examples:**
- `mysqlsh_version`: Get MySQL Shell version and installation status.
- `mysqlsh_dump_instance`: Dump entire MySQL instance.
- `mysqlsh_load_dump`: Load MySQL Shell dump.

> [!TIP]
> Use the `mysql_setup_shell` prompt to securely configure and test MySQL Shell integrations. Note: The `mysqlsh` binary must be explicitly available in your system `PATH` for the prompt and integration to function correctly.

---
## Enforce Tool Requirements

| Tool | Requirements |
|------|--------------|
| `mysqlsh_import_json` | Requires X Protocol (typically port 33060) for collection imports. NDJSON format only |
| `mysqlsh_import_table` | Requires target tables to have a PRIMARY KEY when importing to InnoDB Cluster |
| `mysqlsh_load_dump` / `mysqlsh_import_table` | Requires `local_infile=ON` in MySQL Server config. Use `SET GLOBAL local_infile = 1;` or configure it in `my.cnf`. |
| `mysqlsh_check_upgrade` | User needs RELOAD, PROCESS, SELECT privileges |
| `mysqlsh_dump_*` / `mysqlsh_load_dump` | Shell version should match server version |
| `mysqlsh_*` | Operates under standard execution boundaries. When OAuth is enabled, the shell tools require the `admin` scope. |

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
| `MYSQLSH_PATH` | `-` | Path to MySQL Shell binary |
| `MYSQLSH_HOST` | `localhost` | Default MySQL Shell host |
| `MYSQLSH_PORT` | `3306` | Default MySQL Shell port (Note: typical standalone instances use 3306, but the official internal test cluster uses 3307) |
| `MYSQLSH_XPORT` | `33060` | X Protocol port for MySQL Shell |
| `MYSQLSH_DOCKER_CONTAINER` | `-` | Docker container name if running shell in container |
| `MYSQLSH_WORK_DIR` | `-` | Working directory for dump/load operations |
| `MYSQLSH_TIMEOUT` | `300000` | Command timeout in milliseconds (5 min) |

> [!WARNING]
> **MySQL Shell commands execute as subprocesses.** Ensure proper file permissions. Note: `--allowed-io-roots` enforces filesystem boundaries at the MCP protocol level, which is completely distinct from the secure V8 code execution sandboxing utilized by the `codemode` tools.
> Furthermore, while `MYSQLSH_TIMEOUT` defaults to 5 minutes, this is only fully realizable over the `stdio` transport. When using the `http` transport, long-running shell commands will be subject to the hardcoded 120s HTTP connection limit.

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
        "mysql://user:password@localhost:3307/database",
        "--allowed-io-roots",
        "/data"
      ],
      "env": {
        "MYSQLSH_PATH": "mysqlsh",
        "MYSQLSH_PORT": "3307"
      }
    }
  }
}
```

> [!NOTE]
> Global install users can substitute `npx -y @neverinfamous/mysql-mcp` with `mysql-mcp`.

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
        "mysql://user:password@localhost:3307/database",
        "--allowed-io-roots",
        "/data",
        "--tool-filter",
        "shell,-codemode"
      ],
      "env": {
        "MYSQLSH_PORT": "3307"
      }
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
