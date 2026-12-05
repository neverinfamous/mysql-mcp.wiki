# Redis Integration


> **Value Proposition**
> **Empower massive multi-agent scaling with robust, distributed rate limiting. By integrating Redis, you establish a resilient, highly available operational boundary that guarantees consistent and predictable performance for your AI workflows, fortified by real-time observability.** [Read the full value proposition](Home).

---

## Architectural Overview

Master the Redis architecture to guarantee a resilient, enterprise-grade system design. Redis serves a highly focused, critical purpose within the `mysql-mcp` architecture: powering robust **distributed fixed-window rate limiting for [Code Mode](Code-Mode)** (`mysql_execute_code`) and the **SSE (Server-Sent Events) Transport Layer**. This establishes a highly available operational boundary that ensures consistent, predictable performance across massive multi-agent workloads. It is an entirely optional dependency — the server operates identically without it, falling back to a local in-memory rate limiter.

| Aspect | Detail |
|---|---|
| **Client library** | node-redis client |
| **Connection model** | Single client, `disableOfflineQueue: true` |
| **Key pattern** | `codemode:rl:${clientId}` |
| **Data structures** | Simple strings holding integer counters |
| **Pub/Sub / Streams** | Not used |

> [!NOTE]
> Redis is **not** used for schema caching. The schema metadata cache (`SchemaManager`) is implemented as an in-memory `Map` within each server process.

---

## Redis Architecture

### Connection Lifecycle

The `CodeModeSecurityManager` establishes a single Redis connection on startup if `REDIS_URL` is provided. The connection is configured with `disableOfflineQueue: true`, which means commands issued while disconnected are immediately rejected rather than buffered — this is critical for the fallback mechanism to engage instantly.

```
┌──────────────────────────────────────────────────────┐
│                  mysql-mcp Server                     │
│                                                       │
│   ┌─────────────────────┐    ┌─────────────────────┐ │
│   │ CodeModeSecurityMgr │───▶│   Redis (optional)  │ │
│   │                     │    │   Port: 6379        │ │
│   │  REDIS_URL set?     │    └─────────────────────┘ │
│   │  ├─ Yes: Redis RL   │                            │
│   │  └─ No: Memory RL   │                            │
│   └─────────────────────┘                            │
│            │                                          │
│            ▼                                          │
│   ┌─────────────────────┐                            │
│   │   In-Memory Map     │ ◀── Fallback (always       │
│   │   (rate limiter)    │     available)              │
│   └─────────────────────┘                            │
└──────────────────────────────────────────────────────┘
```

### Graceful Fallback

If the Redis client throws an error during a rate limit check (network timeout, connection refused, etc.), the system:

1. **Logs the failure** as a structured warning
2. **Falls through** to the in-memory `Map`-based rate limiter
3. **Continues enforcing limits** locally without interruption
4. **Emits a `mysql_mcp_redis_fallback_to_memory_total` metric** for monitoring

Recovery is automatic — subsequent calls will attempt Redis again if the client reconnects.

---

## Rate Limiting Mechanisms

### Fixed Window Algorithm

The rate limiter uses a **fixed window** algorithm implemented as an atomic Lua script executed via `EVAL`:

```lua
local current = redis.call('INCR', KEYS[1])
if current == 1 then
  redis.call('PEXPIRE', KEYS[1], ARGV[1])
end
return current
```

**How it works:**
1. `INCR` atomically increments the counter for the client's key
2. On the **first increment** (counter == 1), a TTL is set via `PEXPIRE` (millisecond precision)
3. The returned count is compared against configurable limits (e.g., 60 executions per minute)
4. When the TTL expires, Redis automatically evicts the key, resetting the window

This approach is race-condition-free because the entire script executes atomically within Redis.

### Key Patterns

**Code Mode Rate Limiting:**
```
codemode:rl:${clientId}
```
- **Prefix**: `codemode:rl:` — identifies this as a Code Mode rate limit key
- **Suffix**: `${clientId}` — unique per IP address or user
- **TTL**: Driven by a configurable time window (`windowMs`)

**HTTP Transport Rate Limiting:**
```
http:rl:${ipAddress}
```
- **Prefix**: `http:rl:` — identifies this as an HTTP transport rate limit key
- **Suffix**: `${ipAddress}` — client IP address
- **TTL**: Driven by a configurable time window (`windowMs`)

### Multi-Client Behavior

Each client gets an independent counter. Under the MCP SSE (Server-Sent Events) Transport Layer with multiple agents, Code Mode execution limits (`CODEMODE_RATE_LIMIT_MAX`) are enforced globally per user/IP address via atomic Redis Lua scripts. In contrast, SSE (Server-Sent Events) Transport Layer rate limits (`MCP_RATE_LIMIT_MAX`) are strictly enforced globally per IP address. An agent cannot circumvent limits by reconnecting.

---

## Enforce Redis Configuration

| Variable | Default | Description |
|---|---|---|
| `REDIS_URL` | *(none)* | Redis connection URL (e.g., `redis://localhost:6379`). If unset, rate limiting uses in-memory only. |
| `CODEMODE_RATE_LIMIT_MAX` | `60` | Maximum Code Mode executions per client per window |
| `MCP_RATE_LIMIT_MAX` | `100` | Maximum HTTP requests per IP address per window (SSE (Server-Sent Events) Transport Layer only) |
| `ALLOWED_IO_ROOTS` | *(none)* | Explicitly authorize filesystem boundaries |
| `AUDIT_LOG_PATH` | *(none)* | Read-only path to the audit JSONL file tailed by `mysql-mcp-exporter` for Prometheus fallback metrics (not used for log writing or Datadog/Loki ingestion; configure writing via `--audit-log`) |

> [!IMPORTANT]
> The `stdio` transport is **not** subject to SSE (Server-Sent Events) Transport Layer rate limits (`MCP_RATE_LIMIT_MAX`). However, Code Mode execution (`mysql_execute_code`) is always subject to `CODEMODE_RATE_LIMIT_MAX` regardless of transport — enforced globally via Redis or locally in-memory.

---

## Timeout & Fallback Behavior

### How Timeout is Detected

The Redis client is configured with `disableOfflineQueue: true`. This means:
- If the connection drops, commands are **not queued** — they throw immediately
- The catch block in `checkRateLimit()` traps the error and falls through to the in-memory path

### Latency Characteristics

| Scenario | Latency | Notes |
|---|---|---|
| Redis healthy | Sub-millisecond | Local network Lua EVAL |
| Redis unreachable | ~0ms penalty | Immediate throw due to `disableOfflineQueue` |
| In-memory fallback | Sub-millisecond | Simple Map lookup |

### Recovery

The node-redis client includes automatic reconnection. When the connection is restored:
- The `ready` event fires
- Subsequent `checkRateLimit()` calls will use Redis again
- No manual intervention is required

---

## Enforce Test Isolation

Redis integration tests use a carefully designed isolation pattern to prevent cross-test contamination.

### UUID-Prefixed Key Namespaces

Each test generates a unique namespace:
```typescript
const prefix = getRedisTestPrefix(suiteName);
```

This ensures parallel test runs never interfere with each other.

### Safe Teardown (No FLUSHDB)

The test utilities explicitly **prohibit** `FLUSHDB` and `FLUSHALL` to prevent wiping real data. Instead, cleanup uses targeted key deletion:

```typescript
// Scan for keys matching the test prefix
const keys = await redis.keys(`${prefix}*`);
if (keys.length > 0) {
  const multi = redis.multi();
  for (const key of keys) {
    multi.del(key);
  }
  await multi.exec();
}
```

### TTL Assertion Utility

A `waitForKeyExpiry` polling utility validates the Lua script's timeout logic in integration tests by repeatedly checking `EXISTS` until the key expires.

> [!TIP]
> See `src/__tests__/helpers/redis-test-utils.ts` for the complete test harness implementation. The test ecosystem comprehensively benchmarks code mode VM sandbox performance against these rate limiting capabilities.

---

## Monitoring & Observability

### Prometheus Metrics

The following application-level Redis metrics are exported via the `/metrics` endpoint:

> [!NOTE]
> **Audit Trail:** Rate-limiting rejection events are also captured in the file-based audit trail configured via `--audit-log` for comprehensive security analysis.

| Metric | Type | Description |
|---|---|---|
| `mysql_mcp_redis_rate_limit_exceeded_total` | counter | Code Mode rate limit rejections |
| `mysql_mcp_redis_fallback_to_memory_total` | counter | Fallback events to in-memory rate limiter |
| `mysql_mcp_redis_connected` | gauge | Whether Redis is currently connected (0/1) |
| `mysql_mcp_redis_lua_eval_latency_p95_ms` | gauge | P95 latency of the rate limit Lua EVAL |

### Datadog & OpenTelemetry Dashboards

Sync the following JSON Dashboards via your Datadog provisioning tool (e.g., pup, Terraform, or API) to ensure complete visibility:
- AI Efficiency
- Token & Tool Metrics
- MySQL Cluster Telemetry
- Redis Telemetry
- Agent Execution Telemetry
- Infrastructure Telemetry
- Logs

The Redis Telemetry dashboard provides infrastructure-level monitoring including:
- Memory usage and fragmentation ratio
- Keyspace metrics (total keys, expires, evictions)
- Client connections (connected, blocked, rejected)
- Commands per second and slowlog
- Cache hit/miss rate
- Network I/O throughput
- Replication health

**OpenTelemetry Tracing Rules:**
To integrate successfully, ensure your OpenTelemetry configuration adheres to the following rules:
- Utilize `gen_ai.*` semantic telemetry conventions.
- Configure the OTLP exporter securely.
- Ensure standard `traceparent` and `tracestate` headers are propagated across all service boundaries.
- Utilize a batch span processor for optimal export performance.

See [Observability](Observability#enable-datadog-telemetry) for dashboard setup instructions.

### Key Metrics to Watch

| Metric | Why | Alert Threshold |
|---|---|---|
| `mysql_mcp_redis_fallback_to_memory_total` | Indicates Redis connectivity issues | Any increment |
| `redis.mem.fragmentation_ratio` | High fragmentation wastes memory | > 1.5 |
| `redis.keys.evicted` | Evictions mean memory pressure | Any non-zero |
| `redis.clients.blocked` | Blocked clients indicate contention | > 0 sustained |
| `redis.net.rejected` | Connection limit reached | Any non-zero |

---

## Resolve Troubleshooting Scenarios

### Redis Unreachable

**Symptom**: Warning logs: `Redis rate limit error, falling back to memory`

**Resolution**:
1. Verify Redis is running: `docker ps | grep redis`
2. Test connectivity: `redis-cli -h <host> -p 6379 ping`
3. Check `REDIS_URL` environment variable
4. The server continues to function via in-memory fallback — no action is strictly required

### High Eviction Rates

**Symptom**: `redis.keys.evicted` metric is non-zero

**Resolution**:
1. Check `maxmemory` configuration
2. Rate limit keys are tiny (integer counters) and short-lived — evictions should not occur under normal load
3. If evictions persist, another workload may be consuming Redis memory

### Rate Limits Not Synchronizing

**Symptom**: Different agents can exceed the global rate limit

**Resolution**:
1. Verify all server instances use the same `REDIS_URL`
2. Check that `CODEMODE_RATE_LIMIT_MAX` is consistent across instances
3. Confirm Redis is not in cluster mode (the Lua script requires all keys on one node)

---

## Explore Related Topics

- [Code Mode](Code-Mode) - Code Mode API documentation
- [Performance Tuning](Performance-Tuning) - Connection pooling and rate limiting guidance
- [Configuration](Configuration) - Environment variable reference
- [Observability](Observability) - Telemetry and monitoring setup
- [Test Ecosystem](Test-Ecosystem) - Infrastructure setup and testing
