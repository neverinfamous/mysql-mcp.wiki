# Instant Deployment: Zero-Friction Enterprise Rollout

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-23-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition

- **Deploy locally via NPX.**
- **Run isolated Docker containers.**
- **Build from source.**
- **Validate setups with health checks.**

## Mission-Critical Prerequisites

- **Node.js 24+** - Required to run both the high-performance MCP server and the MCP Inspector without compatibility issues.
- **MySQL 5.7+ or 8.0+** - Enterprise server to connect to (MySQL 9.x is supported with limitations regarding MySQL Shell driver version mismatches)
- **pnpm** - Package manager

## Choose Your Installation Method

### Method 1: NPM / PNPM (Recommended)

```bash
# Install globally
pnpm add -g @neverinfamous/mysql-mcp

# Run
mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database

# Or run locally via node
node dist/cli.js --transport stdio --mysql mysql://user:password@localhost:3306/database
```

### Method 2: Clone from GitHub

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

### Method 3: Docker

```bash
docker run -i --rm \
  -e MYSQL_HOST=host.docker.internal \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -e MYSQL_DATABASE=database \
  neverinfamous/mysql-mcp:latest \
  --transport stdio
```

> **Note:** The `neverinfamous` Docker namespace is the official organization publishing the container image for `@neverinfamous/mysql-mcp`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/neverinfamous/mysql-mcp).

## Verify Your Installation

Test the server responds to MCP initialization:

**Global Installation (`mysql-mcp`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | mysql-mcp --transport stdio --mysql mysql://user:pass@localhost/db
```

**Local Installation (`node dist/cli.js`):**
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:pass@localhost/db
```

## Next Steps for Enterprise Deployment

- [[Configuration]] - Configure MCP clients and environment variables
- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[OAuth]] - Configure OAuth 2.1 authentication
- [[Performance-Tuning]] - Tune connection pooling and metadata caching
