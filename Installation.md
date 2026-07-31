# Installation

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)
> **Value Proposition**
> **Establish a robust foundation for enterprise AI integrations. Deploy securely across any environment with flexible installation options, distributed rate limiting, and strict operational boundaries.** [Read the full value proposition](Home).

---

## Enterprise Prerequisites

Deploy reliably and efficiently, laying a resilient foundation for your AI-driven database operations.

- **Current Node.js LTS version** - Required to run the MCP server and Inspector smoothly.
- **A modern MySQL release** - Required for database connections. A recent major release is required for native vector embeddings.
- **Redis (Optional)** - Required for distributed rate limiting.
- **pnpm** - Package manager

## Flexible Deployment Architectures

> **Note:** Connection configuration is supported both via the CLI flag (`--mysql`) and Environment Variables.

### 🚀 Quick Start via NPX (Recommended)

```bash
# Run directly without installation
npx -y @neverinfamous/mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database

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
  -e ALLOWED_IO_ROOTS=/data \
  writenotenow/mysql-mcp:latest \
  --transport stdio
```

### 🐋 Install via Docker Compose

Run `docker compose up -d` from the repository root to spin up a minimal `mysql-mcp` stack, which does not include pre-loaded Grafana dashboards; you must build your own. For the Datadog test ecosystem and pre-loaded Grafana dashboards, deploy from the `test-server/infrastructure` directory.

> [!NOTE]
> The Docker image uses the `writenotenow` namespace, whereas the GitHub repo and NPM package use `neverinfamous`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## 🔍 Validate Deployment

Test the server responds to MCP initialization:

**Using NPX (`npx -y @neverinfamous/mysql-mcp`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}' | npx -y @neverinfamous/mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database
```

**Local Installation (`node dist/cli.js`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:password@localhost:3306/database
```

**HTTP Transport (MCP v2 Stateless via `POST /mcp`):**
```bash
curl -k -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"<protocol-version>","capabilities":{},"clientInfo":{"name":"test","version":"<client-version>"}}}'
```

> [!WARNING]
> **Stateless Limitations:** When running HTTP Transport in `--stateless` mode, resource subscriptions and progress notifications are completely disabled. Server-Sent Events (SSE) will not function. Do not use this mode if your AI requires long-running task updates.

## Performance Benchmarks

| Metric | Performance |
| ------ | ----------- |
| `parseToolFilter` | ~32,000-62,000 ops/sec |
| `CodeModeSandbox.create` cold start | ~2.78M ops/sec |
| Sandbox dispose | ~2.37M ops/sec |
| `SandboxPool` init | ~109k ops/sec |
| `Set.has` tool check | ~4.4M ops/sec |
| `Map.get` reverse lookup | ~4.5M ops/sec |
| `Map.get` URI match | ~5.1M ops/sec |
| `validateCode` safe short | ~173k ops/sec |
| `validateCode` blocked | ~298k ops/sec |
| `checkRateLimit` | ~205k ops/sec |
| `sanitizeResult` small payload | ~1.49M ops/sec |
| `prompt` schema parse | ~1.3M ops/sec |

## Explore Related Topics

- [Configuration](Configuration) - Configure MCP clients and environment variables
- [Tools](Tools) - Complete tool list
- [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
- [OAuth](OAuth) - Configure OAuth authentication
- [Performance Tuning](Performance-Tuning) - Tune connection pooling and metadata caching
