# Token Optimization: Context-Aware Tooling

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Conserve context window space and reduce LLM inference costs. Streamline agent tasks with targeted capabilities by systematically filtering irrelevant tools.** [Read the full value proposition](Home).

---

## Streamline Operations with Context-Aware Tooling

Filter easily using **whitelist mode**. Specify the desired preset or group. This automatically disables everything else.

**Recommended Default:**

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
        // Local testing requires port 3307 and root/root
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "user",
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
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "user",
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
        "MYSQL_USER=user",
        "-e",
        "MYSQL_PASSWORD=<YOUR_PASSWORD>",
        "-e",
        "MYSQL_DATABASE=database",
        "-e",
        "REDIS_URL=redis://host.docker.internal:6379",
        "-e",
        "ALLOWED_IO_ROOTS=/tmp/sandbox",
        "writenotenow/mysql-mcp:<VERSION>",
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

## Context Window Optimization

> [!NOTE]
> Exclusions (`-`) CAN be combined with whitelists/presets. This excludes specific tools from a broader group (e.g., `--tool-filter "starter,-codemode"`).

1. **Whitelist Mode (Recommended):** Precision control for optimal context window efficiency. Enforce strict capability boundaries by starting with a curated preset or standalone `group`.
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

### 🛠️ Create Custom Toolchains

List individual tool names (without `+` prefix) to create a fully custom whitelist. This enables only your specified tools:

```bash
# Enable specific tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_create_index,mysql_json_extract"

# Combine with a preset or group
--tool-filter "core,+mysql_like_search,+mysql_json_stats"
```
This helps automated clients needing minimal capabilities. *Note: `codemode` is included in the `starter` preset. It is not globally auto-injected.*

---

## 📦 Shortcuts (Predefined Bundles)

> [!NOTE]
> Tool counts are illustrative and may vary as new capabilities are released. Note: `codemode` is included in the `starter` preset and these shortcuts, but it is not globally auto-injected.

| Shortcut | Tools | Use Case | What's Included |
|---|---|---|---|
| `starter` | 43 | Standard Package | core, json, transactions, text, codemode |
| `essential` | 20 | Minimal footprint | core, transactions, codemode |
| `dev-power` | 48 | Power Developer | core, schema, performance, fulltext, transactions, codemode |
| `dev-analytics` | 44 | Developer Analytics | core, stats, performance, codemode |
| `ai-data-nosql` | 39 | AI Data NoSQL | core, json, docstore, codemode |
| `ai-search` | 35 | AI Search | core, text, fulltext, vector, codemode |
| `ai-spatial` | 32 | AI Spatial Analyst | core, spatial, transactions, codemode |
| `ai-vector` | 29 | AI Vector Analyst | core, vector, fulltext, codemode |
| `dba-monitor` | 43 | DBA Monitoring | core, monitoring, performance, sysschema, optimization, codemode |
| `dba-manage` | 44 | DBA Management | core, admin, backup, replication, partitioning, events, codemode |
| `dba-secure` | 37 | DBA Security | core, security, roles, transactions, codemode |
| `dba-schema` | 37 | DBA Schema | core, schema, introspection, migration, codemode |
| `base-relational` | 38 | Base Relational | core, transactions, text, schema, codemode |
| `base-analytics` | 27 | Base Analytics | stats, events, codemode |
| `base-nosql` | 33 | Base NoSQL | docstore, spatial, vector, codemode |
| `ecosystem` | 41 | External Tools | cluster, proxysql, router, shell, codemode |

---

## 🛠️ Tool Groups (28 Available)

> Note: Tool counts below do NOT include Code Mode (`mysql_execute_code`), which is automatically added to all groups.

| Group | Tools | Description |
|---|---|---|
| `codemode` | 1 | Code Mode (sandboxed code execution) 🌟 Recommended |
| `core` | 12 | Read/write queries, tables, indexes |
| `transactions` | 7 | BEGIN, COMMIT, ROLLBACK, savepoints |
| `json` | 17 | JSON functions, merge, diff, stats |
| `text` | 6 | REGEXP, LIKE, SOUNDEX |
| `fulltext` | 5 | Natural language & boolean search |
| `performance` | 11 | EXPLAIN, query analysis, anomaly detection |
| `optimization` | 4 | Index hints, database-wide audits, EXPLAIN recommendations |
| `admin` | 9 | OPTIMIZE, ANALYZE, CHECK, insights |
| `monitoring` | 7 | PROCESSLIST, status variables |
| `backup` | 7 | Export, import, mysqldump, audit backups |
| `replication` | 5 | Master/slave, binlog |
| `partitioning` | 4 | Partition management |
| `schema` | 12 | Views, procedures, triggers, constraints |
| `introspection` | 6 | Dependency graphs, cascade simulation, snapshots |
| `migration` | 6 | Schema versioning, apply, rollback, history |
| `shell` | 10 | MySQL Shell utilities |
| `events` | 6 | Event Scheduler management |
| `sysschema` | 8 | sys schema diagnostics |
| `stats` | 20 | Statistical analysis, window functions, sampling |
| `spatial` | 12 | Spatial/GIS operations |
| `security` | 9 | Audit, SSL, encryption, masking |
| `roles` | 8 | MySQL 8.0 role management |
| `docstore` | 9 | Document Store collections |
| `cluster` | 10 | Group Replication, InnoDB Cluster |
| `proxysql` | 11 | ProxySQL management |
| `router` | 9 | MySQL Router REST API |
| `vector` | 11 | Vector embeddings, KNN search, hybrid search (MySQL 9.0+) |

---

## Explore Related Topics

- [Tools](Tools) - Complete list of all tools
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
