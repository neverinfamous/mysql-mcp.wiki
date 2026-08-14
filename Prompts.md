# Workflow Automation: Available Prompts

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-yellow?style=for-the-badge)

> **Value Proposition**
> **Streamline workflows with context-aware automation prompts. Minimize boilerplate, preserve token budgets, and enable your AI agents to orchestrate complex database operations.** [Read the full value proposition](Home).

---

## Automating Workflows

The server provides context-aware prompts designed for context window efficiency. These prompts initialize complex tasks and streamline autonomous workflows, minimizing boilerplate code and preserving token budgets. Query the server via the MCP protocol for the current list of prompts. Note that the `mysql_tool_index` prompt lists only available tools. It does not list resources or prompts.

### Explore Prominent Categories

- **Core Workflows**: Essential automation (e.g., `mysql_query_builder`, `mysql_schema_design`, `mysql_quick_query`, `mysql_quick_schema`, `mysql_mcp_heal`, `mysql_tool_index`).
- **Health & Ops**: Proactive diagnostics (e.g., `mysql_database_health_check`, `mysql_sys_schema_guide`, `mysql_performance_analysis`, `mysql_backup_strategy`, `mysql_index_tuning`).
- **Migrations**: Database migrations (e.g., `mysql_migration`).
- **Setup Guides**: Advanced configurations (e.g., `mysql_setup_replication`, `mysql_setup_proxysql`).

---

## Executing Prompt Workflows

In Claude Desktop or Cursor, you can invoke prompts directly:

```
Use the mysql_schema_design prompt to design a users table
→ Invokes schema design workflow

Run the mysql_database_health_check prompt
→ Starts comprehensive health assessment

Help me setup replication
→ Uses mysql_setup_replication prompt
```

---

## Review Prompt Features

### `mysql_database_health_check`

Comprehensive health assessment workflow:
1. Check connection health
2. Assess performance metrics
3. Review storage and table health
4. Check replication status
5. Generate recommendations

### `mysql_backup_strategy`

Backup planning:
- RPO/RTO requirements analysis
- Choosing backup method (mysqldump, MySQL Shell, XtraBackup)
- Point-in-time recovery setup
- Testing procedures

### `mysql_index_tuning`

Index optimization workflow:
- Identify unused indexes
- Find missing indexes for slow queries
- Detect duplicate indexes
- EXPLAIN analysis for optimization

### `mysql_sys_schema_guide`

Diagnostics using the MySQL sys schema:
- Analyze I/O usage
- Find most expensive statements
- Check for full table scans
- Investigate excessive locking

### mysql_tool_index

Dynamic discoverability prompt that searches for specific tools and enables quick index-based tool selection.

### Configure Setup Prompts

The setup prompts provide step-by-step guides for advanced MySQL features. Examples include, but are not limited to:
- **Router (`mysql_setup_router`)**: Configure MySQL Router REST API endpoints and integrate with InnoDB Cluster.
- **ProxySQL (`mysql_setup_proxysql`)**: Deploy query routing rules, digest stats, and connection pooling.
- **Replication (`mysql_setup_replication`)**: Initialize source/replica architectures, measure lag, and handle failover.
- **Shell (`mysql_setup_shell`)**: Leverage MySQL Shell utilities for reliable schema dumps and parallel imports.
- **Cluster (`mysql_setup_cluster`)**: InnoDB Cluster and Group Replication setup
- **Spatial (`mysql_setup_spatial`)**: Enabling GIS features and creating spatial indexes
- **DocStore (`mysql_setup_docstore`)**: Using MySQL as a NoSQL document store
- **Events (`mysql_setup_events`)**: Configuring the Event Scheduler

Each guide includes prerequisites, installation steps, configuration commands, and verification tools.

---

## Explore Related Topics

- [Tools](Tools) - Complete list of all tools
- [Resources](Resources) - Database telemetry resources (MCP)
- [Observability & Telemetry](Observability) - System telemetry (Prometheus, Grafana, Datadog)
