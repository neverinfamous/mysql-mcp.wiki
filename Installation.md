# Enterprise Installation & Deployment

> **Value Proposition**
> **Accelerate deployment and manage AI infrastructure reliably. Deploy securely across diverse environments with flexible installation options, distributed rate limiting, and clear operational boundaries. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

---

## Prerequisites

Accelerate your path to production with infinitely scalable deployment options engineered to establish an unbreakable, high-performance foundation for AI orchestration.

- **Current Node.js LTS version** - Required to run the MCP server and Inspector smoothly.
- **A modern MySQL release** - Required for database connections. A recent major release is required for native vector embeddings.
- **Redis (Optional)** - Required for distributed rate limiting.
- **pnpm** - Package manager

## 🏗️ Flexible Deployment Strategies

Support integration with adaptable, enterprise-ready deployment architectures.

> [!NOTE]
> Connection configuration is supported both via the CLI flag (`--mysql`) and Environment Variables.

### 🚀 Quick Start via NPX (Recommended)

```bash
# Run directly without installation
npx -y @neverinfamous/mysql-mcp --transport stdio --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
```

### 📦 Install Globally via PNPM

```bash
pnpm add -g @neverinfamous/mysql-mcp

# Run the server
mysql-mcp --transport stdio --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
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
node dist/cli.js --transport stdio --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
```

### 🐳 Install via Docker

```bash
docker run -i --rm \
  -e MYSQL_HOST=host.docker.internal \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -e MYSQL_DATABASE=database \
  -e ALLOWED_IO_ROOTS="/data" \
  writenotenow/mysql-mcp:latest \
  --transport stdio
```

### 🐋 Install via Docker Compose

Achieve production-ready observability out-of-the-box. Navigate to the `examples/` directory and use the provided Docker Compose templates to deploy your AI database stack. The repository root does not contain a docker compose file.

> [!NOTE]
> The GitHub repo and NPM package use the `neverinfamous` namespace; the Docker image uses `writenotenow/mysql-mcp`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## 🔍 Validate Deployment

Test the server responds to MCP initialization:

**Using NPX (`npx -y @neverinfamous/mysql-mcp`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}' | npx -y @neverinfamous/mysql-mcp --transport stdio --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
```

**Local Installation (`node dist/cli.js`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}' | node dist/cli.js --transport stdio --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
```

**HTTP Transport (Streamable Mode):**
First, start the server:
```bash
npx -y @neverinfamous/mysql-mcp --transport http --server-host 127.0.0.1 --port 3000 --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
```
Then, connect your Streamable HTTP MCP client to `http://localhost:3000/mcp`.

**HTTP Transport (Stateless Mode):**
First, start the server:
```bash
npx -y @neverinfamous/mysql-mcp --transport http --stateless --server-host 127.0.0.1 --port 3000 --allowed-io-roots "/data" --mysql mysql://user:password@localhost:3306/database
```
Then, initialize the session:
```bash
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}'
```

> [!WARNING]
> **Stateless Limitations:** When using HTTP Transport (`--transport http`) with the `--stateless` flag, the server operates in a stateless mode. Resource subscriptions and progress notifications are completely disabled. Server-Sent Events (SSE) will not function. Do not use this mode if your AI requires long-running task updates.

## Performance Benchmarks

Engineered for high-throughput operations, the server delivers sub-millisecond overhead across schema parsing, rate limiting, and Code Mode sandbox initialization. For comprehensive benchmark data, refer to [Performance Tuning](Performance-Tuning).

## Explore Related Topics

- [Configuration](Configuration) - Configure MCP clients and environment variables
- [Tools](Tools) - Curated Tool Showcase
- [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
- [OAuth](OAuth) - Configure OAuth authentication
- [Performance Tuning](Performance-Tuning) - Tune connection pooling and metadata caching
