# MySQL MCP Server

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![GitHub Release](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/) [![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/mysql-mcp)](https://hub.docker.com/r/writenotenow/mysql-mcp) [![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp)

_Enterprise-grade MySQL MCP Server with OAuth, Extensive Specialized Tool Library, and Code Mode (`mysql_execute_code`) – TypeScript Edition_

---

> **Value Proposition**
> - **Architected for Scale**: Engineered for demanding multi-agent concurrency. It uses robust connection pooling and distributed rate limiting.
> - **Strict Execution Boundaries**: Securely integrate AI workflows. We enforce rigorously validated schemas and isolated data operations.
> - **Native Security**: Protect enterprise infrastructure. We use seamless OAuth integration and granular operational controls.
> - **Sandboxed Isolation**: Execute advanced operations safely. We use hardened V8 environments for mission-critical reliability.
> - **Enterprise Observability**: Maintain complete operational oversight. We provide comprehensive telemetry and standard observability stacks.

## Optimize Database Operations with Context-Aware AI

**mysql-mcp** empowers AI agents to autonomously manage and query databases. We provide enterprise-grade security and robust token efficiency. Support ranges from rapid schema discovery to sandboxed operations. It optimizes how AI interacts with your data.

## Scale AI Autonomy with Confidence

Minimize token overhead. Safely execute multi-step operations via sandboxed Code Mode. Lock down your infrastructure using OAuth authentication. This server modernizes database operations. It empowers AI agents to perform safely at scale.

## Access Quick Links

| Resource           | Description                                     |
| ------------------ | ----------------------------------------------- |
| [Installation](Installation) | Prerequisites and setup guide                   |
| [Configuration](Configuration) | Environment variables, MCP client configs       |
| [Tool Filtering](Tool-Filtering) | Reduce tool count for IDE limits                |
| [Tools](Tools) | Complete list of all available tools                  |
| [Code Mode](Code-Mode) | Sandboxed code execution (`mysql_execute_code`) (Substantial token savings) |
| [Resources](Resources) | Database observability resources                |
| [Observability & Telemetry](Observability) | System telemetry, Datadog, Prometheus, Grafana |
| [Prompts](Prompts) | AI-powered multi-step workflows with sandboxed Code Mode and OAuth authentication |
| [Audit Trail](Audit-Trail) | JSONL forensic logging & token metrics          |

## Deploy Instantly

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp` (recommended)
- **Docker**:
  ```bash
  docker run -i --rm \
    -e MYSQL_HOST=host.docker.internal \
    -e MYSQL_USER=user \
    -e MYSQL_PASSWORD=password \
    -e MYSQL_DATABASE=database \
    writenotenow/mysql-mcp:latest \
    --transport stdio
  ```

## Leverage Core Features

- **Extensive Specialized Tool Library** across categories (including Code Mode)
- **Ecosystem Integrations** for MySQL Router, ProxySQL, and MySQL Shell
- **Deterministic Error Handling** — All system errors are rigorously managed. We return enriched, actionable ErrorResponse payloads. This guarantees resilient execution.
- **Adaptive Instruction Architecture** — The system intelligently loads targeted help content based on the active toolset. This preserves valuable token bandwidth.
- **Resource Subscriptions** — Native MCP subscriptions deliver real-time schema and status update notifications.
- **Progress Tracking** — The system emits real-time progress notifications for long-running administrative operations.
- **Audit Trail** — JSONL forensic logging with pre-mutation snapshots
- **Observability Resources** for database observability
- **Prometheus Metrics Export (`/metrics`)** and Pre-configured Grafana Dashboard
- **Shortcuts** for rapid tool filtering
- **AI-Powered Prompts** for guided multi-step workflows featuring sandboxed Code Mode and OAuth authentication
- **Native Sandbox Isolation** — Code Mode executes within a native isolated-vm V8 instance. Features include synchronous callbacks, enforced heap limits, and hard timeouts.
- **Token-Optimized Payloads** — Tools with large responses offer `summary`, `limit`, and `compact` flags. These flags significantly reduce token usage.
- **Distributed Rate Limiting** — Redis backs both HTTP Transport and Code Mode. Automatic in-memory fallback supports high-availability environments.
- **Connection Pooling** via mysql2
- **OAuth** enterprise authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Docker Deployment** with multi-arch images

## Understand the Architecture

`mysql-mcp` is designed as a secure, enterprise-grade middleware layer bridging AI agents and MySQL infrastructure. It enforces strict data boundaries, provides distributed rate limiting, and supports high-throughput connection pooling. With multi-transport capabilities (STDIO and unified HTTP/SSE) and native OAuth support, it integrates seamlessly into both local development environments and complex cloud-native architectures, ensuring secure, autonomous database operations at scale.

## Explore Tool Categories

| Category | Description |
|---|---|
| **Core Database** | CRUD, schema, indexing, transactions, and text search |
| **Performance & Admin** | EXPLAIN, insights, anomalies |
| **Ecosystem & Cloud** | Replication, cluster, backup tools |
| **Advanced Data** | Vector embeddings, JSON document store |
| **Code Mode** | Sandboxed JavaScript execution (`mysql_execute_code`) |

## Master Advanced Topics

| Topic              | Description                          |
| ------------------ | ------------------------------------ |
| [OAuth](OAuth) | OAuth enterprise authentication  |
| [HTTP Transport](HTTP-Transport) | Dual HTTP transport deployment guide |
| [Test Ecosystem](Test-Ecosystem) | Validate and test external integrations |
| [Schema](Schema) | Strict schema boundaries and introspection |
| [MCP Inspector](MCP-Inspector) | Visual debugging guide                                   |
| [Capacity Planning](Capacity-Planning) | Database sizing, caching, maintenance, token budgets     |
| [Performance Tuning](Performance-Tuning) | Connection pools, query analysis, Code Mode efficiency   |

## Track Innovations

### Security Features
- **Enterprise Security**: Implements OAuth validator middleware for secure integrations.

### Core Architecture Capabilities
- **Native Standard Schema**: Tools leverage Zod's Standard Schema implementation. This supports sophisticated aliases and type coercion. It preserves standard JSON Schema generation. It accelerates agent integrations.
- **Graceful error handling**: Integrates Standard Schema interfaces via strictly typed Zod boundaries (`.safeParse()`). This provides deterministic, type-safe I/O boundaries that gracefully reject hallucinated AI payloads without throwing unhandled exceptions.

## Visit External Links

- [GitHub Repository](https://github.com/neverinfamous/mysql-mcp)
- [Docker Hub](https://hub.docker.com/r/writenotenow/mysql-mcp)
- [Changelog](https://github.com/neverinfamous/mysql-mcp/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/neverinfamous/mysql-mcp/blob/main/SECURITY.md)

---

_Status: Production/Stable_

