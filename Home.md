# MySQL MCP Server

_Enterprise-grade MySQL MCP Server with OAuth 2.1, 241 Specialized Tools, and Code Mode – TypeScript Edition_

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp) [![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/mysql-mcp)](https://hub.docker.com/r/writenotenow/mysql-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<br>
[![Version](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest) [![MCP](https://img.shields.io/badge/MCP-Ready-blue)](https://modelcontextprotocol.io)

---

## What is mysql-mcp?

A **MySQL MCP Server** (v3.2.2) that enables AI assistants (Claude, Cursor, etc.) to interact with MySQL databases through the Model Context Protocol with **deterministic error handling**. It provides an unparalleled enterprise toolkit of **241 Specialized Tools** across **28 Tool Groups**, **21 Observability Resources**, **16 Shortcuts**, and **28 AI-powered prompts** for superior database operations, performance analysis, and administration.

## 🚀 Value Proposition

mysql-mcp transforms database interactions for AI agents. It eliminates multi-step token bloat. Through Code Mode and Token-Optimized Payloads, achieve up to 90% token savings. Maintain complete enterprise-grade security with OAuth 2.1. Execute complex, multi-step operations safely, seamlessly, and instantly.

## 🚀 Quick Links

| Resource           | Description                                     |
| ------------------ | ----------------------------------------------- |
| [[Installation]]   | Prerequisites and setup guide                   |
| [[Configuration]]  | Environment variables, MCP client configs       |
| [[Tool-Filtering]] | Reduce tool count for IDE limits                |
| [[Tools]] | Complete list of all 241 tools                  |
| [[Code-Mode]]      | Sandboxed code execution (70-90% token savings) |
| [[Resources]]      | Database observability (21 resources)           |
| [[Prompts]]        | AI-powered workflows (28 prompts)               |
| [[Audit-Trail]]    | JSONL forensic logging & token metrics          |

## 📦 Deployment Options

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp` (recommended)
- **Docker**: `docker run -i --rm writenotenow/mysql-mcp:latest`

## 🔥 Core Features

- **241 MySQL Tools** across 28 categories
- **Deterministic Error Handling** — all errors extend `MySQLMcpError` (9 categories) returning enriched `ErrorResponse` via `formatHandlerError()`. Never raw MCP exceptions.
- **Adaptive Instruction Architecture** — dynamic loading of help content based on active tool groups to ensure clients stay within token limits
- **Resource Subscriptions** — native MCP subscriptions (`resources/subscribe`) for real-time schema and status update notifications
- **Progress Tracking** — real-time progress notifications (`notifications/progress`) for long-running administrative operations (e.g., table checks, exports, Code Mode)
- **Audit Trail & Token Logging** — JSONL forensic logging with pre-mutation snapshots
- **21 Observability Resources** for database observability
- **16 Shortcuts** for rapid tool filtering
- **28 AI-Powered Prompts** for guided workflows
- **Native Sandbox Isolation** — Code Mode executes in a native isolated-vm V8 instance with synchronous callbacks, enforced heap limits, Code Mode payload limits, and hard timeouts
- **Token-Optimized Payloads** — Tools with large responses offer optional `summary`, `limit`, and `compact` flags to reduce token usage
- **Tool Filtering Shortcuts** (starter, dev-power, dba-monitor, etc.)
- **Connection Pooling** via mysql2
- **OAuth 2.1** enterprise authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Docker Deployment** with multi-arch images

## 🏗️ Architecture / Module Tree

The `mysql-mcp` project is organized into modular directories under `src/`:

- `src/adapters/` — Database driver adapters and the 241 tool implementations (utilizing the Dual-Schema Pattern: `z.object()` Base and `z.preprocess()` wrapper)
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

## 🛠️ Tool Categories

| Category           | Tools | Description                                         |
| ------------------ | ----- | --------------------------------------------------- |
| Core               | 12    | CRUD, schema, tables, indexes                       |
| Transactions       | 7     | BEGIN, COMMIT, ROLLBACK, savepoints                 |
| JSON               | 17    | JSON functions + merge, diff, stats                 |
| Text               | 6     | REGEXP, LIKE, SOUNDEX                               |
| FULLTEXT           | 5     | Natural language search                             |
| Performance        | 11    | EXPLAIN, query analysis, anomaly detection          |
| Optimization       | 4     | Index hints, recommendations                        |
| Admin              | 9     | OPTIMIZE, ANALYZE, CHECK, insights                  |
| Monitoring         | 7     | PROCESSLIST, status variables                       |
| Backup             | 7     | Export, import, mysqldump, audit backups             |
| Replication        | 5     | Master/slave, binlog                                |
| Partitioning       | 4     | Partition management                                |
| Router             | 9     | MySQL Router REST API                               |
| ProxySQL           | 11    | Proxy management                                    |
| Shell              | 10    | MySQL Shell utilities                               |
| **Schema**         | 11    | Views, procedures, triggers, constraints            |
| **Introspection**  | 6     | Dependency graphs, cascade simulation, snapshots    |
| **Migration**      | 6     | Schema versioning, apply, rollback, history         |
| **Events**         | 6     | Event Scheduler management                          |
| **sys Schema**     | 8     | MySQL sys schema diagnostics                        |
| **Statistics**     | 20    | Statistical analysis, window functions, sampling    |
| **Spatial/GIS**    | 12    | Geometry operations, distance, GeoJSON              |
| **Vector**         | 11    | Vector embeddings, KNN search, hybrid search        |
| **Security**       | 9     | Audit, SSL, encryption, masking                     |
| **Cluster**        | 10    | Group Replication, InnoDB Cluster                   |
| **Roles**          | 8     | MySQL 8.0 role management                           |
| **Document Store** | 9     | JSON document collections                           |
| **Code Mode**      | 1     | Sandboxed code execution (isolated-vm V8 isolate, 70-90% token savings) |

## 📚 Advanced Topics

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

## 🔗 External Links

- [GitHub Repository](https://github.com/neverinfamous/mysql-mcp)
- [Docker Hub](https://hub.docker.com/r/writenotenow/mysql-mcp)
- [Changelog](https://github.com/neverinfamous/mysql-mcp/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/neverinfamous/mysql-mcp/blob/main/SECURITY.md)

---

_Status: Production/Stable_
