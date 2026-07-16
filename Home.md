# MySQL MCP Server

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)


_Enterprise-grade MySQL MCP Server with OAuth, Extensive Specialized Tool Library, and Code Mode (`mysql_execute_code`) – TypeScript Edition_

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/mysql--mcp-blue?logo=github)](https://github.com/neverinfamous/mysql-mcp) [![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/mysql-mcp)](https://hub.docker.com/r/writenotenow/mysql-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<br>
[![Version](https://img.shields.io/github/v/release/neverinfamous/mysql-mcp?color=green&label=version)](https://github.com/neverinfamous/mysql-mcp/releases/latest) [![MCP](https://img.shields.io/badge/MCP-Ready-blue)](https://modelcontextprotocol.io)

---

> **Value Proposition**
> - **Optimize AI Context Windows**: Streamline intricate database operations natively with Code Mode, significantly reducing token overhead while maximizing throughput.
> - **Streamline Enterprise Deployments**: Integrate AI safely using zero-trust telemetry, comprehensive observability, and strict execution boundaries.
> - **Enable Autonomous Operations**: Empower intelligent agents with granular, schema-enforced capabilities across the entire MySQL ecosystem.
> - **Scale with Confidence**: Support high-throughput multi-agent concurrency via robust connection pooling and distributed Redis-backed rate limiting.
> - **Secure Mission-Critical Data**: Protect your infrastructure with native OAuth authentication and fully sandboxed V8 execution.

## Optimize Database Operations

The Model Context Protocol powers **mysql-mcp**, delivering deterministic error handling using Zod's Standard Schema implementation. It seamlessly orchestrates a comprehensive suite of tools, empowering your AI to command databases autonomously. Monitor using observability resources, navigate via adaptable tool-filtering shortcuts, and automate using AI prompts.

## Enhance AI Autonomy

Engineered for AI autonomy, security, and scalability, this server modernizes database operations and empowers AI agents with enterprise-grade capabilities. Minimize token overhead, execute multi-step operations via V8 isolation, and lock down your infrastructure using OAuth authentication.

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
| [Prompts](Prompts) | AI-powered workflows               |
| [Audit Trail](Audit-Trail) | JSONL forensic logging & token metrics          |

## Deploy Instantly

- **PNPM**: `pnpm add -g @neverinfamous/mysql-mcp` (recommended)
- **Docker**: `docker run -i --rm -e MYSQL_HOST=host.docker.internal -e MYSQL_USER=user -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=database writenotenow/mysql-mcp:latest --transport stdio`

## Leverage Core Features

- **Extensive Specialized Tool Library** across categories (including Code Mode)
- **Deterministic Error Handling** — Errors extend `MySQLMcpError` and return enriched `ErrorResponse` payloads. We prevent raw MCP exceptions.
- **Adaptive Instruction Architecture** — The system dynamically loads help content based on active tools. This preserves tokens.
- **Resource Subscriptions** — Native MCP subscriptions deliver real-time schema and status update notifications.
- **Progress Tracking** — The system emits real-time progress notifications for long-running administrative operations.
- **Audit Trail & Token Logging** — JSONL forensic logging with pre-mutation snapshots
- **Observability Resources** for database observability
- **Prometheus Metrics Export (`/metrics`)** and Pre-configured Grafana Dashboard
- **Shortcuts** for rapid tool filtering
- **AI-Powered Prompts** for guided workflows
- **Native Sandbox Isolation** — Code Mode executes within a native isolated-vm V8 instance. It features synchronous callbacks, enforced heap limits, and hard timeouts.
- **Token-Optimized Payloads** — Tools with large responses offer `summary`, `limit`, and `compact` flags. These drastically reduce token usage.
- **Distributed Redis-backed Rate Limiting** for both HTTP Transport and Code Mode, with automatic in-memory fallback for high-availability environments.
- **Tool Filtering Shortcuts** (starter, dev-power, dba-monitor, etc.)
- **Connection Pooling** via mysql2
- **OAuth** enterprise authentication support
- **Advanced Encryption** (TLS/SSL, masking, compliance tools)
- **Docker Deployment** with multi-arch images

## Understand the Architecture

`mysql-mcp` is designed as a secure, enterprise-grade middleware layer bridging AI agents and MySQL infrastructure. It enforces strict data boundaries, provides distributed rate limiting, and supports high-throughput connection pooling. With dual-transport capabilities (STDIO and HTTP/SSE) and native OAuth support, it integrates seamlessly into both local development environments and complex cloud-native architectures, ensuring secure, autonomous database operations at scale.

## Explore Tool Categories

| Category | Description |
|---|---|
| **Core Database** | CRUD, schema, indexing, transactions, and text search |
| **Performance & Admin** | EXPLAIN, insights, anomalies, statistics, partitioning |
| **Ecosystem & Cloud** | Replication, cluster, proxy, router, and backup tools |
| **Advanced Data** | Vector embeddings, spatial GIS, JSON document store |
| **Code Mode** | Sandboxed JavaScript execution (`mysql_execute_code`) |

## Master Advanced Topics

| Topic              | Description                          |
| ------------------ | ------------------------------------ |
| [OAuth](OAuth) | OAuth enterprise authentication  |
| [HTTP Transport](HTTP-Transport) | Dual HTTP transport deployment guide |
| [MySQL Router](MySQL-Router) | Configure MySQL Router tool access   |
| [ProxySQL](ProxySQL) | Configure ProxySQL admin access      |
| [MySQL Shell](MySQL-Shell) | Configure MySQL Shell integration    |
| [Test Ecosystem](Test-Ecosystem) | Validate and test external integrations |
| [Schema](Schema) | Strict schema boundaries and introspection |
| [MCP Inspector](MCP-Inspector) | Visual debugging guide                                   |
| [Capacity Planning](Capacity-Planning) | Database sizing, caching, maintenance, token budgets     |
| [Performance Tuning](Performance-Tuning) | Connection pools, query analysis, Code Mode efficiency   |

## Track Innovations

### Security Features
- **Enterprise Security**: Implemented OAuth validator middleware for secure integrations.

### Core Architecture Capabilities
- **Native Standard Schema**: Tools leverage Zod's Standard Schema implementation. This supports sophisticated aliases and type coercion. It preserves standard JSON Schema generation. It accelerates agent integrations.
- **Graceful error handling**: All errors extend `MySQLMcpError` and return enriched `ErrorResponse` payloads. We never expose raw MCP exceptions. Integrates Standard Schema interfaces via strictly typed Zod boundaries (`.safeParse()`). This provides deterministic, type-safe I/O boundaries that gracefully reject hallucinated AI payloads without throwing unhandled exceptions.

## Visit External Links

- [GitHub Repository](https://github.com/neverinfamous/mysql-mcp)
- [Docker Hub](https://hub.docker.com/r/writenotenow/mysql-mcp)
- [Changelog](https://github.com/neverinfamous/mysql-mcp/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/neverinfamous/mysql-mcp/blob/main/SECURITY.md)

---

_Status: Production/Stable_

