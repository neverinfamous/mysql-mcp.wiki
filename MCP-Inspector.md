# MCP Inspector

## 🚀 Value Proposition
Test all 241 tools visually. Debug AI workflows in real-time. Verify OAuth 2.1 securely. Inspect Code Mode executions interactively. Export configurations with one click.

Use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) to visually test and debug mysql-mcp's unparalleled Enterprise-grade toolkit (v3.2.2). This includes all 241 specialized tools, our revolutionary Code Mode, and highly secure OAuth 2.1 integration. The Inspector is a developer tool that provides an interactive web UI for browsing tools, resources, and prompts.

> **Note:** MCP Inspector requires Node.js ^22.7.5

---

## Accelerate Your Testing (Quick Start)

```bash
# Build mysql-mcp first
cd /path/to/mysql-mcp
pnpm run build

# Launch Inspector with mysql-mcp
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```

Open **http://localhost:6274** in your browser.

---

## Discover What You Can Do

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all 241 tools, view schemas, test with custom inputs |
| **Resources** | View all 19 observability resource endpoints and their current content |
| **Prompts** | Test all 19 prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---



## Optimize With Tool Filtering

Test with specific tool subsets:

```bash
# Test with starter tools only (43 tools)
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "starter"

# Test with DBA Monitoring tools (43 tools)
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "dba-monitor"
```

---

## Export Your Configuration

The Inspector UI provides buttons to export your server configuration:

- **Server Entry** — Copy a single server config for your `mcp.json`
- **Servers File** — Copy a complete `mcpServers` configuration

This makes it easy to configure Cursor, Claude Desktop, or other MCP clients.

---

## Launch via Docker Usage

```bash
# Start Inspector in Docker
docker run --rm --network host ghcr.io/modelcontextprotocol/inspector:latest

# Then configure it to connect to your mysql-mcp instance
```

---

## Expand Your Knowledge (External Resources)

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
