# Configuration

This page covers MCP client configuration, environment variables, and database connection scenarios.

---

## MCP Client Configuration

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
        "writenotenow/mysql-mcp:latest",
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

## HTTP Transport (Advanced)

For remote deployments, you can run `mysql-mcp` as an HTTP server instead of using stdio:

```bash
# Local installation
node dist/cli.js --transport http --port 3000 --server-host 0.0.0.0 --mysql mysql://user:password@localhost:3306/database

# Docker with port mapping
docker run -p 3000:3000 writenotenow/mysql-mcp \
  --transport http \
  --port 3000 \
  --server-host 0.0.0.0 \
  --mysql mysql://user:password@host.docker.internal:3306/database
```

**When to use HTTP mode:**

- Deploying to cloud platforms (AWS, GCP, Azure)
- Multiple AI clients connecting to one database
- Enabling OAuth 2.1 authentication
- Running as a standalone network service

> **💡 Tip:** Most users should use stdio mode for local development. See [[HTTP-Transport]] for complete HTTP deployment guide.

---

## CLI Flags

| Option                    | Environment Variable    | Description                                         |
| ------------------------- | ----------------------- | --------------------------------------------------- |
| `--config`, `-c`          | —                       | Configuration file path (.yaml or .json)            |
| `--dump-config`           | —                       | Print the resolved configuration and exit           |
| `--transport`, `-t`       | —                       | Transport type (stdio, http, sse)                   |
| `--port`, `-p`            | `MYSQLMCP_PORT`         | HTTP port for http/sse transports                   |
| `--server-host`           | `MCP_HOST`              | Host to bind HTTP transport to (default: localhost) |
| `--mysql`, `-m`           | `MYSQL_URL`             | MySQL connection string                             |
| `--mysql-host`            | `MYSQL_HOST`            | MySQL host                                          |
| `--mysql-port`            | `MYSQL_PORT`            | MySQL port                                          |
| `--mysql-user`            | `MYSQL_USER`            | MySQL username                                      |
| `--mysql-password`        | `MYSQL_PASSWORD`        | MySQL password                                      |
| `--mysql-database`        | `MYSQL_DATABASE`        | MySQL database name                                 |
| `--pool-size`             | `MYSQL_POOL_SIZE`       | Connection pool size                                |
| `--pool-timeout`          | `MYSQL_POOL_TIMEOUT`    | Connection acquire timeout (ms)                     |
| `--pool-queue-limit`      | `MYSQL_POOL_QUEUE_LIMIT`| Queue limit for waiting requests                    |
| `--tool-filter`, `-f`     | `MYSQL_MCP_TOOL_FILTER` | Tool filter string                                  |
| `--name`                  | `MCP_SERVER_NAME`       | Server name                                         |
| `--auth-token`            | `MCP_AUTH_TOKEN`        | Simple bearer token for HTTP authentication         |
| `--stateless`             | —                       | Enable stateless HTTP mode (no sessions, no SSE)    |
| `--trust-proxy`           | `TRUST_PROXY`           | Trust X-Forwarded-For for client IP                 |
| `--enable-hsts`           | `MCP_ENABLE_HSTS`       | Enable HTTP Strict Transport Security               |
| `--metrics-export`        | `MCP_METRICS_EXPORT`    | Enable prometheus metrics endpoint                  |
| `--log-level`             | `LOG_LEVEL`             | Log level: debug, info, warn, error                 |
| `--allowed-io-roots`      | `ALLOWED_IO_ROOTS`      | JSON array or comma list of allowed paths for HTTP/SSE and shell tools |
| `--audit-log`             | `AUDIT_LOG_PATH`        | Path to JSONL audit log file                        |
| `--audit-redact`          | `AUDIT_REDACT`          | Redact tool arguments from audit log                |
| `--audit-reads`           | `AUDIT_READS`           | Log read operations                                 |
| `--audit-log-max-size`    | `AUDIT_LOG_MAX_SIZE`    | Max audit log size in bytes before rotation         |
| `--audit-backup`          | `AUDIT_BACKUP`          | Enable pre-mutation snapshots                       |
| `--audit-backup-data`     | `AUDIT_BACKUP_DATA`     | Include sample data in pre-mutation snapshots       |
| `--audit-backup-max-size` | `AUDIT_BACKUP_MAX_SIZE` | Max table size in bytes for data capture            |
| `--oauth-enabled`, `-o`   | `OAUTH_ENABLED`         | Enable OAuth 2.0 authentication                     |
| `--oauth-issuer`          | `OAUTH_ISSUER`          | Authorization server URL                            |
| `--oauth-audience`        | `OAUTH_AUDIENCE`        | Expected token audience                             |
| `--oauth-jwks-uri`        | `OAUTH_JWKS_URI`        | JWKS URI (auto-discovered)                          |
| `--oauth-clock-tolerance` | `OAUTH_CLOCK_TOLERANCE` | Clock tolerance in seconds                          |
| `--version`, `-v`         | —                       | Print version and exit                              |
| `--help`, `-h`            | —                       | Print help information                              |

---

## Environment Variables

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
| `MYSQL_MCP_TOOL_FILTER` | -        | Filter tools by group or exact name                            |

#### Server
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MYSQLMCP_PORT`      | -           | HTTP port for http/sse transports                              |
| `MCP_HOST`           | `localhost` | Host to bind HTTP transport to                                 |
| `MCP_AUTH_TOKEN`     | -           | Simple bearer token for HTTP authentication                    |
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
| `ALLOWED_IO_ROOTS`   | -           | JSON array or comma list of allowed paths for HTTP/SSE and shell tools |
| `AUDIT_LOG_PATH`     | -           | Path to JSONL audit log file                                   |
| `AUDIT_LOG_MAX_SIZE` | `10485760`  | Max audit log size in bytes before rotation                    |
| `AUDIT_REDACT`       | `false`     | Redact tool arguments from audit log                           |
| `AUDIT_READS`        | `false`     | Log read operations                                            |
| `AUDIT_BACKUP`       | `false`     | Enable pre-mutation snapshots                                  |
| `AUDIT_BACKUP_DATA`  | `false`     | Include sample data in pre-mutation snapshots                  |
| `AUDIT_BACKUP_MAX_SIZE` | `52428800`  | Max table size in bytes for data capture                       |

#### OAuth
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `OAUTH_ENABLED`      | `false`     | Enable OAuth 2.0 authentication                                |
| `OAUTH_ISSUER`       | -           | OAuth issuer URL                                               |
| `OAUTH_AUDIENCE`     | -           | OAuth audience                                                 |
| `OAUTH_JWKS_URI`     | -           | JWKS URI (auto-discovered)                                     |
| `OAUTH_CLOCK_TOLERANCE` | -        | Clock tolerance in seconds                                     |

#### Briefing
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `BRIEFING_PATH`      | -           | Path to custom project briefing file                           |

#### Agent Context
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `PROJECT_REGISTRY`   | -           | Target project registry for GitHub Copilot                     |
| `TEAM_DB_PATH`       | -           | Absolute path for shared team databases                        |

#### Commander
| Variable             | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `COMMANDER_ENABLED`  | -           | Enable commander mode                                          |

### Performance Tuning Variables

| Variable                    | Default  | Description                                                               |
| --------------------------- | -------- | ------------------------------------------------------------------------- |
| `METADATA_CACHE_TTL_MS`     | `30000`  | Cache TTL for schema metadata (ms)                                        |
| `LOG_LEVEL`                 | `info`   | Log verbosity: `debug`, `info`, `warning`, `error`                        |
| `CODEMODE_ISOLATION`        | `isolate` | Sandbox mode (only native `isolate` is supported) |
| `CODE_MODE_MAX_RESULT_SIZE` | `102400` | Max bytes for Code Mode result serialization (100KB default, 50MB max)    |

> **Tip:** Lower `METADATA_CACHE_TTL_MS` for development (e.g., `5000`), or increase for production with stable schemas (e.g., `300000` = 5 min).

### Token-Optimized Payloads

Many tools support optional parameters to reduce response size and token usage:

| Flag | Effect | Tool Groups |
| --- | --- | --- |
| `summary: true` | Return parsed metrics or key decisions instead of raw output | monitoring (`innodb_status`), optimization (`optimizer_trace`), performance (`buffer_pool_stats`) |
| `limit: N` | Cap the number of returned rows/items | sysschema, stats, spatial, security, monitoring (`show_status`, `show_variables`), cluster, docstore |
| `compact: true` | Omit verbose fields from results | Applicable to tools that return large metadata objects |

> **Tip:** When tools support `limit`, they also return a `limited: true` flag and `totalAvailable` count so you know if results were truncated.

---

## Database Connection Scenarios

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

## Connection Pooling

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

## Ecosystem Configuration (Router, ProxySQL, Shell)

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

## See Also

- [[HTTP-Transport]] - HTTP transport deployment
- [[OAuth]] - OAuth 2.1 authentication setup
- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[MySQL-Router]] - Configure Router tool access
- [[ProxySQL]] - Configure ProxySQL tool access
- [[MySQL-Shell]] - Configure MySQL Shell integration
