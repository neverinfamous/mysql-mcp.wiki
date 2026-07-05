# OAuth 2.1 Authentication

## 🚀 Value Proposition
Fortify your AI infrastructure with our Enterprise-grade OAuth 2.1 authentication. Implement zero-trust security architecture and enforce granular, fine-grained access control across 241 specialized tools. 

**mysql-mcp** supports simple bearer token authentication. We also provide enterprise-grade OAuth 2.1 authentication. A high-performance validator middleware powers this security. Seamlessly integrate with identity providers like Keycloak. Guarantee your data operations remain fully compliant. Ensure your infrastructure is auditable and uncompromised.

---

## Secure Simple Bearer Token

Lightweight authentication for development or single-tenant deployments. No external identity provider needed.

```bash
node dist/cli.js --transport http --port 3001 --auth-token my-secret --mysql mysql://...

# Or via environment variable
export MCP_AUTH_TOKEN=my-secret
export MYSQLMCP_PORT=3001
node dist/cli.js --transport http --mysql mysql://...
```

Clients must include `Authorization: Bearer <token>` on all requests. `/health` and `/` are exempt. Unauthenticated requests receive `401` with `WWW-Authenticate: Bearer` headers per RFC 6750.

> **Priority:** When both `--auth-token` and `--oauth-enabled` are set, OAuth 2.1 takes precedence. The bearer token middleware is skipped when OAuth is active.

---

## Accelerate OAuth 2.1 Quick Start

Enable OAuth with CLI arguments:

```bash
mysql-mcp --mysql mysql://root:pass@localhost/db \
          --oauth-enabled \
          --oauth-issuer http://localhost:8080/realms/mysql-mcp \
          --oauth-audience mysql-mcp
```

Or with environment variables:

```bash
# OAuth
export OAUTH_ENABLED=true
export OAUTH_ISSUER=http://localhost:8080/realms/mysql-mcp
export OAUTH_AUDIENCE=mysql-mcp

# Database
export MYSQL_HOST=localhost
export MYSQL_PORT=3306
export MYSQL_USER=root
export MYSQL_PASSWORD=pass
export MYSQL_DATABASE=db

mysql-mcp
```

---

## Optimize Configuration Options

| Option | Environment | Description |
|--------|-------------|-------------|
| `--oauth-enabled` / `-o` | `OAUTH_ENABLED` | Enable OAuth 2.1 authentication |
| `--oauth-issuer` | `OAUTH_ISSUER` | Authorization server URL (issuer) |
| `--oauth-audience` | `OAUTH_AUDIENCE` | Expected token audience |
| `--oauth-jwks-uri` | `OAUTH_JWKS_URI` | JWKS URI (auto-discovered if not set) |
| `--oauth-clock-tolerance` | `OAUTH_CLOCK_TOLERANCE` | Clock tolerance in seconds (default: 60) |

### MCP Client Configuration

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
        "--transport", "stdio",
        "--mysql", "mysql://user:password@localhost:3306/database",
        "--oauth-enabled",
        "--oauth-issuer", "http://localhost:8080/realms/mysql-mcp",
        "--oauth-audience", "mysql-mcp"
      ]
    }
  }
}
```

---

## Understand Granular Scopes

mysql-mcp uses scopes to control access to tools:

| Scope | Description | Tool Groups |
|-------|-------------|-------------|
| `read` | Read-only database queries | json, text, fulltext, performance, optimization, monitoring, router, proxysql, schema, sysschema, stats, spatial, cluster, introspection |
| `write` | Read and write operations | core, transactions, docstore, migration, vector |
| `admin` | Administrative operations | admin, backup, replication, partitioning, shell, events, security, roles, codemode |
| `full` | All operations | All tool groups |

### Scope Hierarchy

Scopes follow a hierarchy - having a higher scope grants access to lower scopes:

```
full → admin → write → read
```

### Pattern Scopes

Fine-grained access with pattern scopes:

| Pattern | Example | Description |
|---------|---------|-------------|
| `db:*` | `db:mydb` | Access to specific database |
| `table:*:*` | `table:mydb:users` | Access to specific table |

---

## Integrate Your Keycloak Setup

### Prerequisites

Download Keycloak from [keycloak.org](https://www.keycloak.org/downloads) and extract to a folder (e.g., `C:\keycloak-26.4.7`).

### 1. Start Keycloak

```powershell
cd C:\keycloak-26.4.7\bin
.\kc.bat start-dev
```

Wait for: `Keycloak started in X.XXs. Listening on: http://0.0.0.0:8080`

### 2. Create Admin Account

1. Open http://localhost:8080
2. Create an admin user on first access

### 3. Create Realm and Client (CLI)

```powershell
# Login to admin CLI
.\kcadm.bat config credentials --server http://localhost:8080 --realm master --user admin --password YOUR_PASSWORD

# Create mysql-mcp realm
.\kcadm.bat create realms -s realm=mysql-mcp -s enabled=true

# Create client with client_credentials grant
.\kcadm.bat create clients -r mysql-mcp -s clientId=mysql-mcp -s enabled=true -s clientAuthenticatorType=client-secret -s secret=test-secret -s serviceAccountsEnabled=true -s directAccessGrantsEnabled=true

# Create scopes
.\kcadm.bat create client-scopes -r mysql-mcp -s name=read -s protocol=openid-connect
.\kcadm.bat create client-scopes -r mysql-mcp -s name=write -s protocol=openid-connect
.\kcadm.bat create client-scopes -r mysql-mcp -s name=admin -s protocol=openid-connect
.\kcadm.bat create client-scopes -r mysql-mcp -s name=full -s protocol=openid-connect
```

### 4. Verify Token Endpoint

```bash
curl -X POST http://localhost:8080/realms/mysql-mcp/protocol/openid-connect/token \
  -d "client_id=mysql-mcp" \
  -d "client_secret=test-secret" \
  -d "grant_type=client_credentials"
```

### 5. Issuer URL

Your issuer URL is: `http://localhost:8080/realms/mysql-mcp`

---

## Verify Standards Compliance

mysql-mcp implements:

- **RFC 9728** - OAuth 2.1 Protected Resource Metadata
- **RFC 8414** - OAuth 2.1 Authorization Server Metadata Discovery
- **RFC 7591** - OAuth 2.1 Dynamic Client Registration

---

## Expand Your Knowledge (See Also)

- [[Configuration]] - General server configuration
- [[Tool-Filtering]] - Control which tools are exposed
- [[Tool-Reference]] - Complete tool documentation
