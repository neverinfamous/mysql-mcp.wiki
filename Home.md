# MySQL MCP Server

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


_Enterprise-grade MySQL MCP Server with OAuth 2.1, 241 Specialized Tools, and Code Mode (`mysql_execute_code`) – TypeScript Edition_

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp) [![Docker Pulls](https://img.shields.io/docker/pulls/neverinfamous/mysql-mcp)](https://hub.docker.com/r/neverinfamous/mysql-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<br>
[![Version](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest) [![MCP](https://img.shields.io/badge/MCP-Ready-blue)](https://modelcontextprotocol.io)

---

## 🤔 Discover mysql-mcp

Powered by the Model Context Protocol, **mysql-mcp** delivers bulletproof deterministic error handling (powered by Zod 4's `.safeParse()` architecture) and seamless orchestration across **241 Specialized Tools**, empowering your AI to command mission-critical databases with absolute autonomy and precision. Monitor with **23 Observability Resources**. Navigate via **16 Shortcuts**. Automate with **23 AI-powered prompts**.

## 🔥 Unleash Enterprise AI Superpowers

The Definitive Enterprise MySQL MCP Server: Engineered for uncompromising AI autonomy, ironclad zero-trust security, and limitless hyper-scale execution. mysql-mcp transforms legacy database operations into high-velocity AI workflows. Eliminate token bloat, execute multi-step operations via V8 isolation, and lock down your infrastructure with true OAuth 2.1 authentication.

## 🚀 Access Quick Links

| Resource           | Description                                     |
| ------------------ | ----------------------------------------------- |
| [[Installation]]   | Prerequisites and setup guide                   |
| [[Configuration]]  | Environment variables, MCP client configs       |
| [[Tool-Filtering]] | Reduce tool count for IDE limits                |
| [[Tools]] | Complete list of all 241 tools                  |
| [[Code-Mode]]      | Sandboxed code execution (`mysql_execute_code`) (Up to 90% token savings) |
| [[Resources]]      | Database observability (23 resources)           |
| [[Prompts]]        | AI-powered workflows (23 prompts)               |
| [[Audit-Trail]]    | JSONL forensic logging & token metrics          |

## 📦 Deploy Instantly

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp` (recommended)
- **Docker**: `docker run -i --rm -e MYSQL_HOST=host.docker.internal -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=database neverinfamous/mysql-mcp:latest`

## 🔥 Leverage Core Features

- **241 MySQL Tools** across 28 categories (including Code Mode)
- **Deterministic Error Handling** — all errors extend `MySQLMcpError` (9 categories) returning enriched `ErrorResponse` via `formatHandlerError()`. Never raw MCP exceptions.
- **Adaptive Instruction Architecture** — dynamic loading of help content based on active tool groups to ensure clients stay within token limits
- **Resource Subscriptions** — native MCP subscriptions (`resources/subscribe`) for real-time schema and status update notifications
- **Progress Tracking** — real-time progress notifications (`notifications/progress`) for long-running administrative operations (e.g., table checks, exports, Code Mode (`mysql_execute_code`))
- **Audit Trail & Token Logging** — JSONL forensic logging with pre-mutation snapshots
- **23 Observability Resources** for database observability
- **16 Shortcuts** for rapid tool filtering
- **23 AI-Powered Prompts** for guided workflows
- **Native Sandbox Isolation** — Code Mode (`mysql_execute_code`) executes in a native isolated-vm V8 instance with synchronous callbacks, enforced heap limits, Code Mode payload limits, and hard timeouts
- **Token-Optimized Payloads** — Tools with large responses offer optional `summary`, `limit`, and `compact` flags to reduce token usage
- **Tool Filtering Shortcuts** (starter, dev-power, dba-monitor, etc.)
- **Connection Pooling** via mysql2
- **OAuth 2.1** enterprise authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Docker Deployment** with multi-arch images

## 🏗️ Understand the Architecture

The `mysql-mcp` project is organized into modular directories under `src/`:

- `src/adapters/` — Database driver adapters and the 241 tool implementations (utilizing the Dual-Schema Validation Pattern)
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

## 🚀 Track Innovations (Version History)

### v3.2.2 Updates
- **Enterprise Security**: Implemented OAuth 2.1 validator middleware for secure integrations.

### v3.0.2 Changes
- **Native Standard Schema**: Tools leverage Zod 4's native Standard Schema implementation to seamlessly support sophisticated aliases and advanced type coercion without breaking standard JSON Schema generation, accelerating robust agent integrations.
- **Graceful error handling**: All errors extend `MySQLMcpError` (9 categories) and return an enriched `ErrorResponse` via `formatHandlerError()`. Never raw MCP exceptions. These error payloads are secured by Zod 4's `.safeParse()` I/O boundaries to ensure predictable AI agent parsing.

## 🔗 Visit External Links

- [GitHub Repository](https://github.com/neverinfamous/mysql-mcp)
- [Docker Hub](https://hub.docker.com/r/neverinfamous/mysql-mcp)
- [Changelog](https://github.com/neverinfamous/mysql-mcp/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/neverinfamous/mysql-mcp/blob/main/SECURITY.md)

---

_Status: Production/Stable_
