# Scale Enterprise Workloads

> **Value Proposition**
> Achieve uncompromised enterprise scale with high-throughput connection pooling, token-optimized payloads, and intelligent schema caching—meticulously engineered for seamless, multi-agent concurrency. [Read the full value proposition](Home).

## 1. 🛜 Optimize High-Throughput Connection Pooling

- **Connection lifecycle:** `mysql2` keeps idle connections alive. There is no idle timeout in the pool. Connections persist until the server process exits or MySQL closes them via `wait_timeout`.

> **Rule of Thumb:** Set `--pool-size` to 2× the expected concurrent AI tool calls. For a single-agent setup, the default of 10 provides ample headroom.

## 2. 🗄️ Optimize Vector Storage

mysql-mcp's vector tools use MySQL's native `VECTOR` columns. They compute distances server-side via `DISTANCE()`. InnoDB stores vectors on disk, not in memory.

### Storage Overhead

MySQL VECTOR columns store embeddings as compact binary arrays (4 bytes per float32 dimension):

| Embedding Profile        | Dimensions | Storage/Row | 100K Rows | 1M Rows |
| ------------------------ | ---------- | ----------- | --------- | ------- |
| Example Profile A        | 384        | ~1.5 KB     | ~150 MB   | ~1.5 GB |
| Example Profile B        | 1536       | ~6 KB       | ~600 MB   | ~6 GB   |
| Example Profile C        | 3072       | ~12 KB      | ~1.2 GB   | ~12 GB  |

### Performance Considerations

- **VECTOR INDEX**: Use `mysql_vector_create_index` for approximate nearest-neighbor searches on large datasets. Otherwise, `mysql_vector_search` performs full table scans. This computes distances for every row.
- **Distance metrics:** MySQL computes COSINE (default), EUCLIDEAN, and DOT server-side. This eliminates V8 memory pressure.
- **Pre-filter with `WHERE`:** Use the `filter` parameter on search tools. This narrows candidates before computing distance. It helps especially on unindexed tables.

## 3. ⚡ Cache Schemas Real-Time

The server caches schema metadata in memory. This reduces redundant `INFORMATION_SCHEMA` queries.

- **Default TTL:** `30000` ms (30 seconds), controlled via `METADATA_CACHE_TTL_MS`.
- **Footprint:** Moderate schema metadata consumes minimal memory (e.g., a few megabytes).
- **Invalidation:** DDL tools automatically invalidate the cache upon execution.

### Recommended TTLs

| Environment | TTL | Rationale |
| --- | --- | --- |
| Production (stable schema) | `300000` (5 min) or higher | Eliminates introspection overhead during AI reasoning |
| Active development | `5000`–`30000` (5–30 s) | Keeps AI in sync with frequent schema changes |
| Migration runs | `0` (disabled) | Guarantees fresh metadata after every DDL statement |

```bash
export METADATA_CACHE_TTL_MS=300000
```

## 4. 🏥 Automate Database Healing

AI agents rapidly modify data. This causes InnoDB tables to accumulate fragmentation. It also creates stale optimizer statistics.

### `OPTIMIZE TABLE`

InnoDB does not automatically reclaim disk space from deleted rows. `OPTIMIZE TABLE` rebuilds tables and indexes. This defragments the data file.

- **When to use:** After large bulk deletes, archival operations, or significant churn.
- **How:** Use the `mysql_optimize_table` tool, or execute `mysql.admin.optimizeTable()` via Code Mode.
- **Note:** `OPTIMIZE TABLE` locks the table. It remains I/O-intensive. Schedule this during low-traffic windows.

### `ANALYZE TABLE`

- **When to use:** After bulk loads that change data distribution significantly. Stale statistics cause the query optimizer to choose suboptimal indexes.
- **How:** Use the `mysql_admin_analyze_table` tool, or execute `mysql.admin.analyzeTable()` via Code Mode.
- **Note:** For MySQL, consider using histogram statistics (`ANALYZE TABLE ... UPDATE HISTOGRAM ON ...`) for columns with skewed distributions.

### Partitioned Tables

Consider range partitioning for exceptionally large tables or time-series segments. Use the `mysql_partition_info` tool to manage them. Benefits:
- Partition pruning reduces scan scope for time-bounded queries.
- `ALTER TABLE ... DROP PARTITION` is instant compared to `DELETE FROM ... WHERE date < X`.

## 5. 🚀 Maximize Buffer Pool

The InnoDB buffer pool is MySQL's primary memory cache. Its size directly impacts query performance and serves as a cornerstone for responsive, enterprise-scale AI data operations.

- **Monitoring:** Use `mysql_buffer_pool_stats` to inspect hit rates, dirty page ratios, and free buffer counts.
- **Sizing rule of thumb:** Set `innodb_buffer_pool_size` to 70–80% of available RAM on a dedicated MySQL server.
- **Hit rate target:** A hit rate below 99% indicates a pool too small for the working set. Check via `mysql_show_status` → `Innodb_buffer_pool_read_requests` vs `Innodb_buffer_pool_reads`.

> **Note:** Administrators should use the pre-configured Grafana dashboard for ongoing capacity planning (visualizing buffer pool stats) to reduce the need for constant manual polling.

## 6. 🪙 Manage Token Budgets

- **Cost Optimization and Context Efficiency:** Passing raw results directly to an LLM context window creates immediate scaling and cost bottlenecks. Code Mode acts as an intelligent processing layer, drastically reducing context bloat by aggregating data server-side.
- **Default limit:** mysql-mcp enforces default limits via tool arguments (e.g. LIMIT 50 on `mysql_read_query`) rather than a configurable global server default.
- **Cursor pagination:** Use the `cursor` parameter for scanning large tables instead of `OFFSET`. `OFFSET 100000` forces MySQL to scan and discard 100,000 rows. Cursor pagination uses keyset ordering. This executes in O(1) time on indexed columns.
- **Token-saving flags:** Many tools support `compact`, `summary`, and `limit` flags. These provide a significant reduction in token overhead. Truncating tools return `limited` and `totalAvailable` flags. This informs agents about capped results.

---

*See also: [Performance-Tuning](Performance-Tuning) · [Configuration](Configuration) · [Tool-Filtering](Tool-Filtering)*
