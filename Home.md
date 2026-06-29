# AgentOps Workbench

AgentOps Workbench is a local observability and audit tool for AI coding-agent runs.

It ingests post-hoc session artifacts, stores normalized events in local SQLite, flags risk/evidence signals, and generates Markdown reports for developers and reviewers.

## Current Status

- Public release: `v1.0.0`
- Current `main`: stable local review workflow with documented compatibility for schemas, adapters, CLI commands, config, reports, exports, migrations, privacy defaults, and release smoke coverage
- Runtime model: local CLI, local SQLite, stdout reports, local dashboard
- Native Codex `codex exec --json` ingestion: implemented
- Native Claude Code `stream-json` ingestion: implemented

## Start Here

- [[CLI]]
- [[Adapters]]
- [[Privacy-and-Safety]]
- [[Roadmap|Roadmap to 1.0]]
- [[Roadmap-After-1.0]]
- [[Packaging]]

## Repository

- Repo: https://github.com/DevenDucommun/agentops-workbench
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v1.0.0
- Compatibility: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/COMPATIBILITY.md
- README: https://github.com/DevenDucommun/agentops-workbench#readme
