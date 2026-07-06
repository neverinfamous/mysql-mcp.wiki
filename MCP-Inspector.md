
# MCP Inspector

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)

![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)

![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)

![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 💎 Value Proposition

The enterprise-grade MySQL integration for AI agents. Drastically reduce LLM token overhead with sandboxed Code Mode execution, scale seamlessly with built-in connection pooling, and enforce zero-trust security via strict OAuth 2.1 access controls.

> **Note:**

 You must use Node.js 24+ to satisfy server and Inspector requirements.
---
## Quick Start
```bash
# Build mysql-mcp first
cd /path/to/mysql-mcp
pnpm run build

# Launch Inspector with mysql-mcp
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```
Open **http://localhost:5173** in your browser.

### Test HTTP Transport
```bash
# Start the HTTP server in one terminal:
node dist/cli.js --transport http --server-host 0.0.0.0 --port 3001 --allowed-io-roots /data --mysql mysql://user:password@localhost:3306/database

# In a separate terminal, launch the Inspector pointing to the SSE endpoint:
npx @modelcontextprotocol/inspector http://localhost:3001/sse
```

---

## Platform Capabilities

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all 200+ tools, view schemas, test with custom inputs |
| **Resources** | View all 23 observability resource endpoints and their current content |
| **Prompts** | Test all 19 prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## Tool Filtering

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
## Export Configuration

The Inspector UI provides buttons to export your server configuration:
- **Server Entry** — Copy a single server config for your `mcp.json`
- **Servers File** — Copy a complete `mcpServers` configuration

This makes configuring clients like Cursor or Claude Desktop easy.
---
## Docker Usage

```bash
# Start Inspector in Docker
docker run --rm --network host ghcr.io/modelcontextprotocol/inspector:latest
# Then configure it to connect to your mysql-mcp instance
```

> **Note:** The Docker image uses the `writenotenow` namespace, whereas the GitHub repo and NPM package use `neverinfamous`.

> **Tip:** When manually testing HTTP transport endpoints, connect to the `/sse` endpoint instead of `/mcp`. The Inspector manages session negotiation for you.

---
## See Also

- [[Tools]] - Complete tool list
- [[Code-Mode]] - Code Mode documentation

### External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
