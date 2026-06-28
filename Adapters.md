# Adapters

AgentOps uses adapters to normalize source artifacts into the shared `agentops.event.v1` JSONL schema.

The implemented adapter identifiers are stable in `v1.0.0`.

## Implemented

- `agentops-jsonl`: canonical AgentOps JSONL
- `pai-export-jsonl`: sanitized PAI/KAI-style AgentOps JSONL export
- `claude-code-jsonl`: sanitized Claude Code AgentOps JSONL export
- `claude-code-stream-json`: native `claude -p --output-format stream-json` JSONL stream
- `codex-jsonl`: sanitized Codex AgentOps JSONL export
- `codex-exec-jsonl`: native `codex exec --json` JSONL stream

## Important Boundary

Claude Code supports both sanitized exports and native `stream-json` captures.
Codex supports both sanitized exports and native `codex exec --json` captures.

Raw Claude Code transcript-file parsing remains out of scope.

Current research recommendation:

- Codex native target: `codex exec --json` captured JSONL. Status: implemented.
- Claude Code native target: synthetic `claude -p --output-format stream-json --verbose` captured JSONL. Status: implemented.
- Hook-based capture stays future work because it requires user trust review and active instrumentation.
- Raw local transcript-file parsing stays experimental until synthetic fixtures and redaction checks prove it is safe.

## Inspect Detection

```bash
./bin/agentops adapters
./bin/agentops adapters --input ./fixtures/claude-code-stream-session.jsonl
./bin/agentops adapters --input ./fixtures/codex-session.jsonl
./bin/agentops adapters --input ./fixtures/codex-exec-session.jsonl
```

Canonical repo docs:

- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/ADAPTER_STRATEGY.md
- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/NATIVE_ADAPTER_RESEARCH.md
- https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/EVENT_SCHEMA.md
