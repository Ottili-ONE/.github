# .github — shared reusable workflows

Reusable GitHub Actions workflows for Ottili-ONE and Alran-AI repositories. This repo is public so that both organisations can call it.

| Workflow | Use for | Stages |
|---|---|---|
| `node-ci.yml` | pnpm or npm repos | install (frozen, cached) → `ci:lint` → `ci:typecheck` → `ci:test` → `ci:build`; optional `ci:e2e` job |
| `script-ci.yml` | non-Node repos, or extra tooling | optional Node or uv setup → one `command` |
| `secret-scan.yml` | every repo | gitleaks 8.30.1 (sha256-verified), PR commits or working tree |

Each stage runs the package script of that name only if it exists (`--if-present`). The repo's `ci:check` script runs the same chain locally, so `tq pnpm ci:check` matches CI.

## Caller example

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  node:
    uses: Ottili-ONE/.github/.github/workflows/node-ci.yml@<FULL-COMMIT-SHA> # v1.0.0
    with:
      runner: '"ubuntu-latest"'
  secrets:
    uses: Ottili-ONE/.github/.github/workflows/secret-scan.yml@<FULL-COMMIT-SHA> # v1.0.0
    with:
      runner: '"ubuntu-latest"'
```

Private repositories pass the runner label from a variable, so the runner can be switched without a PR:

```yaml
    with:
      runner: ${{ vars.OTTILI_CI_RUNNER || '["self-hosted","linux","x64","ottili-ci"]' }}
```

## Rules

- Callers pin by full commit SHA with a `# vX.Y.Z` comment. Never `@main`.
- Callers pass no secrets. `secret-scan.yml` needs none, so it runs safely for fork PRs.
- Workflows use `permissions: contents: read` and `persist-credentials: false`.
- All actions are pinned to commit SHAs. Dependabot updates them weekly.
- Reusable workflows do not deploy. Deploy workflows stay in their own repos and are not changed by this repo.
