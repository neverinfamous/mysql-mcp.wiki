# MCP Inspector

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)

![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)

![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)

![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 💎 Enterprise-Grade Value Proposition

- **Maximize AI Context Windows**: Transform complex database workflows via Code Mode, unlocking up to 90% token efficiency.
- **Accelerate Agent Deployments**: Build autonomous AI integrations instantly with zero-trust telemetry and strict boundaries.
- **Unleash Autonomous Operations**: Equip intelligent agents with granular, schema-enforced database capabilities.
- **Scale Without Bottlenecks**: Sustain high-throughput agent swarms with robust, enterprise-grade connection pooling.
- **Secure Every Transaction**: Fortify your infrastructure with native OAuth 2.1 authentication and sandboxed execution.

---
## Get Started Quickly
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

## Review Platform Capabilities

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all tools, view schemas, test with custom inputs |
| **Resources** | View all observability resource endpoints and their current content |
| **Prompts** | Test all prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## Curate Focused Tool Contexts

Test with specific tool subsets:
```bash
# Test with starter tools only
npx @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --mysql mysql://user:pass@localhost:3306/db \
  --tool-filter "starter"

# Test with DBA Monitoring tools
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

This makes configuring clients like Cursor or Claude Desktop easy.
---
## Run with Docker

```bash
# Start Inspector in Docker
docker run --rm --network host ghcr.io/modelcontextprotocol/inspector:latest
# Then configure it to connect to your mysql-mcp instance
```



> **Tip:** Connect to the `/sse` endpoint instead of `/mcp` when manually testing HTTP transport endpoints. The Inspector manages session negotiation automatically.

---
## Explore Related Topics

- [[Tools]] - Complete tool list
- [[Code-Mode]] - Code Mode documentation

### External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
