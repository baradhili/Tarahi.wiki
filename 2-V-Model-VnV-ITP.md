# Integration Test Plan (ITP)

> **Status: realized by the workspace test architecture** (the #97/#125 test-architecture wave de-duplicated and organized the suites); a separate formal ITP document is not maintained. This page describes how integration verification actually works today.

## Integration seams and how they are tested

| Seam | Tests |
|---|---|
| **vsdx ↔ dc-core** | command-layer tests verify surgical edits on parsed packages; edited packages re-verify through the round-trip gate; a fully-undone edit session produces a byte-identical package |
| **dc-core ↔ dc (render/edit)** | `dc edit` CLI end-to-end tests; renderer tests over synthetic + master-backed shapes |
| **dc ↔ dc-ui (canvas)** | the GUI renders pages through the same SVG backend — kittest golden snapshots pin the composed output |
| **GUI interactions** | headless kittest interaction suites (`--test shell`, `--test interactions`, per-feature tests) covering drag, glue, context menus, dialogs |
| **Package integrity** | 679-file shipped-corpus `roundtrip --verify` (canonical XML + byte + model + render equality) |

## Where the evidence lands

Per-requirement traces of the above suites are named in the [OQ](2-V-Model-VnV-OQ) and [IQ](2-V-Model-VnV-IQ) exports; suite budgets and platform-failure logs live in the code repo's `docs/test-metrics.md` ledger.
