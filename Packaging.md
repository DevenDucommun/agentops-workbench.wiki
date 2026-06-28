# Packaging

## Current Decision

The next distribution path is an npm source package with the existing
`agentops` bin entry.

The package is not published yet. Publishing should be a future release
decision, not an implicit side effect of the current repository state.

As of `v1.0.0`, `"private": true` remains intentional. The supported public
install path is still a fresh clone with Bun or a GitHub source archive for
non-repo-aware smoke testing.

## Runtime

The CLI still requires Bun:

```bash
#!/usr/bin/env bun
```

## Verification

```bash
bun run smoke:package
bun run smoke:pack-install
```

The package smoke runs `npm pack --dry-run --json` with a temporary npm cache
and checks that runtime files are included while repo-only files are excluded.
The packed install smoke creates a real local tarball, extracts it, and runs
the CLI from the package contents.

Canonical repo doc: https://github.com/DevenDucommun/agentops-workbench/blob/main/docs/PACKAGING.md
