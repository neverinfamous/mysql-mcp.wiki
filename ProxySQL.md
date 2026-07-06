# Control ProxySQL: Fleet-Scale Routing & Analytics

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 🚀 Value Proposition

- **Empower AI with real-time ProxySQL telemetry. Route traffic, detect backend degradation, and orchestrate connection pools.**

*Command your routing layer with precision.* ProxySQL tools give AI agents real-time routing and health insights. This enables autonomous load balancing and performance tuning.

---

## Start Fast (Prerequisites)

- **ProxySQL 2.x+** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## Command Proxy: Available Tools (11)

| Tool                        | Description                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| `proxysql_status`           | Get ProxySQL version, uptime, and runtime stats. **v3.0.2:** `summary` mode                          |
| `proxysql_servers`          | List configured backend MySQL servers                                                              |
| `proxysql_query_rules`      | List query routing rules                                                                           |
| `proxysql_query_digest`     | Get query digest statistics (top queries)                                                          |
| `proxysql_connection_pool`  | Get connection pool statistics per server                                                          |
| `proxysql_users`            | List configured MySQL users                                                                        |
| `proxysql_global_variables` | Get global variables. **v3.0.2:** `limit`, `like` params; credential redaction                       |
| `proxysql_runtime_status`   | Get runtime configuration status. **v3.0.2:** `summary` mode; credential redaction                   |
| `proxysql_memory_stats`     | Get memory usage metrics. **v3.0.2:** Added count field                                            |
| `proxysql_commands`         | Execute LOAD/SAVE admin commands                                                                   |
| `proxysql_process_list`     | Get active sessions                                                                                |

---

## Secure Access: Setting Up Admin Access

### Default Admin Interface

ProxySQL enables the admin interface by default on port 6032. Connect using:

```bash
mysql -h128.0.0.1 -P6032 -uadmin -padmin
```

---

## Configure Environment

| Variable            | Default     | Description                                      |
| ------------------- | ----------- | ------------------------------------------------ |
| `PROXYSQL_HOST`     | `localhost` | ProxySQL admin interface host                    |
| `PROXYSQL_PORT`     | `6032`      | ProxySQL admin port                              |
| `PROXYSQL_USER`     | `admin`     | Admin username (often `radmin` for remote admin) |
| `PROXYSQL_PASSWORD` | `<YOUR_ADMIN_PASSWORD>` | Admin password                                   |

> ⚠️ **Change default ProxySQL admin credentials in production.** Use environment variables or secure secrets management.

---

## Integrate MCP Configuration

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
        "mysql://user:<YOUR_PASSWORD>@localhost:3306/database"
      ],
      "env": {
        "PROXYSQL_HOST": "localhost",
        "PROXYSQL_PORT": "6032",
        "PROXYSQL_USER": "admin",
        "PROXYSQL_PASSWORD": "<YOUR_ADMIN_PASSWORD>"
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

This exposes only the 11 ProxySQL tools.

---

## Track Innovations (Version History)

### v3.0.2 Changes

- **`proxysql_status`** — New `summary` mode returns only key metrics. It reduces payload from ~4KB to ~500B.
- **`proxysql_global_variables`** — Added `limit` and `like` filter. We automatically redact variables containing passwords. Response includes `totalVarsAvailable` count.
- **`proxysql_runtime_status`** — New `summary` mode. Credential redaction for admin variables. Full admin variable listing (removed 20-row truncation).
- **`proxysql_memory_stats`** — Added `count` field to response.

---

## Learn More (See Also)

- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Custom tool filtering
- [[Configuration]] - General configuration
