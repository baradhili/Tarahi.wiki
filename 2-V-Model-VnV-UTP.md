> Distilled from the verification strategy in `Design/build-plan.md` and the code repo's README. Synced 2026-11-25.

# Unit Test Plan (UTP)

## Principles

- Tests run through the project's own harness: **`cargo test --workspace`** is the gate for every change.
- All fixtures are **synthetic or committed inside the repo** (`crates/<crate>/tests/fixtures/`) — no test depends on the local reference material, so suites pass on any machine and in CI.
- A missing fixture fails the parse rather than silently skipping.
- The one sanctioned manual exception: the corpus sweep against the local reference install (manual by design, because that content can never be committed).

## Suite organization

| Crate | Suite focus |
|---|---|
| `vsdx` | OPC package access, XML parse/write, inheritance, formula evaluator, canonical round-trip units |
| `dc-core` | command semantics, history/undo-redo (incl. undo byte-exactness), scopes, connects, layers |
| `dc` | renderer geometry (arcs, curves, text, arrows, line patterns), `edit` CLI, jump rules |
| `dc-ui` | headless **kittest** pixel snapshots + interaction tests (shell, canvas gestures, dialogs); goldens in `tests/snapshots/`, regenerate with `UPDATE_SNAPSHOTS=1` |

## Commands

```sh
cargo build --workspace
cargo test --workspace

# GUI headless pixel/interaction tests
cargo test -p dc-ui --test shell
cargo test -p dc-ui --test interactions

# Lossless round-trip verification (the realized byte-canonical gate)
cargo run -p dc -- roundtrip path/to/file.vsdx -o out.vsdx --verify
```

## Quality gates

- **Clippy gate** at pre-push: `cargo clippy --workspace --all-targets -- -D warnings` — the zero-warning baseline.
- **Commit linting**: Conventional Commits enforced by `cargo-commitlint` through the repo's `commit-msg` hook.
- Per-suite wall-time budgets and golden-churn cadence are tracked in the code repo's `docs/test-metrics.md`.
