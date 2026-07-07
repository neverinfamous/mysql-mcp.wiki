# ProxySQL Management: Fleet-Scale Routing & Analytics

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

- **ProxySQL 2.x+** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## Browse ProxySQL Tools

| Tool                        | Description                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| `proxysql_status`           | Get ProxySQL version, uptime, and runtime stats. `summary` mode                                      |
| `proxysql_servers`          | List configured backend MySQL servers                                                              |
| `proxysql_query_rules`      | List query routing rules                                                                           |
| `proxysql_query_digest`     | Get query digest statistics (top queries)                                                          |
| `proxysql_connection_pool`  | Get connection pool statistics per server                                                          |
| `proxysql_users`            | List configured MySQL users                                                                        |
| `proxysql_global_variables` | Get global variables (mysql-* and admin-*). `limit`, `like` params; credential redaction             |
| `proxysql_runtime_status`   | Get runtime configuration status. `summary` mode; credential redaction                               |
| `proxysql_memory_stats`     | Get memory usage metrics. Added count field                                                        |
| `proxysql_commands`         | Execute LOAD/SAVE admin commands                                                                   |
| `proxysql_process_list`     | Get active sessions                                                                                |

---

## Secure Admin Access

### Configure Default Admin Interface

ProxySQL enables the admin interface by default on port 6032. Connect using:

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

## Isolate Your Workloads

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

This exposes only the ProxySQL tools.

---

## Explore Related Topics

- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Custom tool filtering
- [[Configuration]] - General configuration
