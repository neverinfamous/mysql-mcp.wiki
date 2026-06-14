# MySQL MCP Server

_Enterprise-grade MySQL MCP Server with OAuth 2.1 authentication, connection pooling & tool filtering – TypeScript Edition_

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp)
[![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/mysql-mcp)](https://hub.docker.com/r/writenotenow/mysql-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest)

---

## What is mysql-mcp?

A **MySQL MCP Server** that enables AI assistants (Claude, Cursor, etc.) to interact with MySQL databases through the Model Context Protocol with **deterministic error handling**. It provides **241 Specialized Tools**, **19 resources**, and **19 AI-powered prompts** for database operations, performance analysis, and administration.

## 🚀 Quick Links

| Resource           | Description                                     |
| ------------------ | ----------------------------------------------- |
| [[Installation]]   | Prerequisites and setup guide                   |
| [[Configuration]]  | Environment variables, MCP client configs       |
| [[Tool-Filtering]] | Reduce tool count for IDE limits                |
| [[Tool-Reference]] | Complete list of all 241 tools                  |
| [[Code-Mode]]      | Sandboxed code execution (70-90% token savings) |
| [[Resources]]      | Database observability (19 resources)           |
| [[Prompts]]        | AI-powered workflows (19 prompts)               |
| [[Audit-Trail]]    | JSONL forensic logging & token metrics          |

## 📦 Deployment Options

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp` (recommended)
- **Docker**: `docker run -i --rm writenotenow/mysql-mcp:latest`

## 🔥 Core Features

- **241 MySQL Tools** across 28 categories
- **Deterministic Error Handling** — structured `{success, error, code, category, suggestion, recoverable}` on every tool
- **Adaptive Instruction Architecture** — dynamic loading of help content based on active tool groups to ensure clients stay within token limits
- **Resource Subscriptions** — native MCP subscriptions (`resources/subscribe`) for real-time schema and status update notifications
- **Progress Tracking** — real-time progress notifications (`notifications/progress`) for long-running administrative operations (e.g., table checks, exports, Code Mode)
- **Audit Trail & Token Logging** — JSONL forensic logging with pre-mutation snapshots
- **19 resources** for database observability
- **19 AI-Powered Prompts** for guided workflows
- **Native Sandbox Isolation** — Code Mode executes in a native isolated-vm V8 instance with synchronous callbacks, enforced heap limits, and hard timeouts
- **Token-Optimized Payloads** — Tools with large responses offer optional `summary`, `limit`, and `compact` flags to reduce token usage
- **Tool Filtering Shortcuts** (starter, dev-power, dba-monitor, etc.)
- **Connection Pooling** via mysql2
- **OAuth 2.1** enterprise authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Docker Deployment** with multi-arch images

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
| **Code Mode**      | 1     | Sandboxed code execution (isolated-vm V8 isolate) |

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
