# ProxySQL: Traffic Orchestration


> **Value Proposition**
> **Streamline enterprise database traffic. Integrating ProxySQL empowers autonomous AI agents to dynamically optimize connection pools, leverage intelligent dynamic routing, and surface real-time diagnostic insights for robust, high-availability deployments. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

---

## Prerequisites

- **ProxySQL** with admin interface enabled
- Admin interface credentials (default: admin/admin on port 6032)
- Network access to ProxySQL admin port

---

## Orchestrate ProxySQL Tools

Master database traffic orchestration at enterprise scale. The server provides a comprehensive suite of advanced tools for dynamic ProxySQL management. Leverage the native MCP discovery mechanism or use the `mysql_tool_index` prompt to dump the complete tool catalog and identify the available tools within your context.

**Prominent Examples:**
- `proxysql_status`: Get ProxySQL version, uptime, and runtime stats.
- `proxysql_query_rules`: List query routing rules.
- `proxysql_process_list`: Get active sessions.

> [!NOTE]
> **Database Privileges:** ProxySQL tools enforce security via tool filtering: the `read` scope for status and monitoring tools, and the `admin` scope for command and configuration tools.

> [!TIP]
> **Performance:** ProxySQL operations are comprehensively benchmarked via the E2E ecosystem payload contracts to guarantee deterministic routing validation.

> [!TIP]
> **See [Tools](Tools) for global token optimization parameters.**

---

## Enforce Secure Administrative Access

### Configure the Default Admin Interface

Seamlessly integrate and manage your high-availability routing layer. ProxySQL's native administrative interface empowers AI agents to dynamically optimize connection pools, enforce query routing policies, and secure traffic. Establish a connection using:

```bash
mysql -h127.0.0.1 -P6032 -uadmin -padmin
```

> [!TIP]
> We use `127.0.0.1` intentionally in the bash example to force a TCP connection for the `mysql` CLI client, as using the application default `localhost` would cause the CLI to attempt a local socket connection.

---

## Configure Traffic Routing Environments

| Variable            | Default     | Description                                      |
| ------------------- | ----------- | ------------------------------------------------ |
| `PROXYSQL_HOST`     | `localhost` | ProxySQL admin interface host                    |
| `PROXYSQL_PORT`     | `6032`      | ProxySQL admin port                              |
| `PROXYSQL_USER`     | `admin`     | Admin username (Note: `admin` is the local admin, while `radmin` is the remote Datadog monitoring user) |
| `PROXYSQL_PASSWORD` | `admin`     | Admin password                                   |

> [!NOTE]
> ProxySQL environment variables (`PROXYSQL_HOST`, etc.) function identically across `stdio` and the SSE (Server-Sent Events) Transport Layer.

> [!CAUTION]
> **Change default ProxySQL admin credentials in production.** Use environment variables or secure secrets management.

> [!TIP]
> Use the `mysql_setup_proxysql` prompt as an integrated way to initialize configurations.

> [!NOTE]
> **Agent Routing:** To dynamically route data traffic, agents should configure the `MYSQL_PORT` to use the ProxySQL data port (typically `6033`). *(Example port topology: 3306 standalone, 3307 test cluster, 6033 proxysql)*

---

## Integrate Advanced MCP Configurations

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
        "--allowed-io-roots",
        "/data",
        "--mysql",
        "mysql://user:password@localhost:6033/database"
      ],
      "env": {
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

## Isolate Administrative Boundaries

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
        "proxysql,-codemode"
      ]
    }
  }
}
```

This exposes only the ProxySQL tools, explicitly preserving access to standalone tools like `proxysql_status` within the filtered context. Note that `codemode` is injected automatically by default in whitelist filters unless explicitly excluded (e.g., `-codemode`).

---

## Explore Related Topics

- [Tools](Tools)
- [Tool Filtering](Tool-Filtering)
- [Configuration](Configuration)
