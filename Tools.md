# Optimize Operational Efficiency and Context Windows with MCP Tools

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)

> **Value Proposition**
> **Execute secure, highly context-aware data operations. Our specialized tools are engineered to minimize token overhead, empowering AI agents to accomplish complex database tasks faster and more cost-effectively.** [Read the full value proposition](Home).

> [!NOTE]
> **Global Parameter Note:** All tools support token-optimized payloads. They use optional `summary`, `limit`, and `compact` parameters where applicable.


---

## Accelerate with Curated Presets

Tool filters can use convenient, context-aware presets to instantly unlock specific groups of capabilities tailored for targeted execution. 

| Shortcut | Scope | Use Case | What's Included |
|---|---|---|---|
| `starter` | Core Set | Standard Package | core, json, transactions, text, codemode |
| `essential` | Minimal | Minimal footprint | core, transactions, codemode |
| `dev-power` | Full Suite | Power Developer | core, schema, performance, fulltext, transactions, codemode |
| `dev-analytics` | Extensive | Developer Analytics | core, stats, performance, codemode |
| `ai-data-nosql` | Extensive | AI Data NoSQL | core, json, docstore, codemode |
| `ai-search` | Targeted | AI Search | core, text, fulltext, vector, codemode |
| `ai-spatial` | Targeted | AI Spatial Analyst | core, spatial, transactions, codemode |
| `ai-vector` | Targeted | AI Vector Analyst | core, vector, fulltext, codemode |
| `dba-monitor` | Full Suite | DBA Monitoring | core, monitoring, performance, sysschema, optimization, codemode |
| `dba-manage` | Full Suite | DBA Management | core, admin, backup, replication, partitioning, events, codemode |
| `dba-secure` | Extensive | DBA Security | core, security, roles, transactions, codemode |
| `dba-schema` | Extensive | DBA Schema | core, schema, introspection, migration, codemode |
| `base-relational` | Extensive | Base Relational | core, transactions, text, schema, codemode |
| `base-analytics` | Targeted | Base Analytics | stats, events, codemode |
| `base-nosql` | Targeted | Base NoSQL | docstore, spatial, vector, codemode |
| `ecosystem` | Full Suite | External Tools | cluster, proxysql, router, shell, codemode |

---

## Core Data Operations

> **CLI Group: `--tool-filter core`**
> Execute secure, high-performance data manipulation and schema queries with built-in parameterization and rigorous security controls.

| Tool                       | Description                                |
| -------------------------- | ------------------------------------------ |
| `mysql_read_query`         | Execute SELECT with parameter binding      |
| `mysql_write_query`        | Execute INSERT/UPDATE/DELETE               |
| `mysql_list_tables`        | List tables with metadata                  |
| `mysql_describe_table`     | Get column definitions                     |
| `mysql_create_index`       | Create an index on a table                 |
| `mysql_create_table`       | Create a new table                         |

---

## Transactions

> **CLI Group: `--tool-filter transactions`**
> Execute transactions including BEGIN, COMMIT, ROLLBACK, and savepoints.

| Tool                       | Description                                |
| -------------------------- | ------------------------------------------ |
| `mysql_begin_transaction`  | Start a new transaction (BEGIN)            |
| `mysql_commit`             | Commit the current transaction             |
| `mysql_rollback`           | Rollback the current transaction           |
| `mysql_savepoint`          | Create or rollback to savepoints           |



## JSON Operations

> **CLI Group: `--tool-filter json`**
> Deeply integrate with MySQL's native JSON capabilities to read, mutate, and validate documents with minimal overhead.

| Tool                       | Description                                |
| -------------------------- | ------------------------------------------ |
| `mysql_json_extract`       | Extract data from JSON documents           |
| `mysql_json_set`           | Insert/update data in JSON documents       |
| `mysql_json_insert`        | Insert data into JSON documents            |
| `mysql_json_replace`       | Replace values in JSON documents           |
| `mysql_json_merge`         | Merge JSON documents                       |
| `mysql_json_diff`          | Compute diff between JSON documents        |
| `mysql_json_stats`         | Generate statistics for JSON documents     |

---

## Text Operations

> **CLI Group: `--tool-filter text`**
> Perform highly efficient pattern matching and text operations directly within the database engine.

| Tool                       | Description                                |
| -------------------------- | ------------------------------------------ |
| `mysql_regexp_match`       | Perform regular expression pattern matches |
| `mysql_like_search`        | Perform LIKE pattern matching              |
| `mysql_soundex`            | Perform SOUNDEX string phonetic matching   |

---

## Code Mode Sandbox

> **CLI Group: `--tool-filter codemode`**
> Safely execute JavaScript in an isolated-vm V8 instance for improved token efficiency and security. Read [Code Mode](Code-Mode) for API documentation.

| Tool                 | Description                                                                       |
| -------------------- | --------------------------------------------------------------------------------- |
| `mysql_execute_code` | Execute code with access to all `mysql.*` APIs. Yields token savings. |

---

## Performance Tuning

> **CLI Group: `--tool-filter performance`**
> Proactively analyze query execution plans and optimize database performance to resolve bottlenecks faster.

| Tool Name | Description |
|---|---|
| `mysql_explain` | Get the execution plan for a SQL statement |

---

## Query Optimization

> **CLI Group: `--tool-filter optimization`**
> Apply index hints, run database-wide audits, and get EXPLAIN recommendations.

| Tool Name | Description |
|---|---|
| `mysql_optimizer_trace` | Enable and retrieve optimizer trace data |

---

## Administrative Operations

> **CLI Group: `--tool-filter admin`**
> Execute essential database administration tasks such as OPTIMIZE, ANALYZE, and CHECK to maintain database health.

| Tool | Description |
|---|---|
| `mysql_optimize_table` | Optimize table storage space |
| `mysql_analyze_table` | Analyze and store key distribution |
| `mysql_check_table` | Check a table for errors |

---

## ProxySQL Operations

> **CLI Group: `--tool-filter proxysql`**
> Dynamically control ProxySQL routing rules and connection pooling to ensure highly available, read-scaled AI workflows.

| Tool Name | Description |
|---|---|
| `proxysql_status` | Retrieve global status variables |
| `proxysql_query_rules` | View configured query routing rules |

> [!NOTE]
> **Disclaimer:** The tools listed on this page are non-exhaustive examples. For a complete list of tools and their respective groups, please refer to the [Tool Filtering](Tool-Filtering) page.

---

## Explore Related Topics

- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
- [Database Resources](Resources) - Database telemetry resources (MCP)

> **💡 Pro Tip:** Use the [`mysql_tool_index`](Prompts) prompt. It provides a compact categorization of all available tools, enabling discoverability of the complete toolset. (Note: this outputs a full structured markdown listing, not a query-based search).

