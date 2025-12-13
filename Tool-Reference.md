# Tool Reference

Complete list of all **106 tools** across 15 categories.

---

## Core Database (8 tools)

| Tool | Description |
|------|-------------|
| `mysql_read_query` | Execute SELECT with parameter binding |
| `mysql_write_query` | Execute INSERT/UPDATE/DELETE |
| `mysql_list_tables` | List tables with metadata |
| `mysql_describe_table` | Get column definitions |
| `mysql_create_table` | CREATE TABLE with engine/charset |
| `mysql_drop_table` | DROP TABLE with IF EXISTS |
| `mysql_create_index` | CREATE INDEX (BTREE, HASH, FULLTEXT) |
| `mysql_get_indexes` | SHOW INDEX FROM table |

---

## Transactions (7 tools)

| Tool | Description |
|------|-------------|
| `mysql_transaction_begin` | START TRANSACTION with isolation level |
| `mysql_transaction_commit` | COMMIT |
| `mysql_transaction_rollback` | ROLLBACK |
| `mysql_transaction_savepoint` | SAVEPOINT name |
| `mysql_transaction_release` | RELEASE SAVEPOINT |
| `mysql_transaction_rollback_to` | ROLLBACK TO SAVEPOINT |
| `mysql_transaction_execute` | Execute statements atomically |

---

## JSON Operations (12 tools)

| Tool | Description |
|------|-------------|
| `mysql_json_extract` | JSON_EXTRACT with path |
| `mysql_json_set` | JSON_SET to modify values |
| `mysql_json_insert` | JSON_INSERT (no overwrite) |
| `mysql_json_replace` | JSON_REPLACE (only existing) |
| `mysql_json_remove` | JSON_REMOVE paths |
| `mysql_json_contains` | JSON_CONTAINS for filtering |
| `mysql_json_keys` | JSON_KEYS to list object keys |
| `mysql_json_array_append` | JSON_ARRAY_APPEND |
| `mysql_json_get` | Simple JSON value extraction |
| `mysql_json_update` | Update JSON field by path |
| `mysql_json_search` | Search JSON for string value |
| `mysql_json_validate` | Validate JSON structure |

---

## Text Processing (6 tools)

| Tool | Description |
|------|-------------|
| `mysql_regexp_match` | REGEXP pattern matching |
| `mysql_like_search` | LIKE with wildcards |
| `mysql_soundex` | SOUNDEX phonetic matching |
| `mysql_substring` | SUBSTRING extraction |
| `mysql_concat` | String concatenation |
| `mysql_collation_convert` | Character set conversion |

---

## FULLTEXT Search (4 tools)

| Tool | Description |
|------|-------------|
| `mysql_fulltext_create` | Create FULLTEXT index |
| `mysql_fulltext_search` | MATCH...AGAINST natural language |
| `mysql_fulltext_boolean` | Boolean mode search |
| `mysql_fulltext_expand` | WITH QUERY EXPANSION |

---

## Performance (8 tools)

| Tool | Description |
|------|-------------|
| `mysql_explain` | EXPLAIN query execution plan |
| `mysql_explain_analyze` | EXPLAIN ANALYZE (MySQL 8.0) |
| `mysql_slow_queries` | Query slow query log |
| `mysql_query_stats` | Performance schema stats |
| `mysql_index_usage` | Index usage statistics |
| `mysql_table_stats` | Table statistics |
| `mysql_buffer_pool_stats` | InnoDB buffer pool info |
| `mysql_thread_stats` | Thread activity stats |

---

## Optimization (4 tools)

| Tool | Description |
|------|-------------|
| `mysql_index_recommendation` | Suggest missing indexes |
| `mysql_query_rewrite` | Query optimization hints |
| `mysql_force_index` | Generate FORCE INDEX hints |
| `mysql_optimizer_trace` | View optimizer decisions |

---

## Admin (6 tools)

| Tool | Description |
|------|-------------|
| `mysql_optimize_table` | OPTIMIZE TABLE |
| `mysql_analyze_table` | ANALYZE TABLE statistics |
| `mysql_check_table` | CHECK TABLE integrity |
| `mysql_repair_table` | REPAIR TABLE (MyISAM) |
| `mysql_flush_tables` | FLUSH TABLES |
| `mysql_kill_query` | KILL connection/query |

---

## Monitoring (7 tools)

| Tool | Description |
|------|-------------|
| `mysql_show_processlist` | SHOW PROCESSLIST |
| `mysql_show_status` | SHOW STATUS variables |
| `mysql_show_variables` | SHOW VARIABLES |
| `mysql_innodb_status` | SHOW ENGINE INNODB STATUS |
| `mysql_replication_status` | SHOW SLAVE STATUS |
| `mysql_pool_stats` | Connection pool statistics |
| `mysql_server_health` | Server health check |

---

## Backup (4 tools)

| Tool | Description |
|------|-------------|
| `mysql_export_table` | Export table to SQL/CSV |
| `mysql_import_data` | LOAD DATA INFILE |
| `mysql_create_dump` | mysqldump command generation |
| `mysql_restore_dump` | Restore from dump |

---

## Replication (5 tools)

| Tool | Description |
|------|-------------|
| `mysql_master_status` | SHOW MASTER STATUS |
| `mysql_slave_status` | SHOW SLAVE STATUS |
| `mysql_binlog_events` | SHOW BINLOG EVENTS |
| `mysql_gtid_status` | GTID_EXECUTED status |
| `mysql_replication_lag` | Calculate replication lag |

---

## Partitioning (4 tools)

| Tool | Description |
|------|-------------|
| `mysql_partition_info` | Partition information |
| `mysql_add_partition` | ADD PARTITION |
| `mysql_drop_partition` | DROP PARTITION |
| `mysql_reorganize_partition` | REORGANIZE PARTITION |

---

## MySQL Router (9 tools)

> **Note:** Requires MySQL Router 8.0.17+ with REST API enabled. See [[MySQL-Router]].

| Tool | Description |
|------|-------------|
| `mysql_router_status` | Get Router process status and version |
| `mysql_router_routes` | List all configured routes |
| `mysql_router_route_status` | Get status of a specific route |
| `mysql_router_route_health` | Check health/liveness of a route |
| `mysql_router_route_connections` | List active connections on route |
| `mysql_router_route_destinations` | List backend MySQL server destinations |
| `mysql_router_route_blocked_hosts` | List blocked IP addresses for a route |
| `mysql_router_metadata_status` | InnoDB Cluster metadata cache status ⚠️ |
| `mysql_router_pool_status` | Connection pool statistics ⚠️ |

⚠️ = Requires InnoDB Cluster

---

## ProxySQL (12 tools)

> **Note:** Requires access to ProxySQL admin interface. See [[ProxySQL]].

| Tool | Description |
|------|-------------|
| `proxysql_status` | Get ProxySQL version, uptime, and runtime stats |
| `proxysql_servers` | List configured backend MySQL servers |
| `proxysql_hostgroups` | List hostgroup configurations |
| `proxysql_query_rules` | List query routing rules |
| `proxysql_query_digest` | Get query digest statistics (top queries) |
| `proxysql_connection_pool` | Get connection pool statistics per server |
| `proxysql_users` | List configured MySQL users |
| `proxysql_global_variables` | Get global variables (mysql-* and admin-*) |
| `proxysql_runtime_status` | Get runtime configuration status |
| `proxysql_memory_stats` | Get memory usage metrics |
| `proxysql_commands` | Execute LOAD/SAVE admin commands |
| `proxysql_process_list` | Get active sessions |

---

## MySQL Shell (10 tools)

> **Note:** Requires MySQL Shell 8.0+ installed. See [[MySQL-Shell]].

| Tool | Description |
|------|-------------|
| `mysqlsh_version` | Get MySQL Shell version and installation status |
| `mysqlsh_check_upgrade` | Check server upgrade compatibility |
| `mysqlsh_export_table` | Export table to file (CSV, TSV, JSON) |
| `mysqlsh_import_table` | Parallel table import from file |
| `mysqlsh_import_json` | Import JSON documents to collection or table |
| `mysqlsh_dump_instance` | Dump entire MySQL instance |
| `mysqlsh_dump_schemas` | Dump selected schemas |
| `mysqlsh_dump_tables` | Dump specific tables |
| `mysqlsh_load_dump` | Load MySQL Shell dump |
| `mysqlsh_run_script` | Execute JS/Python/SQL script via MySQL Shell |

---

## AI-Powered Prompts (4 prompts)

In addition to tools, the server provides guided prompts:

| Prompt | Description |
|--------|-------------|
| `mysql_query_builder` | Construct SQL queries with security best practices |
| `mysql_schema_design` | Design table schemas with indexes and relationships |
| `mysql_performance_analysis` | Analyze slow queries with optimization recommendations |
| `mysql_migration` | Generate migration scripts with rollback options |

---

## See Also

- [[Tool-Filtering]] - Reduce tool count for IDE limits
- [[Configuration]] - MCP client configuration
