# Authorization & Identity Management

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)

> **Value Proposition**
> **Secure your database ecosystem with fine-grained access controls. Our OAuth integration supports a zero-trust architecture, leveraging scope-based permissions to establish clear security boundaries for autonomous AI agents.** [Read the full value proposition](Home).

---
## Configure Authentication

> [!IMPORTANT]
> OAuth validation requires the HTTP transport to process bearer tokens. The HTTP mode utilizes the MCP v2 stateless server (`NodeStreamableHTTPServerTransport`). The default `stdio` transport does not support OAuth.

Streamline your secure deployments and enforce strict access boundaries. Enable enterprise OAuth via standard CLI arguments:

```bash
npx -y @neverinfamous/mysql-mcp --mysql mysql://user:password@localhost:3306/database \
          --transport http \
          --port 3000 \
          --server-host 0.0.0.0 \
          --allowed-io-roots "/data,C:/temp" \
          --oauth-enabled \
          --oauth-issuer https://localhost:8081/realms/mysql-mcp \
          --oauth-audience mysql-mcp-client
```

Or with environment variables:

```bash
# OAuth
export OAUTH_ENABLED=true
export OAUTH_ISSUER=https://localhost:8081/realms/mysql-mcp
export OAUTH_AUDIENCE=mysql-mcp-client

# Database
export MYSQL_HOST=localhost
export MYSQL_PORT=3306
export MYSQL_USER=user
export MYSQL_PASSWORD=password
export MYSQL_DATABASE=database

npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3000 --allowed-io-roots "/data,C:/temp"
```

> **Note:** The `--mysql <uri>` argument is supported in addition to environment variables.

> [!NOTE]
> Global install users can substitute `npx -y @neverinfamous/mysql-mcp` with `mysql-mcp`.

---

## Configure Authorization Parameters

| Option | Environment | Description |
|--------|-------------|-------------|
| `--oauth-enabled` / `-o` | `OAUTH_ENABLED` | Enable OAuth authentication |
| `--oauth-issuer` | `OAUTH_ISSUER` | Authorization server URL (issuer) |
| `--oauth-audience` | `OAUTH_AUDIENCE` | Expected token audience |
| `--oauth-jwks-uri` | `OAUTH_JWKS_URI` | JWKS URI (auto-discovered if not set) |
| `--oauth-clock-tolerance` | `OAUTH_CLOCK_TOLERANCE` | Clock tolerance in seconds (default: 60) |

### Client Configuration

| Scope | Operations | Allowed Tool Groups |
|-------|------------|---------------------|
| `full` | All operations | All tool groups |
| `read` | Read-only operations | core (read), schema, json, stats, dba-monitor, router, proxysql |
| `write` | Data modification | core (write), transactions, docstore |
| `admin` | Administrative operations | admin, backup, roles, codemode, shell, proxysql |

**Note:** The scope mapping table above is illustrative and omits major meta-groups (e.g., `vector`, `spatial`, etc.). To maintain a strict security boundary, highly privileged operations like Code Mode (`mysql_execute_code`) and the `shell` group explicitly require the `admin` scope.

### Pattern Scopes

Fine-grained access with pattern scopes:

| Pattern | Example | Description |
|---------|---------|-------------|
| `db:*` | `db:mydb` | Access to specific database |
| `table:*:*` | `table:mydb:users` | Access to specific table |

---

## Configure Keycloak Identity Brokering

### Verify Prerequisites

Download Keycloak from [keycloak.org](https://www.keycloak.org/downloads) and extract it.

> [!NOTE]
> Windows users should use `.bat` scripts (e.g., `kc.bat`, `kcadm.bat`) instead of `.sh` and `set` or `$env:` instead of `export` for environment variable configuration.

### 1. Start Keycloak

```bash
cd keycloak-<version>/bin
./kc.sh start-dev --http-port 8081
```

Wait for: `Keycloak started in X.XXs. Listening on: https://0.0.0.0:8081`

### 2. Create Admin Account

1. Open https://localhost:8081
2. Create an admin user on first access

### 3. Create Realm and Client (CLI)

Open a new terminal and navigate to the `keycloak-<version>/bin` directory.

```bash
# Login to admin CLI
./kcadm.sh config credentials --server https://localhost:8081 --realm master --user admin --password YOUR_PASSWORD

# Create mysql-mcp realm
./kcadm.sh create realms -s realm=mysql-mcp -s enabled=true

# Create client with client_credentials grant
./kcadm.sh create clients -r mysql-mcp -s clientId=mysql-mcp-client -s enabled=true -s clientAuthenticatorType=client-secret -s secret=test-secret -s serviceAccountsEnabled=true

# Create scopes
./kcadm.sh create client-scopes -r mysql-mcp -s name=read -s protocol=openid-connect
./kcadm.sh create client-scopes -r mysql-mcp -s name=write -s protocol=openid-connect
./kcadm.sh create client-scopes -r mysql-mcp -s name=admin -s protocol=openid-connect
./kcadm.sh create client-scopes -r mysql-mcp -s name=full -s protocol=openid-connect
```

### 4. Verify Token Endpoint

```bash
curl -k -X POST https://localhost:8081/realms/mysql-mcp/protocol/openid-connect/token \
  -d "client_id=mysql-mcp-client" \
  -d "client_secret=test-secret" \
  -d "grant_type=client_credentials"
```

### 5. Issuer URL

Your issuer URL is: `https://localhost:8081/realms/mysql-mcp`

---

## Compliance

mysql-mcp implements:

- **RFC 8414** - OAuth 2.0 Authorization Server Metadata Discovery
- **RFC 7591** - OAuth 2.0 Dynamic Client Registration
- **RFC 9728** - OAuth 2.0 Protected Resource Metadata

---

## Explore Related Topics

- [Tools](Tools) - Complete tool list
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
