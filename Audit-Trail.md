# Audit Trail

[![npm version](https://img.shields.io/npm/v/@neverinfamous/mysql-mcp.svg)](https://npmjs.org/package/@neverinfamous/mysql-mcp) [![License](https://img.shields.io/npm/l/@neverinfamous/mysql-mcp.svg)](https://github.com/neverinfamous/mysql-mcp/blob/main/LICENSE) [![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)  
[![Model Context Protocol](https://img.shields.io/badge/MCP-Protocol-purple.svg)](https://modelcontextprotocol.io/) [![Docker Support](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)

## 🚀 Value Proposition

Ensure total database compliance and security tracking without sacrificing performance. `mysql-mcp`'s Audit Trail tools empower your AI to seamlessly list, restore, and diff schema snapshots over time. Track database drift instantly, enforce SOC2/HIPAA compliance, and safely simulate disaster recovery with dry-run capabilities.
| Tool                         | Scope   | Parameters                                           | Description                                   |
| ---------------------------- | ------- | ---------------------------------------------------- | --------------------------------------------- |
| `mysql_audit_search`         | Read    | `limit`, `offset`, `filters`                         | Search and filter system audit logs           |
| `mysql_audit_list_backups`   | Read    | (None)                                               | List available snapshots                      |
| `mysql_audit_restore_backup` | Admin   | `backupId`, `dryRun`                                 | Restore a snapshot                            |
| `mysql_audit_diff_backup`    | Read    | `backupId`                                           | Diff a snapshot                               |

- **[Resources](Resources)** — `mysql://audit` resource details
- **[Code Mode](Code-Mode)** — Admin scope requirements and native isolated-vm sandbox
- **[Tools](Tools)** — Full tool list with scope groups
