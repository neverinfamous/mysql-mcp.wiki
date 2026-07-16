# 📡 Database Telemetry: Autonomous Resources

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> Empower your AI agents with real-time database telemetry. Proactively detect performance bottlenecks, rapidly respond to schema changes, and enable autonomous monitoring for a more resilient, self-healing infrastructure. [Read the full value proposition](Home).

## ⏱️ Real-Time Autonomous Telemetry

MCP clients access resources automatically. In Claude Desktop or Cursor, reference them directly:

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

## 🔔 Event-Driven Subscriptions

The server seamlessly integrates with the MCP `resources/subscribe` feature, ensuring your agents receive immediate, real-time notifications when critical data or schema changes occur.

**Prominent Subscribable URIs:**
- `mysql://schema`: Any DDL change across the database.
- `mysql://health`: Periodic health status updates.
- `mysql://insights`: Analyzes the database and surfaces potential performance bottlenecks or configuration issues.

> [!NOTE]
> Tool executions detect changes. External changes bypassing the MCP server delay notifications.

---

## 🔍 Active vs. Passive Telemetry

- **Passive Telemetry:** System-level telemetry (Prometheus, Grafana, Datadog) silently collects data in the background. See [Observability & Telemetry](Observability).
- **Active Troubleshooting:** MCP Resources (like `mysql://insights`) and Tools are actively invoked by the AI agent to drill down into specific database issues identified by the passive telemetry.
> [!NOTE]
> Run the `mysql_tool_index` prompt (which indexes both tools and resources) or the CLI `--help` command for the full list of supported resources.

---

## 📊 Resource Metrics Reference

The server exposes detailed telemetry through standard MCP resources. Use the `mysql_tool_index` prompt (which indexes both tools and resources) or check `--help` for the full, current list.

**Prominent Categories:**
- **Database & Schema**: Overview of structures and tables (e.g., `mysql://schema`, `mysql://tables`).
- **Performance & Health**: Active diagnostics and query insights (e.g., `mysql://health`, `mysql://performance`, `mysql://sysschema`, `mysql://locks`).
- **Replication & Topology**: Cluster and slave telemetry (e.g., `mysql://replication`, `mysql://cluster`).

---

## 🌐 Explore Related Topics

- [Tools](Tools) - Complete list of all tools
- [Tool Filtering](Tool-Filtering) - Reduce tool count for IDE limits
