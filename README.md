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
│   ├── terraform-module-ci.yml         reusable CI (fmt, validate, tflint, checkov, terraform test, Terratest)
│   └── terraform-module-release.yml    reusable release (tag → GitHub release with changelog body)
└── actions/
    └── terraform-setup/action.yml      composite action: setup-terraform + optional fmt/init
```

## How a module consumes it

Every `terraform-aws-*` module has a thin wrapper at `.github/workflows/ci.yml`:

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

And `.github/workflows/release.yml`:

```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]

jobs:
  release:
    uses: isaacoluwade/mtkp-platform-actions/.github/workflows/terraform-module-release.yml@main
```

## Inputs reference (`terraform-module-ci.yml`)

| Input | Default | Purpose |
|---|---|---|
| `terraform_version` | `"1.7.5"` | Terraform CLI version |
| `go_version` | `"1.22"` | Go toolchain for Terratest |
| `terratest_enabled` | `true` | Run Terratest on push-to-main |
| `terratest_timeout_minutes` | `15` | Job timeout (Go `-timeout` is set to one minute less) |
| `aws_region` | `"us-east-1"` | Primary region for Terratest |
| `aws_dr_region` | `""` | DR region; empty = module doesn't support DR |
| `tflint_config_path` | `".tflint.hcl"` | Module-relative |
| `checkov_config_path` | `".checkov.yaml"` | Module-relative |
| `skip_examples_check` | `false` | Skip `terraform validate` on `examples/*/` |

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
