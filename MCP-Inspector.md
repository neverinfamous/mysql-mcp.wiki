# MCP Inspector

Use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) to visually test and debug mysql-mcp. The Inspector is a developer tool that provides an interactive web UI for browsing tools, resources, and prompts.

> **Note:** MCP Inspector requires Node.js ^22.7.5

---

## Quick Start

```bash
# Build mysql-mcp first
cd /path/to/mysql-mcp
npm run build

# Launch Inspector with mysql-mcp
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```

Open **http://localhost:6274** in your browser.

---

## What You Can Do

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all 230+ tools, view schemas, test with custom inputs |
| **Resources** | View all 18 resources and their current content |
| **Prompts** | Test all 19 prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## CLI Mode

For scripting and automation, use CLI mode:

```bash
# List all tools
npx @modelcontextprotocol/inspector --cli node dist/cli.js \
  --transport stdio --mysql mysql://user:pass@localhost:3306/db \
  --method tools/list

# Call a specific tool
npx @modelcontextprotocol/inspector --cli node dist/cli.js \
  --transport stdio --mysql mysql://user:pass@localhost:3306/db \
  --method tools/call --tool-name mysql_list_tables

# List resources
npx @modelcontextprotocol/inspector --cli node dist/cli.js \
  --transport stdio --mysql mysql://user:pass@localhost:3306/db \
  --method resources/list

# List prompts
npx @modelcontextprotocol/inspector --cli node dist/cli.js \
  --transport stdio --mysql mysql://user:pass@localhost:3306/db \
  --method prompts/list
```

---

## With Tool Filtering

Test with specific tool subsets:

```bash
# Test with starter tools only (39 tools)
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "starter"

# Test with DBA Monitoring tools (36 tools)
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "dba-monitor"
```

---

## Configuration Export

The Inspector UI provides buttons to export your server configuration:

- **Server Entry** — Copy a single server config for your `mcp.json`
- **Servers File** — Copy a complete `mcpServers` configuration

This makes it easy to configure Cursor, Claude Desktop, or other MCP clients.

---

## Docker Usage

```bash
# Start Inspector in Docker
docker run --rm --network host ghcr.io/modelcontextprotocol/inspector:latest

# Then configure it to connect to your mysql-mcp instance
```

---

## External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
