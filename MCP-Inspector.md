# MCP Inspector


> **Value Proposition**
> **Accelerate AI prototyping and validate operational safety. The MCP Inspector provides an isolated environment to visually audit tool boundaries, debug complex workflows, and verify agent performance prior to production rollout.** [Read the full value proposition](Home).

---
## Validate Agent Workflows
```bash
# Launch Inspector
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --allowed-io-roots "C:/Users/chris/Desktop/mysql-mcp/.agents/scratch" \
  --mysql mysql://user:password@localhost:3306/database
```
Open **http://localhost:5173** in your browser.

> [!NOTE]
> Global install users can substitute `npx -y @neverinfamous/mysql-mcp` with `mysql-mcp`.

### Differentiate Transports

The MCP Inspector works seamlessly out-of-the-box with the default `stdio` transport.

If you choose to test with the HTTP transport (`--transport http`), note that the Inspector requires Server-Sent Events (SSE). SSE is natively supported by the standard Streamable HTTP transport, making it fully compatible.

However, the optional `--stateless` flag disables SSE, enabling the MCP stateless architecture. To test the stateless HTTP endpoint, you cannot use the Inspector; you must use `curl` instead:

```bash
# Start the HTTP server in one terminal:
npx -y @neverinfamous/mysql-mcp --transport http --stateless --server-host 0.0.0.0 --port 3000 --allowed-io-roots "C:/Users/chris/Desktop/mysql-mcp/.agents/scratch" --mysql mysql://user:password@localhost:3306/database

# In a separate terminal, test the unified POST endpoint using curl:
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "<protocol-version>", "capabilities": {}, "clientInfo": {"name": "test", "version": "<client-version>"}}}'
```

> [!WARNING]
> Testing the optional stateless HTTP Transport involves the MCP stateless architecture on `/mcp`. Ensure your configuration supports the stateless constraints and test the unified POST endpoint.
> 
> **Stateless Limitations:** When using HTTP Transport (`--transport http`) **with the `--stateless` flag**, the server operates in a stateless mode. Resource subscriptions and progress notifications are completely disabled. Server-Sent Events (SSE) will not function. Do not use this mode if your AI requires long-running task updates.

> [!NOTE]
> The `/metrics` endpoint can be enabled by passing the `--metrics-export prometheus` CLI flag or setting the `MCP_METRICS_EXPORT=prometheus` environment variable. When using HTTP transport, it is exposed natively. When using `stdio` transport, it will spawn a standalone background HTTP server on port 3000 to expose the metrics.

See [HTTP Transport](HTTP-Transport) and [Configuration](Configuration) for more details.

---

## Explore Inspector Capabilities

| Tab | Capability |
|-----|------------|
| **Tools** | Browse all tools, view schemas, test with custom inputs |
| **Resources** | View all observability resource endpoints and their current content |
| **Prompts** | Test all prompts with custom arguments |
| **Notifications** | View server logs and notifications in real-time |

---

## Test Custom Tool Configurations

Test with specific tool subsets (e.g., codemode or dba-monitor):
```bash
# Example: Test with codemode tools only
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --allowed-io-roots "C:/Users/chris/Desktop/mysql-mcp/.agents/scratch" \
  --mysql mysql://user:password@localhost:3306/database \
  --tool-filter "codemode"

# Example: Test with DBA Monitoring tools
npx -y @modelcontextprotocol/inspector npx -y @neverinfamous/mysql-mcp \
  --transport stdio \
  --allowed-io-roots "C:/Users/chris/Desktop/mysql-mcp/.agents/scratch" \
  --mysql mysql://user:password@localhost:3306/database \
  --tool-filter "dba-monitor"
```

---
## Export Configuration

The Inspector UI provides buttons to export your server configuration:
- **Server Entry** — Copy a single server config for your `mcp.json`
- **Servers File** — Copy a complete `mcpServers` configuration

This makes configuring clients like Cursor or Claude Desktop easy.
---
## Seamlessly Deploy with Docker

```bash
# Start Inspector in Docker
docker run --rm -p 5173:5173 ghcr.io/modelcontextprotocol/inspector:latest
# Then configure it to connect to your mysql-mcp instance
```

> [!TIP]
> When testing the stateless HTTP Transport endpoints manually, direct your requests to the `/mcp` path.

---
### Accelerate Source Builds (Advanced)

If you are developing the server locally, run the inspector directly against your build:
```bash
cd /path/to/mysql-mcp
pnpm run build
npx -y @modelcontextprotocol/inspector node dist/cli.js \
  --transport stdio \
  --allowed-io-roots "C:/Users/chris/Desktop/mysql-mcp/.agents/scratch" \
  --mysql mysql://user:password@localhost:3306/database
```

## Performance Benchmarks

Engineered for high-throughput operations, the server delivers microsecond-level latency across schema parsing, rate limiting, and Code Mode sandbox initialization. For comprehensive benchmark data, refer to [Performance Tuning](Performance-Tuning).

## Explore Related Topics

- [Tools](Tools) - Curated overview of available tools
- [Code Mode](Code-Mode) - Code Mode documentation

### Access External Resources

- [MCP Inspector GitHub](https://github.com/modelcontextprotocol/inspector)
- [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
- [MCP Debugging Guide](https://modelcontextprotocol.io/docs/tools/debugging)
