# Configuration

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> **Unlock comprehensive deployment flexibility. Seamlessly adapt to any AI agent architecture with versatile deployment modes, robust connection pooling, and intelligent, token-optimized payloads.** [Read the full value proposition](Home).

---

## 🔒 Secure Your Environment

The server environment supports external configuration via environment variables (e.g., `.env` files) and explicit configuration files (e.g., `--config config.json`). While `.env` is typically used for secrets and simple variables, `--config` allows for complex JSON or YAML structured settings. Review the repository root for working templates like `.env.example`.

## 🤖 Configure AI Agents

### Cursor IDE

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
        "--tool-filter",
        "starter"
      ]
    }
  }
}
```

### Claude Desktop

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
        "mysql://user:password@localhost:3306/database"
      ]
    }
  }
}
```

### Docker Configuration

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "MYSQL_HOST=host.docker.internal",
        "-e",
        "MYSQL_USER=user",
        "-e",
        "MYSQL_PASSWORD=password",
        "-e",
        "MYSQL_DATABASE=database",
        "docker.io/writenotenow/mysql-mcp:latest",
        "--transport",
        "stdio"
      ]
    }
  }
}
```

> **Note:** Use `host.docker.internal` to connect to MySQL running on your host machine from Docker.
> **Note:** Docker images use the `writenotenow` namespace. The GitHub repo and NPM package use `neverinfamous`.

---

## ⚖️ Scale HTTP Transport

Run `mysql-mcp` as an HTTP server for remote deployments instead of using stdio:

```bash
# Local installation
npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3001 --allowed-io-roots /data --mysql mysql://user:password@localhost:3306/database

# Docker with port mapping
docker run -p 3001:3001 \
  -e MYSQL_HOST=host.docker.internal \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -e MYSQL_DATABASE=database \
  docker.io/writenotenow/mysql-mcp:latest \
  --transport http \
  --server-host 0.0.0.0 \
  --port 3001 \
  --allowed-io-roots /data
```

**When to use HTTP mode:**

- Deploying to cloud platforms (AWS, GCP, Azure)
- Multiple AI clients connecting to one database
- Enabling OAuth authentication
- Running as a standalone network service

> **💡 Tip:** Most users should use stdio mode for local development. See [HTTP Transport](HTTP-Transport) for HTTP deployment details.
> **Note:** The CLI and ecosystem environments both default to port `3001` for frictionless out-of-the-box scaling.

---

## 🚩 Master CLI Flags

| Option                    | Environment Variable    | Description                                         |
| ------------------------- | ----------------------- | --------------------------------------------------- |
| `--config`, `-c`          | —                       | Configuration file path (.yaml or .json)            |
| `--dump-config`           | —                       | Dump current configuration to stdout and exit       |

| `--transport`, `-t`       | —                       | Transport type: stdio, http (unified modern HTTP/SSE), sse (legacy standalone SSE) |
| `--port`, `-p`            | `MYSQLMCP_PORT`, `PORT` | HTTP port for http/sse transports                   |
| `--server-host`           | `MCP_HOST`              | Host to bind HTTP transport to (default: localhost) |
| `--mysql`, `-m`           | —                       | MySQL connection string                             |
| `--mysql-host`            | `MYSQL_HOST`            | MySQL host                                          |
| `--mysql-port`            | `MYSQL_PORT`            | MySQL port                                          |
| `--mysql-user`            | `MYSQL_USER`            | MySQL username                                      |
| `--mysql-password`        | `MYSQL_PASSWORD`        | MySQL password                                      |
| `--mysql-database`        | `MYSQL_DATABASE`        | MySQL database name                                 |
| `--pool-size`             | `MYSQL_POOL_SIZE`       | Connection pool size (default: 10)                  |
| `--pool-timeout`          | `MYSQL_POOL_TIMEOUT`    | Connection acquire timeout in ms (default: 30000)   |
| `--pool-queue-limit`      | `MYSQL_POOL_QUEUE_LIMIT`| Queue limit for waiting requests (default: 0)       |
| `--tool-filter`, `-f`     | `TOOL_FILTER`           | Tool filter string                                  |
| `--name`                  | `MCP_SERVER_NAME`       | Server name                                         |
| `--auth-token`            | `MCP_AUTH_TOKEN`        | Simple bearer token for HTTP authentication         |
| `--stateless`             | —                       | Enable stateless HTTP mode (no sessions, no SSE)    |
| `--trust-proxy`           | `TRUST_PROXY`           | Trust X-Forwarded-For for client IP                 |
| `--enable-hsts`           | `MCP_ENABLE_HSTS`       | Enable HTTP Strict Transport Security               |
| `--metrics-export`        | `MCP_METRICS_EXPORT`    | Enable prometheus metrics endpoint                  |
| `--log-level`             | `LOG_LEVEL`             | Log level: debug, info, warn, error                 |
| `--allowed-io-roots`      | `ALLOWED_IO_ROOTS`      | Explicitly authorize filesystem boundaries *(Required when using HTTP transport)* |
| `--audit-log`             | `AUDIT_LOG`             | Path to the audit log file                          |
| `--audit-backup`          | `AUDIT_BACKUP`          | Enable pre-mutation snapshots for DDL changes       |
| `--audit-reads`           | `AUDIT_READS`           | Include read-scope tool calls in the audit log      |
| `--audit-redact`          | `AUDIT_REDACT`          | Redact sensitive arguments in the audit log         |
| `--audit-log-max-size`    | `AUDIT_LOG_MAX_SIZE`    | Max file size before rotation (bytes)               |
| `--audit-backup-data`     | `AUDIT_BACKUP_DATA`     | Include sample data in pre-mutation snapshots       |
| `--audit-backup-max-size` | `AUDIT_BACKUP_MAX_SIZE` | Max table size in bytes for data capture            |
| `--oauth-enabled`, `-o`   | `OAUTH_ENABLED`         | Enable OAuth authentication                     |
| `--oauth-issuer`          | `OAUTH_ISSUER`          | OAuth issuer URL |
| `--oauth-audience`        | `OAUTH_AUDIENCE`        | OAuth audience (default: mysql-mcp-client)                         |
| `--oauth-jwks-uri`        | `OAUTH_JWKS_URI`        | JWKS URI (auto-discovered)                          |
| `--oauth-clock-tolerance` | `OAUTH_CLOCK_TOLERANCE` | Clock tolerance in seconds                          |
| —                         | `MYSQL_ROUTER_URL`      | MySQL Router URL                                    |
| —                         | `MYSQL_ROUTER_USER`     | MySQL Router user                                   |
| —                         | `MYSQL_ROUTER_PASSWORD` | MySQL Router password                               |
| —                         | `MYSQL_ROUTER_INSECURE` | Bypass Router TLS verification                      |
| —                         | `PROXYSQL_HOST`         | ProxySQL host                                       |
| —                         | `PROXYSQL_PORT`         | ProxySQL port                                       |
| —                         | `PROXYSQL_USER`         | ProxySQL user                                       |
| —                         | `PROXYSQL_PASSWORD`     | ProxySQL password                                   |
| —                         | `MYSQLSH_PATH`          | Path to MySQL Shell executable                      |
| —                         | `MYSQL_XPORT`           | MySQL X Protocol port (default 33060)               |
| —                         | `CODEMODE_ISOLATION`    | Code mode isolation level                           |
| —                         | `CODEMODE_TIMEOUT_MS`   | Code mode execution timeout in ms                   |
| —                         | `METADATA_CACHE_TTL_MS` | Cache TTL for schema metadata                       |
| —                         | `CODE_MODE_MAX_RESULT_SIZE` | Max Code Mode result payload in bytes (default 100KB, up to 100MB limit) |
| —                         | `REDIS_URL`             | Redis connection URL (used for rate limiting)       |
| —                         | `MCP_RATE_LIMIT_MAX`    | HTTP request limit per IP per minute (default 100)   |
| —                         | `CODEMODE_RATE_LIMIT_MAX`| Code Mode execution limit per IP address per minute (default 60) |
| —                         | `MCP_MAX_BODY_SIZE`     | Maximum request body size in bytes (default 1048576) |
| —                         | `MCP_REQUEST_TIMEOUT`   | Global request timeout in ms (default 120000)        |
| —                         | `MCP_HEADERS_TIMEOUT`   | Global headers timeout in ms (default 66000)         |
| —                         | `MCP_KEEPALIVE_TIMEOUT` | Keep-alive timeout in ms (default 65000)             |
| —                         | `MCP_IDLE_TIMEOUT`      | Idle session timeout in ms (default 300000)          |
| —                         | `MCP_ABSOLUTE_TIMEOUT`  | Absolute session timeout in ms (default 3600000)     |
| —                         | `MCP_REAPER_INTERVAL`   | Session reaper interval in ms (default 60000)        |

---

## 🔐 Configure Secure Variables

For security, use environment variables instead of connection strings:

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": ["-y", "@neverinfamous/mysql-mcp", "--transport", "stdio"],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "your_user",
        "MYSQL_PASSWORD": "your_password",
        "MYSQL_DATABASE": "your_database",
        "REDIS_URL": "redis://localhost:6379"
      }
    }
  }
}
```

### Review Available Variables

#### Database
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MYSQL_HOST`         | -           | MySQL server hostname                                          |
| `MYSQL_PORT`         | `3306`      | MySQL server port                                              |
| `MYSQL_USER`         | -           | MySQL username                                                 |
| `MYSQL_PASSWORD`     | -           | MySQL password                                                 |
| `MYSQL_DATABASE`     | -           | Default database                                               |
| `MYSQL_POOL_SIZE`    | `10`        | Max connections in pool                                        |
| `MYSQL_POOL_TIMEOUT` | `30000`     | Connection timeout (ms)                                        |
| `MYSQL_POOL_QUEUE_LIMIT` | `0`         | Queue limit for waiting requests                               |

#### GitHub
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `GITHUB_TOKEN`       | -           | GitHub API Token                                               |

#### Tool Filtering
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `TOOL_FILTER`        | -           | Filter tools by group or exact name                            |

#### Server
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MCP_SERVER_NAME`    | -           | Server name for identification                                 |
| `MCP_HOST`           | `localhost` | Host to bind HTTP transport to (Alias: `HOST`)                 |
| `MYSQLMCP_PORT`      | `3001`      | HTTP port for http/sse transports (Alias: `PORT`)              |
| `MCP_AUTH_TOKEN`     | -           | Simple bearer token for HTTP authentication                    |
| `MCP_RATE_LIMIT_MAX` | `100`       | Max HTTP requests per minute per IP address (requires REDIS_URL for distributed tracking, falls back to in-memory) |
| `CODEMODE_RATE_LIMIT_MAX` | `60`       | Code Mode executions per minute per IP address (requires REDIS_URL for distributed tracking, falls back to in-memory) |
| `REDIS_URL`          | -           | Redis URL for distributed rate limiting                        |
| `TRUST_PROXY`        | `false`     | Trust X-Forwarded-For for client IP                            |
| `MCP_ENABLE_HSTS`    | `false`     | Enable HTTP Strict Transport Security                          |
| `MCP_METRICS_EXPORT` | `false`     | Enable prometheus metrics endpoint `/metrics`                  |
| `MYSQL_ROUTER_URL`   | -           | URL for MySQL Router REST API                                  |
| `MYSQL_ROUTER_USER`  | -           | Username for MySQL Router REST API                             |
| `MYSQL_ROUTER_PASSWORD` | -        | Password for MySQL Router REST API                             |
| `MYSQL_ROUTER_INSECURE` | `false`  | Allow insecure connections to MySQL Router                     |
| `PROXYSQL_HOST`      | -           | ProxySQL admin interface hostname                              |
| `PROXYSQL_PORT`      | `6032`      | ProxySQL admin interface port                                  |
| `PROXYSQL_USER`      | -           | ProxySQL admin username                                        |
| `PROXYSQL_PASSWORD`  | -           | ProxySQL admin password                                        |
| `MYSQLSH_PATH`       | -           | Path to mysqlsh executable                                     |
| `MYSQL_XPORT`        | `33060`     | X Protocol port (for `mysqlsh_import_json` and docstore tools) |
| `ALLOWED_IO_ROOTS`   | _none_         | Explicitly authorize filesystem boundaries *(Required when using HTTP transport)* |
| `CODE_MODE_MAX_RESULT_SIZE` | `102400 (100KB)` | Max Code Mode result payload in bytes (default 100KB, up to 100MB limit) |
| `MCP_MAX_BODY_SIZE`  | `1048576`   | Maximum request body size in bytes                             |
| `MCP_REQUEST_TIMEOUT`| `120000`    | Global request timeout in ms                                   |
| `MCP_HEADERS_TIMEOUT`| `66000`     | Global headers timeout in ms                                   |
| `MCP_KEEPALIVE_TIMEOUT`| `65000`   | Keep-alive timeout in ms                                       |
| `MCP_IDLE_TIMEOUT`   | `300000`    | Idle session timeout in ms                                     |
| `MCP_ABSOLUTE_TIMEOUT`| `3600000`  | Absolute session timeout in ms                                 |
| `MCP_REAPER_INTERVAL`| `60000`     | Session reaper interval in ms                                  |

#### Audit Trail
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `AUDIT_LOG`          | -           | Path to the audit log file                                     |
| `AUDIT_BACKUP`       | `false`     | Enable pre-mutation snapshots for DDL changes                  |
| `AUDIT_READS`        | `false`     | Include read-scope tool calls in the audit log                 |
| `AUDIT_REDACT`       | `false`     | Redact sensitive arguments in the audit log                    |
| `AUDIT_LOG_MAX_SIZE` | -           | Max file size before rotation (bytes)                          |
| `AUDIT_BACKUP_DATA`  | `false`     | Include sample data in pre-mutation snapshots                  |
| `AUDIT_BACKUP_MAX_SIZE` | -        | Max table size in bytes for data capture                       |


#### OAuth
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `OAUTH_ENABLED`      | `false`     | Enable OAuth 2.0 / OIDC authentication (Enterprise Identity Providers like Okta, Auth0, etc.) |
| `OAUTH_ISSUER`       | `-` | OAuth issuer URL                   |
| `OAUTH_AUDIENCE`     | `mysql-mcp-client` | OAuth audience                                                 |
| `OAUTH_JWKS_URI`     | -           | JWKS URI (auto-discovered)                                     |
| `OAUTH_CLOCK_TOLERANCE` | `60`       | Clock tolerance in seconds                                     |



### Optimize Core Performance Variables

Optimize your server by tuning these core parameters.

| Variable                    | Default  | Description                                                               |
| --------------------------- | -------- | ------------------------------------------------------------------------- |
| `METADATA_CACHE_TTL_MS`     | `30000`  | Cache TTL for schema metadata (ms)                                        |
| `LOG_LEVEL`                 | `info`   | Log verbosity: `debug`, `info`, `warn`, `error`                        |
| `CODEMODE_ISOLATION`        | `isolate` | Sandbox mode (only native `isolate` is supported) |
| `CODEMODE_TIMEOUT_MS`       | `30000`  | Code mode execution timeout (ms)                                          |


> **Tip:** Lower `METADATA_CACHE_TTL_MS` for development. Increase it for production databases with stable schemas.

### Use Token-Optimized Payloads

Many tools support optional parameters to reduce response size and token usage:

| Flag | Effect | Tool Groups |
| --- | --- | --- |
| `summary: boolean` | Condense large responses | monitoring (`innodb_status`), optimization (`optimizer_trace`) |
| `limit` | Cap the number of returned rows/items (up to a configured maximum) | such as stats, spatial, and monitoring tools |
| `compact: true` | Omit verbose fields from results | Applicable to tools that return large metadata objects |

> **Tip:** Tools supporting `limit` return `limited` and `totalAvailable` flags. This informs you about truncated results.

---

## 🔌 Connect Databases Instantly

### 🖥️ Local MySQL (Installed on Your Machine)

```json
{
  "env": {
    "MYSQL_HOST": "localhost",
    "MYSQL_PORT": "3306",
    "MYSQL_USER": "root",
    "MYSQL_PASSWORD": "password",
    "MYSQL_DATABASE": "mydb"
  }
}
```

### 🐳 Docker MySQL (Container)

**Option 1: Port Mapping (Recommended)**

If MySQL container uses `-p 3306:3306`:

```json
{
  "env": {
    "MYSQL_HOST": "localhost",
    "MYSQL_PORT": "3306"
  }
}
```

**Option 2: Container IP**

```bash
# Find container IP
docker inspect mysql-container | grep IPAddress
```

```json
{
  "env": {
    "MYSQL_HOST": "172.17.0.2",
    "MYSQL_PORT": "3306"
  }
}
```

### ☁️ Remote MySQL (Cloud/RDS)

```json
{
  "env": {
    "MYSQL_HOST": "your-db.us-east-1.rds.amazonaws.com",
    "MYSQL_PORT": "3306",
    "MYSQL_USER": "admin",
    "MYSQL_PASSWORD": "password",
    "MYSQL_DATABASE": "production"
  }
}
```

**Common cloud hostnames:**

| Provider         | Example Hostname                                 |
| ---------------- | ------------------------------------------------ |
| AWS RDS          | `your-instance.xxxx.us-east-1.rds.amazonaws.com` |
| Google Cloud SQL | `project:region:instance` (via Cloud SQL Proxy)  |
| Azure MySQL      | `your-server.mysql.database.azure.com`           |
| PlanetScale      | `aws.connect.psdb.cloud` (SSL required)          |
| DigitalOcean     | `your-cluster-do-user-xxx.db.ondigitalocean.com` |

> **Tip:** Remote connections may require SSL. Check your provider's documentation.

---

## 📊 Configure Observability & Telemetry

Enable native Prometheus metrics export via the `/metrics` endpoint using the `--metrics-export` CLI flag or the `MCP_METRICS_EXPORT=true` environment variable.

```json
{
  "env": {
    "MCP_METRICS_EXPORT": "true"
  }
}
```

When deploying via the repository's `docker-compose.yml`, Prometheus and Grafana are pre-configured to scrape this endpoint and display metrics instantly.

---

## 🏊 Optimize Connection Pooling

MySQL benefits from connection pooling. Configure via environment variables:

```json
{
  "env": {
    "MYSQL_HOST": "localhost",
    "MYSQL_PORT": "3306",
    "MYSQL_USER": "app_user",
    "MYSQL_PASSWORD": "secure_password",
    "MYSQL_DATABASE": "production",
    "MYSQL_POOL_SIZE": "20",
    "MYSQL_POOL_TIMEOUT": "30000"
  }
}
```

---

## 🧩 Integrate Ecosystem Tools

For InnoDB Cluster deployments with MySQL Router, ProxySQL, and MySQL Shell:

```json
{
  "env": {
    "MYSQL_HOST": "localhost",
    "MYSQL_PORT": "3307",
    "MYSQL_USER": "cluster_admin",
    "MYSQL_PASSWORD": "cluster_password",
    "MYSQL_DATABASE": "mysql",
    "MYSQL_XPORT": "6448",
    "MYSQL_ROUTER_URL": "https://localhost:8443",
    "MYSQL_ROUTER_USER": "rest_api",
    "MYSQL_ROUTER_PASSWORD": "router_password",
    "MYSQL_ROUTER_INSECURE": "true",
    "PROXYSQL_HOST": "localhost",
    "PROXYSQL_PORT": "6032",
    "PROXYSQL_USER": "radmin",
    "PROXYSQL_PASSWORD": "radmin",
    "MYSQLSH_PATH": "/usr/local/bin/mysqlsh"
  }
}
```

> **Important:** Router REST API authentication requires a running InnoDB Cluster. See [MySQL Router](MySQL-Router) for troubleshooting steps.

---

## 🌐 Explore Related Topics

- [HTTP Transport](HTTP-Transport) - HTTP transport deployment
- [OAuth](OAuth) - OAuth authentication setup
- [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
- [MySQL Router](MySQL-Router) - Configure Router tool access
- [ProxySQL](ProxySQL) - Configure ProxySQL tool access
- [MySQL Shell](MySQL-Shell) - Configure MySQL Shell integration

