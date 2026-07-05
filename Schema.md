# Schema

Our **Enterprise-grade** system leverages **Zod 4**, the industry-standard validation library, to provide robust, type-safe boundaries. Zod 4 fully implements the **Standard Schema** specification, guaranteeing seamless interoperability across modern frameworks and ensuring maximum reliability for all inputs. We also enforce a **Dual-Schema Pattern** for bulletproof validation at both the input and output boundaries.

Please refer to the repository source for Zod schemas (`src/adapters/mysql/schemas/`). We highly recommend using `schema.safeParse()` when building custom MCP tool execution handlers or client integrations to handle validation errors gracefully without throwing exceptions.

For runtime schema introspection, see the [Code Mode](Code-Mode) documentation, which allows you to programmatically discover API parameters and return types using the `.schema()` introspection method.
