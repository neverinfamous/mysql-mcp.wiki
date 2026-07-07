# Installation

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

## Check Prerequisites

- **Node.js 24+** - Required to run the MCP server and Inspector smoothly.
- **MySQL 5.7+ or 8.0+** - Connect to enterprise servers. MySQL 9.0+ enables native vector embeddings.
- **pnpm** - Package manager

## Choose Your Installation Method

### Install via NPM / PNPM (Recommended)

```bash
# Install globally
pnpm add -g @neverinfamous/mysql-mcp

# Run
mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database

# Or run locally via node
node dist/cli.js --transport stdio --mysql mysql://user:password@localhost:3306/database
```

### Clone from GitHub

```bash
# Clone the repository
git clone https://github.com/neverinfamous/mysql-mcp.git

# Navigate to directory
cd mysql-mcp

# Install dependencies
pnpm install

# Build the project
pnpm run build

# Run the server
node dist/cli.js --transport stdio --mysql mysql://user:password@localhost:3306/database
```

### Install via Docker

```bash
docker run -i --rm \
  -e MYSQL_HOST=host.docker.internal \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -e MYSQL_DATABASE=database \
  writenotenow/mysql-mcp:latest \
  --transport stdio
```

> **Note:** The Docker image uses the `writenotenow` namespace, whereas the GitHub repo and NPM package use `neverinfamous`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## Verify Your Installation

Test the server responds to MCP initialization:

**Global Installation (`mysql-mcp`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | mysql-mcp --transport stdio --mysql mysql://user:pass@localhost/db
```

**Local Installation (`node dist/cli.js`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:pass@localhost/db
```

## Explore Related Topics

* [Configuration](Configuration) - Configure MCP clients and environment variables
* [Tools](Tools) - Complete tool list
* [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
* [OAuth](OAuth) - Configure OAuth 2.1 authentication
* [Performance Tuning](Performance-Tuning) - Tune connection pooling and metadata caching
