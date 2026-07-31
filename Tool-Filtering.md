# Token Optimization: Context-Aware Tooling

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Conserve context window space and significantly reduce LLM inference costs. Streamline agent workflows with targeted capabilities by systematically filtering irrelevant tools, equipping your AI with the precise context it needs for reliable execution.** [Read the full value proposition](Home).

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
        // Local testing requires port 3307 and root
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
> Note: `codemode` is included in the `starter` preset and these shortcuts, but it is not globally auto-injected.

| Shortcut | Scope | Use Case | Tools | What's Included |
|---|---|---|---|---|
| `starter` | Core Set | Standard Package | 43 | core, json, transactions, text, codemode |
| `essential` | Minimal | Minimal footprint | 20 | core, transactions, codemode |
| `dev-power` | Full Suite | Power Developer | 46 | core, schema, performance, fulltext, transactions, codemode |
| `dev-analytics` | Extensive | Developer Analytics | 44 | core, stats, performance, codemode |
| `ai-data-nosql` | Extensive | AI Data NoSQL | 39 | core, json, docstore, codemode |
| `ai-search` | Targeted | AI Search | 35 | core, text, fulltext, vector, codemode |
| `ai-spatial` | Targeted | AI Spatial Analyst | 32 | core, spatial, transactions, codemode |
| `ai-vector` | Targeted | AI Vector Analyst | 29 | core, vector, fulltext, codemode |
| `dba-monitor` | Full Suite | DBA Monitoring | 43 | core, monitoring, performance, sysschema, optimization, codemode |
| `dba-manage` | Full Suite | DBA Management | 44 | core, admin, backup, replication, partitioning, events, codemode |
| `dba-secure` | Extensive | DBA Security | 37 | core, security, roles, transactions, codemode |
| `dba-schema` | Extensive | DBA Schema | 35 | core, schema, introspection, migration, codemode |
| `base-relational` | Extensive | Base Relational | 36 | core, transactions, text, schema, codemode |
| `base-analytics` | Targeted | Base Analytics | 27 | stats, events, codemode |
| `base-nosql` | Targeted | Base NoSQL | 33 | docstore, spatial, vector, codemode |
| `ecosystem` | Full Suite | External Tools | 41 | cluster, proxysql, router, shell, codemode |

---

## 🛠️ Tool Groups

| Group | Description | Tools |
|---|---|---|
| `codemode` | Code Mode (sandboxed code execution) 🌟 Recommended | 1 |
| `core` | Read/write queries, tables, indexes | 12 |
| `transactions` | BEGIN, COMMIT, ROLLBACK, savepoints | 7 |
| `json` | JSON functions, merge, diff, stats | 17 |
| `text` | REGEXP, LIKE, SOUNDEX | 6 |
| `fulltext` | Natural language & boolean search | 5 |
| `performance` | EXPLAIN, query analysis, anomaly detection | 11 |
| `optimization` | Index hints, database-wide audits, EXPLAIN recommendations | 4 |
| `admin` | OPTIMIZE, ANALYZE, CHECK, insights | 9 |
| `monitoring` | PROCESSLIST, status variables | 7 |
| `backup` | Export, import, mysqldump, audit backups | 7 |
| `replication` | Master/slave, binlog | 5 |
| `partitioning` | Partition management | 4 |
| `schema` | Views, procedures, triggers, constraints | 10 |
| `introspection` | Dependency graphs, cascade simulation, snapshots | 6 |
| `migration` | Schema versioning, apply, rollback, history | 6 |
| `shell` | MySQL Shell utilities | 10 |
| `events` | Event Scheduler management | 6 |
| `sysschema` | sys schema diagnostics | 8 |
| `stats` | Statistical analysis, window functions, sampling | 20 |
| `spatial` | Spatial/GIS operations | 12 |
| `security` | Audit, SSL, encryption, masking | 9 |
| `roles` | MySQL 8.0 role management | 8 |
| `docstore` | Document Store collections | 9 |
| `cluster` | Group Replication, InnoDB Cluster | 10 |
| `proxysql` | ProxySQL management | 11 |
| `router` | MySQL Router REST API | 9 |
| `vector` | Vector embeddings, KNN search, hybrid search (MySQL 9.0+) | 11 |

---

## Explore Related Topics

- [Tools](Tools) - Curated overview of available tools
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
