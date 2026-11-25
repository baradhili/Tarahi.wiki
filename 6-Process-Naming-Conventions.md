# Naming Conventions

## Wiki

- Section directories: `N-Section` (`1-Project`, `2-V-Model`, …); pages kebab-case descriptive names (`Vision-and-Scope`).
- Requirements exports keep their GAMP names (`URS`, `FS`, `DS`, `IQ`, `OQ`, `PQ`).
- ADRs: `ADR-NNN-Short-Title` with a running index.

## Code repo

- **Crates**: `vsdx` (format layer), `dc-core` (editing core), `dc` (CLI + renderer), `dc-ui` (GUI).
- **Commits**: Conventional Commits (`feat`/`fix`/`docs`/`refactor`/… with optional scopes), enforced by commitlint through the repo's `commit-msg` hook.
- **Branches**: feature branches per wave or milestone slice (e.g. `feat/v0.4-milestone`, wave-numbered branches); releases are `v*` tags.

## Vocabulary that is never renamed

Model and format vocabulary follows the file format exactly: cell and section names (`PinX`, `LineWeight`, …), master NameU values, shape text, formulas, package part names. Documentation may describe these; tooling must not translate them — which is also why the UI's translation catalogs never touch model vocabulary.
