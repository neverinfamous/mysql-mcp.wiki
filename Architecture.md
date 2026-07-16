# Architecture

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> Build upon a robust, modular foundation designed for scalability, zero-trust telemetry, and secure AI agent orchestration. [Read the full value proposition](Home).

## Core Capabilities
- **Comprehensive Specialized Tool Library** designed to seamlessly orchestrate diverse database operations, from essential CRUD tasks to advanced spatial analysis, distributed across **Tool Groups**.
- **Shortcuts** (Tool Filtering) to configure context-friendly setups.
- **Observability Resources** and **AI-Powered Prompts** to support agent workflows.

## Scale Infrastructure Seamlessly
- **Code Mode (`mysql_execute_code`)**: Advanced sandbox for multi-step data manipulation executing securely within a native isolated-vm V8 instance inside the MCP server without round trips. This delivers cost savings and reduces error points. It includes configurable payload caps and distributed Redis-backed rate limiting (with seamless in-memory fallback).
- **Supported Transports**: Switch between `stdio`, `http` (Streamable HTTP `/mcp`), and `sse` (Legacy `/sse`).
- **Observability & Telemetry**: Native Prometheus `/metrics` export on HTTP transport for pre-configured Grafana dashboards.
- **Authentication**: We support Simple Bearer Tokens or full OAuth (RFC 9728/8414) via OIDC-compliant Enterprise Identity Providers.

## Engineered for Resilience
- **Strict Execution Boundaries**: Secure parameters and query aliases at the MCP layer before interacting with the database.
- **Optimized Payload Delivery**: Require explicit filters for high-cardinality operations to guarantee token efficiency.

## Enforce Robust Security
- **Dual-Schema Validation Pattern**: Tools use a Base schema for visibility. They use a Derived schema for parsing. This supports aliases without breaking JSON Schema. Integrates Standard Schema interfaces via strictly typed Zod boundaries (`.safeParse()`). This provides deterministic, type-safe I/O boundaries that gracefully reject hallucinated AI payloads without throwing unhandled exceptions.

