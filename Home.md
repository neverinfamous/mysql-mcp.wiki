# MySQL MCP Server

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


_Enterprise-grade MySQL MCP Server with OAuth 2.1, 200+ Specialized Tools, and Code Mode (`mysql_execute_code`) – TypeScript Edition_

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp) [![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/mysql-mcp)](https://hub.docker.com/r/writenotenow/mysql-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<br>
[![Version](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest) [![MCP](https://img.shields.io/badge/MCP-Ready-blue)](https://modelcontextprotocol.io)

---

## 💎 Value Proposition

The enterprise-grade MySQL integration for AI agents. Drastically reduce LLM token overhead with sandboxed Code Mode execution, scale seamlessly with built-in connection pooling, and enforce zero-trust security via strict OAuth 2.1 access controls.

- **Execute complex logic natively via Code Mode**, reducing LLM token consumption by up to 90%.
- **Accelerate agentic workflows** with a comprehensive suite of 200+ specialized tools.
- **Provision secure, sandboxed database access** engineered specifically for AI agents.
- **Scale enterprise operations** seamlessly with highly optimized connection pooling.
- **Ensure uncompromising security** with native OAuth 2.1 integration.

## ⚡ Optimize Database Operations

The Model Context Protocol powers **mysql-mcp**. It delivers deterministic error handling using Zod 4's `.safeParse()`. It orchestrates 200+ specialized tools seamlessly. This empowers your AI to command databases autonomously. Monitor using 23 observability resources. Navigate via 16 shortcuts. Automate using 19 AI prompts.

## 🔥 Enhance AI Autonomy

This is the definitive MySQL MCP server. We engineered it for AI autonomy, security, and scalability. It transforms legacy operations into high-velocity AI workflows. Minimize token overhead. Execute multi-step operations via V8 isolation. Lock down your infrastructure using OAuth 2.1 authentication.

## 🚀 Access Quick Links

| Resource           | Description                                     |
| ------------------ | ----------------------------------------------- |
| [[Installation]]   | Prerequisites and setup guide                   |
| [[Configuration]]  | Environment variables, MCP client configs       |
| [[Tool-Filtering]] | Reduce tool count for IDE limits                |
| [[Tools]]             | Complete list of all 200+ tools                  |
| [[Code-Mode]]      | Sandboxed code execution (`mysql_execute_code`) (Up to 90% token savings) |
| [[Resources]]      | Database observability (23 resources)           |
| [[Prompts]]        | AI-powered workflows (19 prompts)               |
| [[Audit-Trail]]    | JSONL forensic logging & token metrics          |

## 📦 Deploy Instantly

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp` (recommended)
- **Docker**: `docker run -i --rm -e MYSQL_HOST=host.docker.internal -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=database writenotenow/mysql-mcp:latest --transport stdio`

## 🔥 Leverage Core Features

- **200+ MySQL Tools** across 28 categories (including Code Mode)
- **Deterministic Error Handling** — Errors extend `MySQLMcpError` and return enriched `ErrorResponse` payloads. We prevent raw MCP exceptions.
- **Adaptive Instruction Architecture** — The system dynamically loads help content based on active tool groups. This keeps clients within token limits.
- **Resource Subscriptions** — Native MCP subscriptions deliver real-time schema and status update notifications.
- **Progress Tracking** — The system emits real-time progress notifications for long-running administrative operations.
- **Audit Trail & Token Logging** — JSONL forensic logging with pre-mutation snapshots
- **23 Observability Resources** for database observability
- **16 Shortcuts** for rapid tool filtering
- **19 AI-Powered Prompts** for guided workflows
- **Native Sandbox Isolation** — Code Mode executes within a native isolated-vm V8 instance. It features synchronous callbacks, enforced heap limits, and hard timeouts.
- **Token-Optimized Payloads** — Tools with large responses offer `summary`, `limit`, and `compact` flags. These drastically reduce token usage.
- **Tool Filtering Shortcuts** (starter, dev-power, dba-monitor, etc.)
- **Connection Pooling** via mysql2
- **OAuth 2.1** enterprise authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Docker Deployment** with multi-arch images

## 🏗️ Understand the Architecture

The `mysql-mcp` project is organized into modular directories under `src/`:

- `src/adapters/` — Database driver adapters and 200+ tool implementations using dual-schema validation.
- `src/audit/` — JSONL forensic logging and token tracking
- `src/auth/` — OAuth 2.1 authentication flow
- `src/cli/` — CLI argument parsing and help output
- `src/codemode/` — Isolated-vm sandbox execution and TS type injection
- `src/constants/` — Static strings, error codes, and configuration defaults
- `src/filtering/` — Meta-group tool shortcuts and filtering logic
- `src/logging/` — Console logging utilities
- `src/observability/` — MCP resources and prompts for database diagnostics
- `src/pool/` — MySQL connection pool management
- `src/progress/` — Real-time progress notifications for long-running tasks
- `src/server/` — Core MCP server initialization and request handling
- `src/transports/` — Stdio, HTTP, and SSE transport layers
- `src/types/` — Shared TypeScript interfaces and Zod schemas
- `src/utils/` — Helper functions and common utilities

## 🛠️ Explore Tool Categories

| Category           | Description                                         |
| ------------------ | --------------------------------------------------- |
| Core               | CRUD, schema, tables, indexes                       |
| Transactions       | BEGIN, COMMIT, ROLLBACK, savepoints                 |
| JSON               | JSON functions + merge, diff, stats                 |
| Text               | REGEXP, LIKE, SOUNDEX                               |
| FULLTEXT           | Natural language search                             |
| Performance        | EXPLAIN, query analysis, anomaly detection          |
| Optimization       | Index hints, recommendations                        |
| Admin              | OPTIMIZE, ANALYZE, CHECK, insights                  |
| Monitoring         | PROCESSLIST, status variables                       |
| Backup             | Export, import, mysqldump, audit backups            |
| Replication        | Master/slave, binlog                                |
| Partitioning       | Partition management                                |
| Router             | MySQL Router REST API                               |
| ProxySQL           | Proxy management                                    |
| Shell              | MySQL Shell utilities                               |
| **Schema**         | Views, procedures, triggers, constraints            |
| **Introspection**  | Dependency graphs, cascade simulation, snapshots    |
| **Migration**      | Schema versioning, apply, rollback, history         |
| **Events**         | Event Scheduler management                          |
| **sys Schema**     | MySQL sys schema diagnostics                        |
| **Statistics**     | Statistical analysis, window functions, sampling    |
| **Spatial/GIS**    | Geometry operations, distance, GeoJSON              |
| **Vector**         | Vector embeddings, KNN search, hybrid search        |
| **Security**       | Audit, SSL, encryption, masking                     |
| **Cluster**        | Group Replication, InnoDB Cluster                   |
| **Roles**          | MySQL 8.0 role management                           |
| **Document Store** | JSON document collections                           |
| **Code Mode** (`mysql_execute_code`) | Sandboxed code execution (isolated-vm V8 isolate)   |

## 📚 Master Advanced Topics

| Topic              | Description                          |
| ------------------ | ------------------------------------ |
| [[OAuth]]          | OAuth 2.1 enterprise authentication  |
| [[HTTP-Transport]] | Dual HTTP transport deployment guide |
| [[MySQL-Router]]   | Configure MySQL Router tool access   |
| [[ProxySQL]]       | Configure ProxySQL admin access      |
| [[MySQL-Shell]]    | Configure MySQL Shell integration    |
| [[MCP-Inspector]]      | Visual debugging guide                                   |
| [[Capacity-Planning]]  | Database sizing, caching, maintenance, token budgets     |
| [[Performance-Tuning]] | Connection pools, query analysis, Code Mode efficiency   |

## 🚀 Track Innovations

### v3.2.2 Updates
- **Enterprise Security**: Implemented OAuth 2.1 validator middleware for secure integrations.

### v3.0.2 Changes
- **Native Standard Schema**: Tools leverage Zod 4's Standard Schema implementation. This supports sophisticated aliases and type coercion. It preserves standard JSON Schema generation. It accelerates agent integrations.
- **Graceful error handling**: All errors extend `MySQLMcpError` and return enriched `ErrorResponse` payloads. We never expose raw MCP exceptions. Zod 4's `.safeParse()` I/O boundaries secure these payloads. This ensures predictable AI agent parsing.

## 🔗 Visit External Links

- [GitHub Repository](https://github.com/neverinfamous/mysql-mcp)
- [Docker Hub](https://hub.docker.com/r/writenotenow/mysql-mcp)
- [Changelog](https://github.com/neverinfamous/mysql-mcp/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/neverinfamous/mysql-mcp/blob/main/SECURITY.md)

---

_Status: Production/Stable_
