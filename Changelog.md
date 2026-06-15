# Wiki Changelog

## 2026-06-15: Exhaustive Wiki Documentation Audit

Wiki synchronized with the main repository following an exhaustive documentation audit against the `doc-audit.md` standards:

- **Configuration**: Added missing CLI flags (`--transport`, `-o`, `--version`, `--help`) and corrected OAuth version reference in environment variables.
- Verified exact module tree structure in `Home.md`.
- Verified Tool Reference parameters, categories (28), and tools (241) against source code.
- Confirmed `Code-Mode.md` accuracy regarding TypeScript Type Injection and `.schema()` introspection capabilities.
- Verified all 19 Wiki Markdown pages are properly linked in `_Sidebar.md`.

## 2026-06-15: Resource Documentation Audit

- **Resources**: Restored documentation for dynamically-injected resources (`mysql://metrics`, `mysql://audit`, `mysql://help`). Updated total resource counts across the wiki from 19 resources to 22 categories (50 endpoints).
- **Code-Mode**: Added cross-reference to `mysql://help` resource for dynamic API discovery.
## 2026-06-15: Wiki Documentation Parity Sync (Doc Audit)

Wiki synchronized with the main repository following an exhaustive wiki documentation audit:

- **Configuration**: Added `MCP_AUTH_TOKEN` to the Available Variables table to match the CLI help.
- **Tool-Filtering**: Corrected the `admin` tool group count from 8 to 9 to match actual implementation.

## 2026-06-14: Exhaustive Wiki Documentation Audit

Wiki synchronized with the main repository following an exhaustive wiki documentation audit:

- **Configuration**: Added CLI Flags table and missing environment variables.
- **Home**: Added Architecture / Module Tree to accurately reflect the `src/` layout.
- **Code-Mode**: Documented TypeScript Type Injection and runtime `.schema()` introspection.

## 2026-06-14: Structural Doc Audit

- Renamed `test-server/Tool-Reference.md` to lowercase `test-server/tool-reference.md`
- Updated `copilot-instructions.md` with explicit `gh copilot` directive
- Updated `.env.example` placeholders

## 2026-06-14: Exhaustive Documentation Parity Sync (Doc Audit)

Wiki completely synchronized with the repository changes after an exhaustive wiki audit to ensure perfect alignment with `mysql-mcp` v3.2.2:

- **Installation**: Updated MCP protocol version to `2024-11-05` to match official standards.
- **Configuration**: Added 14 missing environment variables including proxy, router, shell, and oauth variables to the Environment Variables table.
- **Home**: Updated `Admin` tool count from 8 to 9 to match actual implementation.
- **Code-Mode**: Added missing `introspection`, `migration`, and `vector` groups to the Code Mode API Reference table.
- **Tool-Reference**: Sync'd wiki `Tool-Reference.md` directly from auto-generated `test-server/tool-reference.md`.
- **Tool-Filtering**: Added missing `vector` group to the Tool Groups table.
- **Audit-Trail**: Fixed broken link to `Resources` page.
- **MCP-Inspector**: Corrected `starter` tools count to 43 and `dba-monitor` tools count to 43.

## 2026-06-12: Documentation Parity Sync (Doc Audit)

Wiki synchronized with the repository changes to reflect the new Meta-Group filtering shortcuts:

- Updated `Tool-Filtering.md` to list the newly split shortcuts (`dev-analytics`, `ai-data-nosql`, `ai-search`, `base-relational`, etc.) and ensure all meta-groups conform to the < 50 tool limit.
- Fixed outdated mentions of "27 tool groups" in `Performance-Tuning.md` and `Tool-Filtering.md` to properly state 28 groups.
- Updated `Resources.md` to properly state 19 resources and added the missing `mysql://metrics` row.

## 2026-06-10: Documentation Parity Sync (Vector Integration)

Wiki synchronized with the repository changes to reflect the addition of the Vector tools:

- Updated all "230 tools" references to **241 tools** and "27 categories" to **28 categories**.
- Synced the `Tool-Reference.md` file to list the 11 new vector operations.

## 2026-06-08: Documentation Parity Sync (Metrics Update)

Wiki synchronized with the latest repository changes following the observability metrics update:

### Tool and Resource Count Corrections
- Updated all "229 tools" references to **230 tools** across `Code-Mode.md`, `Home.md`, `MCP-Inspector.md`, `Prompts.md`, `Resources.md`, `Tool-Filtering.md`, and `Tool-Reference.md` to account for the new admin tools.
- Updated `core` and `admin` group tool counts, and adjusted shortcut counts.
- Added `mysql://metrics` resource.
## 2026-06-08: Documentation Parity Sync (Doc Audit)

Wiki synchronized with the latest repository changes following a documentation audit:

### Tool and Resource Count Corrections
- Updated all "224 tools" references to **225 tools** across `Code-Mode.md`, `Home.md`, `MCP-Inspector.md`, `Prompts.md`, `Resources.md`, `Tool-Filtering.md`, and `Tool-Reference.md` to account for the recently added `mysql_server_config` tool.
- Updated "18 resources" references to **19 resources** in `Home.md` and `MCP-Inspector.md` to reflect the current observability resources available.


## 2026-05-23: Documentation Parity Sync (Security Hardening + Doc Audit)

Wiki synchronized with the latest repository changes:

### Code Mode Security Hardening
- Updated [[Code-Mode]] security section with fleet-standard sandbox protections: V8 `codeGeneration` restrictions, frozen prototypes, `Proxy` constructor nullification, RPC allowlist validation, 18 blocked patterns (up from 6 documented), and streaming egress boundary enforcement (`CODE_MODE_MAX_RESULT_SIZE`)
- Updated all "25 tool groups" references to **27 tool groups** across Code-Mode, Home, and Tool-Filtering pages

### Tool Group Count Corrections
- Fixed stale counts in [[Home]] and [[Tool-Filtering]]: `performance` (8→11), `admin` (6→7), `backup` (4→7), `stats` (8→20)
- Added missing `introspection` (6 tools) and `migration` (6 tools) group rows to all tables

### Shortcut Count Corrections
- Fixed stale shortcut counts in [[Tool-Filtering]]: `dev-power` (47→63), `ai-spatial` (44→59), `dba-monitor` (36→39), `dba-manage` (34→38), `base-core` (49→50), `base-advanced` (41→53)
- Updated "Starter + Performance" example from 47→50 tools

### Configuration
- Added `CODE_MODE_MAX_RESULT_SIZE` env var to [[Configuration]] Performance Tuning Variables table

## 2026-05-05: Documentation Parity Sync for v3.1.0

The `mysql-mcp.wiki` documentation has been thoroughly audited and synchronized to align exactly with the latest `v3.1.0` repository source of truth.

## 2026-05-05: Documentation Parity Sync for v3.0.2

The `mysql-mcp.wiki` documentation has been thoroughly audited and synchronized to align exactly with the latest `v3.0.2` repository source of truth.

### Key Documentation Changes
- **Tool Count Accuracy**: Replaced all remaining occurrences of the generalized `230+` tool count with the exact figure of **225** tools to reflect the precise state of the 25 tool groups.
- **Tool-Filtering Updates**: 
  - Added the newly integrated `dba-schema` meta-group shortcut (32 tools) to the Shortcuts table.
  - Corrected the `stats` group tool count from 8 to 20.
  - Added the `introspection` (6 tools) and `migration` (6 tools) groups to the comprehensive Tool Groups listing table, accurately reflecting the fully partitioned groups.


## [June 9, 2026]

### Documentation
- Performed comprehensive documentation audit, syncing tool counts (230) and adding `mysql_audit_search` to Tool Reference.

