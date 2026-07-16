# MCP Inspector

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Accelerate workflow development and testing. mysql-mcp integrates flawlessly with the MCP Inspector, providing a powerful graphical interface to rapidly validate configurations, verify tool responses, and ensure total system reliability.** [Read the full value proposition](Home).

---
## Accelerate Your Validation Workflow
```bash
# Launch Inspector with mysql-mcp
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```
Open **http://localhost:5173** in your browser.

### Test SSE Transport
```bash
# Start the HTTP server in one terminal:
npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3001 --allowed-io-roots /data --mysql mysql://user:password@localhost:3306/database

# In a separate terminal, launch the Inspector pointing to the SSE endpoint:
npx -y @modelcontextprotocol/inspector http://localhost:3001/sse
```

> [!NOTE]
> When testing the SSE Transport, the `/metrics` endpoint also becomes available on the server for Prometheus scraping, provided the `--metrics-export` flag (`MCP_METRICS_EXPORT`) is explicitly enabled (it defaults to `false`).

---

## Leverage Inspector Capabilities

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all tools, view schemas, test with custom inputs |
| **Resources** | View all observability resource endpoints and their current content |
| **Prompts** | Test all prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## Orchestrate Focused Tool Environments

Test with specific tool subsets (e.g., starter or dba-monitor):
```bash
# Example: Test with starter tools only
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "starter"

# Example: Test with DBA Monitoring tools
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "dba-monitor"
```

---
## Export Your Configuration

The Inspector UI provides buttons to export your server configuration:
- **Server Entry** — Copy a single server config for your `mcp.json`
- **Servers File** — Copy a complete `mcpServers` configuration

This makes configuring clients like Cursor or Claude Desktop easy.
---
## Run with Docker

```bash
# Start Inspector in Docker
docker run --rm -p 5173:5173 ghcr.io/modelcontextprotocol/inspector:latest
# Then configure it to connect to your mysql-mcp instance
```



> [!TIP]
> Connect to the `/sse` endpoint instead of `/mcp` when manually testing SSE Transport endpoints. The Inspector manages session negotiation automatically.

---
## Explore Related Topics

* [Tools](Tools) - Complete tool list
* [Code Mode](Code-Mode) - Code Mode documentation

### Build from Source (Advanced)

If you are developing the server locally, you can run the inspector directly against your build:
```bash
cd /path/to/mysql-mcp
pnpm run build
npx -y @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```

### External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
