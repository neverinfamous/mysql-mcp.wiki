# Token Optimization: Context-Aware Tooling

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition

- **Optimize token economy for AI workflows.**
- **Reduce API costs by limiting context window bloat.**
- **Prevent hallucinations.**
- **Manage IDE tool limits.**
- **Curate agent capabilities per session.**

Optimize Your Token Economy: Dynamically inject context-aware agent personas. Optimize TTFT and prevent hallucinations by selectively mounting necessary tools. Use our curated shortcuts to balance capabilities.

---

## Launch Instantly: Recommended Configuration

Filter easily using **whitelist mode** — specify the desired group to disable everything else automatically.

**Recommended Default (~43 tools):**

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
        "--mysql",
        "mysql://user:<YOUR_PASSWORD>@localhost:3306/database",
        "--tool-filter",
        "starter"
      ]
    }
  }
}
```

**Starter + Spatial/GIS (**55** tools):**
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
        "--mysql",
        "mysql://user:<YOUR_PASSWORD>@localhost:3306/database",
        "--tool-filter",
        "starter,+spatial"
      ]
    }
  }
}
```

---

## Master Control: How Filtering Works

> **Note:** Whitelist and Exclusion modes are mutually exclusive. You cannot mix `-` with `+` together.

1. **Whitelist Mode (Recommended):** Simpler and safer. Start with `+group` or just `group`.
   - `starter` → Enables ONLY starter tools (43).
   - `starter,+spatial` → Enables starter AND spatial tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-schema` → Enables ALL 200+ tools, then removes schema tools.
   - **Warning:** This will exceed tool limits in most IDEs.

**Syntax Reference:**

| Prefix | Target | Example | Effect |
|--------|--------|---------|--------|
| `+` (or none) | Shortcut | `starter` | **Whitelist Mode:** Enable ONLY this shortcut |
| (none) | Tool | `mysql_read_query` | **Whitelist Mode:** Enable ONLY this tool |
| `-` | Group | `-admin` | Disable tools in that specific group |
| `+` | Group | `+spatial` | Add tools from this group |
| `-` | Tool | `-mysql_drop_table` | Disable one specific tool |
| `+` | Tool | `+mysql_explain` | Enable one specific tool |

### Custom Tool Selection

List individual tool names (without `+` prefix) to create a fully custom whitelist. This enables only your specified tools:

```bash
# Enable exactly 3 tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_explain,mysql_json_extract"

# Combine with a shortcut or group
--tool-filter "starter,+mysql_spatial_distance,+mysql_json_diff"
```

This helps automated clients needing minimal capabilities. *Note: Filtering by a group does not auto-inject `codemode`. Include it explicitly if needed.*

---

## Available Shortcuts: 16 Curated Tool Groups

Use these meta-groups to instantly load tailored tools for missions. All shortcuts include `codemode`.

| Shortcut | Included Groups |
|----------|-----------------|
| `starter` | `core`, `json`, `transactions`, `text` |
| `essential` | `core`, `transactions` |
| `dev-power` | `core`, `schema`, `performance`, `fulltext`, `transactions` |
| `dev-analytics` | `core`, `stats`, `performance` |
| `ai-data-nosql` | `core`, `json`, `docstore` |
| `ai-search` | `core`, `text`, `fulltext`, `vector` |
| `ai-spatial` | `core`, `spatial`, `transactions` |
| `ai-vector` | `core`, `vector`, `fulltext` |
| `dba-monitor` | `core`, `monitoring`, `performance`, `sysschema`, `optimization` |
| `dba-manage` | `core`, `admin`, `backup`, `replication`, `partitioning`, `events` |
| `dba-secure` | `core`, `security`, `roles`, `transactions` |
| `dba-schema` | `core`, `schema`, `introspection`, `migration` |
| `base-relational`| `core`, `transactions`, `text`, `schema` |
| `base-analytics` | `core`, `stats`, `events` |
| `base-nosql` | `core`, `docstore`, `spatial`, `vector` |
| `ecosystem` | `router`, `proxysql`, `shell`, `cluster` |

---

## Available Tool Groups (28)

If you need fine-grained control, use individual groups:

| Group | Tools | Description |
|-------|-------|-------------|
| `core` | 12 | Read/write queries, tables, indexes |
| `schema` | 11 | Views, procedures, triggers, constraints |
| `transactions` | 7 | BEGIN, COMMIT, ROLLBACK, savepoints |
| `json` | 17 | JSON functions + merge, diff, stats |
| `docstore` | 9 | JSON document collections |
| `text` | 6 | REGEXP, LIKE, SOUNDEX |
| `fulltext` | 5 | Natural language search |
| `spatial` | 12 | Geometry operations, distance, GeoJSON |
| `stats` | 20 | Statistical analysis, window functions, sampling |
| `performance` | 11 | EXPLAIN, query analysis, anomaly detection |
| `optimization` | 4 | Index hints, recommendations |
| `admin` | 9 | OPTIMIZE, ANALYZE, CHECK, insights |
| `security` | 9 | Audit, SSL, encryption, masking |
| `roles` | 8 | MySQL 8.0 role management |
| `monitoring` | 7 | PROCESSLIST, status variables |
| `sysschema` | 8 | MySQL sys schema diagnostics |
| `backup` | 7 | Export, import, mysqldump, audit backups |
| `replication` | 5 | Master/slave, binlog |
| `cluster` | 10 | Group Replication, InnoDB Cluster |
| `partitioning` | 4 | Partition management |
| `events` | 6 | Event Scheduler management |
| `router` | 9 | MySQL Router REST API |
| `proxysql` | 11 | Proxy management |
| `shell` | 10 | MySQL Shell utilities |
| `vector` | 11 | Vector embeddings, KNN search, hybrid search |
| `introspection` | 6 | Dependency graphs, cascade simulation, snapshots |
| `migration` | 6 | Schema versioning, apply, rollback, history |
| `codemode` | 1 | Sandboxed code execution |

---

## Learn More (See Also)

- [Tools](Tools) - Complete list of all 200+ tools
- [Code-Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
