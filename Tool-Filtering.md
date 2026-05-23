# Tool Filtering

With **224 tools**, you need to filter tools to stay within AI IDE limits (Cursor warns at ~80 tools).

---

## Quick Start: Recommended Configuration

The easiest way to filter is using **whitelist mode** — simply specify the group you want, and everything else is automatically disabled.

**Recommended Default (~39 tools):**

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "node",
      "args": [
        "C:/path/to/mysql-mcp/dist/cli.js",
        "--transport", "stdio",
        "--mysql", "mysql://user:password@localhost:3306/database",
        "--tool-filter", "starter"
      ]
    }
  }
}
```

> **Note:** If you provide no `--tool-filter` argument, it defaults to `starter` automatically.

---

## Shortcuts (Meta-Groups)

Shortcuts are predefined groups designed to fit specific roles while staying under the 50-tool limit. Code Mode is **included in all presets** by default for 70-90% token savings. You can also run with **only Code Mode** via `--tool-filter codemode` — see [[Code-Mode]] for details.

| Shortcut | Tools | Use Case | What's Included |
|----------|-------|----------|-----------------|
| `starter` | **39** | 🌟 **Recommended** | core, json, transactions, text, codemode |
| `essential` | 16 | Minimal footprint | core, transactions, codemode |
| `dev-power` | 63 | Power Developer | core, schema, perf, stats, fulltext, transactions, codemode |
| `ai-data` | 46 | AI Data Analyst | core, json, docstore, text, fulltext, codemode |
| `ai-spatial` | 59 | AI Spatial Analyst | core, spatial, stats, perf, transactions, codemode |
| `dba-monitor` | 39 | DBA Monitoring | core, monitor, perf, sysschema, opt, codemode |
| `dba-manage` | 38 | DBA Management | core, admin, backup, repl, parts, events, codemode |
| `dba-secure` | 33 | DBA Security | core, security, roles, transactions, codemode |
| `dba-schema` | 32 | DBA Schema | core, schema, introspection, migration, codemode |
| `base-core` | 50 | Base Ops | core, json, trans, text, schema, codemode |
| `base-advanced` | 53 | Advanced Features | docstore, spatial, stats, fulltext, events, codemode |
| `ecosystem` | 41 | External Tools | cluster, proxysql, router, shell, codemode |
| `codemode` | 1 | Code Mode Only | codemode (single tool, full API access) |

---

## Need More Tools?

Start with a shortcut and add individual groups as needed:

**Starter + Fulltext (__44__ tools):**
```json
"--tool-filter", "starter,+fulltext"
```

**Starter + Performance Analysis (__50__ tools):**
```json
"--tool-filter", "starter,+performance"
```

**Starter + Spatial/GIS (__51__ tools):**
```json
"--tool-filter", "starter,+spatial"
```

---

## How Filtering Works

1. **Whitelist Mode (Recommended):** simpler and safer. Start with `+group` or just `group`.
   - `starter` → Enables ONLY starter tools (39).
   - `starter,+spatial` → Enables starter AND spatial tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-ecosystem` → Enables ALL 224 tools, then removes ecosystem.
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

## All Tool Groups (27 groups)

If you need fine-grained control, use individual groups:

| Group | Tools | Description |
|-------|-------|-------------|
| `core` | 8 | Read/write queries, tables, indexes |
| `transactions` | 7 | BEGIN, COMMIT, ROLLBACK, savepoints |
| `json` | 17 | JSON functions + merge, diff, stats |
| `text` | 6 | REGEXP, LIKE, SOUNDEX |
| `fulltext` | 5 | Natural language search |
| `performance` | 11 | EXPLAIN, query analysis, anomaly detection |
| `optimization` | 4 | Index hints, recommendations |
| `admin` | 7 | OPTIMIZE, ANALYZE, CHECK, insights |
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
| **`codemode`** | 1 | Sandboxed code execution |

---

## See Also

- [[Tool-Reference]] - Complete list of all 224 tools
- [[Code-Mode]] - Code Mode API documentation
- [[Configuration]] - MCP client configuration
