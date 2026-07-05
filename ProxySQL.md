# ProxySQL Configuration

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


## 🚀 Value Proposition
Unleash mission-critical high availability and zero-latency routing. Command database routing instantly, monitor cluster health effortlessly, and perform zero-downtime management through the admin interface. Harness ProxySQL within our comprehensive suite of 241 tools to ensure your infrastructure scales effortlessly and routes traffic flawlessly for massive AI workloads. Maximize efficiency with immense token savings while maintaining a zero-trust architecture.

---

## Accelerate Deployment (Prerequisites)

- **ProxySQL 2.x+** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## Command Your Proxy: Available Tools (11)

| Tool                        | Description                                     |
| --------------------------- | ----------------------------------------------- |
| `proxysql_status`           | Get ProxySQL version, uptime, and runtime stats |
| `proxysql_servers`          | List configured backend MySQL servers           |
| `proxysql_query_rules`      | List query routing rules                        |
| `proxysql_query_digest`     | Get query digest statistics (top queries)       |
| `proxysql_connection_pool`  | Get connection pool statistics per server       |
| `proxysql_users`            | List configured MySQL users                     |
| `proxysql_global_variables` | Get global variables (mysql-* and admin-*)      |
| `proxysql_runtime_status`   | Get runtime configuration status                |
| `proxysql_memory_stats`     | Get memory usage metrics                        |
| `proxysql_commands`         | Execute LOAD/SAVE admin commands                |
| `proxysql_process_list`     | Get active sessions like SHOW PROCESSLIST       |

---

## Secure Your Access: Setting Up Admin Access

### Default Admin Interface

ProxySQL's admin interface is enabled by default on port 6032. Connect using:

```bash
mysql -h127.0.0.1 -P6032 -uadmin -padmin
```

---

## Configure Your Environment

| Variable            | Default     | Description                                      |
| ------------------- | ----------- | ------------------------------------------------ |
| `PROXYSQL_HOST`     | `localhost` | ProxySQL admin interface host                    |
| `PROXYSQL_PORT`     | `6032`      | ProxySQL admin port                              |
| `PROXYSQL_USER`     | `admin`     | Admin username (often `radmin` for remote admin) |
| `PROXYSQL_PASSWORD` | `admin`     | Admin password                                   |

> ⚠️ **Change default ProxySQL admin credentials in production.** Use environment variables or secure secrets management.

---

## Integrate with MCP Configuration

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
        "--transport",
        "stdio",
        "--mysql",
        "mysql://user:password@localhost:3306/database"
      ],
      "env": {
        "PROXYSQL_HOST": "localhost",
        "PROXYSQL_PORT": "6032",
        "PROXYSQL_USER": "admin",
        "PROXYSQL_PASSWORD": "admin"
      }
    }
  }
}
```

---

## Isolate Workloads: ProxySQL-Only Configuration

If you only want ProxySQL tools:

```json
{
  "args": [
    "--transport",
    "stdio",
    "--tool-filter",
    "proxysql"
  ]
}
```

This exposes only the 11 ProxySQL management tools.

---

## Track Innovations (Version History)

### v3.2.2 Updates
- **Enterprise Security**: Implemented OAuth 2.1 validator middleware for secure integrations.
- **Dual-Schema Pattern**: Tools use a plain `z.object()` Base schema for MCP parameter visibility, and a `z.preprocess()` wrapper for handler parsing to support aliases and coercion without breaking standard JSON Schema generation.
- **Graceful error handling**: All errors extend `MySQLMcpError` (9 categories) and return an enriched `ErrorResponse` via `formatHandlerError()` (including success, error, code, category, suggestion, and recoverable fields). Never raw MCP exceptions. Errors include a `suggestion` field for remediation and a `recoverable` flag for autonomous healing.

### v3.0.2 Changes

- **`proxysql_status`** — New `summary` mode returns only key metrics (uptime, queries, connections, buffer sizes) instead of all ~77 status variables. Reduces payload from ~4KB to ~500B.
- **`proxysql_global_variables`** — New `limit` parameter (default: 10, was 200) and `like` filter for LIKE pattern matching. Variables containing `password` or `credentials` are automatically redacted. Response includes `totalVarsAvailable` count.
- **`proxysql_runtime_status`** — New `summary` mode. Credential redaction for admin variables. Full admin variable listing (removed 20-row truncation).
- **`proxysql_memory_stats`** — Added `count` field to response.

---

## Expand Your Knowledge (See Also)

- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Custom tool filtering
- [[Configuration]] - General configuration
