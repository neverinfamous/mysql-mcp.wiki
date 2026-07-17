# Token Optimization: Context-Aware Tooling

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)

> **Value Proposition**
> Maximize AI agent efficiency and drastically reduce token overhead through intelligent, context-aware tool filtering. [Read the full value proposition](Home).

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

**Docker Default:**

```json
{
  "mcpServers": {
    "mysql-mcp": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "MYSQL_HOST=host.docker.internal",
        "-e",
        "MYSQL_USER=user",
        "-e",
        "MYSQL_PASSWORD=<YOUR_PASSWORD>",
        "-e",
        "MYSQL_DATABASE=database",
        "-e",
        "REDIS_URL=redis://host.docker.internal:6379",
        "writenotenow/mysql-mcp:latest",
        "--transport",
        "stdio",
        "--tool-filter",
        "starter"
      ]
    }
  }
}
```

---

## 🔒 Granular Access Control via Master Filter

> [!NOTE]
> Exclusions (`-`) CAN be combined with whitelists/presets to exclude specific tools from a broader group.

1. **Whitelist Mode (Recommended):** Simpler and safer. Start with just a preset or standalone `group`.
   - `group` → If only a group is specified without a preset, only tools in that group are enabled.
   - `starter` → Enables ONLY starter tools.
   - `starter,+spatial` → Enables starter AND spatial tools.

2. **Legacy/Exclusion Mode:** Start with `-group`.
   - `-schema` → Enables ALL tools, then removes schema tools.
   - **Warning:** This will exceed tool limits in most IDEs.

**Syntax Reference:**

| Prefix | Target | Example | Effect |
|--------|--------|---------|--------|
| `+` (or none) | Preset | `starter` | **Base Preset:** Enable ONLY this preset as the foundation |
| (none) | Tool | `mysql_read_query` | **Whitelist Mode:** Enable ONLY this tool |
| `-` | Group | `-admin` | Disable tools in that specific group |
| (none) | Group | `spatial` | **Strict Whitelist:** Enable ONLY tools in this group (when used in isolation) |
| `+` | Group | `+spatial` | **Additive Inclusion:** Append tools from this group to the active selection |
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
--tool-filter "starter,+mysql_explain_analyze,+mysql_slow_queries"
```

This helps automated clients needing minimal capabilities. *Note: Filtering by group auto-injects `codemode` unless explicitly excluded.*

---

## 📦 Curated Tool Presets

Use meta-groups to instantly load tailored tools for missions. Direct your agent to run the `mysql_tool_index` prompt or use `--help` for the full, current list of shortcuts.

**Prominent Examples:**
- **`starter`**: The recommended default (Core CRUD, transactions, JSON, text, and Code Mode).
- **`dba-monitor`**: Tailored for operations (Core CRUD, performance, monitoring, sysschema, optimization, and Code Mode).
- **`ai-search`**: Tailored for search agents (Core CRUD, text, fulltext, vector, and Code Mode).

> [!NOTE]
> **\* Note on `dba-monitor`:** While these tools are designed for active agentic troubleshooting, baseline continuous monitoring should be offloaded to the broader observability stack: Prometheus, Grafana, Datadog, and Dozzle. See [Observability & Telemetry](Observability).

---

## 🗂️ Available Tool Groups

If you need fine-grained control, use individual groups. Run `--help` or the `mysql_tool_index` prompt for the complete current mapping.

**Prominent Categories:**
- **Query & Data (`core`, `json`, `text`)**: Foundational read/write capabilities and formatting.
- **Admin & Ops (`admin`, `performance`, `sysschema`)**: Advanced diagnostics and optimization.
- **Ecosystem (`proxysql`, `router`, `cluster`)**: Fleet management and routing capabilities.

> [!NOTE]
> `sysschema` and `cluster` are both tool groups for active diagnosis and resource URIs for passive telemetry. Ensure you are using the correct context (tool vs. resource) in your workflows.

---

## 🌐 Explore Related Topics

- [Tools](Tools) - Complete list of all tools
- [Code Mode](Code-Mode) - Code Mode API documentation
- [Configuration](Configuration) - MCP client configuration
