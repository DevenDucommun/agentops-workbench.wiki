# Roadmap After 1.0

Canonical repo doc: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/ROADMAP_POST_1_0.md

## Direction

AgentOps Workbench stays local-first and repo-aware. The post-1.0 roadmap
focuses on:

- real capture integrations where agent work already happens
- decision-quality reports and dashboard views
- distribution and CI paths that make adoption simple

## Milestones

### v1.1.0: Real Capture Integrations

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/9
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/48

Targets:

- `agentops capture codex`
- `agentops capture claude`
- safe Codex and Claude Code hook templates
- capture docs and unsupported-shape diagnostics

### v1.2.0: Decision Dashboard

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/10
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/49

Targets:

- merge-readiness summary
- claim-vs-evidence matrix
- risk severity drilldown
- run comparison
- dashboard evidence exports

### v1.3.0: Quality Gates And PR Workflow

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/11
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/50

Targets:

- configurable quality gates
- `agentops gate --session latest`
- repo-aware gate output
- PR/CI workflow docs
- machine-readable gate JSON

### v1.4.0: Distribution And Adoption

- Milestone: https://github.com/DevenDucommun/agentops-workbench/milestone/12
- Tracking issue: https://github.com/DevenDucommun/agentops-workbench/issues/51

Targets:

- npm/source distribution decision
- Windows support decision
- under-five-minute demo path
- synthetic demo artifacts
- Bun standalone feasibility review

## Non-Goals

- reading private PAI memory stores
- publishing raw transcripts as fixtures
- uploading local session data by default
- parsing undocumented private transcript files as stable functionality
- replacing full observability platforms
