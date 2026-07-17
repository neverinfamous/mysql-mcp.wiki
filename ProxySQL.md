# Enterprise ProxySQL Management: Fleet-Scale Routing & Analytics

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Optimize your database architecture with intelligent, fleet-scale routing.** The MCP integrates natively with ProxySQL. It delivers dynamic traffic management and sophisticated connection pooling. It also provides deep analytical insights. Empower your AI agents. They can autonomously govern complex, high-throughput enterprise workloads with unparalleled efficiency. [Read the full value proposition](Home)

---

## Verify Prerequisites

- **ProxySQL** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## Browse Enterprise ProxySQL Tools

The server provides a comprehensive suite of tools engineered for advanced ProxySQL management. Direct users to the native MCP discovery mechanism or the `mysql_tool_index` prompt. They can then explore the complete, dynamic list of capabilities.

**Prominent Examples:**
- `proxysql_status`: Get ProxySQL version, uptime, and runtime stats.
- `proxysql_query_rules`: List query routing rules.
- `proxysql_process_list`: Get active sessions.

💡 **Data retrieval tools support token-optimized payloads via optional `summary`, `limit`, and `compact` flags.**
---

## Secure Administrative Access

### Configure the Default Admin Interface

Securely command your infrastructure's routing layer. ProxySQL natively exposes a robust administrative interface, enabled by default on port 6032. Establish a secure connection using:

```bash
mysql -h127.0.0.1 -P6032 -uadmin -padmin
```

> **Tip:** We use `127.0.0.1` intentionally in the bash example. This forces a TCP connection. This differentiates it from the `localhost` environment variable default.

---

## Configure Your Environment

| Variable            | Default     | Description                                      |
| ------------------- | ----------- | ------------------------------------------------ |
| `PROXYSQL_HOST`     | `localhost` | ProxySQL admin interface host                    |
| `PROXYSQL_PORT`     | `6032`      | ProxySQL admin port                              |
| `PROXYSQL_USER`     | `admin`     | Admin username (often `radmin` for remote admin) |
| `PROXYSQL_PASSWORD` | `admin`     | Admin password                                   |

> [!CAUTION]
> **Change default ProxySQL admin credentials in production.** Use environment variables or secure secrets management.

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
        "stdio"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "user",
        "MYSQL_PASSWORD": "<YOUR_PASSWORD>",
        "MYSQL_DATABASE": "database",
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

## Isolate Administrative Workloads

Streamline your agent's operational context by isolating ProxySQL capabilities. This allows for highly focused, context-efficient administrative workflows:

```json
{
  "args": [
    "-y",
    "@neverinfamous/mysql-mcp",
    "--transport",
    "stdio",
    "--tool-filter",
    "proxysql,-codemode"
  ]
}
```

This exposes only the ProxySQL tools.

---

## Explore Related Topics

- [Tools](Tools) - Complete tool list
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
