# Roadmap To 1.0

Canonical repo doc: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/ROADMAP.md

## Current Status

- Current public release: `v1.0.0`
- Local CLI ingestion, SQLite storage, session inspection, reports, repo reports, dashboard, public-readiness scan, CI, package/archive smoke, fresh-clone smoke, and release smoke automation are implemented.
- Native Codex `codex exec --json` ingestion is implemented.
- Native Claude Code `stream-json` ingestion is implemented.
- Dashboard Markdown report export and specific evidence-claim checks are implemented.
- PAI/KAI support is post-hoc and artifact-based. AgentOps does not read private PAI memory stores.
- Raw Claude Code transcript-file parsing remains out of scope.

## 1.0 Definition

`v1.0.0` means the local review workflow is stable enough for external users to build habits and lightweight automation around it.

Stable public contracts in 1.0:

- `agentops.event.v1` schema and compatibility policy
- `agentops.export.v1` JSON export
- `agentops.config.v1` local configuration
- supported adapter names and documented input boundaries
- CLI commands for ingest, sessions, inspect, report, repo-report, dashboard check, config validation, and publication scan
- Markdown report structure
- configuration file shape
- SQLite migration behavior
- release validation steps

## Release Ladder

### v0.6.0: Roadmap, Capture, And Evidence Hardening

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/7
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/37
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v0.6.0
- Status: complete

Delivered:

- safe capture guide for Claude Code, Codex, and PAI/KAI-style post-hoc artifacts
- dashboard Markdown report export
- stronger checks for claimed tests, lint, typecheck, or build success without matching command evidence
- risk flags grouped by severity in Markdown reports
- generated-file and retry/loop detector decision documented for v0.7 fixture hardening

### v0.7.0: Adapter, Privacy, And Config Hardening

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/6
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/38
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v0.7.0
- Status: complete

Scope:

- schema-drift diagnostics for native Claude Code and Codex streams
- fixture matrix for partial streams, malformed events, failed commands, permission-denied output, retries, and unsupported shapes
- config validation and suppression guardrails
- stronger redaction fixtures
- large-session performance baseline
- migration tests for older SQLite schemas

### v0.8.0: Export And Standards

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/4
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/40
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v0.8.0
- Status: complete

Scope:

- JSON export for sessions and repo reports
- sanitized hook-envelope JSONL documentation
- refreshed PAI/KAI post-hoc import docs
- OpenTelemetry and GenAI semantic convention mapping notes
- OTLP export spike with keep/defer decision
- import/export compatibility tests

### v0.9.0: Packaging, Dashboard Verification, And Release Automation

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/8
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/41
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v0.9.0
- Status: complete

Scope:

- final npm source-package decision
- align `package.json` `private` with packaging direction
- packed tarball install smoke
- package smoke in CI if stable
- platform coverage decision
- dashboard browser or screenshot smoke
- report golden/snapshot tests
- reusable release checklist template

### v1.0.0: Stable Local Agent Review Tool

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/5
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/39
- Release: https://github.com/DevenDucommun/agentops-workbench/releases/tag/v1.0.0
- Status: complete

Scope:

- schema, CLI, config, report, and adapter compatibility policies
- migration verification from known pre-1.0 database schemas
- finalized supported adapter matrix and unsupported transcript boundaries
- release archive and package sanity checks
- fresh clone demo under five minutes
- final public privacy review
- v1.0.0 release notes defining stable and experimental surfaces

## Beyond 1.0

- See [[Roadmap-After-1.0]] for the active post-1.0 plan.
- Canonical repo doc: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/ROADMAP_POST_1_0.md

Planned milestones:

- `v1.1.0`: real capture integrations
- `v1.2.0`: decision dashboard
- `v1.3.0`: quality gates and PR workflow
- `v1.4.0`: distribution and adoption

Still deferred:

- hosted service or team account model
- multi-user auth
- LLM-as-judge scoring
- live agent control
- direct private memory-store ingestion
- raw Claude Code transcript-file parsing
- deep trace visualization comparable to a full observability platform
