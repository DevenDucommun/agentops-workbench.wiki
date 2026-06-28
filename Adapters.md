# Adapters

AgentOps uses adapters to normalize source artifacts into the shared `agentops.event.v1` JSONL schema.

## Implemented

- `agentops-jsonl`: canonical AgentOps JSONL
- `pai-export-jsonl`: sanitized PAI/KAI-style AgentOps JSONL export
- `claude-code-jsonl`: sanitized Claude Code AgentOps JSONL export
- `codex-jsonl`: sanitized Codex AgentOps JSONL export

## Important Boundary

Claude Code and Codex support currently means normalized, sanitized AgentOps JSONL exports.

Native runtime transcript parsing is planned, but not implemented yet.

## Inspect Detection

```bash
./bin/agentops adapters
./bin/agentops adapters --input ./fixtures/codex-session.jsonl
```

Canonical repo docs:

- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/ADAPTER_STRATEGY.md
- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/EVENT_SCHEMA.md
