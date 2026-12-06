# Code Mode: Unparalleled Multi-Step Autonomous Execution

> **Value Proposition**
> **Orchestrate multi-step database operations securely within a unified, high-performance V8 execution context. Minimize network latency and maximize LLM token efficiency to significantly accelerate autonomous AI workflows. Gain continuous insights with robust metrics and real-time observability.** [Read the full value proposition](Home).

---
## Comprehensive API Access

Execute hyper-complex database operations securely within an impenetrable V8 sandbox. Code Mode minimizes network latency and eliminates redundant context roundtrips by consolidating multiple queries into a single, high-performance execution.

---

## ⚡ Minimize Network Latency

```javascript
// Get host summary and wait event statistics in one execution
const hostStats = await mysql.sys.hostSummary();
const waitStats = await mysql.sys.waitSummary({ limit: 5 });

return {
  host: hostStats,
  topWaits: waitStats
};
```

---

## API Reference

The `mysql` object natively exposes all available tool capabilities through a cohesive, unified API. Developers and agents can invoke `mysql.help()` within Code Mode to dynamically discover capabilities:

| Group | Methods | Example |
|-------|---------|---------|
| `mysql.sys`          | includes diagnostic methods like `hostSummary`, `schemaStats`, etc.   | `mysql.sys.hostSummary()`                 |
| `mysql.docstore`     | includes document store methods                                       | `mysql.docstore.find(...)`                |

### Naming Conventions

Tool names strip prefixes and convert to camelCase. A key exception exists:
- Core tools map to `mysql.core`
- Non-core tool groups map to their respective namespace.

| Tool Name | API Call | Alias |
|-----------|----------|-------|
| `mysql_doc_find`          | `mysql.docstore.docFind(args)`     | `mysql.docstore.find(args)` |
| `mysql_sys_host_summary`  | `mysql.sys.sysHostSummary()`       | `mysql.sys.hostSummary()` |

### Positional Shorthand

Common tools accept positional arguments for convenience:
```javascript
// These are equivalent:
await mysql.core.query("SELECT * FROM users");
await mysql.core.query({ query: "SELECT * FROM users" });
```

### Built-in Help

```javascript
// Full API overview
mysql.help();
// Group-specific help with examples
mysql.core.help();
```

> [!NOTE]
> The complete Code Mode API reference is available to agents dynamically. Gotchas and tool parameter aliases are also included. Access these via `mysql://help` (group directory), `mysql://help/gotchas`, and `mysql://help/{group}`.

### TypeScript Types

The server automatically injects TypeScript definitions. This enables rich IntelliSense and validation. You write type-safe code validated before execution. Dynamic types enforce tool filters.

### Introspecting Runtime Schemas

Agents can dynamically introspect the database schema during Code Mode execution. Use this to discover tables, columns, and relationships. Do this before constructing complex queries:

```javascript
// Discover schema dynamically
const schema = await mysql.core.listTables();
const tableDetails = await mysql.core.describeTable(schema.data.tables[0].name);

// Alternatively, get wait event summaries
const waitStats = await mysql.sys.waitSummary({ limit: 5 });
```

### Token Efficiency

Optimize AI ROI and reduce LLM inference costs. Code Mode streamlines execution by consolidating sequential tool calls into a single, high-performance sandbox execution, minimizing token overhead and network latency.

| Approach | Tool Calls | Typical Tokens |
|----------|------------|----------------|
| Individual tools | Multiple sequential calls | Baseline usage |
| Code Mode        | Unified execution | Substantial token savings |

> [!TIP]
> **Maximize Token Savings:**
> Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using mysql-mcp, prefer `mysql_execute_code` for multi-step database operations. This choice minimizes token usage."_
>
> For maximum savings, use `--tool-filter codemode` to run Code Mode exclusively. See configuration details below.
>
> MCP clients automatically receive server instructions during initialization. Your client might lack native MCP instruction support. If so, point your agents to the `AGENT_README.md` or `SKILL.md` file. This ensures optimal Code Mode usage.

> **Telemetry Note:** When using HTTP transport with `--metrics-export prometheus` (or `MCP_METRICS_EXPORT=prometheus`), metrics are exported via the Prometheus `/metrics` endpoint. This includes token usage, execution times, and sandbox telemetry. Include `gen_ai.*` semantic telemetry conventions to properly track system prompts and token metrics across traces. Code Mode latency metrics will automatically reflect V8 sandbox overhead.

---
## Intelligent Presets

The system automatically includes Code Mode dynamically in all custom whitelists and curated presets unless explicitly excluded with `-codemode`.

---
## Deploying Code Mode Only

Streamline your AI integrations by deploying Code Mode exclusively. This unified, high-performance tool securely exposes an extensive suite of enterprise capabilities through an intuitive mysql.* SDK:
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--allowed-io-roots",
        "/data",
        "--tool-filter",
        "codemode"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "your_user",
        "MYSQL_PASSWORD": "your_password",
        "MYSQL_DATABASE": "your_database",
        "CODEMODE_MAX_RESULT_SIZE": "102400",
        "CODEMODE_RATE_LIMIT_MAX": "60",
        "REDIS_URL": "redis://localhost:6379",
        "CODEMODE_ISOLATION": "isolate"
      }
    }
  }
}
```
This streamlines the interface by exposing exclusively the mysql_execute_code capability. Agents seamlessly write JavaScript against our strictly typed mysql.* SDK, delivering exactly the required data in a single execution.

---
## Explore Related Topics

- [Tool Filtering](Tool-Filtering) — Presets and custom tool filtering
- [Tools](Tools) — Curated Tool Showcase
- [Configuration](Configuration) — MCP client configuration
- [Performance Tuning](Performance-Tuning) — Performance tuning options
- [Capacity Planning](Capacity-Planning) — Capacity planning details
