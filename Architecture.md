# Architecture

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 💎 Value Proposition

MySQL MCP is a production-ready integration engineered for AI agents. It minimizes LLM token consumption by up to 90% via sandboxed Code Mode. It scales reliably through built-in connection pooling. It secures database access using strict OAuth 2.1 validation.

*Engineered for AI autonomy.* Empower AI Agents with **mysql-mcp's** **Adaptive Instruction Architecture**. Built for enterprise environments. It enforces zero-trust security boundaries and high scalability. Significantly reduce token consumption with V8 sandboxing. Toggle dynamic transports seamlessly. Lock down data with OAuth 2.1. Rely on strict schema validation powered by Zod 4's `.safeParse()` architecture.

See [`code-map.md`](https://github.com/neverinfamous/mysql-mcp/blob/main/test-server/code-map.md) in the main repository for architecture, logic flows, and module trees.

Our Adaptive Instruction Architecture compiles modular markdown into a streamlined artifact. We transmit efficient pointer strings to clients. This reduces token bloat. It unlocks dynamic help via `mysql://help` resources.

## ⚡ Unlock Core Capabilities
- **200+ Specialized Tools** distributed across **28 Tool Groups** to handle everything from CRUD to Spatial analysis.
- **16 Shortcuts** (Tool Filtering) to easily configure context-friendly setups.
- **23 Observability Resources** and **19 AI-Powered Prompts** to empower proactive agent workflows.

## 🏗️ Scale Infrastructure Seamlessly
- **Code Mode Execution**: An `isolated-vm` sandbox reduces token overhead. This delivers massive cost savings. It includes configurable payload caps and rate limiting.
- **Supported Transports**: Seamlessly switch between `stdio`, `http` (Streamable HTTP `/mcp`), and `sse` (Legacy `/sse`).
- **Authentication**: We support Simple Bearer Tokens or full OAuth 2.1 (RFC 9728/8414) via Keycloak.

## 🔄 Review Recent Enhancements
- `fix(security)`: allow mask data alias validation at MCP boundary.
- `docs(tests)`: strengthen anti-hallucination guardrails across coordinator workflows (list_dir requirements, task.md checklist).
- `fix(core)`: add conditional update aliases for data and conditions.
- `fix(security)`: require at least one filter for audit tool to prevent payload bloat.
- `fix(optimization)`: allow database-wide index audit in indexRecommendation by removing empty payload validation.
- `test(http)`: streamable and http transport tests added.

## 🛡️ Enforce Robust Security
- **Dual-Schema Validation Pattern**: Tools use a Base schema for visibility. They use a Derived schema for parsing. This supports aliases without breaking JSON Schema. Integrates Standard Schema interfaces via Zod's safe parsing patterns to strictly enforce tool boundaries. This robustly rejects invalid or hallucinated payloads at the MCP boundary, ensuring predictable AI agent execution.
