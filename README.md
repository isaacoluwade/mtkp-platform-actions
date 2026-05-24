# mtkp-platform-actions

Reusable GitHub Actions workflows and composite actions shared by every
`terraform-aws-*` module in the MTKP (Multi-Tenant Kubernetes Platform on AWS)
module library.

This repo is the single source of truth for what "CI" means for a platform
Terraform module. Module repos delegate to it via thin wrappers, so a change
to the CI policy is one edit here instead of ten edits across the library.

## What's in here

```
mtkp-platform-actions/
├── .github/workflows/
│   ├── terraform-module-ci.yml         reusable CI: version-check (PRs) + fmt + validate + tflint + checkov + terraform test + Terratest
│   └── terraform-module-release.yml    reusable release: VERSION → tag + GitHub release, automatic on merge to main
└── actions/
    └── terraform-setup/action.yml      composite action: setup-terraform + optional fmt/init
```

## Release model — release on merge to main

Modeled on the CTC ADO Terraform-module pipeline's GetVersion / CheckVersion /
TagReleaseVer / MajorVersionCommunication stages.

### Developer flow

1. Open a PR that bumps `VERSION` (e.g. `1.0.0` → `2.0.0`) AND adds a
   matching `## [2.0.0] - YYYY-MM-DD` entry to `CHANGELOG.md`, plus the
   actual code change.
2. PR CI's `version-check` job validates the pairing at PR review time:
   - Fails if `VERSION` was bumped but `CHANGELOG.md` has no entry for it.
   - Fails if `CHANGELOG.md` added a new `## [...]` entry but `VERSION` was
     not bumped.
   - Fails if `vX.Y.Z` already exists on the remote (pick a higher version).
3. Static + unit tests run (fmt, validate, tflint, checkov, terraform test).
4. Reviewer approves; PR merges to `main`.
5. **`Release` workflow runs automatically on the merge commit.** It reads
   `VERSION`, confirms the matching `CHANGELOG.md` entry, creates the
   annotated tag `vX.Y.Z`, and publishes the GitHub release with the
   changelog entry as the body.
6. Major-version bumps emit an extra workflow notice for visibility.

No manual `git tag && git push origin vX.Y.Z` ever needed.

### Idempotence

The release workflow is a no-op if `VERSION` is unchanged from the last
released tag. Re-running it (e.g. via `workflow_dispatch`) is safe.

## How a module consumes it

Every `terraform-aws-*` module has two wrapper workflows.

`.github/workflows/ci.yml` (PRs + push to main):

```yaml
name: CI

on:
  pull_request: { branches: [main] }
  push:         { branches: [main] }

jobs:
  ci:
    uses: isaacoluwade/mtkp-platform-actions/.github/workflows/terraform-module-ci.yml@main
    with:
      terratest_timeout_minutes: 20    # override per module
      aws_dr_region: us-west-2         # this module supports DR
    secrets:
      AWS_OIDC_ROLE_ARN: ${{ secrets.AWS_OIDC_ROLE_ARN }}
```

`.github/workflows/release.yml` (auto-release on merge to main):

```yaml
name: Release

on:
  push:
    branches: [main]
    paths:
      - "VERSION"
      - "CHANGELOG.md"
  workflow_dispatch:   # for manual re-trigger after a failed run

permissions:
  contents: write

jobs:
  release:
    uses: isaacoluwade/mtkp-platform-actions/.github/workflows/terraform-module-release.yml@main
```

## Inputs reference

### `terraform-module-ci.yml`

| Input | Default | Purpose |
|---|---|---|
| `terraform_version` | `"1.7.5"` | Terraform CLI version |
| `go_version` | `"1.22"` | Go toolchain for Terratest |
| `terratest_enabled` | `true` | Run Terratest as PR build-validation (matches the CTC ADO model — runs on PR + workflow_dispatch; skipped on post-merge push to main, since the same code was already validated on the PR) |
| `terratest_timeout_minutes` | `15` | Job timeout (Go `-timeout` is set to one minute less) |
| `aws_region` | `"us-east-1"` | Primary region for Terratest |
| `aws_dr_region` | `""` | DR region; empty = module doesn't support DR |
| `tflint_config_path` | `".tflint.hcl"` | Module-relative |
| `checkov_config_path` | `".checkov.yaml"` | Module-relative |
| `skip_examples_check` | `false` | Skip `terraform validate` on `examples/*/` |

### Trigger model — at a glance

| Event | static-and-unit | Terratest | release |
|---|:---:|:---:|:---:|
| Open PR / push to PR branch | ✅ | ✅ build validation | — |
| `workflow_dispatch` from a PR branch | ✅ | ✅ | — |
| Push to `main` (post-merge) | ✅ | — (already proven on the PR) | ✅ if VERSION/CHANGELOG changed |
| `workflow_dispatch` from `main` | ✅ | ✅ on demand | ✅ if VERSION/CHANGELOG changed |

A new push to the same PR branch **cancels** the in-flight CI run via the
workflow-level `concurrency` block — so a PR with 5 commits during review
spends real-AWS budget on the last commit only, not 5×.

### `terraform-module-release.yml`

| Input | Default | Purpose |
|---|---|---|
| `version_file` | `"VERSION"` | Path to the VERSION file relative to module root |
| `changelog_file` | `"CHANGELOG.md"` | Path to the CHANGELOG file relative to module root |
| `enable_major_version_notice` | `true` | Emit a `::notice::` annotation on major version bumps. Hook this up to Slack / Discord later if needed. |

## Per-module recommended inputs

Document the override pattern for each module. Update when you add a new module.

| Module | `terratest_timeout_minutes` | `aws_dr_region` |
|---|---:|---|
| `terraform-aws-s3-backend` | 15 | `us-west-2` |
| `terraform-aws-kms` | 10 | `us-west-2` |
| `terraform-aws-vpc` | 20 | `""` |
| `terraform-aws-eks` | 30 | `""` |
| `terraform-aws-ecr` | 15 | `us-west-2` |
| `terraform-aws-secrets-manager` | 10 | `us-west-2` |
| `terraform-aws-iam-platform` | 8 | `""` |
| `terraform-aws-route53` | 12 | `""` |
| `terraform-aws-acm` | 15 | `""` |
| `terraform-aws-velero-backend` | 15 | `us-west-2` |

## Versioning the templates

Module wrappers reference this repo via Git ref:

- `@main` — always current. Use during active platform development.
- `@v1.x.y` — pinned. Use after you tag a stable platform CI contract; lets
  you roll forward modules independently.

Tag this repo with `v1.0.0` after the initial drop. Subsequent breaking changes
to the input contract (renamed input, changed default that affects behavior)
bump the major.

## Why a separate repo

Three reasons:

1. **Single point of change.** Upgrade Terraform 1.7.5 → 1.8.0 once.
2. **Public reusability.** This repo must be public (or the module repos in the
   same org with workflow-access enabled) for the `uses:` reference to resolve.
   A dedicated repo keeps the public surface small.
3. **Stable contract.** Module wrappers pin a ref. The reusable workflow's
   input shape is the contract; the implementation can evolve without breaking
   pinned consumers.

## Adding a new reusable workflow

1. Drop the workflow file into `.github/workflows/` with `on.workflow_call`.
2. Document it here.
3. Optionally bump the version of this repo if you're changing existing input
   contracts; new workflows are additive and don't require a version bump.
