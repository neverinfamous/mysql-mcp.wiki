# Architecture

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> **Deploy a resilient, enterprise-grade foundation engineered for robust scalability and reliable AI agent integration. We provide comprehensive telemetry and secure orchestration.** [Read the full value proposition](Home).

## 🏢 Core Enterprise Capabilities
- **Comprehensive Database Operations:** Execute everything from fundamental CRUD tasks to advanced system health monitoring, while maintaining strict reliability and optimal token efficiency.
- **Contextual Tool Filtering:** Tailor capabilities precisely to your operational requirements for focused agent contexts.
- **Observability Resources and AI-Powered Prompts:** Accelerate agent workflows with deep diagnostic insights.

## Scale Infrastructure Seamlessly for Enterprise Demands
- **Code Mode (`mysql_execute_code`):** An advanced runtime sandbox that executes complex, multi-step data manipulations securely within a native V8 isolate directly on the MCP server. This eliminates network round trips, reducing latency and operational costs while minimizing error vectors. Features include configurable payload thresholds and distributed Redis-backed rate limiting with seamless in-memory fallbacks.
- **Supported Transports:** Switch smoothly between `stdio`, `http` (unified modern HTTP/SSE), and `sse` (Legacy `/sse`).
- **Observability & Telemetry:** Native Prometheus `/metrics` export on the HTTP transport, enabling pre-configured Grafana dashboards.
- **Authentication:** Secure deployments with Simple Bearer Tokens or full OAuth 2.0 / OIDC authentication via standard Enterprise Identity Providers.

## Engineered for Resilience
- **Strict Execution Boundaries:** Enforce zero-trust security by validating parameters and query aliases at the MCP layer prior to database execution.
- **Optimized Payload Delivery:** Manage LLM token consumption efficiently by enforcing explicit filters for high-cardinality operations.

## Enforce Zero-Trust Security and Robust Validation
- **Dual-Schema Validation Pattern**: Tools use a Base schema for visibility. They use a Derived schema for parsing. This supports aliases without breaking JSON Schema. Integrates Standard Schema interfaces via strictly typed Zod boundaries (`.safeParse()`). This provides deterministic, type-safe I/O boundaries that gracefully reject hallucinated AI payloads without throwing unhandled exceptions.

