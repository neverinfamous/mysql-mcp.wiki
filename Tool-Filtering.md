# Tool Filtering

With **106 tools**, you may need to filter tools to stay within AI IDE limits (Cursor warns at ~80 tools).

---

## Tool Groups

| Group | Tools | Description |
|-------|-------|-------------|
| `core` | 8 | Basic CRUD, schema, tables |
| `json` | 12 | JSON operations (MySQL 5.7+) |
| `text` | 6 | REGEXP, LIKE, SOUNDEX |
| `fulltext` | 4 | FULLTEXT search |
| `performance` | 8 | EXPLAIN, query analysis |
| `optimization` | 4 | Index hints, recommendations |
| `admin` | 6 | OPTIMIZE, ANALYZE, FLUSH |
| `monitoring` | 7 | PROCESSLIST, status variables |
| `backup` | 4 | Export, import, mysqldump |
| `replication` | 5 | Master/slave, binlog |
| `partitioning` | 4 | Partition management |
| `transactions` | 7 | Transaction control |
| `router` | 9 | MySQL Router management |
| `proxysql` | 12 | ProxySQL proxy management |
| `shell` | 10 | MySQL Shell utilities |

---

## Filtering Syntax

| Syntax | Description |
|--------|-------------|
| `-group` | Disable all tools in a group |
| `-tool_name` | Disable a specific tool |
| `+tool_name` | Re-enable a tool after group disable |

**Example:**
```bash
# Disable replication and partitioning, but keep mysql_master_status
--tool-filter "-replication,-partitioning,+mysql_master_status"
```

---

## Presets

### Minimal (~30 tools) ⭐ Recommended

Core database operations with JSON and text. Best for general development.

```json
{
  "args": [
    "--transport", "stdio",
    "--mysql", "mysql://user:password@localhost:3306/database",
    "--tool-filter", "-performance,-optimization,-backup,-replication,-partitioning,-monitoring,-router,-proxysql,-shell"
  ]
}
```

### DBA (~37 tools)

Admin, monitoring, performance, and optimization tools. For database administration.

```json
{
  "args": [
    "--transport", "stdio",
    "--mysql", "mysql://user:password@localhost:3306/database",
    "--tool-filter", "-json,-text,-fulltext"
  ]
}
```

### Development (~42 tools)

Core, JSON, text, fulltext, and transactions. For application development.

```json
{
  "args": [
    "--transport", "stdio",
    "--mysql", "mysql://user:password@localhost:3306/database",
    "--tool-filter", "-performance,-optimization,-backup,-replication,-partitioning"
  ]
}
```

### Monitoring (~21 tools)

Monitoring, admin, and replication tools. For operations and observability.

```json
{
  "args": [
    "--transport", "stdio",
    "--mysql", "mysql://user:password@localhost:3306/database",
    "--tool-filter", "-core,-json,-text,-fulltext,-optimization,-backup,-partitioning,-transactions"
  ]
}
```

### Router-Only (9 tools)

Only MySQL Router management tools.

```json
{
  "args": [
    "--tool-filter", "-core,-json,-text,-fulltext,-performance,-optimization,-admin,-monitoring,-backup,-replication,-partitioning,-transactions,-proxysql,-shell"
  ]
}
```

### ProxySQL-Only (12 tools)

Only ProxySQL proxy management tools.

```json
{
  "args": [
    "--tool-filter", "-core,-json,-text,-fulltext,-performance,-optimization,-admin,-monitoring,-backup,-replication,-partitioning,-transactions,-router,-shell"
  ]
}
```

### Shell-Only (10 tools)

Only MySQL Shell utilities.

```json
{
  "args": [
    "--tool-filter", "-core,-json,-text,-fulltext,-performance,-optimization,-admin,-monitoring,-backup,-replication,-partitioning,-transactions,-router,-proxysql"
  ]
}
```

---

## See Also

- [[Tool-Reference]] - Complete list of all 106 tools
- [[Configuration]] - MCP client configuration
