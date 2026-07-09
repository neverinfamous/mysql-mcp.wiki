# Strict Boundary Validation: Schema Definitions

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
mysql-mcp establishes a strict, zero-trust boundary. Every input parameter is deterministically validated before execution, ensuring secure and reliable LLM workflows. [Read the full value proposition](Home).

## Robust Schema Validation

Schema validation is treated as a strict data boundary. Every input parameter is strictly validated, ensuring reliable workflows.

## Strict Zero-Trust Boundary Controls

These schemas are strictly enforced at the MCP boundary for secure integrations:

1. **Strict Error Responses**: Failing tools return structured error responses. Errors extend `MySQLMcpError` and use `formatHandlerError()`. This empowers autonomous workflows. The schema is:
   `{ success: false, error: string, code: string, category: string, suggestion: string, recoverable: boolean }`
2. **Deterministic Table Queries**: Table queries return `{ exists: false, table: string }` for missing tables. This enables graceful fallback handling in AI workflows.
3. **Sandboxed File Operations**: File interactions are bounded using `ALLOWED_IO_ROOTS`. This prevents directory traversal and ensures isolated, secure execution.
4. **Standard Schema Interoperability**: Tools use Zod's Standard Schema implementation. This supports aliases and type coercion while preserving JSON Schema compatibility.
5. **Static Schemas**: All schemas must be defined statically as constants at the module level.
6. **Environment Validation**: Enforce the validation of `process.env` at startup using Zod.

## Seamless, Type-Safe Integrations

See the repository source for Zod schemas (`src/adapters/mysql/schemas/`). It is recommended to use Zod's `.safeParse(input)` to handle validation errors gracefully without exceptions.

For runtime schema introspection, see the [Code Mode](Code-Mode) documentation. It lets you discover API parameters programmatically using the `.schema()` introspection method.
