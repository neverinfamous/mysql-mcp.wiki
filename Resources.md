# Database Resources and Telemetry

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Provide AI agents with secure, real-time access to database telemetry. Exposing structured resource endpoints enables autonomous diagnostics, allowing agents to quickly evaluate performance metrics and respond to structural changes without breaking context.** [Read the full value proposition](Home).

## Empower Agents with Timely Diagnostics

**Transform your workflow with seamless IDE integration! Within powerful environments like Claude Desktop or Cursor, MCP clients securely access critical database resources in real time. Agents effortlessly reference live telemetry without ever breaking context—instantly unlocking actionable insights and driving unparalleled productivity:**

```
Show me the database health status
→ Uses mysql://health resource

What tables exist in this database?
→ Uses mysql://tables resource

Check the replication lag
→ Uses mysql://replication resource

Show me any locking issues
→ Uses mysql://locks resource
```

---

## React via Event-Driven Subscriptions

The server integrates natively with the core MCP `resources/subscribe` protocol. Agents receive timely push notifications. These cover critical schema mutations and state changes.

**Prominent Subscribable URIs:**
- `mysql://schema`: Awareness of any DDL change across the database.
- `mysql://health`: Periodic, high-fidelity health status updates.

> [!TIP]
> The MCP server automatically and deterministically synchronizes state changes triggered by local tool executions. External architectural modifications may experience minor notification delays. These delays are bounded by the configured polling cycle.

---

## Active Diagnostics

- **Passive Telemetry:** System-level observability infrastructure aggregates large datasets in the background continuously (e.g., Prometheus, Grafana, Datadog). See [Observability & Telemetry](Observability).
- **Active Root Cause Analysis:** Empowers AI agents to autonomously query specialized MCP Resources, dynamically surfacing actionable insights to resolve complex bottlenecks faster.


---

## Reference Enterprise Resource Metrics

The server securely exposes detailed telemetry through standard MCP resources. Query the native MCP protocol to discover all available resources.

**Prominent Categories:**
- **Database & Schema**: Overview of structures and tables (e.g., `mysql://schema`, `mysql://tables`).
- **Performance & Health**: Active diagnostics and query insights (e.g., `mysql://health`, `mysql://insights`, `mysql://sysschema`, `mysql://locks`).
- **Replication & Topology**: Cluster and replica telemetry (e.g., `mysql://replication`, `mysql://cluster`).

---

## Explore Related Topics

- [Tools](Tools) - Complete tool list
- [Tool Filtering](Tool-Filtering) - Custom tool filtering
- [Configuration](Configuration) - General configuration
