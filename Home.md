# MySQL MCP Server

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![GitHub Release](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/) [![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/mysql-mcp)](https://hub.docker.com/r/writenotenow/mysql-mcp) [![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp)

_Production-Ready MySQL MCP Server with OAuth 2.0 / OIDC, Extensive Specialized Tool Library, and Code Mode (`mysql_execute_code`) – TypeScript Edition_

---

> **Value Proposition**
> **Accelerate autonomous AI operations with a production-ready MySQL MCP server. Leverage isolated Code Mode execution for safe scripting, enforce strict schema boundaries, and deploy with confidence using native OAuth 2.0 / OIDC authentication. Designed for enterprise resilience and high-concurrency workloads.**

## Streamline Database Operations with Context-Aware AI

mysql-mcp seamlessly optimizes AI-data interactions by empowering agents to autonomously manage and query databases. It provides comprehensive capabilities—from rapid schema discovery to secure, sandboxed operations—while delivering strict security and robust token efficiency.

## Scale Autonomous Database Operations

Minimize token overhead and safely execute complex, multi-step operations via the sandboxed Code Mode. Lock down your infrastructure with robust OAuth 2.0 / OIDC authentication. This server modernizes database operations, empowering AI agents to perform securely at any scale.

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
| [Prompts](Prompts) | AI-powered multi-step workflows with sandboxed Code Mode and OAuth 2.0 / OIDC authentication |
| [Audit Trail](Audit-Trail) | JSONL forensic logging & token metrics          |

## Deployment Options

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp`
- **Docker**:
  ```bash
  docker run -i --rm \
    -e MYSQL_HOST=host.docker.internal \
    -e MYSQL_USER=user \
    -e MYSQL_PASSWORD=password \
    -e MYSQL_DATABASE=database \
    -e ALLOWED_IO_ROOTS=/data \
    writenotenow/mysql-mcp:latest \
    --transport stdio
  ```

## Core Capabilities

### Performance & Optimization
- **Token-Optimized Payloads** — Tools with large responses offer `summary`, `limit`, and `compact` flags. These flags significantly reduce token usage.
- **Adaptive Instruction Architecture** — The system intelligently loads targeted help content based on the active toolset. This preserves valuable token bandwidth.
- **Connection Pooling** via mysql2

### Security & Reliability
- **OAuth 2.0 / OIDC** standard authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Deterministic Error Handling** — All system errors are rigorously managed. Returns enriched, actionable ErrorResponse payloads. This ensures resilient execution.
- **Distributed Rate Limiting** — Redis backs both HTTP Transport and Code Mode. Automatic in-memory fallback supports high-availability environments.

### Execution & Operations
- **Extensive Specialized Tool Library** across categories (including Code Mode)
- **Native Sandbox Isolation** — Code Mode executes within a native isolated-vm V8 instance. Features include synchronous callbacks, enforced heap limits, and hard timeouts.
- **AI-Powered Prompts** for guided multi-step workflows featuring sandboxed Code Mode and OAuth 2.0 / OIDC authentication
- **Shortcuts** for rapid tool filtering
- **Docker Deployment** with multi-arch images
- **Ecosystem Integrations** for MySQL Router, ProxySQL, and MySQL Shell

### Monitoring & Telemetry
- **Resource Subscriptions** — Native MCP subscriptions deliver real-time schema and status update notifications.
- **Progress Tracking** — The system emits real-time progress notifications for long-running administrative operations.
- **Audit Trail** — JSONL forensic logging with pre-mutation snapshots and token metrics
- **Observability Resources** for database observability
- **Prometheus Metrics Export (`/metrics`)** and Pre-configured Grafana Dashboard

## Understand the Architecture

`mysql-mcp` is designed as a secure, production-ready middleware layer. It bridges AI agents and MySQL infrastructure. It enforces strict data boundaries, provides distributed rate limiting, and supports high-throughput connection pooling. It offers multi-transport capabilities (STDIO and NodeStreamableHTTPServerTransport for MCP v2 stateless HTTP architecture) and native OAuth 2.0 / OIDC support. It integrates seamlessly into local development environments. It also supports complex cloud-native architectures. This ensures secure, autonomous database operations at scale.

## Explore Tool Categories

Discover a comprehensive suite of tools carefully designed to elevate your database management experience, providing both high-level insights and granular control.

| Category | Description |
|---|---|
| **Core Database** | CRUD, schema, indexing, transactions, and text search |
| **Performance & Admin** | EXPLAIN, insights, anomalies |
| **Ecosystem & Cloud** | Replication, cluster, backup tools |
| **Advanced Data** | Vector embeddings, JSON document store |
| **Code Mode** | Sandboxed TypeScript/JavaScript execution (`mysql_execute_code`) |

## Master Advanced Topics

| Topic              | Description                          |
| ------------------ | ------------------------------------ |
| [OAuth](OAuth) | OAuth 2.0 / OIDC authentication  |
| [HTTP Transport](HTTP-Transport) | Enterprise HTTP transport deployment guide |
| [Test Ecosystem](Test-Ecosystem) | Validate and test external integrations |
| [Schema](Schema) | Strict schema boundaries and introspection |
| [MCP Inspector](MCP-Inspector) | Visual debugging guide                                   |
| [Capacity Planning](Capacity-Planning) | Database sizing, caching, maintenance, token budgets     |
| [Performance Tuning](Performance-Tuning) | Connection pools, query analysis, Code Mode efficiency   |

## Track Innovations

### Performance Benchmarks
| Metric | Performance |
| ------ | ----------- |
| `parseToolFilter` | ~32,000-62,000 ops/sec |
| `CodeModeSandbox.create` cold start | ~2.78M ops/sec |
| Sandbox dispose | ~2.37M ops/sec |
| `SandboxPool` init | ~109k ops/sec |
| `Set.has` tool check | ~4.4M ops/sec |
| `Map.get` reverse lookup | ~4.5M ops/sec |
| `Map.get` URI match | ~5.1M ops/sec |
| `validateCode` safe short | ~173k ops/sec |
| `validateCode` blocked | ~298k ops/sec |
| `checkRateLimit` | ~205k ops/sec |
| `sanitizeResult` small payload | ~1.49M ops/sec |
| `prompt` schema parse | ~1.3M ops/sec |

### Security Features
- **Strict Security Standards**: Implements OAuth 2.0 / OIDC validator middleware for secure integrations.

### Core Architecture Capabilities
- **Native Standard Schema**: Tools leverage Zod's Standard Schema implementation. This supports sophisticated aliases and type coercion. It preserves standard JSON Schema generation. It accelerates agent integrations.
- **Graceful error handling**: Integrates Standard Schema interfaces via strictly typed Zod boundaries (`.safeParse()`). This provides deterministic, type-safe I/O boundaries. They gracefully reject hallucinated AI payloads. They do not throw unhandled exceptions.

## Visit External Links

- [GitHub Repository](https://github.com/neverinfamous/mysql-mcp)
- [Docker Hub](https://hub.docker.com/r/writenotenow/mysql-mcp)
- [Changelog](https://github.com/neverinfamous/mysql-mcp/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/neverinfamous/mysql-mcp/blob/main/SECURITY.md)

---

_Status: Production/Stable_

