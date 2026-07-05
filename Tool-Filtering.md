# Tool Filtering

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


## 🚀 Value Proposition

Maintain surgical precision over your AI agent's capabilities. With fine-grained tool filtering, you can seamlessly navigate restrictive AI IDE tool limits and ensure zero-token waste. Instantly tailor our comprehensive suite of 243 specialized tools into hyper-focused, domain-specific toolkits—optimizing context windows and empowering autonomous workflows to execute with unmatched efficiency and control.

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

## Optimize Tokens: Shortcuts (Meta-Groups)

The **16 tool filter shortcuts** are designed to fit specific roles. They stay under the 50-tool limit. Code Mode is included in all presets by default. Code Mode (`mysql_execute_code`) dramatically reduces token usage (70–90%). Run with only Code Mode via `--tool-filter codemode`. The `TOOL_FILTER` environment variable is also supported.

| Shortcut | Tools | Use Case | What's Included |
|----------|-------|----------|-----------------|
| `starter`         | **43** | 🌟 **Recommended**  | core, json, transactions, text, codemode |
| `essential`       | 20     | Minimal footprint   | core, transactions, codemode |
| `dev-power`       | 46     | Power Developer     | core, schema, performance, fulltext, transactions, codemode |
| `dev-analytics`   | 44     | Developer Analytics | core, stats, performance, codemode |
| `ai-data-nosql`   | 39     | AI Data NoSQL       | core, json, docstore, codemode |
| `ai-search`       | 35     | AI Search           | core, text, fulltext, vector, codemode |
| `ai-spatial`      | 32     | AI Spatial Analyst  | core, spatial, transactions, codemode |
| `ai-vector`       | 29     | AI Vector Analyst   | core, vector, fulltext, codemode |
| `dba-monitor`     | 43     | DBA Monitoring      | core, monitoring, performance, sysschema, optimization, codemode |
| `dba-manage`      | 44     | DBA Management      | core, admin, backup, replication, partitioning, events, codemode |
| `dba-secure`      | 37     | DBA Security        | core, security, roles, transactions, codemode |
| `dba-schema`      | 35     | DBA Schema          | core, schema, introspection, migration, codemode |
| `base-relational` | 36     | Base Relational     | core, transactions, text, schema, codemode |
| `base-analytics`  | 27     | Base Analytics      | stats, events, codemode |
| `base-nosql`      | 33     | Base NoSQL          | docstore, spatial, vector, codemode |
| `ecosystem`       | 41     | External Tools      | cluster, proxysql, router, shell, codemode |

---

## Scale Effortlessly: Adding More Tools

Start with a shortcut and add individual groups as needed:

**Starter + Fulltext (__48__ tools):**
```json
"--tool-filter", "starter,+fulltext"
```

**Starter + Performance Analysis (__54__ tools):**
```json
"--tool-filter", "starter,+performance"
```

**Starter + Spatial/GIS (__55__ tools):**
```json
"--tool-filter", "starter,+spatial"
```

---

## Master Control: How Filtering Works

1. **Whitelist Mode (Recommended):** Simpler and safer. Start with `+group` or just `group`.
   - `starter` → Enables ONLY starter tools (43).
   - `starter,+spatial` → Enables starter AND spatial tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-ecosystem` → Enables ALL 243 tools, then removes ecosystem.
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
| **`schema`** | 10 | Views, procedures, triggers, constraints |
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

- [[Tools]] - Complete list of all 243 tools
- [[Code-Mode]] - Code Mode API documentation
- [[Configuration]] - MCP client configuration
