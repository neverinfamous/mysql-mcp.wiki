# Secure Your Audit Trail

![Tools](https://img.shields.io/badge/Tools-Extensive-blue?style=for-the-badge)
![Resources](https://img.shields.io/badge/Resources-Available-green?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-Available-purple?style=for-the-badge)
<br>
![OAuth](https://img.shields.io/badge/OAuth-blue?style=for-the-badge)
![Code Mode](https://img.shields.io/badge/Code-Mode-orange?style=for-the-badge)
> **Value Proposition**
> **Automate compliance workflows and enforce strict data governance with comprehensive audit tracking. Capture pre-mutation snapshots to ensure comprehensive visibility into agent actions, seamlessly bridging AI autonomy with rigorous organizational security requirements.**

## ⚙️ Automate Compliance & Governance

Deliver uncompromising data governance and streamline compliance workflows with our robust, automated audit tracking. Ensure complete operational visibility across all AI database interactions by capturing granular pre-mutation snapshots—empowering autonomous agents without sacrificing enterprise security.

Configure by passing the following flags during server initialization:

- `--audit-log <path>`: Enables the audit log and specifies the file path (e.g., `--audit-log /var/log/mcp-audit.jsonl`).
- `--audit-backup`: Enables pre-mutation snapshots for DML changes.
- `--audit-reads`: Includes read-scope tool calls (like SELECTs) in the audit log.
- `--audit-redact`: Automatically redacts sensitive parameters from the JSONL output.
- `--audit-log-max-size`: Maximum size for the audit log file. Reaching this maximum triggers automatic log rotation.
- `--audit-backup-data`: Includes the original row data in pre-mutation snapshots.
- `--audit-backup-max-size`: Maximum table size in bytes for data capture.

See the [Configuration](Configuration) guide for all audit options, including size limits and the redaction toggle.

- **[Resources](Resources)** — `mysql://audit` resource details
- **[Code Mode](Code-Mode)** — Native V8 isolate
- **[Tools](Tools)** — Full tool list with scope groups
