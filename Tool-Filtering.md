# Token Optimization: Context-Aware Tooling

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 💎 Value Proposition

- **Execute complex logic via Code Mode**, reducing token usage by 70-90%.
- **Build AI integrations instantly**.
- **Empower agents with secure database access**.
- **Scale operations with robust connection pooling**.
- **Leverage OAuth 2.1** for enterprise security.

---

## Launch Instantly: Use Recommended Configuration

Filter easily using **whitelist mode** — specify the desired group to disable everything else automatically.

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
        "--mysql",
        "mysql://user:<YOUR_PASSWORD>@localhost:3306/database",
        "--tool-filter",
        "starter"
      ]
    }
  }
}
```

**Starter + Spatial/GIS:**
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

## Control the Master Filter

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

### Select Custom Tools

List individual tool names (without `+` prefix) to create a fully custom whitelist. This enables only your specified tools:

```bash
# Enable exactly 3 tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_explain,mysql_json_extract"

# Combine with a shortcut or group
--tool-filter "starter,+mysql_spatial_distance,+mysql_json_diff"
```

This helps automated clients needing minimal capabilities. *Note: Filtering by group does not auto-inject `codemode`. Include it explicitly.*

---

## Browse Curated Tool Groups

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

## Browse Tool Groups

If you need fine-grained control, use individual groups:

| Group | Description |
|-------|-------------|
| `core` | Read/write queries, tables, indexes |
| `schema` | Views, procedures, triggers, constraints |
| `transactions` | BEGIN, COMMIT, ROLLBACK, savepoints |
| `json` | JSON functions + merge, diff, stats |
| `docstore` | JSON document collections |
| `text` | REGEXP, LIKE, SOUNDEX |
| `fulltext` | Natural language search |
| `spatial` | Geometry operations, distance, GeoJSON |
| `stats` | Statistical analysis, window functions, sampling |
| `performance` | EXPLAIN, query analysis, anomaly detection |
| `optimization` | Index hints, recommendations |
| `admin` | OPTIMIZE, ANALYZE, CHECK, insights |
| `security` | Audit, SSL, encryption, masking |
| `roles` | MySQL 8.0 role management |
| `monitoring` | PROCESSLIST, status variables |
| `sysschema` | MySQL sys schema diagnostics |
| `backup` | Export, import, mysqldump, audit backups |
| `replication` | Master/slave, binlog |
| `cluster` | Group Replication, InnoDB Cluster |
| `partitioning` | Partition management |
| `events` | Event Scheduler management |
| `router` | MySQL Router REST API |
| `proxysql` | Proxy management |
| `shell` | MySQL Shell utilities |
| `vector` | Vector embeddings, KNN search, hybrid search |
| `introspection` | Dependency graphs, cascade simulation, snapshots |
| `migration` | Schema versioning, apply, rollback, history |
| `codemode` | Sandboxed code execution |

---

## Explore Related Topics

- [Tools](Tools) - Complete list of all 200+ tools
- [Code-Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
