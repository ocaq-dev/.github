# Security Policy

## Reporting a Vulnerability

The Ocaq Dev security team takes every security report seriously.

- **Email:** [support@ocaq.dev](mailto:support@ocaq.dev)
- **Response SLA:** Initial acknowledgment within **24 hours**; triage and remediation plan within **72 hours**.
- **Scope:** All repositories under `github.com/ocaq-dev`, `ocaq.dev`, `*.ocaq.dev`, and Ocaq API services.

Please **do not** open public GitHub issues for undisclosed vulnerabilities, leaked credentials, or access-control bugs.

## Org Security Controls

- Automated secret scanning (Gitleaks), SAST (Semgrep), and dependency and misconfiguration scanning (Trivy) on CI/CD pipelines.
- Dependabot vulnerability alerts and automated security updates enabled organization-wide.
- Protected default branches with mandatory CI checks on public repositories.
