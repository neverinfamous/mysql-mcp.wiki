# Code Mode

**Code Mode** (`mysql_execute_code`) is a revolutionary approach that provides access to all 224 tools through a single JavaScript sandbox, eliminating the massive token overhead of multi-step tool calls. It dramatically reduces token usage (up to 90%) and is included by default in all presets.

Instead of spending thousands of tokens on back-and-forth tool calls, AI agents use a single execution to reason faster. Code executes in a **worker-thread sandbox** — a separate V8 isolate with its own memory space. All `mysql.*` API calls are forwarded to the main thread via a `MessagePort`-based RPC bridge, where the actual database operations execute. This provides:

- **V8 code generation restrictions** — `eval()` and `Function()` disabled at the engine level via `codeGeneration: { strings: false, wasm: false }`
- **Frozen prototypes** — all built-in prototypes frozen inside the vm context to prevent dynamic constructor chain escapes
- **18 blocked patterns** — static regex rules blocking `require()`, `process`, `eval()`, `Reflect.*`, `Symbol.*`, `new Proxy()`, and filesystem/network access
- **RPC allowlist** — host-side validation prevents workers from invoking unauthorized API methods
- **Egress boundary enforcement** — result serialization aborted mid-flight when exceeding configurable limit (default 100KB)
- **Readonly enforcement** — when `readonly: true`, write methods return structured errors instead of executing
- **Hard timeouts** — worker termination if execution exceeds the configured limit
- **Full API access** — all 27 tool groups are available via `mysql.*` (e.g., `mysql.core.readQuery()`, `mysql.json.extract()`)

Set `CODEMODE_ISOLATION=vm` to fall back to the in-process `vm` module sandbox if needed.

---

## When to Use

Prefer Code Mode when a task requires:

- **3+ sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple tables
- **Complex orchestrations** — loops, error handling, and multi-step workflows

---

## Quick Example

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

## API Reference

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

---

## Parameters

| Parameter  | Type    | Default      | Description                                   |
| ---------- | ------- | ------------ | --------------------------------------------- |
| `code`     | string  | _(required)_ | JavaScript/TypeScript code to execute         |
| `readonly` | boolean | `false`      | Restrict to read-only operations              |
| `timeout`  | number  | `30000`      | Execution timeout in milliseconds (max 30000) |

> **Environment variable:** Set `CODEMODE_ISOLATION` to control the sandbox mode. Default is `worker` (separate V8 isolate via `worker_threads`). Set to `vm` to fall back to the in-process `vm` module sandbox.

---

## Security

Code Mode runs in a **worker-thread sandbox** — a separate V8 isolate with its own memory space. All `mysql.*` API calls are forwarded to the main thread via a `MessagePort`-based RPC bridge, where actual database operations execute. User code never touches the database connection directly.

- **Worker-thread isolation** — each execution spawns a fresh `Worker` with enforced V8 heap limits (`resourceLimits`)
- **V8 code generation disabled** — `codeGeneration: { strings: false, wasm: false }` prevents `eval()` and `Function()` construction from strings at the V8 engine level
- **Frozen prototypes** — all built-in prototypes (Object, Function, Array, Error, Map, Set, Promise, etc.) frozen inside the vm context to prevent dynamic constructor chain escapes
- **Proxy constructor nullified** — `Proxy: undefined` in the sandbox context prevents meta-object protocol abuse
- **18 blocked patterns** — regex rules blocking `require()`, `import()`, `eval()`, `Function()`, `__proto__`, `constructor.constructor`, `['constructor']`, `Reflect.*`, `Symbol.*`, `new Proxy()`, and filesystem/network/child_process references
- **RPC allowlist** — host-side validation prevents workers from invoking unauthorized API methods
- **MessagePort RPC bridge** — `mysql.*` calls send `{ id, group, method, args }` over a `MessagePort`; the main thread dispatches to real API functions and returns `{ id, result }` or `{ id, error }`
- **Egress boundary enforcement** — streaming `JSON.stringify` replacer aborts serialization mid-flight when result exceeds `CODE_MODE_MAX_RESULT_SIZE` (default 100KB, max 50MB)
- **Readonly enforcement** — when `readonly: true`, write methods are replaced with stubs returning `{ success: false, error }` with descriptive messages
- **Hard timeouts** — worker is terminated if execution exceeds the configured limit
- **Rate-limited** to prevent abuse
- **Transaction safety** — any uncommitted transactions are automatically rolled back on completion
- Requires `admin` scope (when OAuth is enabled)

---

## Massive Token Savings

Code Mode replaces multiple sequential tool calls with a single execution:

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

## Included by Default

Code Mode (`codemode` group) is **automatically included in all tool filtering presets**. You never need to add it manually — it's available in `starter`, `essential`, `dev-power`, and every other shortcut.

---

## ⚡ Code Mode Only (Maximum Token Savings)

If you control your own setup, you can run with **only Code Mode enabled** — a single tool that provides access to all 224 tools' worth of capability through the `mysql.*` API:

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

This exposes just `mysql_execute_code`. The agent writes JavaScript against the typed `mysql.*` SDK — composing queries, chaining operations across all 27 tool groups, and returning exactly the data it needs — in one execution. This mirrors the [Code Mode pattern](https://blog.cloudflare.com/code-mode-mcp/) pioneered by Cloudflare for their entire API: fixed token cost regardless of how many capabilities exist.

---

## See Also

- [[Tool-Filtering]] — Presets and custom tool filtering
- [[Tool-Reference]] — Complete tool list
- [[Configuration]] — MCP client configuration
