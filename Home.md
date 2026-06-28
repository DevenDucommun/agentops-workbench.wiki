# AgentOps Workbench

AgentOps Workbench is a local observability and audit tool for AI coding-agent runs.

It ingests post-hoc session artifacts, stores normalized events in local SQLite, flags risk/evidence signals, and generates Markdown reports for developers and reviewers.

## Current Status

- Public release: `v0.6.0`
- Current `main`: includes CLI inspection, sanitized Claude/Codex export adapter work, native Codex exec ingestion, native Claude Code stream ingestion, usage metadata, dashboard filtering/tool mapping, dashboard Markdown report export, stronger evidence-claim checks, release archive smoke automation, and package dry-run smoke
- Runtime model: local CLI, local SQLite, stdout reports, local dashboard
- Native Codex `codex exec --json` ingestion: implemented
- Native Claude Code `stream-json` ingestion: implemented

## Start Here

- [[CLI]]
- [[Adapters]]
- [[Privacy-and-Safety]]
- [[Roadmap|Roadmap to 1.0]]
- [[Packaging]]

## Repository

- Repo: https://github.com/DevenDucommun/agentops-workbench
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v0.6.0
- README: https://github.com/DevenDucommun/agentops-workbench#readme
