# Token Optimization: Context-Aware Tooling


> **Value Proposition**
> **Maximize AI efficiency with precision-targeted, context-aware toolsets. By defining strict execution boundaries and deploying optimized whitelist configurations, you drastically reduce context window bloat and minimize hallucination vectors, ensuring lightning-fast autonomous workflows.** [Read the full value proposition](Home).

---

## Configure Context-Aware Tooling

Accelerate autonomous agent integrations by deploying precision **whitelist mode**. Specify the desired preset or group to establish strict execution boundaries, optimize context windows, and disable all extraneous tools.

**Recommended Default:**

*(Example port topology: 3306 standalone, 3307 test cluster, 6033 proxysql)*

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
        "codemode",
        "--audit-log",
        "/path/to/mcp-audit.jsonl"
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
        "core,+text",
        "--audit-log",
        "/path/to/mcp-audit.jsonl"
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
        "MYSQL_USER=root",
        "-e",
        "MYSQL_PASSWORD=<YOUR_PASSWORD>",
        "-e",
        "MYSQL_DATABASE=database",
        "-e",
        "REDIS_URL=redis://host.docker.internal:6379",
        "-e",
        "ALLOWED_IO_ROOTS=/tmp/sandbox",
        "writenotenow/mysql-mcp:latest",
        "--transport",
        "stdio",
        "--tool-filter",
        "codemode",
        "--audit-log",
        "/tmp/mcp-audit.jsonl"
      ]
    }
  }
}
```

---

## Context Window Optimization

> [!NOTE]
> **Exclusions:** Exclusions (`-`) CAN be combined with whitelists/presets. This excludes specific tools from a broader group (e.g., `--tool-filter "starter,-mysql_read_query"`).
>
> **Code Mode Inclusion:** Code Mode is structurally included in all predefined bundles by default. When using a custom group whitelist, `codemode` is automatically injected dynamically into the resulting toolset to ensure advanced autonomous capabilities remain available by default. If you require a strict minimal footprint, explicitly using `-codemode` disables it, whereas explicitly defining `"codemode"` as the ONLY argument isolates it as the exclusive group.

1. **Whitelist Mode (Recommended):** Precision control for optimal context window efficiency. Enforce strict capability boundaries by starting with a curated preset or standalone `group`.
   - `group` → Specify a group without a preset. Only tools in that group are enabled (plus auto-injected `codemode` unless `-codemode` is appended).
   - `starter` → Enables core, transactions, json, and text tools (codemode is auto-injected).
   - `core,+text` → Enables core AND text tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-core` → Enables ALL tools, then removes core tools.

**Syntax Reference:**

| Prefix | Target | Example | Effect |
|--------|--------|---------|--------|
| `+` (or none) | Preset | `starter` | **Base Preset:** Enable ONLY this preset as the foundation |
| (none) | Tool | `mysql_read_query` | **Exclusive Whitelist:** Enable ONLY this tool (plus auto-injected `codemode` unless `-codemode` is appended) |
| `-` | Group | `-json` | Disable tools in that specific group |
| (none) | Group | `text` | **Exclusive Whitelist:** Enable ONLY tools in this group (when used in isolation; plus auto-injected `codemode` unless `-codemode` is appended) |
| `+` | Group | `+text` | **Context-Aware Modifier:** Append tools from this group to the active selection |
| `-` | Tool | `-mysql_drop_table` | Disable one specific tool |
| `+` | Tool | `+mysql_create_index` | Enable one specific tool |

### 🛠️ Custom Toolchains

List individual tool names (without `+` prefix) to create a fully custom whitelist. This enables only your specified tools (plus auto-injected `codemode` unless `-codemode` is appended):

```bash
# Enable specific tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_create_index,mysql_json_extract"

# Combine with a preset or group
--tool-filter "core,+mysql_like_search,+mysql_json_stats"
```
This helps automated clients needing minimal capabilities.

---

## 📦 Accelerate with Predefined Bundles

> [!NOTE]
> Code Mode is seamlessly auto-injected into all custom whitelists and predefined bundles to ensure advanced capabilities remain available by default (unless explicitly excluded with `-codemode`).

| Shortcut | Scope | Use Case | What's Included |
|---|---|---|---|
| `starter` | Core Set | Standard Package | core, json, transactions, text |
| `essential` | Minimal | Minimal footprint | core, transactions |
| `dev-power` | Full Suite | Power Developer | core, schema, performance, fulltext, transactions |
| `dev-analytics` | Extensive | Developer Analytics | core, stats, performance |
| `ai-data-nosql` | Extensive | AI Data NoSQL | core, json, docstore |
| `ai-search` | Targeted | AI Search | core, text, fulltext, vector |
| `ai-spatial` | Targeted | AI Spatial Analyst | core, spatial, transactions |
| `ai-vector` | Targeted | AI Vector Analyst | core, vector, fulltext |
| `dba-monitor` | Full Suite | DBA Monitoring | core, monitoring, performance, sysschema, optimization |
| `dba-manage` | Full Suite | DBA Management | core, admin, backup, replication, partitioning, events |
| `dba-secure` | Extensive | DBA Security | core, security, roles, transactions |
| `dba-schema` | Extensive | DBA Schema | core, schema, introspection, migration |
| `base-relational` | Extensive | Base Relational | core, transactions, text, schema |
| `base-analytics` | Targeted | Base Analytics | stats, events |
| `base-nosql` | Targeted | Base NoSQL | docstore, spatial, vector |
| `ecosystem` | Full Suite | External Tools | cluster, proxysql, router, shell |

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

- [Tools](Tools) - Curated Tool Showcase
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
