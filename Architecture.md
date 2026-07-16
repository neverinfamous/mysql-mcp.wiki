# Architecture

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> Build upon an industrial-grade, modular foundation engineered for boundless scalability, zero-trust telemetry, and secure, high-performance AI agent orchestration. [Read the full value proposition](Home).

## Enterprise Capabilities
- **Comprehensive Specialized Tool Library engineered to seamlessly orchestrate complex database operations—ranging from essential CRUD tasks to advanced spatial analysis—while ensuring high reliability and maximum token efficiency.**
- **Shortcuts** (Tool Filtering) to configure context-friendly setups.
- **Observability Resources** and **AI-Powered Prompts** to support agent workflows.

## Scale Infrastructure Seamlessly
- **Code Mode (`mysql_execute_code`)**: Advanced sandbox for multi-step data manipulation executing securely within a native isolated-vm V8 instance inside the MCP server without round trips. This delivers cost savings and reduces error points. It includes configurable payload caps and distributed Redis-backed rate limiting (with seamless in-memory fallback).
- **Supported Transports**: Switch between `stdio`, `http` (unified modern HTTP/SSE), and `sse` (Legacy `/sse`).
- **Observability & Telemetry**: Native Prometheus `/metrics` export on HTTP transport for pre-configured Grafana dashboards.
- **Authentication**: We support Simple Bearer Tokens or full OAuth 2.0 / OIDC authentication via OIDC-compliant Enterprise Identity Providers.

## Engineered for Resilience
- **Strict Execution Boundaries**: Enforce zero-trust security by validating parameters and query aliases at the MCP layer prior to database execution.
- **Optimized Payload Delivery**: Drastically reduce LLM token costs by enforcing explicit filters for high-cardinality operations.

## Enforce Robust Security
- **Dual-Schema Validation Pattern**: Tools use a Base schema for visibility. They use a Derived schema for parsing. This supports aliases without breaking JSON Schema. Integrates Standard Schema interfaces via strictly typed Zod boundaries (`.safeParse()`). This provides deterministic, type-safe I/O boundaries that gracefully reject hallucinated AI payloads without throwing unhandled exceptions.

