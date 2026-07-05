# Code Mode

[![npm version](https://img.shields.io/npm/v/mysql-mcp.svg)](https://npmjs.org/package/mysql-mcp) [![License](https://img.shields.io/npm/l/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


## 🚀 Value Proposition

Experience a paradigm shift in AI efficiency. **Code Mode** obliterates **70–90% of token costs**. We multiplex 241 tools into a lightning-fast V8 sandbox. Execute complex, multi-step orchestrations in one call. Eliminate massive back-and-forth token overhead. Enforce absolute enterprise-grade security through Air-Gapped V8 Isolate Execution and uncompromising execution speed.

**Code Mode** (`mysql_execute_code`) revolutionizes tool access. It provides 241 tools through one JavaScript sandbox. It eliminates massive token overhead. It reduces token usage by 70–90%. All presets include it by default. We multiplexed `codemode` to all tools.

Instead of spending thousands of tokens on back-and-forth tool calls, AI agents use a single execution to reason faster. Code executes in a native **isolated-vm sandbox** — a fully isolated V8 engine instance. The sandbox safely invokes host functions through synchronous reference callbacks. This provides:

- **Complete Isolation** — V8 isolates prevent prototype pollution and enforce fleet-standard restrictions
- **Synchronous Callbacks** — host-side validation prevents the sandbox from invoking unauthorized API methods
- **Frozen prototypes** — all built-in prototypes frozen inside the vm context to prevent dynamic constructor chain escapes
- **29 blocked patterns** — static regex rules blocking `require()`, `process`, `eval()`, `Reflect.*`, `Symbol.*`, `new Proxy()`, and filesystem/network access
- **RPC allowlist** — host-side validation prevents the sandbox from invoking unauthorized API methods
- **Egress boundary enforcement** — result serialization aborted mid-flight when exceeding configurable limit (default 100KB)
- **Rate limiting** — 60 executions per minute per client, distributed via Redis (if `REDIS_URL` is set) with graceful in-memory fallback
- **Readonly enforcement** — when `readonly: true`, write methods return structured errors instead of executing
- **Hard timeouts** — synchronous engine-level termination if execution exceeds the configured limit
- **Full API access** — all 28 tool groups are available via `mysql.*` (e.g., `mysql.core.readQuery()`, `mysql.json.extract()`)

**Note:** Code Mode requires standard ES2020 JavaScript. Imports and CommonJS `require()` are not available within the sandbox.

---

## ⏱️ Know When to Use

Prefer Code Mode when a task requires:

- **3+ sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple tables
- **Complex orchestrations** — loops, error handling, and multi-step workflows

---

## ⚡ Run Quick Example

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

The `mysql` object exposes all other **27 tool groups** via the API:

| Group                | Methods                                                                                  | Example                                   |
| -------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------- |
| `mysql.core`         | `readQuery`, `writeQuery`, `listTables`, `describeTable`, `createTable`, `createIndex`   | `mysql.core.readQuery("SELECT 1")`        |
| `mysql.transactions` | `begin`, `commit`, `rollback`, `savepoint`, `execute`                                    | `mysql.transactions.begin()`              |
| `mysql.json`         | `extract`, `set`, `insert`, `remove`, `contains`, `keys`, `merge`, `diff`, `stats`       | `mysql.json.extract({...})`               |
| `mysql.text`         | `regexpMatch`, `likeSearch`, `soundex`, `substring`, `concat`, `collationConvert`        | `mysql.text.likeSearch({...})`            |
| `mysql.fulltext`     | `fulltextSearch`, `fulltextCreate`, `fulltextBoolean`, `fulltextExpand`                  | `mysql.fulltext.fulltextSearch({...})`    |
| `mysql.performance`  | `explain`, `explainAnalyze`, `slowQueries`, `bufferPoolStats`, `tableStats`              | `mysql.performance.explain({...})`        |
| `mysql.optimization` | `indexRecommendation`, `queryRewrite`, `forceIndex`, `optimizerTrace`                    | `mysql.optimization.explain({...})`       |
| `mysql.admin`        | `optimizeTable`, `analyzeTable`, `checkTable`, `repairTable`, `flushTables`, `killQuery` | `mysql.admin.analyzeTable({...})`         |
| `mysql.monitoring`   | `showProcesslist`, `showStatus`, `showVariables`, `innodbStatus`, `poolStats`            | `mysql.monitoring.showStatus({...})`      |
| `mysql.backup`       | `createDump`, `exportTable`, `importData`, `restoreDump`                                 | `mysql.backup.exportTable({...})`         |
| `mysql.replication`  | `masterStatus`, `slaveStatus`, `binlogEvents`, `gtidStatus`, `replicationLag`            | `mysql.replication.gtidStatus()`          |
| `mysql.partitioning` | `partitionInfo`, `addPartition`, `dropPartition`, `reorganizePartition`                  | `mysql.partitioning.partitionInfo({...})` |
| `mysql.schema`       | `listSchemas`, `createView`, `listFunctions`, `listTriggers`                             | `mysql.schema.listSchemas()`              |
| `mysql.events`       | `eventCreate`, `eventAlter`, `eventDrop`, `eventList`, `schedulerStatus`                 | `mysql.events.eventList()`                |
| `mysql.sysschema`    | `sysSchemaStats`, `sysStatementSummary`, `sysIoSummary`                                  | `mysql.sysschema.sysSchemaStats({...})`   |
| `mysql.stats`        | `descriptive`, `percentiles`, `correlation`, `regression`, `timeSeries`, `histogram`     | `mysql.stats.descriptive({...})`          |
| `mysql.spatial`      | `distance`, `distanceSphere`, `point`, `polygon`, `buffer`                               | `mysql.spatial.point({...})`              |
| `mysql.security`     | `sslStatus`, `userPrivileges`, `audit`, `sensitiveTables`                                | `mysql.security.sslStatus()`              |
| `mysql.cluster`      | `clusterStatus`, `grStatus`, `grMembers`, `clusterTopology`                              | `mysql.cluster.clusterStatus()`           |
| `mysql.roles`        | `roleCreate`, `roleGrant`, `roleAssign`, `roleList`                                      | `mysql.roles.roleList()`                  |
| `mysql.docstore`     | `docCreateCollection`, `docFind`, `docAdd`, `docModify`                                  | `mysql.docstore.docFind({...})`           |
| `mysql.router`       | `routerStatus`, `routerRoutes`, `routerRouteHealth`                                      | `mysql.router.routerStatus()`             |
| `mysql.proxysql`     | `status`, `servers`, `queryRules`, `queryDigest`                                         | `mysql.proxysql.status()`                 |
| `mysql.shell`        | `version`, `checkUpgrade`, `dumpInstance`, `runScript`                                   | `mysql.shell.version()`                   |
| `mysql.introspection`| `dependencyGraph`, `topologicalSort`, `cascadeSimulator`, `schemaSnapshot`               | `mysql.introspection.schemaSnapshot()`    |
| `mysql.migration`    | `migrationInit`, `migrationRecord`, `migrationApply`, `migrationRollback`                | `mysql.migration.migrationApply({...})`   |
| `mysql.vector`       | `vectorStore`, `vectorBatchStore`, `vectorDelete`, `vectorSearch`, `vectorHybridSearch`  | `mysql.vector.vectorSearch({...})`        |

### Method Naming Convention

Tool names map to methods by stripping the prefix and converting to camelCase:

| Tool Name                 | API Call                         |
| ------------------------- | -------------------------------- |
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

> **Note:** The complete Code Mode API reference, gotchas, and tool parameter aliases are also available to agents dynamically via the `mysql://help` and `mysql://help/[group]` resources.

### TypeScript Type Injection

To provide rich IntelliSense and validation within Code Mode, `mysql-mcp` automatically injects TypeScript type definitions into the sandbox context. This allows you to write type-safe code that is validated before execution. The types are dynamically generated based on the active tool filter, ensuring that only the tools you have access to are available in the sandbox.

### Runtime Schema Introspection

You can programmatically discover API parameters and return types from within Code Mode using the `.schema()` introspection method. This is particularly useful when you need to understand the exact structure expected by a specific tool dynamically.

```javascript
// Get the Standard Schema (Zod) for the readQuery tool parameters
// Dual-Schema Pattern is used under the hood for safe parsing
const readQuerySchema = mysql.core.readQuery.schema();
console.log(JSON.stringify(readQuerySchema, null, 2));
```

---

## 🎛️ Configure Execution Parameters

| Parameter  | Type    | Default      | Description                                   |
| ---------- | ------- | ------------ | --------------------------------------------- |
| `code`     | string  | _(required)_ | JavaScript/TypeScript code to execute         |
| `readonly` | boolean | `false`      | Restrict to read-only operations              |
| `timeout`  | number  | `30000`      | Execution timeout in milliseconds (max 30000) |
| `CODE_MODE_MAX_RESULT_SIZE` | number | `102400` | Maximum Code Mode result payload in bytes |
| `CODEMODE_ISOLATION` | string  | `isolate`    | Sandbox mode                                  |

> **Environment variable:** `CODEMODE_ISOLATION` defaults to `isolate`. The fallback `vm` module is deprecated.

```bash
# Server
CODEMODE_ISOLATION=isolate
CODE_MODE_MAX_RESULT_SIZE=102400

# Database
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=app_user
MYSQL_PASSWORD=secure_password
MYSQL_DATABASE=production
```

---

## 🔐 Guarantee Strict Security

Code Mode runs in a native **isolated-vm sandbox** — a separate V8 engine instance with its own memory space. All `mysql.*` API calls are forwarded to the host via synchronous Reference callbacks, where actual database operations execute. User code never touches the database connection directly.

- **Native Isolation** — each execution spawns a fresh V8 isolate with strict memory limits and execution timeouts
- **Memory Safety** — complete prevention of prototype pollution by design (no constructor chain escapes)
- **Proxy constructor nullified** — `Proxy: undefined` in the sandbox context prevents meta-object protocol abuse
- **Global object sanitization** — `eval`, `Function`, `setTimeout`, and `Math.random` are either removed or tightly restricted
- **Timeout enforcement** — hard timeout termination if execution exceeds the limit
- **Synchronous Callbacks** — `mysql.*` calls securely cross the isolate boundary using native Reference callbacks
- **Egress boundary enforcement** — streaming `JSON.stringify` replacer aborts serialization mid-flight when result exceeds `CODE_MODE_MAX_RESULT_SIZE` (default 100KB, max 50MB)
- **Readonly enforcement** — when `readonly: true`, write methods are replaced with stubs returning strict error responses extending `MySQLMcpError` via `formatHandlerError()`. Never raw MCP exceptions.
- **Hard timeouts** — sandbox is terminated if execution exceeds the configured limit
- **Rate limiting** — 60 executions per minute per client, distributed via Redis (if `REDIS_URL` is set) with graceful in-memory fallback
- **Transaction safety** — any uncommitted transactions are automatically rolled back on completion
- Requires `admin` scope (when OAuth is enabled)

---

## 📉 Maximize Token Savings

Code Mode replaces multiple sequential tool calls with one execution:

| Approach         | Tool Calls  | Typical Tokens |
| ---------------- | ----------- | -------------- |
| Individual tools | 5-10+ calls | ~5,000-15,000  |
| Code Mode        | 1 call      | ~500-1,500     |

> [!TIP]
> **Maximize Token Savings:** Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using mysql-mcp, prefer `mysql_execute_code` (Code Mode) for multi-step database operations to minimize token usage."_
>
> For maximum savings, use `--tool-filter codemode` to run with Code Mode as your only tool. See the section below for configuration.

> [!NOTE]
> **AntiGravity Users:** Server instructions are automatically sent to MCP clients during initialization. However, AntiGravity does not currently support MCP server instructions. For optimal Code Mode usage in AntiGravity, point the agent to the [[Tool-Reference]] wiki page.

---

## 🎁 Enjoy Automatic Inclusion

Code Mode (`codemode` group) is **automatically included in all tool filtering presets**. You never need to add it manually — it's available in `starter`, `essential`, `dev-power`, and every other shortcut.

---

## ⚡ Deploy Code Mode Only

If you control your own setup, you can run with **only Code Mode enabled** — a single tool that provides access to 241 tools' worth of capability through the `mysql.*` API:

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

This exposes just `mysql_execute_code`. The agent writes JavaScript against the typed `mysql.*` SDK — composing queries, chaining operations across all 28 tool groups, and returning exactly the data it needs — in one execution. This mirrors the [Code Mode pattern](https://blog.cloudflare.com/code-mode-mcp/) pioneered by Cloudflare for their entire API: fixed token cost regardless of how many capabilities exist.

---

## 🔗 Explore Related Topics

- [[Tool-Filtering]] — Presets and custom tool filtering
- [[Tool-Reference]] — Complete tool list
- [[Configuration]] — MCP client configuration
