# Packaging

## Current Decision

The next distribution path is an npm source package with the existing
`agentops` bin entry.

The package is not published yet. Publishing should be a future release
decision, not an implicit side effect of the current repository state.

## Runtime

The CLI still requires Bun:

```bash
#!/usr/bin/env bun
```

## Verification

```bash
bun run smoke:package
```

The package smoke runs `npm pack --dry-run --json` with a temporary npm cache
and checks that runtime files are included while repo-only files are excluded.

Canonical repo doc: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/PACKAGING.md
