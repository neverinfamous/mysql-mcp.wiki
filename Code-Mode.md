# Code Mode (acts as an additional tool group)

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 💎 Enterprise-Grade Value Proposition

- **Optimize AI Context Windows**: Consolidate complex database workflows using Code Mode to significantly improve token efficiency.
- **Streamline Agent Deployments**: Integrate AI safely using zero-trust telemetry and strict execution boundaries.
- **Enable Autonomous Operations**: Provide intelligent agents with granular, schema-enforced database capabilities.
- **Scale Reliably**: Support high-throughput agent concurrency with robust connection pooling.
- **Secure Transactions**: Protect your infrastructure with native OAuth authentication and sandboxed execution.

---
## Empower AI Agents

Prefer Code Mode when a task requires:
- **Multiple sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple tables
- **Complex orchestrations** — loops, error handling, and multi-step workflows
---

## Minimize Latency

```javascript
// Get all tables and their row counts in one call
const tables = await mysql.core.listTables();
const results = [];
for (const t of tables.tables) {
  const count = await mysql.core.readQuery(
    `SELECT COUNT(*) as n FROM \`${t.name}\``,
  );
  results.push({ table: t.name, rows: count.rows[0].n });
}
return results;
```

---

## Browse API Reference

The `mysql` object exposes all other tool groups via the API. (Use `mysql.help()` in Code Mode to list all available tools and categories):

| Group | Methods | Example |
|-------|---------|---------|
| `mysql.core`         | `readQuery`, `writeQuery`, `listTables`, `describeTable`, `createTable`, `createIndex`   | `mysql.core.readQuery("SELECT 1")`        |
| `mysql.transactions` | `begin`, `commit`, `rollback`, `savepoint`, `execute`                                    | `mysql.transactions.begin()`              |
| `mysql.json`         | `extract`, `set`, `insert`, `remove`, `contains`, `keys`, `merge`, `diff`, `stats`       | `mysql.json.extract({...})`               |

### Follow Naming Conventions

Tool names strip prefixes and convert to camelCase. Key exceptions exist:
- Core tools map to `mysql.core`
- Shell tools map to `mysql.shell`
- `mysql_audit_*` tools map to logical API groups (e.g., `mysql.backup`, `mysql.admin`), not just `mysql.security`

| Tool Name | API Call |
|-----------|----------|
| `mysql_read_query`        | `mysql.core.readQuery(sql)`      |
| `mysql_json_extract`      | `mysql.json.extract({...})`      |
| `mysql_stats_descriptive` | `mysql.stats.descriptive({...})` |
| `mysqlsh_version`         | `mysql.shell.version()`          |

### Use Positional Shorthand

Common tools accept positional arguments for convenience:
```javascript
// These are equivalent:
await mysql.core.readQuery("SELECT * FROM users");
await mysql.core.readQuery({ query: "SELECT * FROM users" });
```

### Access Built-in Help

```javascript
// Full API overview
mysql.help();
// Group-specific help with examples
mysql.core.help();
mysql.json.help();
```

> **Note:**
> The complete Code Mode API reference, gotchas, and tool parameter aliases are also available to agents dynamically via the `mysql://help` and `mysql://help/[group]` resources.

### Leverage TypeScript Types

The server automatically injects TypeScript definitions. This enables rich IntelliSense and validation. You write type-safe code validated before execution. Dynamic types enforce tool filters.

### Introspect Runtime Schemas

Agents can dynamically introspect the database schema during Code Mode execution. Use this to discover tables, columns, and relationships before constructing complex queries:

```javascript
// Discover schema dynamically
const schema = await mysql.core.listTables();
const tableDetails = await mysql.core.describeTable(schema.tables[0].name);

// Alternatively, query INFORMATION_SCHEMA directly
const keys = await mysql.core.readQuery(`
  SELECT COLUMN_NAME, REFERENCED_TABLE_NAME 
  FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE 
  WHERE TABLE_NAME = '${schema.tables[0].name}'
`);
```

### Maximize Token Efficiency

Code Mode replaces multiple sequential tool calls with one execution:

| Approach | Tool Calls | Typical Tokens |
|----------|------------|----------------|
| Individual tools | 5-10+ calls | ~5,000-15,000 |
| Code Mode        | 1 call      | ~500-1,500    |

> [!TIP]
> **Maximize Token Savings:**
> Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using mysql-mcp, prefer `mysql_execute_code` (Code Mode) for multi-step database operations to minimize token usage."_
>
> For maximum savings, use `--tool-filter codemode` to run Code Mode exclusively. See configuration details below.
>
> MCP clients automatically receive server instructions during initialization. However, if your client lacks native MCP instruction support, point your agents to the [Tools](Tools) wiki page for optimal Code Mode usage.

> **Telemetry Note:** Token usage, Code Mode execution times, and sandbox telemetry are continuously exported via the Prometheus `/metrics` endpoint.
---
## Use Built-in Shortcuts

The system automatically includes Code Mode in all curated shortcuts (meta-groups). When filtering by individual tool groups, it must be added explicitly.
---
## Deploy Code Mode Only

You can run with only Code Mode enabled. This single tool provides access to an extensive suite of capabilities via the `mysql.*` API:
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
        "--tool-filter",
        "codemode"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "your_user",
        "MYSQL_PASSWORD": "your_password",
        "MYSQL_DATABASE": "your_database"
      }
    }
  }
}
```
This exposes only `mysql_execute_code`. The agent writes JavaScript against the typed `mysql.*` SDK. It composes queries and chains operations across all groups. It returns exactly the required data in one execution. This mirrors standard serverless edge execution patterns. It fixes token costs regardless of capability counts.
---
## Explore Related Topics

- [Tool-Filtering](Tool-Filtering) — Presets and custom tool filtering
- [Tools](Tools) — Complete tool list
- [Configuration](Configuration) — MCP client configuration
