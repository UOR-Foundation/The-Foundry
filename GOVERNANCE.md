# Governance entry point

This is a navigation document for the existing repository policies and
evidence. It does not amend the Phase Mirror contract, establish a new
authority, or change the Foundation's policy.

| Subject | Existing source |
| --- | --- |
| Foundation governance | [Foundation Framework](https://github.com/UOR-Foundation/.github/blob/main/governance/GOVERNANCE.md) |
| Local scope and evidence posture | [Governance and evidence](docs/GOVERNANCE.md) |
| Formal operational contract | [Contract](CONTRACT.md) |
| Architecture decision records | [ADR ledger](docs/adr/README.md) |
| Repository authority evidence | [Maintainers](MAINTAINERS.md) |
| Agent instructions | [AGENTS.md](AGENTS.md) |
| Vulnerability reporting | [Security](SECURITY.md) and [Foundation security policy](https://github.com/UOR-Foundation/.github/blob/main/SECURITY.md) |
| Acceptance | [Verification policy](VERIFICATION.md) and [Justfile](Justfile) |

The maintainer record does not establish a current accountable owner or
appointment. The local security contact and supported-version statements
need reconciliation with the Foundation policy and actual release evidence.
This page makes no appointment, changes no reporting address, and does not
waive either policy.

The Foundation's [neutral Template](https://github.com/UOR-Foundation/template)
describes optional Qortara Logic integration and a portable evidence path.
Those references do not replace the repository's accepted formal and product
checks, create an approval, or establish a new mandatory tool dependency.

## Open verification reconciliation

Source inspection at `faaff8b4` (15 December 2026) found that the
[template contract](template-contract.json) names three missing paths:
`prismpm.lock`, `template.lock` and `.github/workflows/bootstrap.yml`.
The [devcontainer](.devcontainer/devcontainer.json) is a binding placeholder.

The [Justfile](Justfile) starts `just vv` with `template-check`. Its first
command, `cargo run -q -p xtask -- check-model`, selects a package outside
the declared [root workspace](Cargo.toml). The [xtask manifest](xtask/Cargo.toml)
also inherits `repo-model`, which the workspace does not define. Restoring
the lock files alone cannot resolve package selection. Verify workspace
membership and dependency resolution with `cargo metadata --locked --format-version 1`
before running the complete `just vv` gate.

The agent instructions also name absent claim/ledger files and a missing
Sedona Spine CI workflow. Actual full-gate execution and effective provider
enforcement are not established by this document. The existing contract and
required verification remain unchanged pending an authorized reconciliation.
