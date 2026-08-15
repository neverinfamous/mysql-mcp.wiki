# Scale Enterprise Workloads

> **Value Proposition**
> **Empower your enterprise with resilient, high-concurrency AI operations. Maximize throughput with intelligent connection pooling, sub-millisecond in-memory schema caching, and token-optimized payloads engineered for massive scale.** [Read the full value proposition](Home).

## 1. 🛜 Optimize Connection Pooling

- **Connection lifecycle:** The database driver keeps idle connections alive. There is no idle timeout in the pool. Connections persist until the server process exits or MySQL closes them via `wait_timeout`. Configure with `--pool-size` (default 10), and the `--pool-timeout` (default 30000 ms) and `--pool-queue-limit` (default 0 for unlimited) CLI flags to manage connection backlogs.

> [!TIP]
> Set `--pool-size` based on concurrent AI tool calls. The pool size is fully configurable for your single-agent or multi-agent setup.

## 2. ⚡ Leverage Intelligent Schema Caching

The server's **intelligent schema metadata caching** proactively eliminates redundant introspection, significantly accelerating AI execution and enabling seamless, high-throughput concurrent operations.

- **Default TTL:** Configurable via `METADATA_CACHE_TTL_MS` (defaults to `30000` ms).
- **Footprint:** Moderate schema metadata consumes minimal memory (e.g., a few megabytes).
- **Invalidation:** DDL tools automatically invalidate the cache upon execution.

### Apply Recommended TTLs

| Environment | TTL | Rationale |
| --- | --- | --- |
| Production (stable schema) | `300000` (5 min) or higher | Eliminates introspection overhead during AI reasoning |
| Active development | `5000`–`30000` (5–30 s) | Keeps AI in sync with frequent schema changes |
| Migration runs | `0` (disabled) | Guarantees fresh metadata after every DDL statement |

```bash
export METADATA_CACHE_TTL_MS=300000
```

## 3. 🏥 Perform Proactive Database Maintenance

As AI agents intelligently orchestrate high-volume data operations, proactive maintenance of InnoDB tables becomes vital. Implement regular optimization workflows to mitigate fragmentation, preserve sustained high throughput, and minimize long-term system overhead.

### Optimize Tables

Because InnoDB does not automatically reclaim disk space from deleted rows, optimize your storage footprint by using OPTIMIZE TABLE to rebuild tables and indexes, defragmenting your data files.

- **When to use:** After large bulk deletes, archival operations, or significant churn.
- **How:** Use the `mysql_optimize_table` tool.
- **Note:** `OPTIMIZE TABLE` locks the table. It remains I/O-intensive. Schedule this during low-traffic windows.

### Analyze Tables

- **When to use:** After bulk loads that change data distribution significantly. Stale statistics cause the query optimizer to choose suboptimal indexes.
- **How:** Use the `mysql_analyze_table` tool.
- **Note:** For newer MySQL environments, consider using histogram statistics. Use `ANALYZE TABLE ... UPDATE HISTOGRAM ON ...`. Do this for columns with skewed distributions.

### Partition Tables

Consider range partitioning for large tables or time-series segments. Use the `mysql_add_partition` tool to manage them. Benefits:
- Partition pruning reduces scan scope for time-bounded queries.
- `ALTER TABLE ... DROP PARTITION` is instant. This is compared to `DELETE FROM ... WHERE date < X`.

## 4. 🚀 Maximize Buffer Pool Optimization

The InnoDB buffer pool is MySQL's primary memory cache. Its size directly impacts query performance and supports enterprise-scale AI data operations.

- **Monitoring:** Use `mysql_sys_host_summary` / `mysql_sys_memory_summary` or the `mysql_buffer_pool_stats` / `mysql_innodb_status` tools to query performance metrics. Inspect hit rates, dirty page ratios, and free buffers.
- **Sizing rule of thumb:** Set `innodb_buffer_pool_size` to 70–80% of available RAM on a dedicated MySQL server.
- **Hit rate target:** A hit rate below 99% indicates a pool too small for the working set. Use `mysql_sys_host_summary` / `mysql_sys_memory_summary` or the `mysql_buffer_pool_stats` / `mysql_innodb_status` tools to review this metric.

> [!NOTE]
> Administrators should use the pre-configured Grafana, Datadog, or OpenTelemetry dashboards to aid ongoing capacity planning and visualize buffer pool stats, reducing constant manual polling.

## 5. 🪙 Control Cost & Token Usage

- **Cost Optimization:** Transmitting raw query results to LLMs incurs scaling limits and cost bottlenecks. Code Mode addresses this by aggregating data server-side to reduce context size and token consumption. For Code Mode rate limiting, consider Redis memory usage and scaling requirements.
- **Granular limits:** Granular tool-level arguments efficiently enforce row limits on read queries, delivering precise control over context windows without relying on restrictive global server defaults. Code Mode strictly enforces a global payload boundary (`CODEMODE_MAX_RESULT_SIZE` default 102400 bytes).
- **Cursor pagination:** Leverage keyset-based cursor pagination for scanning large tables instead of traditional OFFSET, which inefficiently forces MySQL to scan and discard rows. Cursor pagination executes in optimal O(1) time on indexed columns, ensuring consistent performance regardless of table size.
- **Token-saving flags:** Many tools support `compact`, `summary`, and `limit` flags to significantly reduce token overhead. Truncating tools return `limited` and `totalAvailable` flags to inform agents about capped results.

---

*See also: [Performance-Tuning](Performance-Tuning) · [Configuration](Configuration) · [Tool Filtering](Tool-Filtering)*
