# Epics & Backlog

> High-level only — the working backlog is the GitHub issue tracker on [baradhili/Tarahi](https://github.com/baradhili/Tarahi/issues), where every defect and feature is filed issue-first and sequenced into the [milestone waves](5-Roadmap-Product-Roadmap).

## Epics

| Epic | Milestone | Summary |
|---|---|---|
| **Shell depth** | M5 wave 8 | ribbon fidelity completion, Tell Me, Options dialog set, Size & Position, Pan & Zoom, Drawing Explorer, AutoRecover, find & replace |
| **Performance** | M5 wave 9 | targeted render-path refinements (open parse overhead, fit-settle debounce, per-layer tree reuse) |
| **Authoring features** | M5 wave 10 | freeform drawing, native tables, Change Shape, template flow, theme & effects completion, presentation mode |
| **Data linking** | M6 | CSV/SQLite recordsets bound to shape data |
| **Layout & validation** | M6 | org-chart/auto-layout crate, validation rules |
| **Export & interop breadth** | M6 | PDF/HTML/PowerPoint export; draw.io/Gliffy/Lucidchart import; legacy `.vsd` reader |
| **Macro execution** | M7 | `.vsdm` round-trip → VBA project reader → interpreter subset → security model |
| **Add-in hosting** | M8 | feasibility spike → automation object model → host/loader (spike-gated) |
| **Plugins & languages** | M9 | plugin API; d2 / DOT / Mermaid import-renderers with configurable shape mapping |

## Standing backlog

Render-fidelity findings that ride along any milestone are tracked issue-first; known-lossy format areas are kept explicit ("nothing known-lossy" is itself a tracked state). The carry-forward ledger lives in `Design/build-plan.md` in the internal docs repo.
