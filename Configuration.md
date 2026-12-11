# Architect Mission-Critical Enterprise Deployments

> **Value Proposition**
> **Accelerate your AI architecture with highly adaptable configuration frameworks. Securely orchestrate scalable database integrations across any environment—from local sandboxes to global cloud networks—using granular controls and varied transport protocols to support data-intensive autonomous operations. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

---

## 🔒 Bank-Grade Environment Security

Deploy with a highly adaptable, enterprise-ready configuration framework. Securely orchestrate scalable infrastructure across any environment, utilizing granular controls for seamless integration with existing network architectures and identity providers. Manage secrets securely via environment variables or .env files, and use the `--config` flag to inject comprehensive JSON/YAML settings.

> [!WARNING]
> JSON/YAML config files support strict server properties but do NOT support camelCase mapping for environment-specific variables (e.g., `redisUrl`). Use standard environment variables or CLI flags for those settings.

## 🤖 AI Agent Integration

### Configure Cursor IDE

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
        "mysql://user:password@localhost:3306/database",
        "--tool-filter",
        "codemode"
      ]
    }
  }
}
```

### Configure Claude Desktop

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
        "mysql://user:password@localhost:3306/database"
      ]
    }
  }
}
```

### Configure Docker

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
        "-e",
        "ALLOWED_IO_ROOTS=/data",
        "writenotenow/mysql-mcp:latest",
        "--transport",
        "stdio"
      ]
    }
  }
}
```

> [!NOTE]
> Use `host.docker.internal` to connect to MySQL running on your host machine from Docker.
> Docker Hub images use `writenotenow/mysql-mcp:latest`. The GitHub repo uses `neverinfamous` and the NPM package uses `@neverinfamous`.

---

## ⚖️ Optimize Enterprise Throughput

Accelerate enterprise scalability and orchestrate seamless horizontal growth by deploying mysql-mcp as a robust HTTP server for remote cloud deployments:

```bash
# Local installation (loopback)
npx -y @neverinfamous/mysql-mcp --transport http --server-host 127.0.0.1 --port 3000 --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database

# Docker with port mapping (non-loopback requires auth or MCP_ALLOW_UNAUTHENTICATED_HTTP=1)
docker run -p 3000:3000 \
  -e MYSQL_HOST=host.docker.internal \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -e MYSQL_DATABASE=database \
  -e MCP_AUTH_TOKEN=your-secret-token \
  writenotenow/mysql-mcp:latest \
  --transport http \
  --server-host 0.0.0.0 \
  --port 3000 \
  --allowed-io-roots "/data"
```

**When to use HTTP mode:**

- Deploying to cloud platforms (AWS, GCP, Azure)
- Multiple AI clients connecting to one database
- Enabling OAuth 2.1 authentication
- Running as a standalone network service
- Serverless/stateless deployments (--stateless)
- Exposing Prometheus metrics (/metrics) for telemetry

> [!TIP]
> Most users should use stdio mode for local development. See [HTTP Transport](HTTP-Transport) for HTTP deployment details.
> The CLI and ecosystem environments both default to port `3000` for frictionless out-of-the-box scaling.

---

## 🚩 Configure via Command-Line

| Option                    | Environment Variable    | Default | Description                                         |
| ------------------------- | ----------------------- | ------- | --------------------------------------------------- |
| `--config`, `-c`          | -                       | `-`       | Configuration file path (.yaml or .json)            |
| `--name`                  | -                       | `mysql-mcp` | Set the MCP server name identifier                  |
| `--dump-config`           | -                       | `-`       | Dump current configuration to stdout and exit       |
| `--version`, `-v`         | -                       | `-`       | Show version number                                 |
| `--help`, `-h`            | -                       | `-`       | Show help                                           |
| `--json`                  | -                       | `false`   | Output CLI info/config in JSON format               |
| `--transport`, `-t`       | -                       | `stdio` | Transport type: `stdio` or `http` (legacy `sse` alias; Streamable HTTP transport at `/mcp`, plus `/health` and optional `/metrics`). |
| `--port`, `-p`            | `MYSQLMCP_PORT`, `PORT` | `3000`  | HTTP port for HTTP transport. The HTTP transport inherently includes the `/metrics` endpoint. Note: The `stdio` transport can spawn a standalone background metrics server, which defaults to port 3000 but natively honors the `--port` or `PORT` configuration. (fallback alias: `PORT`) |
| `--server-host`           | `MCP_HOST`              | `localhost` | Host to bind HTTP transport to (Alias: `HOST`)      |
| `[ENV Only]`              | `MCP_ALLOW_UNAUTHENTICATED_HTTP` | `false` | Allow unauthenticated non-loopback HTTP/metrics binds (`1` or `true`) |
| `[ENV Only]`              | `ALLOWED_HOSTS`         | `localhost,127.0.0.1,[::1]` | Comma-separated `Host` header allowlist for HTTP DNS-rebinding protection (e.g., `mysql-mcp-exporter,localhost,127.0.0.1`). |
| `--mysql`, `-m`           | -                       | `-`       | MySQL connection string                             |
| `--mysql-host`            | `MYSQL_HOST`            | `localhost`       | MySQL host                                          |
| `--mysql-port`            | `MYSQL_PORT`            | `3306`  | MySQL port                                          |
| `--mysql-user`            | `MYSQL_USER`            | `-`       | MySQL username                                      |
| `--mysql-password`        | `MYSQL_PASSWORD`        | `-`       | MySQL password                                      |
| `--mysql-database`        | `MYSQL_DATABASE`        | `-`       | MySQL database name                                 |
| `--pool-size`             | `MYSQL_POOL_SIZE`       | `10`    | Connection pool size                                |
| `--pool-timeout`          | `-`                     | `30000` | Connection acquire timeout in ms                    |
| `--pool-queue-limit`      | `-`                     | `0`     | Queue limit for waiting requests                    |
| `--tool-filter`, `-f`     | `TOOL_FILTER`           | `-`       | Tool filter string                                  |
| `--auth-token`            | `MCP_AUTH_TOKEN`        | `-`       | Simple bearer token for HTTP authentication         |
| `--stateless`             | -                       | `false` | Enable stateless HTTP mode for serverless and auto-scaling cloud deployments. *Note: CLI-only flag, no direct env var equivalent.* |
| `--trust-proxy`           | `TRUST_PROXY`           | `false` | Trust X-Forwarded-For for client IP                 |
| `--enable-hsts`           | `MCP_ENABLE_HSTS`       | `false` | Enable HTTP Strict Transport Security               |
| `--metrics-export`        | `MCP_METRICS_EXPORT`    | `disabled` | Enable Prometheus format metrics endpoint (requires a string provider, e.g., 'prometheus'). *(Starts a standalone server on port 3000 in stdio mode)* |
| `--opentelemetry`         | `MCP_OPENTELEMETRY`     | `false` | Enable experimental MCP SDK OpenTelemetry spans, `mcp.server.operation.duration` metrics, and `_meta` trace-context propagation (also configurable via `openTelemetry: true` in JSON/YAML config) |
| `--log-level`             | `LOG_LEVEL`             | `info`  | Log level: debug, info, notice, warning (warn), error, critical, alert, emergency |
| `--allowed-io-roots`      | `ALLOWED_IO_ROOTS`      | `-`       | Explicitly authorize filesystem boundaries *(Required when using HTTP transport; emits warning for stdio)* |
| `--audit-log`             | `-`                     | `-`       | Write path for the server's forensic audit log file |
| `[ENV Only]`              | `AUDIT_LOG_PATH`        | `-`       | Read-only path to audit JSONL used strictly by Prometheus metrics exporter |
| `--audit-backup`          | `-`                     | `false` | Enable pre-mutation snapshots for destructive DDL and schema maintenance operations |
| `--audit-reads`           | `-`                     | `false` | Include read-scope tool calls in the audit log      |
| `--audit-redact`          | `-`                     | `false` | Redact sensitive arguments in the audit log         |
| `--audit-log-max-size`    | `-`                     | `10485760` | Max file size before rotation (10MB)                |
| `--audit-backup-data`     | `-`                     | `false` | Include original row data in pre-mutation snapshots |
| `--audit-backup-max-size` | `-`                     | `52428800` | Max table size in bytes for data capture (50MB)     |
| `[ENV Only]`              | `MYSQL_ROUTER_URL`      | `https://localhost:8443` | URL for MySQL Router REST API                       |
| `[ENV Only]`              | `MYSQL_ROUTER_API_VERSION` | `/api/20190715` | MySQL Router REST API path structure (e.g., `/api/20190715`), not a software version |
| `[ENV Only]`              | `MYSQL_ROUTER_USER`     | `-`       | Username for MySQL Router REST API                  |
| `[ENV Only]`              | `MYSQL_ROUTER_PASSWORD` | `-`       | Password for MySQL Router REST API                  |
| `[ENV Only]`              | `MYSQL_ROUTER_INSECURE` | `false` | Allow insecure connections to MySQL Router          |
| `[ENV Only]`              | `PROXYSQL_HOST`         | `localhost` | ProxySQL admin interface hostname                   |
| `[ENV Only]`              | `PROXYSQL_PORT`         | `6032`  | ProxySQL admin interface port                       |
| `[ENV Only]`              | `PROXYSQL_USER`         | `admin` | ProxySQL admin username                             |
| `[ENV Only]`              | `PROXYSQL_PASSWORD`     | `admin` | ProxySQL admin password                             |
| `[ENV Only]`              | `MYSQLSH_PATH`          | `mysqlsh` | Path to mysqlsh executable                          |
| `[ENV Only]`              | `MYSQLSH_HOST`          | `localhost` | Default MySQL Shell host                                       |
| `[ENV Only]`              | `MYSQLSH_DOCKER_CONTAINER`| `-`       | Docker container name if running shell in container            |
| `[ENV Only]`              | `MYSQLSH_WORK_DIR`      | `-`         | Working directory for dump/load operations                     |
| `[ENV Only]`              | `MYSQLSH_TIMEOUT`       | `300000`  | Command timeout in milliseconds (5 min)                        |
| `[ENV Only]`              | `MYSQLSH_XPORT`         | `33060` | X Protocol port (fallback alias: `MYSQL_XPORT`; for `mysqlsh_import_json` and docstore tools) |
| `--oauth-enabled`, `-o`   | `OAUTH_ENABLED`         | `false` | Enable OAuth 2.1 authentication (Enterprise Identity Providers like Okta, Auth0, etc.) |
| `--oauth-issuer`          | `OAUTH_ISSUER`          | `-`       | OAuth issuer URL (required when OAuth is enabled) |
| `--oauth-audience`        | `OAUTH_AUDIENCE`        | `-`       | OAuth audience (required when OAuth is enabled, e.g., `mysql-mcp-client`) |
| `--oauth-jwks-uri`        | `OAUTH_JWKS_URI`        | `-`       | JWKS URI (auto-discovered)                          |
| `--oauth-clock-tolerance` | `OAUTH_CLOCK_TOLERANCE` | `60`    | Clock tolerance in seconds                          |
| `[ENV Only]`              | `CODEMODE_ISOLATION`    | `isolate` | Sandbox mode (only native `isolate` is supported)   |
| `[ENV Only]`              | `METADATA_CACHE_TTL_MS` | `30000` | Cache TTL for schema metadata (ms)                  |
| `[ENV Only]`              | `CODEMODE_MAX_RESULT_SIZE` | `102400` | Max Code Mode result payload in bytes               |
| `[ENV Only]`              | `MCP_RATE_LIMIT_MAX`    | `100`   | Max HTTP requests per minute per IP                 |
| `[ENV Only]`              | `CODEMODE_RATE_LIMIT_MAX`| `60`    | Max Code Mode executions per minute per IP          |
| `[ENV Only]`              | `REDIS_URL`             | `-`     | Redis URL for distributed rate limiting             |


---

## 🔐 Deploy via Environment Variables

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
        "ALLOWED_IO_ROOTS": "/data"
      }
    }
  }
}
```

### Review Available Variables

#### Database
| Parameter            | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MYSQL_HOST`         | `localhost`   | MySQL server hostname                                          |
| `MYSQL_PORT`         | `3306`      | MySQL server port                                              |
| `MYSQL_USER`         | `-`           | MySQL username                                                 |
| `MYSQL_PASSWORD`     | `-`           | MySQL password                                                 |
| `MYSQL_DATABASE`     | `-`           | Default database                                               |
| `MYSQL_POOL_SIZE`    | `10`        | Max connections in pool                                        |


#### Tool Filtering
| Parameter            | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `TOOL_FILTER`        | `-`           | Filter tools by group or exact name                            |

#### Server
| Parameter            | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `MCP_HOST`           | `localhost` | Host to bind HTTP transport to (Alias: `HOST`)                 |
| `MCP_ALLOW_UNAUTHENTICATED_HTTP` | `false` | Allow unauthenticated non-loopback HTTP/metrics binds (`1` or `true`) |
| `ALLOWED_HOSTS`      | `localhost,127.0.0.1,[::1]` | Comma-separated `Host` header allowlist for HTTP DNS-rebinding protection |
| `MYSQLMCP_PORT`      | `3000`      | HTTP port for HTTP transport. Note: The stdio metrics server defaults to port 3000 but natively honors this configuration. (fallback alias: `PORT`) |
| `MCP_AUTH_TOKEN`     | `-`           | Simple bearer token for HTTP authentication                    |
| `MCP_RATE_LIMIT_MAX` | `100`       | Max HTTP requests per minute per IP address. Requires REDIS_URL for distributed tracking. Falls back to in-memory. |
| `CODEMODE_RATE_LIMIT_MAX` | `60`       | Code Mode executions per minute per IP address. Requires REDIS_URL for distributed tracking. Falls back to in-memory. |
| `REDIS_URL`          | `-`           | Redis URL for distributed rate limiting                        |
| `TRUST_PROXY`        | `false`     | Trust X-Forwarded-For for client IP                            |
| `MCP_ENABLE_HSTS`    | `false`     | Enable HTTP Strict Transport Security                          |
| `MCP_METRICS_EXPORT` | `disabled`     | Enable Prometheus format metrics endpoint `/metrics` (requires a string provider, e.g., 'prometheus'). *(Starts a standalone server on port 3000 in stdio mode)* |
| `MCP_OPENTELEMETRY`  | `false`        | Enable experimental MCP SDK OpenTelemetry spans, `mcp.server.operation.duration` metrics, and `_meta` trace-context propagation (`true`/`false`/`1`/`0`, fail-closed) |
| `MYSQL_ROUTER_URL`   | `https://localhost:8443` | URL for MySQL Router REST API                                  |
| `MYSQL_ROUTER_API_VERSION` | `/api/20190715` | MySQL Router REST API path structure (e.g., `/api/20190715`), not a software version |
| `MYSQL_ROUTER_USER`  | `-`           | Username for MySQL Router REST API                             |
| `MYSQL_ROUTER_PASSWORD` | `-`        | Password for MySQL Router REST API                             |
| `MYSQL_ROUTER_INSECURE` | `false`  | Allow insecure connections to MySQL Router                     |
| `PROXYSQL_HOST`      | `localhost` | ProxySQL admin interface hostname                              |
| `PROXYSQL_PORT`      | `6032`      | ProxySQL admin interface port                                  |
| `PROXYSQL_USER`      | `admin`     | ProxySQL admin username                                        |
| `PROXYSQL_PASSWORD`  | `admin`     | ProxySQL admin password                                        |
| `MYSQLSH_PATH`       | `mysqlsh`   | Path to mysqlsh executable                                     |
| `MYSQLSH_XPORT`      | `33060`     | X Protocol port (fallback alias: `MYSQL_XPORT`; for `mysqlsh_import_json` and docstore tools) |
| `MYSQLSH_HOST`       | `localhost` | Default MySQL Shell host                                       |
| `MYSQLSH_DOCKER_CONTAINER`| `-`    | Docker container name if running shell in container            |
| `MYSQLSH_WORK_DIR`   | `-`         | Working directory for dump/load operations                     |
| `MYSQLSH_TIMEOUT`    | `300000`    | Command timeout in milliseconds (5 min)                        |
| `ALLOWED_IO_ROOTS`   | `-`            | Explicitly authorize filesystem boundaries *(Required when using HTTP transport; emits warning for stdio)* |
| `CODEMODE_MAX_RESULT_SIZE` | `102400`   | Max Code Mode result payload in bytes (default 100KB; positive integer) |

#### Audit Trail
| Parameter            | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `AUDIT_LOG_PATH` | `-` | Read-only path to audit JSONL used strictly by the Prometheus metrics JSONL fallback reader (overrides `--audit-log` for read path, does NOT enable audit logging) |


#### OAuth
| Parameter            | Default     | Description                                                    |
| -------------------- | ----------- | -------------------------------------------------------------- |
| `OAUTH_ENABLED`      | `false`     | Enable OAuth 2.1 authentication (Enterprise Identity Providers like Okta, Auth0, etc.) |
| `OAUTH_ISSUER`       | `-` | OAuth issuer URL (required when OAuth is enabled) |
| `OAUTH_AUDIENCE`     | `-` | OAuth audience (required when OAuth is enabled, e.g., `mysql-mcp-client`) |
| `OAUTH_JWKS_URI`     | `-`           | JWKS URI (auto-discovered)                                     |
| `OAUTH_CLOCK_TOLERANCE` | `60`       | Clock tolerance in seconds                                     |



### Core Performance Parameters

Fine-tune your deployment for peak performance by configuring these enterprise-grade core parameters.

| Parameter                   | Default  | Description                                                               |
| --------------------------- | -------- | ------------------------------------------------------------------------- |
| `METADATA_CACHE_TTL_MS`     | `30000`  | Cache TTL for schema metadata (ms)                                        |
| `LOG_LEVEL`                 | `info`   | Log verbosity: `debug`, `info`, `notice`, `warning` (`warn`), `error`, `critical`, `alert`, `emergency` |
| `--stateless`               | `false`  | Enable stateless HTTP mode for serverless and auto-scaling cloud deployments. *Note: CLI-only flag, cannot be set via env.* |
| `CODEMODE_ISOLATION`        | `isolate` | Sandbox mode (only native `isolate` is supported)                        |


> [!TIP]
> Lower `METADATA_CACHE_TTL_MS` for development. Increase it for production databases with stable schemas.

### Token-Optimized Payloads

Many tools support optional parameters to reduce response size and token usage:

| Flag | Effect | Tool Groups |
| --- | --- | --- |
| `summary` | Return a concise summary instead of full detailed results | Applicable to tools returning large datasets |
| `limit` | Cap the number of returned rows/items (up to a configured maximum) | such as stats, spatial, and monitoring tools |
| `compact` | Omit verbose fields from results | Applicable to tools that return large metadata objects |

> [!TIP]
> Tools supporting `limit` return `limited` and `totalAvailable` flags. This informs you about truncated results.

---

## 🔌 Connect to Databases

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

### ☁️ Seamless Cloud-Native Orchestration: Remote MySQL (Cloud/RDS)

Securely connect autonomous workflows to managed cloud databases with ease.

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
| Google Cloud SQL | `127.0.0.1` (when using Cloud SQL Proxy locally)  |
| Azure MySQL      | `your-server.mysql.database.azure.com`           |
| PlanetScale      | `aws.connect.psdb.cloud` (SSL required)          |
| DigitalOcean     | `your-cluster-do-user-xxx.db.ondigitalocean.com` |

> [!TIP]
> Remote connections may require SSL. Check your provider's documentation.

---

## 📊 Integrate Observability & Telemetry

Enable native Prometheus format metrics export via the `/metrics` endpoint. When using the `http` transport, the `/metrics` endpoint is natively exposed on the same server, whereas running under `stdio` spawns a separate standalone metrics server on port 3000. Use the `--metrics-export` CLI flag or the `MCP_METRICS_EXPORT=prometheus` environment variable.

```json
{
  "env": {
    "MCP_METRICS_EXPORT": "prometheus"
  }
}
```

Deploy via the portable templates in [`examples/full-observability-ecosystem/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/full-observability-ecosystem) (or [`examples/basic-mysql-datadog/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples/basic-mysql-datadog)). Prometheus and Grafana are pre-configured to scrape this endpoint and display dashboards automatically, and metrics can be ingested into Datadog or OpenTelemetry-compatible pipelines via standard OpenMetrics scraping. See [Observability & Telemetry](Observability) for the complete metrics reference.

> [!TIP]
> **Exporter Healthcheck & Host Validation:** You can verify the exporter is running using `wget --spider -q http://127.0.0.1:3000/metrics`. When scraping from Prometheus or Datadog over a Docker network, set `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1` so `Host` header validation permits the service name.

### Datadog Hardening

> [!WARNING]
> **Autodiscovery Conflicts:** Do NOT use the internal `AUDIT_LOG_PATH` environment variable to configure Datadog or OpenTelemetry log ingestion. `AUDIT_LOG_PATH` is strictly for the internal Prometheus metrics exporter. External sidecars must be configured to tail the physical file path (e.g., `/var/log/mysql-mcp/mcp-audit.jsonl`) to prevent autodiscovery and scraping conflicts.

When integrating with Datadog, ensure the following hardening measures are applied:
- **Log Integration:** Configure the Datadog Agent to tail the audit log by adding a custom log integration in `conf.d/mysql_mcp_logs.d/conf.yaml` pointing to the physical file path.
- **Agent Auth:** Configure secure authentication for the Datadog Agent.
- **Agent Host:** Set `DD_AGENT_HOST` (e.g., `host.docker.internal`) to ensure proper metric routing from containerized MCP servers.
- **WSL2 Config:** Ensure network bridging and DNS resolution are properly configured if running in WSL2 (and configure `tail_from_end = true` + `file_watch` in Alloy and `mem_limit: 512m` + `GOMEMLIMIT=400MiB` on Loki).
- **Timeouts:** Adjust scrape timeouts to accommodate potential latency spikes in large environments (e.g., explicitly setting integer `timeout: 10` and `max_returned_metrics: 10000` in OpenMetrics v2 configs).

### OpenTelemetry Integration Rules
For OpenTelemetry pipelines, adhere to these rules:
- **Log Ingestion:** Configure an OpenTelemetry file log receiver to ingest events directly from the physical file path (e.g., `/var/log/mysql-mcp/mcp-audit.jsonl`), not the `AUDIT_LOG_PATH` environment variable.
- **`gen_ai.*` Semantics:** Ensure custom spans and metrics adhere to the `gen_ai.*` semantic conventions for AI operations.
- **Batch Processors:** Configure batch processors to avoid overwhelming the exporter and ensure reliable delivery.
- **Context Propagation:** Maintain context propagation across service boundaries using standard `traceparent` and `tracestate` headers (applies only to HTTP transport).

---

## 🏊 Configure Connection Pooling

MySQL benefits from connection pooling. Configure via environment variables:

```json
{
  "env": {
    "MYSQL_HOST": "localhost",
    "MYSQL_PORT": "3306",
    "MYSQL_USER": "app_user",
    "MYSQL_PASSWORD": "secure_password",
    "MYSQL_DATABASE": "production",
    "MYSQL_POOL_SIZE": "20"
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
    "MYSQLSH_XPORT": "33060",
    "MYSQL_ROUTER_URL": "https://localhost:8443",
    "MYSQL_ROUTER_USER": "rest_api",
    "MYSQL_ROUTER_PASSWORD": "router_password",
    "MYSQL_ROUTER_INSECURE": "true",
    "PROXYSQL_HOST": "127.0.0.1",
    "PROXYSQL_PORT": "6032",
    "PROXYSQL_USER": "admin",
    "PROXYSQL_PASSWORD": "admin",
    "MYSQLSH_PATH": "/usr/local/bin/mysqlsh"
  }
}
```

> [!IMPORTANT]
> Router REST API authentication requires a running InnoDB Cluster. See [MySQL Router](MySQL-Router) for troubleshooting steps.

---

## 🌐 Explore Related Topics

- [HTTP Transport](HTTP-Transport) - HTTP transport deployment
- [OAuth](OAuth) - OAuth 2.1 authentication setup
- [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
- [MySQL Router](MySQL-Router) - Configure Router tool access
- [ProxySQL](ProxySQL) - Configure ProxySQL tool access
- [MySQL Shell](MySQL-Shell) - Configure MySQL Shell integration

