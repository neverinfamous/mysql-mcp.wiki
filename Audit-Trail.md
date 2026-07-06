# Enterprise Security & Audit Trail

![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)
<br>
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
## 🚀 Value Proposition

- **Forge unshakeable trust with zero-trust, dry-runnable visibility and immutable AI forensics.**
- **Track database drift instantly.**
- **Enforce SOC2, HIPAA, and GDPR compliance with built-in redaction.**
- **Safely simulate disaster recovery with dry-run capabilities.**

*Transform your database into a zero-trust environment with immutable AI forensics. Monitor, diff, and rollback agent mutations in real-time before they impact production. Ensure total database compliance and security tracking without sacrificing performance. `mysql-mcp`'s Audit Trail tools empower your AI to seamlessly list, restore, and diff schema snapshots over time.*
| Tool                         | Scope   | Parameters                                           | Description                                   |
| ---------------------------- | ------- | ---------------------------------------------------- | --------------------------------------------- |
| `mysql_audit_search`         | Read    | `limit`, `offset`, `filters`                         | Search and filter system audit logs           |
| `mysql_audit_list_backups`   | Read    | (None)                                               | List available snapshots                      |
| `mysql_audit_restore_backup` | Admin   | `backupId`, `dryRun`                                 | Restore a snapshot                            |
| `mysql_audit_diff_backup`    | Read    | `backupId`                                           | Diff a snapshot                               |

## ⚙️ Configuration

To activate the Audit Trail on your server, you must pass the appropriate flags when starting `mysql-mcp`:

- `--audit-log <path>`: Enables the audit log and specifies the file path (e.g., `--audit-log /var/log/mcp-audit.jsonl`).
- `--audit-backup`: Enables pre-mutation snapshots for DDL changes.
- `--audit-reads`: Includes read-scope tool calls (like SELECTs) in the audit log.
- `--audit-redact`: Automatically redacts sensitive parameters from the JSONL output.
- `--audit-log-max-size`: Maximum size for the audit log file.
- `--audit-backup-data`: Includes sample data in pre-mutation snapshots.
- `--audit-backup-max-size`: Maximum table size in bytes for data capture.

For a complete list of audit configuration options (including max file sizes and redaction rules), please refer to the [Configuration](Configuration) guide.

- **[Resources](Resources)** — `mysql://audit-log` resource details
- **[Code Mode](Code-Mode)** — Admin scope requirements and native isolated-vm sandbox
- **[Tools](Tools)** — Full tool list with scope groups
