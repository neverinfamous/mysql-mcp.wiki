# Installation

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition
Deploy the ultimate AI-native MySQL agent and instantly automate complex, mission-critical data operations. Accelerate enterprise database management by securely exposing 241 specialized tools directly to your AI workflows. 

**mysql-mcp** is the premier Enterprise-grade MySQL MCP Server:
- **Impenetrable Security**: Full OAuth 2.1 authentication and zero-trust execution.
- **High-Performance**: Connection pooling and token-optimized payloads that slash AI execution costs.
- **Cost Reduction**: Harness the revolutionary Code Mode (`mysql_execute_code`) to reduce token usage by 70–90%.
- **Deterministic Reliability**: Rely on strict schema validation (`.safeParse()`) to guarantee autonomous, self-healing recovery across your entire infrastructure.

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
npx @neverinfamous/mysql-mcp --transport stdio --mysql mysql://user:password@localhost:3306/database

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

> **Note:** The `writenotenow` Docker namespace is the official organization publishing the container image for `@neverinfamous/mysql-mcp`.

For Docker setup details, see the [Docker Hub page](https://hub.docker.com/r/writenotenow/mysql-mcp).

## Verify Your Installation

Test the server responds to MCP initialization:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"0.1.0"}}}' | node dist/cli.js --transport stdio --mysql mysql://user:pass@localhost/db
```

## Expand Your Knowledge (Next Steps)

- [[Configuration]] - Configure MCP clients and environment variables
- [[Tools]] - Complete tool list
- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[OAuth]] - Configure OAuth 2.1 authentication
- [[Performance-Tuning]] - Tune connection pooling and metadata caching
