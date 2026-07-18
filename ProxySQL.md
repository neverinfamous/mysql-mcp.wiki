# 🚦 ProxySQL

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> Deliver dynamic traffic management, enterprise-grade connection pooling, and deep analytical insights through native ProxySQL integration. This autonomous routing layer empowers AI agents to intelligently manage and seamlessly redirect database traffic across complex topologies. [Read the full value proposition](Home).

---

## ✅ Verify Prerequisites

- **ProxySQL** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## 🧰 Browse ProxySQL Tools

The server provides a comprehensive suite of tools engineered for advanced ProxySQL management. Direct users to the native MCP discovery mechanism or the `mysql_tool_index` prompt to explore the complete, dynamic list of ProxySQL tools.

**Prominent Examples:**
- `proxysql_status`: Get ProxySQL version, uptime, and runtime stats.
- `proxysql_query_rules`: List query routing rules.
- `proxysql_process_list`: Get active sessions.

> [!TIP]
> **Data retrieval tools support token-optimized payloads via optional `summary`, `limit`, and `compact` flags.**
---

## 🔐 Secure Administrative Access

### Configure the Default Admin Interface

Manage your infrastructure's routing layer securely. ProxySQL natively exposes a robust administrative interface, enabled by default on port 6032. Establish a secure connection using:

```bash
mysql -h127.0.0.1 -P6032 -uadmin -padmin
```

> [!TIP]
> We use `127.0.0.1` intentionally in the bash example. This forces a TCP connection. This differentiates it from the `localhost` environment variable default.

---

## ⚙️ Configure Your Environment

| Variable            | Default     | Description                                      |
| ------------------- | ----------- | ------------------------------------------------ |
| `PROXYSQL_HOST`     | `localhost` | ProxySQL admin interface host                    |
| `PROXYSQL_PORT`     | `6032`      | ProxySQL admin port                              |
| `PROXYSQL_USER`     | `admin`     | Admin username (often `radmin` for remote admin) |
| `PROXYSQL_PASSWORD` | `admin`     | Admin password                                   |

> [!CAUTION]
> **Change default ProxySQL admin credentials in production.** Use environment variables or secure secrets management.

> [!TIP]
> Use the `mysql_setup_proxysql` prompt as an integrated way to initialize configurations.

> [!NOTE]
> **Agent Routing:** To dynamically route data traffic, agents should configure the `MYSQL_PORT` to use the ProxySQL data port (typically `6033`).

---

## 🔗 Integrate MCP Configuration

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
        "PROXYSQL_HOST": "127.0.0.1",
        "PROXYSQL_PORT": "6032",
        "PROXYSQL_USER": "admin",
        "PROXYSQL_PASSWORD": "<YOUR_ADMIN_PASSWORD>"
      }
    }
  }
}
```

---

## 📦 Isolate Administrative Workloads

Streamline your agent's operational context by isolating ProxySQL capabilities. This allows for highly focused, context-efficient administrative workflows:

```json
{
  "args": [
    "-y",
    "@neverinfamous/mysql-mcp",
    "--transport",
    "stdio",
    "--tool-filter",
    "proxysql"
  ]
}
```

This exposes only the ProxySQL tools.

---

## 🌐 Explore Related Topics

- [Tools](Tools) - Complete tool list
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
