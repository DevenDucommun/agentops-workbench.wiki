# CLI

AgentOps Workbench is local-first. Commands read session artifacts from disk, store normalized data in SQLite, and write reports to stdout.

## Quickstart

```bash
git clone https://github.com/DevenDucommun/agentops-workbench.git
cd agentops-workbench
bun install --frozen-lockfile
./bin/agentops ingest ./fixtures/sample-session.jsonl
./bin/agentops sessions
./bin/agentops inspect --session latest
./bin/agentops report --session latest > report.md
./bin/agentops dashboard
```

## Common Commands

```bash
./bin/agentops adapters
./bin/agentops adapters --input ./fixtures/claude-code-stream-session.jsonl
./bin/agentops adapters --input ./fixtures/codex-session.jsonl
./bin/agentops adapters --input ./fixtures/codex-exec-session.jsonl
./bin/agentops ingest ./fixtures/sample-session.jsonl
./bin/agentops ingest ./fixtures/claude-code-stream-session.jsonl
./bin/agentops ingest ./fixtures/codex-exec-session.jsonl
./bin/agentops sessions
./bin/agentops inspect --session latest
./bin/agentops report --session latest > report.md
./bin/agentops export --session latest --format json > agentops-session.json
./bin/agentops export --session latest --format json --scope repo > agentops-repo.json
./bin/agentops repo-report --session latest > repo-report.md
./bin/agentops repo-report --session latest --format github > pr-comment.md
./bin/agentops config --check
./bin/agentops dashboard --check
./bin/agentops scan-publication
```

The GitHub report format is stdout-only. It does not post comments.

The dashboard is local-only, defaults to `http://127.0.0.1:4927`, and reads from the same SQLite store as the CLI.

Release archive sanity check after a GitHub release:

```bash
bun ./scripts/smoke-release-archive.ts v1.0.0
```

Source archives do not include `.git`, so repo-aware reports remain a git-checkout workflow.

Package dry-run smoke:

```bash
bun run smoke:package
bun run smoke:pack-install
bun run smoke:large-session
bun run smoke:dashboard
```

Canonical repo doc: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/CLI.md
