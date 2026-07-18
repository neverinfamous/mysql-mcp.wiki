# Installation

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate-Limiting-yellow?style=for-the-badge)
> **Value Proposition**
> **Deploy a secure, resilient, enterprise-grade foundation for AI-driven database operations. Built with native comprehensive security—including distributed rate limiting and strict execution boundaries—our architecture safely isolates and scales your autonomous agents with complete peace of mind.** [Read the full value proposition](Home).

---

## ✅ Verify Prerequisites

- **Current Node.js LTS version** - Required to run the MCP server and Inspector smoothly.
- **A modern MySQL release** - Required for database connections. A recent major release is required for native vector embeddings.
- **Redis (Optional)** - Required for distributed rate limiting.
- **pnpm** - Package manager

## 📦 Choose Deployment Strategies

> **Note:** Connection configuration is supported both via the CLI flag (`--mysql`) and Environment Variables.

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
  writenotenow/mysql-mcp:latest \
  --transport stdio
```

### 🐋 Install via Docker Compose

Run `docker compose up -d` from the repository root to spin up a minimal `mysql-mcp` stack, which includes basic observability with Prometheus and Grafana. For the comprehensive Datadog test ecosystem, deploy from the `test-server/infrastructure` directory.

> [!NOTE]
> The Docker image uses the `writenotenow` namespace, whereas the GitHub repo and NPM package use `neverinfamous`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## 🔍 Validate Deployment

Test the server responds to MCP initialization:

**Global Installation (`mysql-mcp`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}' | mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database
```

**Local Installation (`node dist/cli.js`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:password@localhost:3306/database
```

## 🌐 Explore Related Topics

* [Configuration](Configuration) - Configure MCP clients and environment variables
* [Tools](Tools) - Complete tool list
* [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
* [OAuth](OAuth) - Configure OAuth authentication
* [Performance Tuning](Performance-Tuning) - Tune connection pooling and metadata caching

