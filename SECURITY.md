# Security Policy

## Reporting a Vulnerability

Do not open public issues or pull requests for security vulnerabilities.

Use GitHub Private Vulnerability Reporting (**Security → Advisories → Report a vulnerability**) on the affected repository under `suyori-project`, including the affected version or commit, reproduction steps, and impact summary.

## Security Defaults

- Secrets are supplied via mounted files or environment references and are never committed or logged.
- External network traffic uses verified TLS by default.
- Operational diagnostics are read-only and can be isolated onto a separate internal port.
