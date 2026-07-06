# Tool Filtering

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition

- **Build AI integrations instantly.**
- **Empower agents with secure database access.**
- **Execute complex logic via Code Mode.**
- **Scale operations with robust connection pooling.**
- **Leverage OAuth 2.1 for enterprise security.**

*Curate your agent's capabilities.* Optimize Time-To-First-Token (TTFT) and prevent AI hallucinations by selectively mounting only the exact tools required for the mission. Use our 16 curated shortcuts to effortlessly balance capability with token economy.

---

## Launch Instantly: Recommended Configuration

The easiest way to filter is using **whitelist mode** — simply specify the group you want, and everything else is automatically disabled.

**Recommended Default (~43 tools):**

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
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

**Starter + Spatial/GIS (__55__ tools):**
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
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

1. **Whitelist Mode (Recommended):** Simpler and safer. Start with `+group` or just `group`.
   - `starter` → Enables ONLY starter tools (43).
   - `starter,+spatial` → Enables starter AND spatial tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-ecosystem` → Enables ALL 241 tools, then removes ecosystem.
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

You can list individual tool names (without `+` prefix) to create a fully custom whitelist — only the tools you specify will be enabled:

```bash
# Enable exactly 3 tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_explain,mysql_json_extract"

# Combine with a shortcut or group
--tool-filter "starter,+mysql_spatial_distance,+mysql_json_diff"
```

This is useful for scripted or automated clients that need a minimal, precise set of capabilities.

---

## Explore the Arsenal: All Tool Groups (28)

If you need fine-grained control, use individual groups:

| Group | Tools | Description |
|-------|-------|-------------|
| `core` | 12 | Read/write queries, tables, indexes |
| `transactions` | 7 | BEGIN, COMMIT, ROLLBACK, savepoints |
| `json` | 17 | JSON functions + merge, diff, stats |
| `text` | 6 | REGEXP, LIKE, SOUNDEX |
| `fulltext` | 5 | Natural language search |
| `performance` | 11 | EXPLAIN, query analysis, anomaly detection |
| `optimization` | 4 | Index hints, recommendations |
| `admin` | 9 | OPTIMIZE, ANALYZE, CHECK, insights |
| `monitoring` | 7 | PROCESSLIST, status variables |
| `backup` | 7 | Export, import, mysqldump, audit backups |
| `replication` | 5 | Master/slave, binlog |
| `partitioning` | 4 | Partition management |
| `router` | 9 | MySQL Router REST API |
| `proxysql` | 11 | Proxy management |
| `shell` | 10 | MySQL Shell utilities |
| **`schema`** | 11 | Views, procedures, triggers, constraints |
| **`introspection`** | 6 | Dependency graphs, cascade simulation, snapshots |
| **`migration`** | 6 | Schema versioning, apply, rollback, history |
| **`events`** | 6 | Event Scheduler management |
| **`sysschema`** | 8 | MySQL sys schema diagnostics |
| **`stats`** | 20 | Statistical analysis, window functions, sampling |
| **`spatial`** | 12 | Geometry operations, distance, GeoJSON |
| **`security`** | 9 | Audit, SSL, encryption, masking |
| **`cluster`** | 10 | Group Replication, InnoDB Cluster |
| **`roles`** | 8 | MySQL 8.0 role management |
| **`docstore`** | 9 | JSON document collections |
| **`vector`** | 11 | Vector embeddings, KNN search, hybrid search |
| **`codemode`** | 1 | Sandboxed code execution |

---

## Expand Your Knowledge (See Also)

- [[Tools]] - Complete list of all 241 tools
- [[Code-Mode]] - Code Mode API documentation
- [[Configuration]] - MCP client configuration
