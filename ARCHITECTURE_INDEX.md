# Architecture entry point

This index maps readers to existing source and evidence surfaces. It does
not assert that every component is registered, operational, or verified.

| Area | Source or record |
| --- | --- |
| Local scope and evidence grades | [Governance and evidence](docs/GOVERNANCE.md) |
| Architecture decisions | [ADR ledger](docs/adr/README.md) |
| Formal ADR implementation | [ADR source guide](ADR/README.md) and [Lake project](lakefile.lean) |
| Current root Rust package | [Cargo manifest](Cargo.toml) |
| Operational contract | [Contract](CONTRACT.md) |
| Generated model evidence | [Conformance](CONFORMANCE.md) |
| Product acceptance | [Verification](VERIFICATION.md) and [Justfile](Justfile) |
| Template boundary | [Template contract](TEMPLATE-CONTRACT.md) |

The historical workspace description and reported passes in the README
require reconciliation against the actual committed manifests and applicable
qualification. No generated ADR, model, or verification artifact is changed
by this index.
