# Architecture

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 💎 Enterprise-Grade Value Proposition

- **Optimize AI Context Windows**: Consolidate complex database workflows using Code Mode to significantly improve token efficiency.
- **Streamline Agent Deployments**: Integrate AI safely using zero-trust telemetry and strict execution boundaries.
- **Enable Autonomous Operations**: Provide intelligent agents with granular, schema-enforced database capabilities.
- **Scale Reliably**: Support high-throughput agent concurrency with robust connection pooling.
- **Secure Transactions**: Protect your infrastructure with native OAuth 2.1 authentication and sandboxed execution.

## Unlock Core Capabilities
- **Extensive Specialized Tool Library** distributed across **Tool Groups** to handle everything from CRUD to Spatial analysis.
- **Shortcuts** (Tool Filtering) to easily configure context-friendly setups.
- **Observability Resources** and **AI-Powered Prompts** to empower proactive agent workflows.

## Scale Infrastructure Seamlessly
- **Code Mode Execution**: An `isolated-vm` sandbox reduces token overhead. This delivers massive cost savings. It includes configurable payload caps and rate limiting.
- **Supported Transports**: Seamlessly switch between `stdio`, `http` (Streamable HTTP `/mcp`), and `sse` (Legacy `/sse`).
- **Authentication**: We support Simple Bearer Tokens or full OAuth 2.1 (RFC 9728/8414) via Keycloak.

## Review Architectural Pillars
- **Strict Execution Boundaries**: Secure parameters and query aliases at the MCP layer before interacting with the database.
- **Anti-Hallucination Guardrails**: Eliminate LLM fabrication via Zod Standard Schema interfaces.
- **Optimized Payload Delivery**: Require explicit filters for high-cardinality operations to guarantee token efficiency.

## Enforce Robust Security
- **Dual-Schema Validation Pattern**: Tools use a Base schema for visibility. They use a Derived schema for parsing. This supports aliases without breaking JSON Schema. Integrates Standard Schema interfaces via Zod's safe parsing patterns to strictly enforce tool boundaries. This robustly rejects invalid or hallucinated payloads at the MCP boundary, ensuring predictable AI agent execution.
