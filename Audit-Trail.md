# Audit Trail

[![Tools](https://img.shields.io/badge/Tools-241-blue?style=for-the-badge)](#)
[![Resources](https://img.shields.io/badge/Resources-23-green?style=for-the-badge)](#)
[![Prompts](https://img.shields.io/badge/Prompts-19-purple?style=for-the-badge)](#)
<br>
[![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-red?style=for-the-badge)](#)
[![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)](#)
## 🚀 Value Proposition

Ensure total database compliance and security tracking without sacrificing performance. `mysql-mcp`'s Audit Trail tools empower your AI to seamlessly list, restore, and diff schema snapshots over time. Track database drift instantly, enforce SOC2/HIPAA compliance, and safely simulate disaster recovery with dry-run capabilities.
| Tool                         | Scope   | Parameters                                           | Description                                   |
| ---------------------------- | ------- | ---------------------------------------------------- | --------------------------------------------- |
| `mysql_audit_search`         | Read    | `limit`, `offset`, `filters`                         | Search and filter system audit logs           |
| `mysql_audit_list_backups`   | Read    | (None)                                               | List available snapshots                      |
| `mysql_audit_restore_backup` | Admin   | `backupId`, `dryRun`                                 | Restore a snapshot                            |
| `mysql_audit_diff_backup`    | Read    | `backupId`                                           | Diff a snapshot                               |

- **[Resources](Resources)** — `mysql://audit-log` resource details
- **[Code Mode](Code-Mode)** — Admin scope requirements and native isolated-vm sandbox
- **[Tools](Tools)** — Full tool list with scope groups
