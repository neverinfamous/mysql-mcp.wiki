# Test Ecosystem Setup Guide

> **Value Proposition**
> **Orchestrate enterprise-grade validation with a pristine, isolated test ecosystem. Safely benchmark AI agents and accurately mirror complex production topologies—including Group Replication and ProxySQL—to rigorously verify execution boundaries and ensure absolute operational confidence before live deployment.** [Read the full value proposition](Home).

**Deploy and orchestrate an enterprise-grade test ecosystem featuring InnoDB Cluster, MySQL Router, and ProxySQL. Securely validate AI agents in a pristine, isolated sandbox prior to production deployment, guaranteeing high availability and absolute operational confidence for MySQL deployments. The stack is configured with Enterprise-grade Observability via Datadog integrations, running alongside Prometheus and Grafana, to provide metrics observability and APM. See [Observability](Observability) for more details. Proper container healthchecks and Unified Service Tagging (`tags.datadoghq.com/env`, `tags.datadoghq.com/service`, `tags.datadoghq.com/version`) are explicitly required for all node deployments.**

> [!TIP]
> **Looking for end-user templates?** This page documents the heavy internal E2E testing infrastructure. To deploy an optimized, end-user Docker template for isolated projects, utilize the [`examples/`](https://github.com/neverinfamous/mysql-mcp/tree/main/examples) directory in the main repository.
>
> **Benchmarks:** This test ecosystem includes comprehensive VM sandbox lifecycle benchmarks to validate sandbox pool performance, security validation, and context creation overhead.

---

## 1. 🚀 Quick Start: E2E Validation via Idempotent Deployments

Accelerate your validation pipeline with fully automated, idempotent deployments. Our automation scripts bootstrap Group Replication, reliably simulating production environments to orchestrate complex AI workflows.

```bash
cd test-server/infrastructure
node scripts/recreate-ecosystem.mjs
```

This master script will:
- Tear down existing containers (`docker compose down --remove-orphans`, intentionally omitting `-v` so persistent `dozzle-data:/data` survives) and purge transient MySQL (`*-data-v4`) and `prometheus_data` volumes.
- Start the fresh test containers (`docker compose up -d`).
- Automatically poll the nodes until they are healthy.
- Initialize the primary node as the cluster creator.
- Join secondary nodes and configure the async read replica (`mysql-async-replica` on `:3310`).
- Seed `testdb` and output the final cluster topology.

---

## 2. 🏛️ Production-Grade Realistic Topologies

This test ecosystem includes the core database architecture alongside a comprehensive observability stack to validate the `mysql-mcp` server:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│               Docker Network: unified-database-ecosystem-net                │
│                                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                       │
│  │ mysql-node1  │  │ mysql-node2  │  │ mysql-node3  │                       │
│  │   PRIMARY    │  │  SECONDARY   │  │  SECONDARY   │                       │
│  │  Cls: 3307   │  │  Cls: 3308   │  │  Cls: 3309   │                       │
│  │  X: 33061    │  │  X: 33062    │  │  X: 33063    │                       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                       │
│         │                 │                 │                                │
│         ├────────────┬────┴─────────────────┘                                │
│         ▼            ▼                                                       │
│ ┌───────────────────┐ [ 🔧 cluster-healer service (Auto-recovery) ]          │
│ │mysql-async-replica│             ▼                                          │
│ │     Cls: 3310     │┌─────────────────────────┐    ┌──────────────┐  ┌──────────────┐ │
│ │     X: 33064      ││       MySQL Router      │    │   ProxySQL   │  │ redis-server │ │
│ └───────────────────┘│ RW:6446    RO:6447/6448 │    │ Admin: 6032  │  │  Port: 6379  │ │
│                      │     REST API: 8443      │    │ Data:  6033  │  │              │ │
│                      └─────────────────────────┴────┴──────────────┘  └──────────────┘ │
│                                                                              │
│            ┌──────────────────┐           ┌──────────────┐  ┌──────────────┐ │
│            │    Prometheus    │           │   Grafana    │  │   Adminer    │ │
│            │   Port: 9090     │           │  Port: 3001  │  │  Port: 8081  │ │
│            └──────────────────┘           └──────────────┘  └──────────────┘ │
│                                                                              │
│            ┌──────────────────┐           ┌──────────────┐                   │
│            │       Loki       │           │  Grafana     │                   │
│            │   Port: 3100     │           │  Alloy       │                   │
│            └──────────────────┘           │ Port: 12345  │                   │
│                                           └──────────────┘                   │
│            ┌──────────────────┐           ┌──────────────┐                   │
│            │      Dozzle      │           │   Datadog    │                   │
│            │    Port: 8080    │           │ Ports: 8125/ │                   │
│            └──────────────────┘           │  udp, 4318   │                   │
│                                           │              │                   │
│                                           └──────────────┘                   │
│            ┌──────────────────┐           ┌────────────────────────┐         │
│            │mysql-mcp-exporter│           │ mysql-router-telemetry │         │
│            │    Port: 3000    │           │                        │         │
│            └──────────────────┘           └────────────────────────┘         │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 🚑 Disaster Recovery Operations

### 🔄 Reset Data (Re-seed E2E Test DB)
Rapidly restore a pristine state. You may need to re-seed the testdb for E2E validation. This avoids the overhead of tearing down the entire cluster:
```bash
cd test-server/infrastructure
node scripts/reset-database.mjs
```

### 🛠️ Automated Cluster Recovery
If containers are restarted and the cluster fails to auto-recover via `SET PERSIST`, you do not need to run manual scripts. The `cluster-healer` Docker sidecar constantly monitors the cluster topology. 
If it detects a complete outage, it automatically executes `dba.rebootClusterFromCompleteOutage('mcpCluster')` and `STOP/START GROUP_REPLICATION` via `mysqlsh`. To monitor recovery events:
```bash
docker logs -f cluster-healer
```

### 🛡️ Host Restart Resilience
All containers in the ecosystem are configured with `restart: unless-stopped` to gracefully survive host laptop reboots and Docker daemon restarts without manual intervention.

---

## 4. 🔌 Network Configurations

### 🐬 MySQL (via InnoDB Cluster)
> [!NOTE]
> The local test cluster uses non-standard ports (3307-3310). This differs from the default `3306` shown in standard configuration examples. This avoids conflicts with local installations.

| Property | Value |
|---|---|
| Primary (R/W) | `tcp://localhost:3307` (Classic), `tcp://localhost:33061` (X-Protocol) |
| Read Replicas (R/O) | `tcp://localhost:3308`, `tcp://localhost:3309` (Classic), `tcp://localhost:33062`, `tcp://localhost:33063` (X-Protocol) |
| Async Replica (R/O) | `tcp://localhost:3310` (Classic), `tcp://localhost:33064` (X-Protocol) |
| User | `root` |
| Password | `root` |

### 🚦 MySQL Router
| Property | Value |
|---|---|
| REST API URL | `https://localhost:8443` |
| REST API User | `rest_api` |
| REST API Password | `router_api` |
| RW Routing Port | `6446` (Classic) (→ PRIMARY) |
| RO Routing Port | `6447` (Classic), `6448` (X-Protocol) (→ SECONDARY) |

### 📊 Observability & Tools
| Property | URL |
|---|---|
| Datadog & OpenTelemetry | `gcr.io/datadoghq/agent:7.86.0` — Ports: 8125/udp (StatsD), 4318 (OTLP HTTP).<br><ul><li>**JSON Dashboards:** Use your Datadog provisioning tool (e.g., `pup`, Terraform, or API) to sync AI Efficiency, Tool Performance, Infrastructure, Logs, MySQL Cluster Telemetry, Redis Telemetry, and Agent Execution Telemetry.</li><li>**Semantic Conventions:** Adhere to `gen_ai.*` semantic conventions and ensure `traceparent` propagation.</li><li>**OTLP Receiver:** Configure OTLP exporters with batch processors.</li><li>**OpenMetrics Scraping:** Ensure Prometheus OpenMetrics v2 scraping targets `http://mysql-mcp-exporter:3000/metrics` with `timeout: 10` (integer) and `max_returned_metrics: 10000`.</li><li>**WSL2 Resource Limits:** Set `mem_limit: 1536m` for Datadog, `mem_limit: 512m` for Grafana, and `mem_limit: 512m` + `GOMEMLIMIT=400MiB` for Loki.</li><li>**MySQL Node Limits:** Ensure `mysql-router` and `proxysql` utilize `stop_grace_period: 30s` to prevent abrupt terminations during Datadog agent shutdowns.</li><li>**Datadog Configs:** Ensure `DD_EXTRA_PERFORMANCE_METRICS: false`, `pid: host`, `cgroup: host` (not `cgroupns_mode: host`), anchored `DD_CONTAINER_EXCLUDE` if satellite agents exist, and `DD_HOSTNAME` (e.g., `mysql-mcp-wsl2` on WSL2) are configured correctly.</li><li>**WSL2 `9p` Log Tailing:** Configure log tailing targeting the physical file path (`/var/log/mysql-mcp/mcp-audit.jsonl`, never `AUDIT_LOG_PATH` on sidecars); in Alloy set `sync_period = "10s"`, `tail_from_end = true`, and `file_watch` (`1s`–`5s`).</li><li>**Avoid Duplicate Integrations:** Prevent duplicate Docker autodiscovery (`conf.d/*.yaml` vs `com.datadoghq.ad.*` labels).</li></ul> |
| Prometheus | `http://localhost:9090` (`prom/prometheus:v3.16.0`) |
| mysql-mcp-exporter | `http://localhost:3000` (`mysql-mcp-exporter:1.0.0` standalone metrics server; sets `ALLOWED_HOSTS=mysql-mcp-exporter,localhost,127.0.0.1` and `AUDIT_LOG_PATH=/var/log/mysql-mcp/mcp-audit.jsonl`. Healthcheck: `wget --spider -q http://127.0.0.1:3000/metrics`) |
| mysql-router-telemetry | `oven/bun:1.4.5-alpine` (Background OTLP metrics scraper for MySQL Router REST `:8443` -> `:4318`) |
| Loki | `http://localhost:3100` (`grafana/loki:3.7.10`, `mem_limit: 512m`, `GOMEMLIMIT=400MiB`) |
| Grafana Alloy | `http://localhost:12345` (`grafana/alloy:v1.22.0` internal HTTP status; routes `mcp-audit.jsonl` strictly to Loki with `tail_from_end = true` + `file_watch`) |
| Grafana | `http://localhost:3001` (`grafana/grafana:13.3.1`, `mem_limit: 512m`, login: `admin` / `admin`) |
| Dozzle (Logs) | `http://localhost:8080` (`amir20/dozzle:v11.5.0`, persistent `dozzle-data:/data` volume) |
| Adminer (DB UI) | `http://localhost:8081` (`adminer:5.5.1` — Server: `mysql-node1`, User: `root`, Pass: `root`) |
| ProxySQL Admin | `tcp://127.0.0.1:6032` (`proxysql/proxysql:3.0.12`) |
| ProxySQL Data | `tcp://127.0.0.1:6033` (`proxysql/proxysql:3.0.12`) |
| Redis | `tcp://localhost:6379` (`redis:8.12.0`) |
| Datadog AI Efficiency | `https://app.datadoghq.com/dashboard/q48-mq9-3i7` (AI token usage, cost, cache efficiency) |
| Datadog Tool Performance | `https://app.datadoghq.com/dashboard/qwe-2un-us8` (Tool calls, errors, latency P50/P95/P99, connection pool) |
| Datadog Infrastructure | `https://app.datadoghq.com/dashboard/hb6-7ex-vq7` (Router, ProxySQL, Node.js runtime, cluster health) |
| Datadog Logs | `https://app.datadoghq.com/dashboard/h3a-dp2-4re` (Includes the **MySQL-MCP Audit Log** & **Error Logs**) |
| Datadog MySQL Custom | `https://app.datadoghq.com/dashboard/4w2-tdx-wf7` (InnoDB Cluster, Group Replication queue lag, host memory treemap) |
| Datadog Redis | `https://app.datadoghq.com/dashboard/khx-zry-d49` (Redis cache hit rate, keyspace hits/misses, latency, memory) |
| Datadog ProxySQL | `https://app.datadoghq.com/dashboard/xij-4r3-br8` (ProxySQL hostgroup/backend health checks, connection pools) |
| Datadog Agent Exec | `https://app.datadoghq.com/dashboard/zi7-trq-jia` (Host command execution and interceptor telemetry) |
| Datadog MySQL Overview | `https://app.datadoghq.com/dash/integration/12/mysql---overview` |

---

## 5. ⚠️ Windows Development: WSL2 Guidance

While this ecosystem can be deployed on any standard Docker host, Windows users running **native `docker-ce` inside WSL2 Ubuntu** (without Docker Desktop) may encounter a known WSL2 idle timeout behavior. The distro may terminate without active Windows-side client sessions, stopping all containers.

<details>
<summary>Windows-Specific Workarounds</summary>

### 🛡️ Maintain the Keepalive Mechanism
A Windows Scheduled Task (`WSL-KeepAlive`) runs at user logon. It is automatically registered by `recreate-ecosystem.mjs`. It launches `wsl.exe -d <Distro-Name> --exec sleep infinity` with a hidden window. This holds the distro alive indefinitely.

### 📡 UDP Telemetry Bridging
When running Datadog Agent or other UDP-based telemetry in a Windows-WSL environment, UDP packets must be explicitly routed across the Windows-WSL boundary. You can achieve this packet bridging using `wsl bash -c "nc -u"`.
In WSL2 environments, you must also enforce strict container resource limits for the Datadog Agent (`mem_limit: 1536m`).

### 🩺 Diagnose Crashes
If containers are cycling (green → red → green repeatedly):

1. **Check if WSL is rebooting:** `wsl bash -c "journalctl --list-boots"`. Multiple short-lived boots indicates a WSL termination issue.
2. **Identify the root cause:** Run `wsl bash -c "dmesg | grep InitTerminateInstanceInternal"`. This message means WSL sent `systemctl poweroff` to the distro.
3. **Check the keepalive task:** `Get-ScheduledTask -TaskName 'WSL-KeepAlive' | Select State` — must be `Running`.
4. **Check Docker daemon:** `wsl bash -c "systemctl status docker"` — must be `active (running)`.
5. **Check iptables backend:** Certain host kernel environments require `iptables-nft`. If Docker fails to start, check `/etc/docker/daemon.json` and `update-alternatives --display iptables`.

### 📄 Review Key Config Files
| File | Purpose |
|---|---|
| `%USERPROFILE%\.wslconfig` | WSL2 VM config: memory, swap, `vmIdleTimeout=-1` |
| `/etc/docker/daemon.json` | Docker storage driver, log rotation |
| `/etc/systemd/system/wsl-keepalive.service` | Backup in-distro keepalive (defense-in-depth) |

</details>

---

## Explore Related Topics

- [MySQL Router](MySQL-Router) - Connect and query through MySQL Router
- [ProxySQL](ProxySQL) - ProxySQL integration
- [MySQL Shell](MySQL-Shell) - Run MySQL Shell scripts
- [Redis Integration](Redis-Integration) - Redis rate limiting and test isolation
- [Observability](Observability) - Telemetry and monitoring setup
