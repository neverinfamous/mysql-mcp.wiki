# Token Optimization: Context-Aware Tooling

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> Optimize AI agent efficiency and focus by curating precise, context-aware tool sets. Tailoring capabilities to specific database missions reduces token overhead and streamlines autonomous operations, empowering your AI with enterprise-grade reliability. [Read the full value proposition](Home).

---

## ⚡ Streamlined Provisioning: Recommended Configurations

Filter easily using **whitelist mode** — specify the desired group to disable everything else automatically.

**Recommended Default:**

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--tool-filter",
        "starter"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "user",
        "MYSQL_PASSWORD": "<YOUR_PASSWORD>",
        "MYSQL_DATABASE": "database",
        "REDIS_URL": "redis://localhost:6379",
        "ALLOWED_IO_ROOTS": "/path/to/allowed/dir"
      }
    }
  }
}
```

**Starter + Spatial/GIS:**
```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@neverinfamous/mysql-mcp",
        "--transport",
        "stdio",
        "--tool-filter",
        "starter,+spatial"
      ],
      "env": {
        "MYSQL_HOST": "localhost",
        "MYSQL_PORT": "3306",
        "MYSQL_USER": "user",
        "MYSQL_PASSWORD": "<YOUR_PASSWORD>",
        "MYSQL_DATABASE": "database",
        "REDIS_URL": "redis://localhost:6379",
        "ALLOWED_IO_ROOTS": "/path/to/allowed/dir"
      }
    }
  }
}
```

---

## 🔒 Granular Access Control via Master Filter

> [!NOTE]
> Whitelist presets and Exclusion modes (`-`) cannot be mixed.

1. **Whitelist Mode (Recommended):** Simpler and safer. Start with `+group` or just `group`.
   - `group` → If only a group is specified without a preset, only tools in that group are enabled.
   - `starter` → Enables ONLY starter tools.
   - `starter,+spatial` → Enables starter AND spatial tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-schema` → Enables ALL tools, then removes schema tools.
   - **Warning:** This will exceed tool limits in most IDEs.

**Syntax Reference:**

| Prefix | Target | Example | Effect |
|--------|--------|---------|--------|
| `+` (or none) | Preset | `starter` | **Whitelist Mode:** Enable ONLY this preset |
| (none) | Tool | `mysql_read_query` | **Whitelist Mode:** Enable ONLY this tool |
| `-` | Group | `-admin` | Disable tools in that specific group |
| `+` (or none) | Group | `+spatial` | Add tools from this group |
| `-` | Tool | `-mysql_drop_table` | Disable one specific tool |
| `+` | Tool | `+mysql_explain` | Enable one specific tool |

### 🛠️ Select Custom Tools

List individual tool names (without `+` prefix) to create a fully custom whitelist. This enables only your specified tools:

```bash
# Enable specific tools (whitelist mode)
--tool-filter "mysql_read_query,mysql_write_query,mysql_list_tables"

# Mix tools from different groups
--tool-filter "mysql_read_query,mysql_explain,mysql_json_extract"

# Combine with a shortcut or group
--tool-filter "starter,+mysql_spatial_distance,+mysql_json_diff"
```

This helps automated clients needing minimal capabilities. *Note: Filtering by group does not auto-inject `codemode`. Include it explicitly.*

---

## 📦 Curated Tool Presets

Use meta-groups to instantly load tailored tools for missions. Direct your agent to run the `mysql_tool_index` prompt or use `--help` for the full, current list of shortcuts.

**Prominent Examples:**
- **`starter`**: The recommended default (Core CRUD, JSON, text, and Code Mode). `mysql_execute_code` is natively bundled in this preset; no need to append `+codemode`.
- **`dba-monitor`**: Tailored for operations (Performance, monitoring, sysschema, optimization, and Code Mode).
- **`ai-search`**: Tailored for search agents (Text, fulltext, vector, and Code Mode).

> [!NOTE]
> **\* Note on `dba-monitor`:** While these tools are designed for active agentic troubleshooting, baseline continuous monitoring should be offloaded to the broader observability stack: Prometheus, Grafana, Datadog, and Dozzle. See [Observability & Telemetry](Observability).

---

## 🗂️ Available Tool Groups

If you need fine-grained control, use individual groups. Run `--help` or the `mysql_tool_index` prompt for the complete current mapping.

**Prominent Categories:**
- **Query & Data (`core`, `json`, `text`)**: Foundational read/write capabilities and formatting.
- **Admin & Ops (`admin`, `performance`, `sysschema`)**: Advanced diagnostics and optimization.
- **Ecosystem (`proxysql`, `router`, `cluster`)**: Fleet management and routing capabilities.

---

## 🌐 Explore Related Topics

- [Tools](Tools) - Complete list of all tools
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
