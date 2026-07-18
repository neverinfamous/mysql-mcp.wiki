# 📊 Enterprise Database Telemetry: Autonomous Resources

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> **Elevate passive observability into active, autonomous intelligence. By equipping AI agents with direct, real-time access to database telemetry, you unlock frictionless, enterprise-grade autonomy—empowering your agents to instantly diagnose performance bottlenecks and proactively orchestrate responses to structural changes.** [Read the full value proposition](Home).

## ⚡ Orchestrate Real-Time Autonomous Telemetry

**MCP clients instantly and securely access critical database resources. Within enterprise IDE environments like Claude Desktop or Cursor, agents can seamlessly reference live telemetry without breaking workflow context, unlocking immediate and actionable insights:**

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

## 🔔 Proactively Subscribe to Event-Driven Architecture

The server integrates natively with the core MCP `resources/subscribe` protocol. Agents receive highly reliable, timely push notifications. These cover critical schema mutations and state changes.

**Prominent Subscribable URIs:**
- `mysql://schema`: Real-time awareness of any DDL change across the database.
- `mysql://health`: Periodic, high-fidelity health status updates.

> [!TIP]
> The MCP server automatically and deterministically synchronizes state changes triggered by local tool executions. External architectural modifications may experience minor notification delays. These delays are bounded by the configured polling cycle.

---

## ⚖️ Contrast Active Intelligence with Passive Telemetry

- **Passive Telemetry:** System-level observability infrastructure aggregates large datasets in the background silently and continuously (e.g., Prometheus, Grafana, Datadog). See [Observability & Telemetry](Observability).
- **Active Root Cause Analysis:** Empowers AI agents to autonomously query specialized MCP Resources, dynamically surfacing actionable insights to resolve complex bottlenecks faster.


---

## 📚 Reference Enterprise Resource Metrics

The server securely exposes detailed telemetry through standard MCP resources. Query the native MCP protocol to instantly discover all available resources.

**Prominent Categories:**
- **Database & Schema**: Overview of structures and tables (e.g., `mysql://schema`, `mysql://tables`).
- **Performance & Health**: Active diagnostics and query insights (e.g., `mysql://health`, `mysql://insights`, `mysql://sysschema`, `mysql://locks`).
- **Replication & Topology**: Cluster and slave telemetry (e.g., `mysql://replication`, `mysql://cluster`).

---

## 🌐 Explore Related Topics

- [Tools](Tools) - Complete list of all tools
- [Tool Filtering](Tool-Filtering) - Optimize toolsets to accommodate IDE context limits
