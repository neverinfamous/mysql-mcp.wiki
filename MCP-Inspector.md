# MCP Inspector

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)

> **Value Proposition**
> **Accelerate AI prototyping and validate operational safety. The MCP Inspector provides an isolated environment to visually audit tool boundaries, debug complex workflows, and verify agent performance prior to production rollout.** [Read the full value proposition](Home)

---
## Accelerate Enterprise Validation Workflows
```bash
# Launch Inspector
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --allowed-io-roots "C:/temp,/tmp" \
  --mysql mysql://user:password@localhost:3306/database
```
Open **http://localhost:5173** in your browser.

> [!NOTE]
> Global install users can substitute `npx -y @neverinfamous/mysql-mcp` with `mysql-mcp`.

### Test HTTP Transport (MCP v2 Stateless)
```bash
# Start the HTTP server in one terminal:
npx -y @neverinfamous/mysql-mcp --transport http --server-host 0.0.0.0 --port 3000 --allowed-io-roots "C:/temp,/tmp" --mysql mysql://user:password@localhost:3306/database

# In a separate terminal, launch the Inspector pointing to the HTTP endpoint:
npx -y @modelcontextprotocol/inspector http://localhost:3000/mcp
```

> [!WARNING]
> Testing HTTP Transport involves the MCP v2 stateless HTTP architecture on `/mcp`. Ensure your configuration supports the stateless constraints and test the unified POST endpoint. **Stateless Limitations:** When running HTTP Transport in `--stateless` mode, resource subscriptions and progress notifications are completely disabled. Server-Sent Events (SSE) will not function. Do not use this mode if your AI requires long-running task updates.

> [!NOTE]
> The HTTP transport exposes the `/metrics` endpoint. Prometheus can scrape this endpoint. To enable the metrics endpoint, pass the `--metrics-export prometheus` flag.

---

## Leverage Inspector Capabilities

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all tools, view schemas, test with custom inputs |
| **Resources** | View all observability resource endpoints and their current content |
| **Prompts** | Test all prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## Orchestrate Purpose-Built Agent Environments

Test with specific tool subsets (e.g., starter or dba-monitor):
```bash
# Example: Test with starter tools only
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --allowed-io-roots "C:/temp,/tmp" \
  --mysql mysql://user:password@localhost:3306/database \
  --tool-filter "starter"

# Example: Test with DBA Monitoring tools
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --allowed-io-roots "C:/temp,/tmp" \
  --mysql mysql://user:password@localhost:3306/database \
  --tool-filter "dba-monitor"
```

---
## Streamline Enterprise Configuration Export

The Inspector UI provides buttons to export your server configuration:
- **Server Entry** — Copy a single server config for your `mcp.json`
- **Servers File** — Copy a complete `mcpServers` configuration

This makes configuring clients like Cursor or Claude Desktop easy.
---
## Seamlessly Deploy with Docker

```bash
# Start Inspector in Docker
docker run --rm -p 5173:5173 ghcr.io/modelcontextprotocol/inspector:<version>
# Then configure it to connect to your mysql-mcp instance
```

> [!TIP]
> Connect to the `/mcp` endpoint when manually testing MCP v2 HTTP Transport endpoints. The Inspector manages standard HTTP JSON-RPC POST communication automatically.

---
### Accelerate Source Builds (Advanced)

If you are developing the server locally, run the inspector directly against your build:
```bash
cd /path/to/mysql-mcp
pnpm run build
npx -y @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --allowed-io-roots "C:/temp,/tmp" \
  --mysql mysql://user:password@localhost:3306/database
```

## Performance Benchmarks

| Metric | Performance |
| ------ | ----------- |
| `parseToolFilter` | ~32,000-62,000 ops/sec |
| `CodeModeSandbox.create` cold start | ~2.78M ops/sec |
| Sandbox dispose | ~2.37M ops/sec |
| `SandboxPool` init | ~109k ops/sec |
| `Set.has` tool check | ~4.4M ops/sec |
| `Map.get` reverse lookup | ~4.5M ops/sec |
| `Map.get` URI match | ~5.1M ops/sec |
| `validateCode` safe short | ~173k ops/sec |
| `validateCode` blocked | ~298k ops/sec |
| `checkRateLimit` | ~205k ops/sec |
| `sanitizeResult` small payload | ~1.49M ops/sec |
| `prompt` schema parse | ~1.3M ops/sec |

## Explore Related Topics

- [Tools](Tools) - Complete tool list
- [Code Mode](Code-Mode) - Code Mode documentation

### Access External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
