# OAuth 2.1 Authentication

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 🚀 Value Proposition

- **Secure agents with OAuth 2.1 authentication.**
- **Enforce RFC-compliant authorization.**
- **Integrate with Keycloak and other providers.**
- **Apply granular scope constraints.**

---

## Accelerate OAuth 2.1 Quick Start

Enable OAuth with CLI arguments:

```bash
npx -y @neverinfamous/mysql-mcp --mysql mysql://root:pass@localhost/db \
          --transport http \
          --server-host 0.0.0.0 \
          --allowed-io-roots "/tmp" \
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

npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --allowed-io-roots "/tmp"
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

| Scope | Operations | Allowed Tool Groups |
|-------|------------|---------------------|
| `full` | All operations | All tool groups |

**Note:** The `codemode` scope explicitly grants access to the `mysql_execute_code` tool.

### Pattern Scopes

Fine-grained access with pattern scopes:

| Pattern | Example | Description |
|---------|---------|-------------|
| `db:*` | `db:mydb` | Access to specific database |
| `table:*:*` | `table:mydb:users` | Access to specific table |

---

## Integrate Your Keycloak Setup

### Prerequisites

Download Keycloak from [keycloak.org](https://www.keycloak.org/downloads) and extract to a folder (e.g., `keycloak-26.4.7`).

### 1. Start Keycloak

```powershell
cd keycloak-26.4.7/bin
../kc.sh start-dev
```

Wait for: `Keycloak started in X.XXs. Listening on: http://0.0.0.0:8080`

### 2. Create Admin Account

1. Open http://localhost:8080
2. Create an admin user on first access

### 3. Create Realm and Client (CLI)

```powershell
# Login to admin CLI
../kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin --password YOUR_PASSWORD

# Create mysql-mcp realm
../kcadm.sh create realms -s realm=mysql-mcp -s enabled=true

# Create client with client_credentials grant
# Note: The default audience is mysql-mcp-client, but we are explicitly overriding it here by naming the client mysql-mcp.
../kcadm.sh create clients -r mysql-mcp -s clientId=mysql-mcp -s enabled=true -s clientAuthenticatorType=client-secret -s secret=test-secret -s serviceAccountsEnabled=true -s directAccessGrantsEnabled=true

# Create scopes
../kcadm.sh create client-scopes -r mysql-mcp -s name=read -s protocol=openid-connect
../kcadm.sh create client-scopes -r mysql-mcp -s name=write -s protocol=openid-connect
../kcadm.sh create client-scopes -r mysql-mcp -s name=admin -s protocol=openid-connect
../kcadm.sh create client-scopes -r mysql-mcp -s name=full -s protocol=openid-connect
../kcadm.sh create client-scopes -r mysql-mcp -s name=codemode -s protocol=openid-connect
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
- **RFC 8414** - OAuth 2.0 Authorization Server Metadata Discovery
- **RFC 7591** - OAuth 2.0 Dynamic Client Registration

---

## Expand Your Knowledge (See Also)

- [[Configuration]] - General server configuration
- [[Tool-Filtering]] - Control which tools are exposed
- [[Tools]] - Complete tool documentation
