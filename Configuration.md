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
        "--transport", "stdio",
        "--mysql", "mysql://user:password@localhost:3306/database",
        "--tool-filter", "starter"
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
        "--transport", "stdio",
        "--mysql", "mysql://user:password@localhost:3306/database"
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
        "run", "-i", "--rm",
        "writenotenow/mysql-mcp:latest",
        "--transport", "stdio",
        "--mysql", "mysql://user:password@host.docker.internal:3306/database"
      ]
    }
  }
}
```

> **Note:** Use `host.docker.internal` to connect to MySQL running on your host machine from Docker.

---

## HTTP/SSE Transport (Advanced)

For remote deployments, you can run `mysql-mcp` as an HTTP server instead of using stdio:

```bash
# Local installation
node dist/cli.js --transport http --port 3000 --mysql mysql://user:password@localhost:3306/database

# Docker with port mapping
docker run -p 3000:3000 writenotenow/mysql-mcp \
  --transport http \
  --port 3000 \
  --mysql mysql://user:password@host.docker.internal:3306/database
```

**When to use HTTP mode:**
- Deploying to cloud platforms (AWS, GCP, Azure)
- Multiple AI clients connecting to one database
- Enabling OAuth 2.0 authentication
- Running as a standalone network service

> **💡 Tip:** Most users should use stdio mode for local development. See [[HTTP-Transport]] for complete HTTP deployment guide.

---

## Environment Variables

For security, use environment variables instead of connection strings:

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
        "--transport", "stdio"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "your_user",
        "MYSQL_PASSWORD": "your_password",
        "MYSQL_DATABASE": "your_database"
      }
    }
  }
}
```

### Available Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MYSQL_HOST` | - | MySQL server hostname |
| `MYSQL_PORT` | `3306` | MySQL server port |
| `MYSQL_USER` | - | MySQL username |
| `MYSQL_PASSWORD` | - | MySQL password |
| `MYSQL_DATABASE` | - | Default database |
| `MYSQL_POOL_SIZE` | `10` | Max connections in pool |
| `MYSQL_POOL_TIMEOUT` | `10000` | Connection timeout (ms) |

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
    "--mysql", "mysql://admin:password@your-db.us-east-1.rds.amazonaws.com:3306/production"
  ]
}
```

**Common cloud hostnames:**

| Provider | Example Hostname |
|----------|------------------|
| AWS RDS | `your-instance.xxxx.us-east-1.rds.amazonaws.com` |
| Google Cloud SQL | `project:region:instance` (via Cloud SQL Proxy) |
| Azure MySQL | `your-server.mysql.database.azure.com` |
| PlanetScale | `aws.connect.psdb.cloud` (SSL required) |
| DigitalOcean | `your-cluster-do-user-xxx.db.ondigitalocean.com` |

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

## See Also

- [[HTTP-Transport]] - HTTP/SSE server deployment
- [[OAuth]] - OAuth 2.0 authentication setup
- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[MySQL-Router]] - Configure Router tool access
- [[ProxySQL]] - Configure ProxySQL tool access
- [[MySQL-Shell]] - Configure MySQL Shell integration
