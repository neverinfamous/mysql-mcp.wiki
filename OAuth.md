# Authorization & Identity Management


> **Value Proposition**
> **Secure your database ecosystem with fine-grained access controls. Our OAuth 2.1 integration supports a zero-trust enterprise architecture, leveraging scope-based permissions to establish clear security boundaries for autonomous AI agents. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

---
## Configure Authentication

> [!NOTE]
> OAuth 2.1 requires the `http` transport. Desktop clients (such as Claude Desktop and Cursor) using `mcp.json` and `stdio` cannot natively use OAuth 2.1. See the sections below for details.

Secure your deployments and enforce access boundaries. Enable enterprise OAuth 2.1 via standard CLI arguments:

```bash
npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3000 --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database \
          --oauth-enabled \
          --oauth-issuer http://localhost:8082/realms/mysql-mcp \
          --oauth-audience mysql-mcp-client
```

Or with environment variables:

```bash
# OAuth
export OAUTH_ENABLED=true
export OAUTH_ISSUER=http://localhost:8082/realms/mysql-mcp
export OAUTH_AUDIENCE=mysql-mcp-client

# Database
export MYSQL_HOST=localhost
export MYSQL_PORT=3306
export MYSQL_USER=user
export MYSQL_PASSWORD=password
export MYSQL_DATABASE=database

npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3000 --allowed-io-roots "/data"
```

> **Note:** The `--mysql <uri>` argument is supported in addition to environment variables.

> [!NOTE]
> Global install users can substitute `npx -y @neverinfamous/mysql-mcp` with `mysql-mcp`.

---

## Configure Authorization Parameters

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
| `read` | Read-only operations | Read-only operations (e.g., querying data, schema introspection, monitoring, and statistics) |
| `write` | Data modification | Data modification operations (e.g., writing data, transactions, document store, and vector embeddings) |
| `admin` | Administrative operations | Administrative operations (e.g., database management, code mode execution, shell utilities, and security roles) |

**Note:** The scope mapping table above is illustrative and omits major meta-groups (e.g., `spatial`, `optimization`, `sysschema`). To maintain a strict security boundary, highly privileged operations like Code Mode (`mysql_execute_code`) and the `shell` group explicitly require the `admin` scope.

### Pattern Scopes

Fine-grained access with pattern scopes:

| Pattern | Example | Description |
|---------|---------|-------------|
| `db:*` | `db:mydb` | Access to specific database |
| `table:*:*` | `table:mydb:users` | Access to specific table |

> [!NOTE]
> When `db:*` or `table:*:*` restrictions are active (without `full`/`admin`), server-wide monitoring, replication, ProxySQL, MySQL Router, InnoDB Cluster, shell, and `/metrics` endpoints are fail-closed, cross-schema stored function calls (`other_db.func()`) in SQL or `where`/`filter`/`condition` arguments require `db:<schema>`, and stateful HTTP `/mcp` sessions are bound to the authenticated principal `(sub, client_id)`.

---

## Configure Keycloak Identity Brokering

Centralize your security posture. Easily integrate with enterprise identity providers like Keycloak to broker zero-trust agent access.

### Verify Prerequisites

Download Keycloak from [keycloak.org](https://www.keycloak.org/downloads) and extract it. These steps were reviewed against **Keycloak 26.8.2** (the current stable release); `mysql-mcp` only validates standard JWT/JWKS tokens, so it works with any recent 26.x release.

> [!NOTE]
> Windows users should use `.bat` scripts (e.g., `kc.bat`, `kcadm.bat`) instead of `.sh` and `set` or `$env:` instead of `export` for environment variable configuration.

### 1. Start Keycloak

```bash
cd keycloak-[version]/bin
./kc.sh start-dev --http-port 8082
```

Wait for: `Keycloak started in X.XXs. Listening on: http://localhost:8082`

> [!NOTE]
> Since Keycloak 26.6, dev mode binds to `localhost` by default (previously all interfaces). If Keycloak runs in a container or must be reachable from another machine, add `--http-host=0.0.0.0`.

### 2. Create Admin Account

1. Open http://localhost:8082
2. Create an admin user on first access

### 3. Create Realm and Client (CLI)

Navigate to the `keycloak-[version]/bin` directory. (Note: On Windows, use `.\kcadm.bat` instead of `./kcadm.sh`).

```bash
# Login to admin CLI
./kcadm.sh config credentials --server http://localhost:8082 --realm master --user admin --password YOUR_PASSWORD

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
curl -X POST http://localhost:8082/realms/mysql-mcp/protocol/openid-connect/token \
  -d "client_id=mysql-mcp-client" \
  -d "client_secret=test-secret" \
  -d "grant_type=client_credentials"
```

### 5. Issuer URL

Your issuer URL is: `http://localhost:8082/realms/mysql-mcp`

---

## Compliance

mysql-mcp implements:

- **RFC 8414** - OAuth 2.0 Authorization Server Metadata Discovery (enforces HTTPS except explicit local loopback dev, DNS-resolved private/reserved IP SSRF blocking, `redirect: "error"`, and 64 KiB response bounds)
- **RFC 7591** - Metadata schema parsing (`registration_endpoint` discovery; resource server does not host a DCR endpoint)
- **RFC 9728** - OAuth 2.0 Protected Resource Metadata
- **JWT / JWKS Hardening** - Enforces asymmetric `algorithms`, `protectedHeader.typ` allowlisting (`jwt`, `at+jwt`, `application/at+jwt`), non-empty `sub` or `client_id`, and SSRF/redirect/size-guarded JWKS fetches via `jose.customFetch`

---

## Explore Related Topics

- [Tools](Tools) - Curated Tool Showcase
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
