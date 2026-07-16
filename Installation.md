# Installation

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate-Limiting-yellow?style=for-the-badge)
> **Value Proposition**
> Establish a secure, enterprise-grade foundation for your AI-driven data infrastructure. The `mysql-mcp` server delivers robust capabilities including native OAuth integration, high-performance sandboxed Code Mode execution, distributed rate limiting, and strict execution boundaries to safely scale your autonomous agent operations. [Read the full value proposition](Home).

---

## ✅ Check Prerequisites

- **Current Node.js LTS version** - Required to run the MCP server and Inspector smoothly.
- **a modern MySQL enterprise release (a recent major release is required for native vector embeddings)** - Connect to enterprise servers.
- **Redis (Optional)** - Required for distributed rate limiting.
- **pnpm** - Package manager

## 📦 Choose Your Installation Method

### 🚀 Install via PNPM (Recommended)

```bash
# Install globally
pnpm add -g @neverinfamous/mysql-mcp

# Run
mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database

```

### 🐙 Clone from GitHub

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

### 🐳 Install via Docker

```bash
docker run -i --rm \
  -e MYSQL_HOST=host.docker.internal \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -e MYSQL_DATABASE=database \
  -e REDIS_URL=redis://host.docker.internal:6379 \
  -e MCP_RATE_LIMIT_MAX=100 \
  -e CODEMODE_RATE_LIMIT_MAX=60 \
  writenotenow/mysql-mcp:latest \
  --transport stdio
```

### 🐋 Install via Docker Compose

Run `docker compose up -d` from the root repository to quickly spin up the `mysql-mcp` server alongside a basic observability stack containing Prometheus and Grafana dashboards. Alternatively, run it from the `test-server/infrastructure` directory for the full Datadog and ProxySQL ecosystem.

> **Note:** The Docker image uses the `writenotenow` namespace, whereas the GitHub repo and NPM package use `neverinfamous`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## 🔍 Verify Your Installation

Test the server responds to MCP initialization:

**Global Installation (`mysql-mcp`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | mysql-mcp --transport stdio --mysql mysql://user:pass@localhost/db
```

**Local Installation (`node dist/cli.js`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:pass@localhost/db
```

## 🌐 Explore Related Topics

* [Configuration](Configuration) - Configure MCP clients and environment variables
* [Tools](Tools) - Complete tool list
* [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
* [OAuth](OAuth) - Configure OAuth authentication
* [Performance Tuning](Performance-Tuning) - Tune connection pooling and metadata caching

