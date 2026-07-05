# Installation

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


## 🚀 Value Proposition
Deploy the ultimate AI-native MySQL agent and instantly automate complex, mission-critical data operations. Accelerate enterprise database management by securely exposing 241 specialized tools directly to your AI workflows. 

**mysql-mcp** is the premier Enterprise-grade MySQL MCP Server. It features impenetrable OAuth 2.1 authentication, high-performance connection pooling, and token-optimized payloads that slash AI execution costs. Harness the revolutionary Code Mode (`mysql_execute_code`) to reduce token usage by 70–90%, while relying on deterministic error handling to guarantee autonomous, self-healing recovery across your entire infrastructure.

## Check Your Prerequisites

- **Node.js 24+** - Required to run both the high-performance MCP server and the MCP Inspector without compatibility issues.
- **MySQL 5.7+ or 8.0+** - Enterprise server to connect to
- **pnpm** - Package manager

## Choose Your Installation Method

### Method 1: NPM / PNPM (Recommended)

```bash
# Install globally
pnpm add -g @neverinfamous/mysql-mcp

# Run
mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database

# Or use npx without installing
npx @neverinfamous/mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database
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
docker run -i --rm writenotenow/mysql-mcp:latest \
  --transport stdio \
  --mysql mysql://user:password@host.docker.internal:3306/database
```

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## Verify Your Installation

Test the server responds to MCP initialization:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:pass@localhost/db
```

## Expand Your Knowledge (Next Steps)

- [[Configuration]] - Configure MCP clients and environment variables
- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[OAuth]] - Configure OAuth 2.1 authentication
- [[Performance-Tuning]] - Tune connection pooling and metadata caching
