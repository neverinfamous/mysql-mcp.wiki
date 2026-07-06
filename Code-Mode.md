
# Code Mode

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)

![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)

![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)

![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

## 💎 Value Proposition

The enterprise-grade MySQL integration for AI agents. Drastically reduce LLM token overhead with sandboxed Code Mode execution, scale seamlessly with built-in connection pooling, and enforce zero-trust security via strict OAuth 2.1 access controls.

- **Execute complex logic natively via Code Mode**, reducing LLM token consumption by up to 90%.
- **Accelerate agentic workflows** with a comprehensive suite of 200+ specialized tools.
- **Provision secure, sandboxed database access** engineered specifically for AI agents.
- **Scale enterprise operations** seamlessly with highly optimized connection pooling.
- **Ensure uncompromising security** with native OAuth 2.1 integration.

npx -y @neverinfamous/mysql-mcp multiplexes 200+ capabilities through a single isolated JavaScript sandbox. Zod 4 secures this sandbox. This reduces multi-step latency. It significantly reduces token consumption by up to 90%.

AI agents use single executions to reason faster, saving thousands of tokens. Code executes in a native **isolated-vm sandbox**. This provides a fully isolated V8 instance. The sandbox safely invokes host functions using synchronous callbacks. This provides:
- **Complete Isolation** — V8 isolates prevent prototype pollution and enforce restrictions.
- **Synchronous Callbacks** — Host-side validation stops unauthorized API invocations.
- **Frozen Prototypes** — The system freezes built-in prototypes to prevent dynamic escapes.
- **Blocked Patterns** — Regex rules block unsafe operations like filesystem access.
- **Strict Payload Boundaries** — The system aborts large serializations to save tokens.
- **Rate Limiting** — Redis distributes execution rate limits across IPs.
- **Readonly Enforcement** — Write methods return structured errors under readonly mode.
- **Hard Timeouts** — The engine synchronously terminates executions exceeding limits.
- **Full API Access** — Agents access 27 tool groups via `mysql.*`. (e.g., `mysql.core.readQuery()`, `mysql.json.extract()`)

**Note:** Code Mode requires ES2020 JavaScript. Imports and CommonJS `require()` are unavailable.
---
## ⏱️ Empower AI Agents with Code Mode

Prefer Code Mode when a task requires:
- **3+ sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple tables
- **Complex orchestrations** — loops, error handling, and multi-step workflows
---

## ⚡ Minimize Latency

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

## 📚 Browse API Reference

The `mysql` object exposes all **27** other tool groups via the API:

| Group | Methods | Example |
|-------|---------|---------|
| `mysql.core`         | `readQuery`, `writeQuery`, `listTables`, `describeTable`, `createTable`, `createIndex`   | `mysql.core.readQuery("SELECT 1")`        |
| `mysql.transactions` | `begin`, `commit`, `rollback`, `savepoint`, `execute`                                    | `mysql.transactions.begin()`              |
| `mysql.json`         | `extract`, `set`, `insert`, `remove`, `contains`, `keys`, `merge`, `diff`, `stats`       | `mysql.json.extract({...})`               |
| `mysql.text`         | `regexpMatch`, `likeSearch`, `soundex`, `substring`, `concat`, `collationConvert`        | `mysql.text.likeSearch({...})`            |
| `mysql.fulltext`     | `fulltextSearch`, `fulltextCreate`, `fulltextBoolean`, `fulltextExpand`                  | `mysql.fulltext.fulltextSearch({...})`    |
| `mysql.performance`  | `explain`, `explainAnalyze`, `slowQueries`, `bufferPoolStats`, `tableStats`              | `mysql.performance.explain({...})`        |
| `mysql.optimization` | `indexRecommendation`, `queryRewrite`, `forceIndex`, `optimizerTrace`                    | `mysql.optimization.indexRecommendation({...})`       |
| `mysql.admin`        | `optimizeTable`, `analyzeTable`, `checkTable`, `repairTable`, `flushTables`, `killQuery`, `clearCache` | `mysql.admin.analyzeTable({...})`         |
| `mysql.monitoring`   | `showProcesslist`, `showStatus`, `showVariables`, `innodbStatus`, `poolStats`            | `mysql.monitoring.showStatus({...})`      |
| `mysql.backup`       | `createDump`, `exportTable`, `importData`, `restoreDump`                                 | `mysql.backup.exportTable({...})`         |
| `mysql.replication`  | `masterStatus`, `slaveStatus`, `binlogEvents`, `gtidStatus`, `replicationLag`            | `mysql.replication.gtidStatus()`          |
| `mysql.partitioning` | `partitionInfo`, `addPartition`, `dropPartition`, `reorganizePartition`                  | `mysql.partitioning.partitionInfo({...})` |
| `mysql.schema`       | `listSchemas`, `createView`, `listFunctions`, `listTriggers`                             | `mysql.schema.listSchemas()`              |
| `mysql.events`       | `eventCreate`, `eventAlter`, `eventDrop`, `eventList`, `schedulerStatus`                 | `mysql.events.list()`                     |
| `mysql.sysschema`    | `sysSchemaStats`, `sysStatementSummary`, `sysIoSummary`                                  | `mysql.sysschema.sysSchemaStats({...})`   |
| `mysql.stats`        | `descriptive`, `percentiles`, `correlation`, `regression`, `timeSeries`, `histogram`     | `mysql.stats.descriptive({...})`          |
| `mysql.spatial`      | `distance`, `distanceSphere`, `point`, `polygon`, `buffer`                               | `mysql.spatial.point({...})`              |
| `mysql.security`     | `sslStatus`, `userPrivileges`, `audit`, `auditSearch`, `auditListBackups`, `auditRestoreBackup`, `auditDiffBackup`, `sensitiveTables` | `mysql.security.sslStatus()`              |
| `mysql.cluster`      | `clusterStatus`, `grStatus`, `grMembers`, `clusterTopology`                              | `mysql.cluster.clusterStatus()`           |
| `mysql.roles`        | `roleCreate`, `roleGrant`, `roleAssign`, `roleList`                                      | `mysql.roles.roleList()`                  |
| `mysql.docstore`     | `docCreateCollection`, `docFind`, `docAdd`, `docModify`                                  | `mysql.docstore.docFind({...})`           |
| `mysql.router`       | `routerStatus`, `routerRoutes`, `routerRouteHealth`                                      | `mysql.router.routerStatus()`             |
| `mysql.proxysql`     | `status`, `servers`, `queryRules`, `queryDigest`                                         | `mysql.proxysql.status()`                 |
| `mysql.shell`        | `version`, `checkUpgrade`, `dumpInstance`, `runScript`                                   | `mysql.shell.version()`                   |
| `mysql.introspection`| `dependencyGraph`, `topologicalSort`, `cascadeSimulator`, `schemaSnapshot`               | `mysql.introspection.schemaSnapshot()`    |
| `mysql.migration`    | `migrationInit`, `migrationRecord`, `migrationApply`, `migrationRollback`                | `mysql.migration.migrationApply({...})`   |
| `mysql.vector`       | `vectorStore`, `vectorBatchStore`, `vectorDelete`, `vectorSearch`, `vectorHybridSearch`, `vectorCreateIndex` | `mysql.vector.vectorSearch({...})`        |

### Method Naming Convention

Tool names strip prefixes and convert to camelCase. Key exceptions exist:
- Core tools map to `mysql.core`
- Shell tools map to `mysql.shell`
- `mysql_audit_*` tools map to the `mysql.security` group

| Tool Name | API Call |
|-----------|----------|
| `mysql_read_query`        | `mysql.core.readQuery(sql)`      |
| `mysql_json_extract`      | `mysql.json.extract({...})`      |
| `mysql_stats_descriptive` | `mysql.stats.descriptive({...})` |
| `mysqlsh_version`         | `mysql.shell.version()`          |

### Positional Shorthand

Common tools accept positional arguments for convenience:
```javascript
// These are equivalent:
await mysql.core.readQuery("SELECT * FROM users");
await mysql.core.readQuery({ query: "SELECT * FROM users" });
```

### Built-in Help

```javascript
// Full API overview
mysql.help();
// Group-specific help with examples
mysql.core.help();
mysql.json.help();
```

> **Note:**
> The complete Code Mode API reference, gotchas, and tool parameter aliases are also available to agents dynamically via the `mysql://help` and `mysql://help/[group]` resources.

### TypeScript Type Injection

The server automatically injects TypeScript definitions into the sandbox. This enables rich IntelliSense and validation. You can write type-safe code validated before execution. The system dynamically generates types based on active tool filters. This ensures you only access permitted tools.

### Runtime Schema Introspection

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
> MCP clients automatically receive server instructions during initialization. However, AntiGravity lacks MCP instruction support. Point AntiGravity agents to the [Tools](Tools) wiki page for optimal Code Mode usage.
---
## 🎁 Use Built-in Shortcuts

The system automatically includes Code Mode in all tool filtering presets. You never need to add it manually. It remains available in every shortcut.
---
## ⚡ Deploy Code Mode Only

You can run with only Code Mode enabled. This single tool provides access to 200+ capabilities via the `mysql.*` API:
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "/path/to/mysql-mcp/dist/cli.js",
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
This exposes only `mysql_execute_code`. The agent writes JavaScript against the typed `mysql.*` SDK. It composes queries and chains operations across all 27 groups. It returns exactly the required data in one execution. This mirrors Cloudflare's Code Mode pattern. It fixes token costs regardless of capability counts.
---
## 🔗 Explore Related Topics

- [Tool-Filtering](Tool-Filtering) — Presets and custom tool filtering
- [Tools](Tools) — Complete tool list
- [Configuration](Configuration) — MCP client configuration
