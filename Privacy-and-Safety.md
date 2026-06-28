# Privacy and Safety

AgentOps Workbench is designed for local post-hoc review.

## Defaults

- Local SQLite database: `.agentops/agentops.db`
- Raw payload storage: disabled by default
- Raw payload hashing: enabled by default
- Redaction before storage: enabled by default
- Public fixtures: synthetic
- `.agentops/`, `.agents/`, databases, and env files: ignored by git

## Public-Readiness Scan

```bash
./bin/agentops scan-publication
```

This is a baseline guardrail. It does not replace dedicated secret scanning.

## Repository Protections

- `main` branch protection enabled
- Required checks: `Test`, `GitGuardian Security Checks`
- GitHub secret scanning enabled
- Push protection enabled
- Dependabot security updates enabled

Canonical repo docs:

- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/PUBLICATION_AND_PRIVACY.md
- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/releases/v0.1.0-readiness-result.md
