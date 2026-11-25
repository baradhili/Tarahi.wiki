# Success Metrics

> **Draft skeleton** — definitions below; current values live in the code repo's `docs/test-metrics.md` ledger and CI. Update this page when metrics are first formally reviewed.

## Candidate metrics

| Metric | Definition | Where measured |
|---|---|---|
| **Round-trip fidelity** | shipped-corpus files passing `dc roundtrip --verify` (canonical XML + byte + model + render equality) — 679 files at the v0.2 gate | `cargo test` corpus suites + the manual sweep |
| **Test suite health** | workspace test count and pass rate, per-suite wall-time vs budgets | `cargo test --workspace`, `docs/test-metrics.md` |
| **GUI golden stability** | weekly golden-churn rate of the headless kittest snapshots | `crates/dc-ui/tests/snapshots/` |
| **Release cadence** | tagged releases (`v*`) per quarter producing installers | GitHub releases |
| **Interop acceptance** | qualification status of the OQ/PQ sets (per-requirement pass) | [OQ](../2-V-Model/Verification-Validation/OQ) / [PQ](../2-V-Model/Verification-Validation/PQ) exports |
| **Requirement coverage** | coverage-rules report (URS → FS → DS → tests) | VeeTrace coverage run at pack level |
