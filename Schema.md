# Bulletproof AI Orchestration: Schema Validation

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition

*Secure your AI integrations.* We enforce strict Zod 4 validation at every I/O boundary. Our architecture provides deterministic payloads, minimizing raw exceptions and supporting resilient agent workflows.

- **Safe Parsing**: Always use Zod 4's `.safeParse(input)` instead of `.parse()` at I/O boundaries to avoid throwing exceptions and to gracefully handle invalid inputs.

## Engineered for Autonomous Reliability: Our Zero-Trust Data Boundary intercepts, coerces, and corrects LLM hallucinations at the I/O edge...

We frame Zod validation as a **Zero-Trust Data Boundary**. Every parameter entering the system is strictly validated. Furthermore, `z.coerce` is used extensively to coerce common LLM hallucinations (such as passing strings for booleans or numbers) into the correct types, ensuring deterministic and resilient workflows.

## Enforce Reliability: Enterprise Validation Rules

To provide a secure and robust integration experience, we strictly enforce the following schemas at the MCP boundary:

1. **Strict Error Responses**: All tools are guaranteed to return a structured error response upon failure. All errors extend `MySQLMcpError` (9 categories) and return enriched `ErrorResponse` via `formatHandlerError()`. Our resilient design ensures you will never encounter raw, unhandled exceptions, empowering self-healing autonomous workflows. The schema is:
   `{ success: false, error: string, code: string, category: string, suggestion: string, recoverable: boolean }`
2. **Deterministic Table Queries**: Tools that query tables will return `{ exists: false, table: string }` if the table does not exist, enabling graceful fallback handling in your LLM workflows.
3. **Sandboxed File Operations**: File system interactions are strictly bounded by `ALLOWED_IO_ROOTS` to prevent directory traversal and ensure isolated, secure execution.
4. **Standard Schema Interoperability Pattern**: Tools leverage Zod 4's native Standard Schema implementation to seamlessly support sophisticated aliases and advanced type coercion without breaking standard JSON Schema generation.

## Build with Confidence: Integration Guide

Please refer to the repository source for Zod schemas (`src/adapters/mysql/schemas/`). We highly recommend using Zod 4's `.safeParse(input)` when building custom MCP tool execution handlers or client integrations to handle validation errors gracefully without throwing exceptions.

For runtime schema introspection, see the [Code Mode](Code-Mode) documentation, which allows you to programmatically discover API parameters and return types using the `.schema()` introspection method.
