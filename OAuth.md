# Robust Authorization

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 💎 Enterprise-Grade Value Proposition

- **Optimize AI Context Windows**: Consolidate complex database workflows using Code Mode to significantly improve token efficiency.
- **Streamline Agent Deployments**: Integrate AI safely using zero-trust telemetry and strict execution boundaries.
- **Enable Autonomous Operations**: Provide intelligent agents with granular, schema-enforced database capabilities.
- **Scale Reliably**: Support high-throughput agent concurrency with robust connection pooling.
- **Secure Transactions**: Protect your infrastructure with native OAuth 2.1 authentication and sandboxed execution.

---

## Get Started Quickly

Enable OAuth with CLI arguments:

```bash
npx -y @neverinfamous/mysql-mcp --mysql mysql://root:pass@localhost/db \
          --transport http \
          --port 3001 \
          --server-host 0.0.0.0 \
          --allowed-io-roots "/tmp" \
          --oauth-enabled \
          --oauth-issuer http://localhost:8080/realms/mysql-mcp \
          --oauth-audience mysql-mcp-client
```

Or with environment variables:

```bash
# OAuth
export OAUTH_ENABLED=true
export OAUTH_ISSUER=http://localhost:8080/realms/mysql-mcp
export OAUTH_AUDIENCE=mysql-mcp-client

# Database
export MYSQL_HOST=localhost
export MYSQL_PORT=3306
export MYSQL_USER=root
export MYSQL_PASSWORD=pass
export MYSQL_DATABASE=db

npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3001 --allowed-io-roots "/tmp"
```

---

## Configure Options

| Option | Environment | Description |
|--------|-------------|-------------|
| `--oauth-enabled` / `-o` | `OAUTH_ENABLED` | Enable OAuth 2.1 authentication |
| `--oauth-issuer` | `OAUTH_ISSUER` | Authorization server URL (issuer) |
| `--oauth-audience` | `OAUTH_AUDIENCE` | Expected token audience |
| `--oauth-jwks-uri` | `OAUTH_JWKS_URI` | JWKS URI (auto-discovered if not set) |
| `--oauth-clock-tolerance` | `OAUTH_CLOCK_TOLERANCE` | Clock tolerance in seconds (default: 60) |

### Client Configuration

| Scope | Operations | Allowed Tool Groups |
|-------|------------|---------------------|
| `full` | All operations | All tool groups |
| `read` | Read-only operations | schema, data read, stats, monitoring |
| `write` | Data modification | data-write |
| `admin` | Administrative operations | dba, users |
| `codemode` | Code execution | `mysql_execute_code` (Explicitly required) |

**Note:** The `codemode` scope explicitly grants access to the `mysql_execute_code` tool.

### Pattern Scopes

Fine-grained access with pattern scopes:

| Pattern | Example | Description |
|---------|---------|-------------|
| `db:*` | `db:mydb` | Access to specific database |
| `table:*:*` | `table:mydb:users` | Access to specific table |

---

## Integrate Keycloak

### Prerequisites

Download Keycloak from [keycloak.org](https://www.keycloak.org/downloads) and extract it.

### 1. Start Keycloak

```powershell
cd keycloak-<version>/bin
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
../kcadm.sh create clients -r mysql-mcp -s clientId=mysql-mcp-client -s enabled=true -s clientAuthenticatorType=client-secret -s secret=test-secret -s serviceAccountsEnabled=true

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
  -d "client_id=mysql-mcp-client" \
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

## Explore Related Topics

* [Configuration](Configuration) - General server configuration
* [Tool Filtering](Tool-Filtering) - Control which tools are exposed
* [Tools](Tools) - Complete tool documentation
