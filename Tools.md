# Comprehensive MySQL Toolset

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> Equip your AI agents with a schema-enforced MySQL toolset. Safely manage core CRUD operations and administrative tasks within secure isolation boundaries. [Read the full value proposition](Home).
> [!NOTE]
> **Global Parameter Note:** All tools support token-optimized payloads via optional `summary`, `limit`, and `compact` parameters where applicable.


---

## Curated Presets

Tool filters can use convenient presets to unlock specific groups of tools instantly. 

| Preset | Tool Groups Unlocked |
|---|---|
| `starter` | `core`, `json`, `text`, `codemode` |

---

## Core Database Operations (CLI Group: `--tool-filter core`)

> Safely execute foundational data manipulation and schema queries with built-in parameterization and rigorous security controls.

| Tool                       | Description                                |
| -------------------------- | ------------------------------------------ |
| `mysql_read_query`         | Execute SELECT with parameter binding      |
| `mysql_write_query`        | Execute INSERT/UPDATE/DELETE               |
| `mysql_list_tables`        | List tables with metadata                  |
| `mysql_describe_table`     | Get column definitions                     |
| `mysql_create_table`       | CREATE TABLE with engine/charset           |
| `mysql_drop_table`         | DROP TABLE with IF EXISTS                  |
| `mysql_create_index`       | CREATE INDEX (BTREE, HASH, FULLTEXT)       |
| `mysql_get_indexes`        | SHOW INDEX FROM table                      |
| `mysql_enable_versioning`  | Enable OCC on a table                      |
| `mysql_disable_versioning` | Disable OCC on a table                     |
| `mysql_check_version`      | Get current _version of a row              |
| `mysql_conditional_update` | Update row conditionally based on version  |

---



## Code Mode Sandbox (CLI Group: `--tool-filter codemode`)

> Execute JavaScript in a native isolated-vm V8 instance with access to MySQL tools. Note: Code Mode operations are securely bound by your outer `--tool-filter` rules, meaning it cannot execute tools that have been explicitly filtered out. Read [Code Mode](Code-Mode) for API documentation.

| Tool                 | Description                                                                       |
| -------------------- | --------------------------------------------------------------------------------- |
| `mysql_execute_code` | Execute code with access to all `mysql.*` APIs. Yields significant token savings. |

---

## Explore Related Topics

- [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
- [Configuration](Configuration) - MCP client configuration
- [Database Resources](Resources) - Monitor and query resources

---

_This documentation is generated automatically._
