> Distilled from `Design/build-plan.md` (the single source of planning truth) in the internal docs repo. Synced 2026-11-25 — check the repo doc for the live status.

# Product Roadmap

## Milestone ladder

| # | Milestone | Status |
|---|---|---|
| M1 | Read VSDX (OPC + model + inheritance) | **done** — v0.1, 2026-10-15 |
| M2 | Render to SVG | **done** — v0.1, 2026-10-15 |
| M3 | Write / lossless round-trip | **done** — v0.2, 2026-10-16 (679-file corpus gate) |
| M4 | Application core (`dc-core`) | **done** — v0.3, 2026-10-16 |
| M5 | GUI (`dc-ui`) — native desktop, Visio-2016 look | **active** — v0.1.0 shipped 2026-10-20; GUI depth continues as 0.2.x waves |
| M6 | Ecosystem (`data`, `layout`, converters) | planned |
| M7 | VBA / `.vsdm` macro execution | planned |
| M8 | Real Visio add-in hosting (GraphVizio first) | planned, **spike-gated** |
| M9 | Plugin system + d2/DOT/Mermaid imports | nice-to-have |

## Where the effort is now: M5 depth waves

The GUI milestone advances in themed waves ordered across the open issue backlog — each wave independently shippable:

| Wave | Theme | State |
|---|---|---|
| 0–1 | edit punch-list, small hot follow-ups | done |
| 2 | rulings & gates (QAT/title band, egui version, clippy gate) | done |
| 3 | group / container / geometry mechanics | done |
| 4 | snap & glue, connectors, guides, align/distribute | done |
| 5 | text-metrics depth (shaped measurement, vendored fonts) | done |
| 6 | stencils on disk + default set | done |
| 7 | remainders close-out (arrow gallery, line jumps, curved routing, containers, curves) | done |
| 8 | shell depth (ribbon fidelity, Tell Me, Options, find & replace…) | open |
| 9 | performance refinements | open |
| 10 | larger authoring features (freeform, tables, Change Shape, templates, themes, presentation) | open |

See [Milestones](5-Roadmap-Milestones) for what each milestone delivered, and [Epics & Backlog](5-Roadmap-Epics-Backlog) for the forward-looking scope.

## Out of scope (v1)

Co-authoring; Office telemetry/licensing; OLE object embedding. (VBA, add-in hosting and the ribbon were once non-goals and are now in scope — see [Vision & Scope](1-Project-Vision-and-Scope).)
