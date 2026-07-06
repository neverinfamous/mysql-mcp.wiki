
# MCP Inspector

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)

![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)

![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)

![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 🚀 Value Proposition

Accelerate your development cycle by visually testing all 241 tools in real-time. Debug complex AI workflows, securely verify OAuth 2.1 integrations, and interactively inspect Code Mode executions with unprecedented clarity. With one-click configuration exports for instant IDE integration, the MCP Inspector transforms troubleshooting into a seamless, high-velocity experience.

Use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) to visually test and debug **mysql-mcp**. Test our Enterprise-grade toolkit interactively. Access all 241 specialized tools. Evaluate our Code Mode (`mysql_execute_code`). Code Mode dramatically reduces token usage (70–90%). Verify highly secure OAuth 2.1 integration. The Inspector provides an interactive web UI. Browse tools, resources, and prompts effortlessly.

> **Note:**

 We recommend Node.js 24+ to satisfy both the mysql-mcp server and MCP Inspector requirements simultaneously.
---
## Accelerate Your Testing (Quick Start)
```bash
# Build mysql-mcp first
cd /path/to/mysql-mcp
npm run build

# Launch Inspector with mysql-mcp
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:password@localhost:3306/database
```
Open **http://localhost:5173** in your browser.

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

> **Tip:** When testing Streamable HTTP transport endpoints manually (e.g., via `curl`), you must include the `-H "Mcp-Session-Id"` header obtained from the `/mcp` initialize response. The MCP Inspector automatically manages this session negotiation for you.

---
## Expand Your Knowledge

- [[Tools]] - Complete tool list
- [[Code-Mode]] - Code Mode documentation

### External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
