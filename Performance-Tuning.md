# Performance Tuning

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)

> **Value Proposition**
> **Maximize throughput and minimize latency across database interactions. Equip your agents with advanced connection pooling, V8-isolated Code Mode, and deep query diagnostics to effortlessly scale and support demanding multi-agent ecosystems.** [Read the full value proposition](Home).

---

## Optimizing Connection Pooling

Fine-tune the underlying `mysql2` connection pool configuration. This is a critical lever. It directly dictates the ceiling of concurrent tool execution. It impacts overall agent responsiveness.

### Key Parameters

| Configuration | CLI Flag | Environment Variable | Default | Description |
| --- | --- | --- | --- | --- |
| `connectionLimit` | `--pool-size` | `MYSQL_POOL_SIZE` | 10 | Max simultaneous connections |
| `acquireTimeout` | `--pool-timeout` | `MYSQL_POOL_TIMEOUT` | 10000 | How long to wait for a free connection |
| `queueLimit` | `--pool-queue-limit` | `MYSQL_POOL_QUEUE_LIMIT` | 0 (∞) | Max requests waiting in queue |

### Guidance

- **stdio (single agent):** Default 10 works well. AI agents usually issue queries sequentially.
- **HTTP Transport (--transport http) (multiple agents):** Increase to 20–50. Each tool call needs a connection. Monitor for `acquireTimeout` errors.
- **Short-lived queries:** If your workload is mostly reads, a pool of 10–15 handles high throughput because connections are returned quickly.
- **Long-running analytics:** Increase the pool for complex aggregations holding connections. Consider using Code Mode. It batches work into a single connection.

## Enforce Distributed Rate Limiting

Configuring `REDIS_URL` synchronizes rate limits across the HTTP Transport layer and Code Mode sandboxes, governed by `MCP_RATE_LIMIT_MAX` and `CODEMODE_RATE_LIMIT_MAX`. Note that the standard `stdio` transport is local and NOT subject to HTTP rate limits, but Code Mode within `stdio` still enforces rate limits locally. The architecture includes a graceful fallback to in-memory rate limiting if the Redis instance becomes unavailable.

This distributed rate limiting strategy acts as an essential safeguard for critical database resources, ensuring balanced compute access and ensuring platform stability in multi-agent environments.

> [!TIP]
> **Monitor Redis Performance:** To visualize cache hit rates, query latencies, and blocked clients for the rate-limiting subsystem, see the **Redis Telemetry** Datadog dashboard documented in [Observability](Observability#enable-datadog-telemetry).

## Contextual Tool Filtering

Exposing the full tool library simultaneously can unnecessarily increase token overhead.

### Understand the Impact of Filters

The `--tool-filter` CLI flag allows you to selectively mount tools, so you only expose what your specific workload demands.

Avoid mounting the entire toolset simultaneously to prevent performance penalties. Leverage specialized presets like `starter` or `dba-monitor` to streamline your agent's context and improve token efficiency.

```bash
# Mount only the tools your agent needs
npx -y @neverinfamous/mysql-mcp --tool-filter "starter"
```

*See [Tool Filtering](Tool-Filtering) for the complete list of groups and shortcuts.*

## Drive Token and Execution Efficiency

Code Mode (`mysql_execute_code`) optimizes agent operations, reducing token overhead by batching complex data pipelines.

### Decide When to Use Individual Tools

- **Single-step retrieval:** "Get the schema for the `users` table."
- **Simple lookups:** "Search for 'payment failed' in the logs."
- **Low latency per step:** Tool calls are fast. Multi-step reasoning requires multiple LLM roundtrips.

### Decide When to Use Code Mode

- **Multi-step data pipelines:** Query tables and process results in JavaScript.
- **Maximize Token and Execution Efficiency:** Batching complex data pipelines reduces token usage, eliminates network latency of multi-step reasoning loops, and returns only the final answer from a V8 isolate.

> *Rule of Thumb: Use Code Mode if a question requires more than two sequential queries.*

## Diagnosing Performance Bottlenecks

Diagnose slow queries and optimize execution plans using standard queries (e.g., `mysql_read_query`) or standalone tools. These diagnostic operations are exposed as dedicated tools.

| Tool | Purpose |
| --- | --- |
| `mysql_explain` | Analyze query execution plans (EXPLAIN) |
| `mysql_explain_analyze` | Analyze query execution plans (EXPLAIN ANALYZE) |
| `mysql_slow_queries` | Identify and analyze slow queries from the performance schema |
| `mysql_index_usage` | Analyze index usage statistics to find unused or inefficient indexes |
| `mysql_table_stats` | Retrieve detailed table statistics and access patterns |
| `mysql_buffer_pool_stats` | Monitor InnoDB buffer pool hit rates and memory usage |

### Follow the Workflow

1. **Identify slow queries** via the `mysql_slow_queries` tool.
2. **Analyze the plan** with the `mysql_explain_analyze` tool for actual execution metrics.
3. **Check for index usage** with `mysql_index_usage` and `mysql_table_stats`.
4. **Verify improvements** by re-running `mysql_explain` after adding indexes.

## InnoDB Tuning

| Setting | Recommendation | Prompt / Query to Monitor |
| --- | --- | --- |
| `innodb_buffer_pool_size` | 70–80% of available RAM on dedicated servers | `mysql_buffer_pool_stats` |
| `innodb_flush_log_at_trx_commit` | `1` for durability, `2` for throughput (risk: 1s data loss on crash) | `mysql_show_variables` |
| `innodb_log_file_size` | Large enough to hold 1–2 hours of writes | `mysql_show_variables` |
| Buffer pool hit rate | Target ≥99% | `mysql_buffer_pool_stats` |

> [!NOTE]
> Tune these server-level settings in your MySQL configuration file or via `SET GLOBAL`. Use the `mysql_show_variables` and `mysql_show_status` tools to query system variables and status.

## Monitor Telemetry Real-Time

Telemetry can be monitored in real-time via the Prometheus `/metrics` endpoint. Visualize them in the Grafana dashboard.
> [!IMPORTANT]
> The `/metrics` endpoint requires the HTTP transport (`--transport http`) and the metrics export flag (`--metrics-export prometheus`).

For full setup instructions, see [Observability & Telemetry](Observability).

## Verify Performance Characteristics

Our benchmarks confirm sub-millisecond overhead on critical paths:

| Area | Key Metric | Notes |
| --- | --- | --- |
| Tool dispatch | High-throughput O(1) hash resolution | O(1) hash-based tool resolution |
| Schema validation | Sub-millisecond validation | Depends on schema complexity |
| Token estimation | Sub-millisecond estimation | Content-type-aware |
| Code Mode sandbox init | Optimized cold start | isolated-vm cold start |
| Logger | High-throughput | Zero work when below `LOG_LEVEL` |

Clone the source repository and run `pnpm run bench` locally for full results on your hardware.

> [!NOTE]
> Standard Schemas are defined statically for near-instantaneous boot times.

---

## Explore Related Topics

- [Capacity Planning](Capacity-Planning) - System capacity and scaling
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - General configuration
