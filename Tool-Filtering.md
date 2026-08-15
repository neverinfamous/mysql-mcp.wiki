# Token Optimization: Context-Aware Tooling


> **Value Proposition**
> **Maximize context window efficiency and significantly reduce LLM inference costs. Streamline autonomous workflows by delivering highly targeted capabilities—systematically filtering out irrelevant tools to equip your AI with the precise, focused context required for highly reliable execution.** [Read the full value proposition](Home).

---

## Architect Operations with Context-Aware Tooling

Filter easily using **whitelist mode**. Specify the desired preset or group. This automatically disables everything else.

**Recommended Default:**

*(Port topology: 3306 standalone, 3307 test cluster, 6033 proxysql)*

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
        "starter"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3307",
        "MYSQL_USER": "root",
        "MYSQL_PASSWORD": "<YOUR_PASSWORD>",
        "MYSQL_DATABASE": "database",
        "REDIS_URL": "redis://localhost:6379",
        "ALLOWED_IO_ROOTS": "/path/to/allowed/dir"
      }
    }
  }
}
```

Combine groups using the `+` prefix to build focused capabilities. For example, to enable core operations alongside text search tools:

**Core + Text:**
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
        "core,+text"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3307",
        "MYSQL_USER": "root",
        "MYSQL_PASSWORD": "<YOUR_PASSWORD>",
        "MYSQL_DATABASE": "database",
        "REDIS_URL": "redis://localhost:6379",
        "ALLOWED_IO_ROOTS": "/path/to/allowed/dir"
      }
    }
  }
}
```

**Docker Default:**

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "MYSQL_HOST=host.docker.internal",
        "-e",
        "MYSQL_PORT=3307",
        "-e",
        "MYSQL_USER=user",
        "-e",
        "MYSQL_PASSWORD=<YOUR_PASSWORD>",
        "-e",
        "MYSQL_DATABASE=database",
        "-e",
        "REDIS_URL=redis://host.docker.internal:6379",
        "-e",
        "ALLOWED_IO_ROOTS=/tmp/sandbox",
        "neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--tool-filter",
        "starter"
      ]
    }
  }
}
```

---

## Master Context Window Optimization

> [!NOTE]
> Exclusions (`-`) CAN be combined with whitelists/presets. This excludes specific tools from a broader group (e.g., `--tool-filter "starter,-codemode"`).

1. **Whitelist Mode (Recommended):** Precision control for optimal context window efficiency. Enforce strict capability boundaries by starting with a curated preset or standalone `group`. When using a whitelist, `codemode` is automatically injected into the resulting toolset to ensure advanced autonomous capabilities remain available by default. Use `-codemode` to explicitly exclude it.
   - `group` → Specify a group without a preset. Only tools in that group are enabled.
   - `starter` → Enables core, transactions, json, text, and codemode tools.
   - `core,+text` → Enables core AND text tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-core` → Enables ALL tools, then removes core tools.

**Syntax Reference:**

| Prefix | Target | Example | Effect |
|--------|--------|---------|--------|
| `+` (or none) | Preset | `starter` | **Base Preset:** Enable ONLY this preset as the foundation |
| (none) | Tool | `mysql_read_query` | **Exclusive Whitelist:** Enable ONLY this tool |
| `-` | Group | `-json` | Disable tools in that specific group |
| (none) | Group | `text` | **Exclusive Whitelist:** Enable ONLY tools in this group (when used in isolation) |
| `+` | Group | `+text` | **Context-Aware Modifier:** Append tools from this group to the active selection |
| `-` | Tool | `-mysql_drop_table` | Disable one specific tool |
| `+` | Tool | `+mysql_create_index` | Enable one specific tool |

### 🛠️ Architect Custom Toolchains

List individual tool names (without `+` prefix) to create a fully custom whitelist. This enables only your specified tools:

```bash
# Enable specific tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_create_index,mysql_json_extract"

# Combine with a preset or group
--tool-filter "core,+mysql_like_search,+mysql_json_stats"
```
This helps automated clients needing minimal capabilities. Note: The `mysql_tool_index` prompt outputs a full structured markdown listing, not a query-based search. *Note: `codemode` IS automatically injected in whitelist mode, reiterate `-codemode` exclusion for a strict whitelist.*

---

## 📦 Accelerate with Predefined Bundles

> [!NOTE]
> `codemode` is automatically injected into all curated bundles in whitelist mode. If you require a strict minimal footprint, you must explicitly use `-codemode` to exclude it.

| Shortcut | Scope | Use Case | What's Included |
|---|---|---|---|
| `starter` | Core Set | Standard Package | core, json, transactions, text, codemode |
| `essential` | Minimal | Minimal footprint | core, transactions, codemode |
| `dev-power` | Full Suite | Power Developer | core, schema, performance, fulltext, transactions, codemode |
| `dev-analytics` | Extensive | Developer Analytics | core, stats, performance, codemode |
| `ai-data-nosql` | Extensive | AI Data NoSQL | core, json, docstore, codemode |
| `ai-search` | Targeted | AI Search | core, text, fulltext, vector, codemode |
| `ai-spatial` | Targeted | AI Spatial Analyst | core, spatial, transactions, codemode |
| `ai-vector` | Targeted | AI Vector Analyst | core, vector, fulltext, codemode |
| `dba-monitor` | Full Suite | DBA Monitoring | core, monitoring, performance, sysschema, optimization, codemode |
| `dba-manage` | Full Suite | DBA Management | core, admin, backup, replication, partitioning, events, codemode |
| `dba-secure` | Extensive | DBA Security | core, security, roles, transactions, codemode |
| `dba-schema` | Extensive | DBA Schema | core, schema, introspection, migration, codemode |
| `base-relational` | Extensive | Base Relational | core, transactions, text, schema, codemode |
| `base-analytics` | Targeted | Base Analytics | stats, events, codemode |
| `base-nosql` | Targeted | Base NoSQL | docstore, spatial, vector, codemode |
| `ecosystem` | Full Suite | External Tools | cluster, proxysql, router, shell, codemode |

---

## 🛠️ Master Tool Groups

| Group | Description |
|---|---|
| `codemode` | Code Mode (sandboxed code execution) 🌟 Recommended |
| `core` | Read/write queries, tables, indexes |
| `transactions` | BEGIN, COMMIT, ROLLBACK, savepoints |
| `json` | JSON functions, merge, diff, stats |
| `text` | REGEXP, LIKE, SOUNDEX |
| `fulltext` | Natural language & boolean search |
| `performance` | EXPLAIN, query analysis, anomaly detection |
| `optimization` | Index hints, database-wide audits, EXPLAIN recommendations |
| `admin` | OPTIMIZE, ANALYZE, CHECK, insights |
| `monitoring` | PROCESSLIST, status variables |
| `backup` | Export, import, mysqldump, audit backups |
| `replication` | Master/slave, binlog |
| `partitioning` | Partition management |
| `schema` | Views, procedures, triggers, constraints |
| `introspection` | Dependency graphs, cascade simulation, snapshots |
| `migration` | Schema versioning, apply, rollback, history |
| `shell` | MySQL Shell utilities |
| `events` | Event Scheduler management |
| `sysschema` | sys schema diagnostics |
| `stats` | Statistical analysis, window functions, sampling |
| `spatial` | Spatial/GIS operations |
| `security` | Audit, SSL, encryption, masking |
| `roles` | Role management |
| `docstore` | Document Store collections |
| `cluster` | Group Replication, InnoDB Cluster |
| `proxysql` | ProxySQL management |
| `router` | MySQL Router REST API |
| `vector` | Vector embeddings, KNN search, hybrid search |

---

## Explore Related Topics

- [Tools](Tools) - Curated overview of available tools
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
