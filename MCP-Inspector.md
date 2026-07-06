
# Total Visibility: The MCP Inspector

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)

![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)

![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)

![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 🚀 Value Proposition

- **Explore all 241 tools visually.**
- **Test endpoints without writing code.**
- **Debug connections and payloads.**
- **Export configurations directly.**

> **Note:**

 Node.js 24+ is required to satisfy both the mysql-mcp server and MCP Inspector requirements simultaneously.
---
## Accelerate Your Testing (Quick Start)
```bash
# Build mysql-mcp first
cd /path/to/mysql-mcp
pnpm run build

# Launch Inspector with mysql-mcp
npx @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```
Open **http://localhost:5173** in your browser.

### Test HTTP Transport
```bash
# Start the HTTP server in one terminal:
npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3001 --allowed-io-roots /data --mysql mysql://user:password@localhost:3306/database

# In a separate terminal, launch the Inspector pointing to the SSE endpoint:
npx @modelcontextprotocol/inspector http://localhost:3001/sse
```

---

## Discover What You Can Do

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all 241 tools, view schemas, test with custom inputs |
| **Resources** | View all 23 observability resource endpoints and their current content |
| **Prompts** | Test all 19 prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## Optimize With Tool Filtering

Test with specific tool subsets:
```bash
# Test with starter tools only (43 tools)
npx @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "starter"

# Test with DBA Monitoring tools (43 tools)
npx @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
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

> **Tip:** When testing Streamable HTTP transport endpoints manually (e.g., via `curl`), you must include the `-H "Mcp-Session-Id"` header obtained from the `/mcp` initialize response. The MCP Inspector automatically manages this session negotiation for you.

---
## Expand Your Knowledge

- [[Tools]] - Complete tool list
- [[Code-Mode]] - Code Mode documentation

### External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
