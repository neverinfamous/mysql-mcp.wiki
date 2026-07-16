# Secure Your Audit Trail

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-red?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> Enforce rigorous compliance and detailed system visibility. mysql-mcp delivers enterprise-grade database operations reinforced by comprehensive audit trails, ensuring every action is securely recorded within strict zero-trust execution boundaries. [Read the full value proposition](Home).

## ⚙️ Configuration

Secure your data governance with uncompromised compliance. Activate enterprise-grade monitoring to capture comprehensive, pre-mutation snapshots and maintain detailed system visibility, ensuring complete accountability.

Configure by passing the following flags during server initialization:

- `--audit-log <path>`: Enables the audit log and specifies the file path (e.g., `--audit-log /var/log/mcp-audit.jsonl`).
- `--audit-backup`: Enables pre-mutation snapshots for DDL changes.
- `--audit-reads`: Includes read-scope tool calls (like SELECTs) in the audit log.
- `--audit-redact`: Automatically redacts sensitive parameters from the JSONL output.
- `--audit-log-max-size`: Maximum size for the audit log file (reaching this maximum triggers automatic log rotation).
- `--audit-backup-data`: Includes sample data in pre-mutation snapshots.
- `--audit-backup-max-size`: Maximum table size in bytes for data capture.

See the [Configuration](Configuration) guide for all audit options, including sizes and redaction rules.

- **[Resources](Resources)** — `mysql://audit-log` resource details
- **[Code Mode](Code-Mode)** — Admin scope requirements and native isolated-vm sandbox
- **[Tools](Tools)** — Full tool list with scope groups
