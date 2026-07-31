# ProxySQL: Traffic Orchestration

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)

> **Value Proposition**
> **Orchestrate enterprise database traffic seamlessly. Integrating ProxySQL empowers autonomous AI agents to dynamically optimize connection pools, route queries intelligently, and surface real-time diagnostic insights for robust, high-availability deployments.** [Read the full value proposition](Home).

---

## Establish Routing Prerequisites

- **ProxySQL** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## Browse ProxySQL Tools

The server provides a suite of tools for ProxySQL management. Leverage the native MCP discovery mechanism or the `mysql_tool_index` prompt to explore the dynamic list of ProxySQL tools.

**Prominent Examples:**
- `proxysql_status`: Get ProxySQL version, uptime, and runtime stats.
- `proxysql_query_rules`: List query routing rules.
- `proxysql_process_list`: Get active sessions.

> [!NOTE]
> **OAuth Scopes:** ProxySQL operations use the `read` scope for status and monitoring tools, and the `admin` scope for command and configuration tools.

> [!TIP]
> **Performance:** ProxySQL operations are comprehensively benchmarked via the E2E ecosystem payload contracts to guarantee deterministic routing validation.

> [!TIP]
> **See [Tools](Tools) for global token optimization parameters.**

---

## Secure Administrative Access

### Configure the Default Admin Interface

Integrate and manage your database routing layer. ProxySQL's native administrative interface allows AI agents to optimize connection pools and query routing. Establish a connection using:

```bash
mysql -h127.0.0.1 -P6032 -uadmin -padmin
```

> [!TIP]
> We use `127.0.0.1` intentionally in the bash example. This forces a TCP connection. This differentiates it from `MYSQL_HOST` or the standard mysql client socket default, rather than implying it defaults to `localhost`.

---

## Configure Your Environment

| Variable            | Default     | Description                                      |
| ------------------- | ----------- | ------------------------------------------------ |
| `PROXYSQL_HOST`     | `127.0.0.1` | ProxySQL admin interface host (forces TCP)       |
| `PROXYSQL_PORT`     | `6032`      | ProxySQL admin port                              |
| `PROXYSQL_USER`     | `admin`     | Admin username (Note: `radmin` is the remote default for ProxySQL) |
| `PROXYSQL_PASSWORD` | `admin`     | Admin password                                   |

> [!NOTE]
> ProxySQL environment variables (`PROXYSQL_HOST`, etc.) function identically across `stdio` and streamable `http` transports under MCP v2 stateless architecture.

> [!CAUTION]
> **Change default ProxySQL admin credentials in production.** Use environment variables or secure secrets management.

> [!TIP]
> Use the `mysql_setup_proxysql` prompt as an integrated way to initialize configurations.

> [!NOTE]
> **Agent Routing:** To dynamically route data traffic, agents should configure the `MYSQL_PORT` to use the ProxySQL data port (typically `6033`).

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
        "MYSQL_HOST": "127.0.0.1",
        "MYSQL_PORT": "6033",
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

## Isolate Administrative Tools

Isolate administrative capabilities to streamline the agent's context window and ensure bounded workflows:

```json
{
  "mcpServers": {
    "mysql-mcp-proxysql": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--tool-filter",
        "proxysql"
      ]
    }
  }
}
```

This exposes only the ProxySQL tools, explicitly preserving access to standalone tools like `proxysql_status` within the filtered context.

---

## Explore Related Topics

- [Tools](Tools)
- [Tool Filtering](Tool-Filtering)
- [Configuration](Configuration)
