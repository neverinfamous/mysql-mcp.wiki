# 🛡️ Secure Your Audit Trail

![Tools](https://img.shields.io/badge/Tools-200%2B-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 💎 Value Proposition

MySQL MCP is a production-ready integration engineered for AI agents. It minimizes LLM token consumption by up to 90% via sandboxed Code Mode. It scales reliably through built-in connection pooling. It secures database access using strict OAuth 2.1 validation.

*Monitor, diff, and rollback agent mutations in real-time to prevent production impact. Ensure compliance and security tracking without sacrificing performance. You can list, restore, and diff schema snapshots over time.*
| Tool                         | Scope   | Parameters                                           | Description                                   |
| ---------------------------- | ------- | ---------------------------------------------------- | --------------------------------------------- |
| `mysql_audit_search`         | Read    | `limit`, `offset`, `filters`                         | Search and filter system audit logs           |
| `mysql_audit_list_backups`   | Read    | (None)                                               | List available snapshots                      |
| `mysql_audit_restore_backup` | Admin   | `backupId`, `dryRun`                                 | Restore a snapshot                            |
| `mysql_audit_diff_backup`    | Read    | `backupId`                                           | Diff a snapshot                               |

## ⚙️ Configuration

Activate the Audit Trail by passing appropriate flags when starting `mysql-mcp`:

- `--audit-log <path>`: Enables the audit log and specifies the file path (e.g., `--audit-log /var/log/mcp-audit.jsonl`).
- `--audit-backup`: Enables pre-mutation snapshots for DDL changes.
- `--audit-reads`: Includes read-scope tool calls (like SELECTs) in the audit log.
- `--audit-redact`: Automatically redacts sensitive parameters from the JSONL output.
- `--audit-log-max-size`: Maximum size for the audit log file.
- `--audit-backup-data`: Includes sample data in pre-mutation snapshots.
- `--audit-backup-max-size`: Maximum table size in bytes for data capture.

See the [Configuration](Configuration) guide for all audit options, including sizes and redaction rules.

- **[Resources](Resources)** — `mysql://audit-log` resource details
- **[Code Mode](Code-Mode)** — Admin scope requirements and native isolated-vm sandbox
- **[Tools](Tools)** — Full tool list with scope groups
