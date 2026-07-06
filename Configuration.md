# Configuration

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition

Seamlessly deploy **mysql-mcp** across any infrastructure with ultimate flexibility. Run locally via `stdio`. Scale out with streamable HTTP transports. Our zero-friction configuration adapts to your needs. Lock down connections with OAuth 2.1 and TLS. Manage high-performance connection pools effortlessly. Fine-tune parameters for blistering speed and safety.

This page covers MCP client configuration, environment variables, and database connection scenarios.

---

## 🛠️ Deploy Zero-Trust Remote Execution

The server environment supports external configuration files. Reference `.env.example`, `mcp-config-example.json`, and `docker-compose.yml` in the repository root for fully working templates.

## 🔌 Connect MCP Clients Easily

### Cursor IDE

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
      "command": "node",
      "args": [
        "/path/to/mysql-mcp/dist/cli.js",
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
        "docker.io/writenotenow/mysql-mcp:latest",
        "--transport",
        "stdio",
        "--mysql",
        "mysql://user:password@host.docker.internal:3306/database"
      ]
    }
  }
}
```

> **Note:** Use `host.docker.internal` to connect to MySQL running on your host machine from Docker.

---

## 🌐 Scale with HTTP Transport

For remote deployments, you can run `mysql-mcp` as an HTTP server instead of using stdio:

```bash
# Local installation
node dist/cli.js --transport http --port 3001 --server-host 0.0.0.0 --mysql mysql://user:password@localhost:3306/database

# Docker with port mapping
docker run -p 3001:3001 docker.io/writenotenow/mysql-mcp:latest \
  --transport http \
  --port 3001 \
  --server-host 0.0.0.0 \
  --mysql mysql://user:password@host.docker.internal:3306/database
```

**When to use HTTP mode:**

- Deploying to cloud platforms (AWS, GCP, Azure)
- Multiple AI clients connecting to one database
- Enabling OAuth 2.1 authentication
- Running as a standalone network service

> **💡 Tip:** Most users should use stdio mode for local development. See [[HTTP-Transport]] for complete HTTP deployment guide.
> **Note:** The CLI and ecosystem environments both default to port `3001` for frictionless out-of-the-box scaling.

---

## 🎛️ Master CLI Flags

| Option                    | Environment Variable    | Description                                         |
| ------------------------- | ----------------------- | --------------------------------------------------- |
| `--config`, `-c`          | —                       | Configuration file path (.yaml or .json)            |
| `--dump-config`           | —                       | Dump current configuration to stdout and exit       |

| `--transport`, `-t`       | —                       | Transport type: stdio, http, sse (default: stdio)   |
| `--port`, `-p`            | `MYSQLMCP_PORT`         | HTTP port for http/sse transports                   |
| `--server-host`           | `MCP_HOST`              | Host to bind HTTP transport to (default: localhost) |
| `--mysql`, `-m`           | —                       | MySQL connection string                             |
| `--mysql-host`            | `MYSQL_HOST`            | MySQL host                                          |
| `--mysql-port`            | `MYSQL_PORT`            | MySQL port                                          |
| `--mysql-user`            | `MYSQL_USER`            | MySQL username                                      |
| `--mysql-password`        | `MYSQL_PASSWORD`        | MySQL password                                      |
| `--mysql-database`        | `MYSQL_DATABASE`        | MySQL database name                                 |
| `--pool-size`             | `MYSQL_POOL_SIZE`       | Connection pool size (default: 10)                  |
| `--pool-timeout`          | —                       | Connection acquire timeout in ms (default: 10000)   |
| `--pool-queue-limit`      | —                       | Queue limit for waiting requests (default: 0)       |
| `--tool-filter`, `-f`     | `TOOL_FILTER`           | Tool filter string                                  |
| `--name`                  | —                       | Server name                                         |
| `--auth-token`            | `MCP_AUTH_TOKEN`        | Simple bearer token for HTTP authentication         |
| `--stateless`             | —                       | Enable stateless HTTP mode (no sessions, no SSE)    |
| `--trust-proxy`           | `TRUST_PROXY`           | Trust X-Forwarded-For for client IP                 |
| `--enable-hsts`           | `MCP_ENABLE_HSTS`       | Enable HTTP Strict Transport Security               |
| `--metrics-export`        | `MCP_METRICS_EXPORT`    | Enable prometheus metrics endpoint                  |
| `--log-level`             | `LOG_LEVEL`             | Log level: debug, info, warn, error                 |
| `--allowed-io-roots`      | `ALLOWED_IO_ROOTS`      | JSON array or comma list of allowed paths for HTTP/SSE and shell tools |
| `--audit-log`             | —                       | Path to the audit log file                          |
| `--audit-backup`          | —                       | Enable pre-mutation snapshots                       |
| `--audit-reads`           | —                       | Include read-scope tool calls in the audit log      |
| `--audit-redact`          | —                       | Redact sensitive arguments in the audit log         |
| `--audit-log-max-size`    | —                       | Max file size before rotation (bytes)               |
| `--audit-backup-data`     | —                       | Include sample data in pre-mutation snapshots       |
| `--audit-backup-max-size` | —                       | Max table size in bytes for data capture            |
| `--oauth-enabled`, `-o`   | `OAUTH_ENABLED`         | Enable OAuth 2.1 authentication                     |
| `--oauth-issuer`          | `OAUTH_ISSUER`          | Authorization server URL                            |
| `--oauth-audience`        | `OAUTH_AUDIENCE`        | Expected token audience                             |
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
| —                         | `METADATA_CACHE_TTL_MS` | Cache TTL for schema metadata                       |
| —                         | `CODE_MODE_MAX_RESULT_SIZE` | Max Code Mode result payload in bytes             |
| —                         | `REDIS_URL`             | Redis connection URL (used for rate limiting)       |
| —                         | `MCP_REQUEST_TIMEOUT`   | Global request timeout in ms (default 30000)        |
| —                         | `MCP_HEADERS_TIMEOUT`   | Global headers timeout in ms (default 5000)         |
| `--max-body-size`         | `MAX_BODY_SIZE`         | Maximum HTTP request body size in bytes             |
| —                         | `CODE_MODE_TIMEOUT_MS`  | Code Mode execution hard timeout in ms              |

---

## 🔐 Secure with Environment Variables

For security, use environment variables instead of connection strings:

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": ["C:/path/to/mysql-mcp/dist/cli.js", "--transport", "stdio"],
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

### Available Variables

#### Database
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MYSQL_HOST`         | -           | MySQL server hostname                                          |
| `MYSQL_PORT`         | `3306`      | MySQL server port                                              |
| `MYSQL_USER`         | -           | MySQL username                                                 |
| `MYSQL_PASSWORD`     | -           | MySQL password                                                 |
| `MYSQL_DATABASE`     | -           | Default database                                               |
| `MYSQL_POOL_SIZE`    | `10`        | Max connections in pool                                        |
| `MYSQL_POOL_TIMEOUT` | `10000`     | Connection timeout (ms)                                        |
| `MYSQL_POOL_QUEUE_LIMIT` | `0`         | Queue limit for waiting requests                               |

#### GitHub
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `GITHUB_TOKEN`       | -           | GitHub API Token                                               |

#### Tool Filtering
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `TOOL_FILTER`            | -                | Filter tools by group or exact name                        |

#### Server
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MCP_SERVER_NAME`    | -           | Server name for identification                                 |
| `MCP_HOST`           | `localhost` | Host to bind HTTP transport to (Alias: `HOST`)                 |
| `MYSQLMCP_PORT`      | `3001`      | HTTP port for http/sse transports (Alias: `PORT`)              |
| `MCP_AUTH_TOKEN`     | -           | Simple bearer token for HTTP authentication                    |
| `MCP_RATE_LIMIT_MAX` | `100`       | Max HTTP requests per minute per IP address                    |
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
| `ALLOWED_IO_ROOTS`   | _none_         | JSON array or comma list of allowed paths for HTTP/SSE and shell tools |
| `MAX_BODY_SIZE`      | -           | Maximum HTTP request body size in bytes                        |
| `CODE_MODE_TIMEOUT_MS`| `30000`    | Code Mode execution hard timeout in ms                         |


#### OAuth
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `OAUTH_ENABLED`      | `false`     | Enable OAuth 2.1 authentication (Enterprise Identity Providers like Okta, Auth0, etc.) |
| `OAUTH_ISSUER`       | `http://localhost:8080/realms/mysql-mcp` | OAuth issuer URL (local development default)                   |
| `OAUTH_AUDIENCE`     | `mysql-mcp-client` | OAuth audience                                                 |
| `OAUTH_JWKS_URI`     | -           | JWKS URI (auto-discovered)                                     |
| `OAUTH_CLOCK_TOLERANCE` | -        | Clock tolerance in seconds                                     |



### Performance Tuning Variables

| Variable                    | Default  | Description                                                               |
| --------------------------- | -------- | ------------------------------------------------------------------------- |
| `METADATA_CACHE_TTL_MS`     | `30000`  | Cache TTL for schema metadata (ms)                                        |
| `LOG_LEVEL`                 | `info`   | Log verbosity: `debug`, `info`, `warn`, `error`                        |
| `CODEMODE_ISOLATION`        | `isolate` | Sandbox mode (only native `isolate` is supported) |
| `CODE_MODE_MAX_RESULT_SIZE` | `102400` | Maximum Code Mode result payload in bytes (default 100KB, cap 50MB)       |
| `CODE_MODE_RATE_LIMIT`      | `60`     | Hardcoded V8 isolate limitation for max Code Mode executions per minute   |


> **Tip:** Lower `METADATA_CACHE_TTL_MS` for development (e.g., `5000`), or increase for production with stable schemas (e.g., `300000` = 5 min).

### Token-Optimized Payloads

Many tools support optional parameters to reduce response size and token usage:

| Flag | Effect | Tool Groups |
| --- | --- | --- |
| `summary: true` | Return parsed metrics or key decisions instead of raw output | monitoring (`innodb_status`), optimization (`optimizer_trace`) |
| `limit: N` | Cap the number of returned rows/items | sysschema, stats, spatial, security, monitoring (`show_status`, `show_variables`), cluster, docstore |
| `compact: true` | Omit verbose fields from results | Applicable to tools that return large metadata objects |

> **Tip:** When tools support `limit`, they also return a `limited: true` flag and `totalAvailable` count so you know if results were truncated.

---

## 📡 Connect Any Database Instantly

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
  "args": [
    "--mysql",
    "mysql://admin:password@your-db.us-east-1.rds.amazonaws.com:3306/production"
  ]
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

## 🔗 Integrate the Ecosystem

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

> **Important:** Router REST API requires the InnoDB Cluster to be running for authentication (uses `metadata_cache` backend). See [[MySQL-Router]] for troubleshooting.

---

## 🔗 Explore Related Topics

- [[HTTP-Transport]] - HTTP transport deployment
- [[OAuth]] - OAuth 2.1 authentication setup
- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[MySQL-Router]] - Configure Router tool access
- [[ProxySQL]] - Configure ProxySQL tool access
- [[MySQL-Shell]] - Configure MySQL Shell integration
