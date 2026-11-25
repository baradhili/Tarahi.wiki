# System Architecture Description (SAD)

> **Status: skeleton.** The as-built design narrative lives in the [Design Specification export](DS); architecture decisions are recorded as ADRs under [4 — Design](../../4-Design/Architecture-Decisions/ADR-Index). This page will grow into the system-level architecture description.

## Current architecture at a glance

```
┌────────────────────────────────────────────────────────┐
│  dc-ui — native desktop GUI (egui/eframe, Visio shell) │
├────────────────────────────────────────────────────────┤
│  dc — CLI + renderer (render/roundtrip/edit/info)      │
├───────────────────────────┬────────────────────────────┤
│  dc-core — commands,      │  (planned: data, layout —  │
│  undo/redo, scopes        │   M6 ecosystem crates)     │
├───────────────────────────┴────────────────────────────┤
│  vsdx — OPC package + VSDX model + formula evaluator   │
└────────────────────────────────────────────────────────┘
```

- **vsdx**: lossless VSDX-family format layer (parse/write/model/inheritance/formulas).
- **dc-core**: the undoable command layer over the model (the `dc edit` and GUI both drive it).
- **dc**: CLI surface and the SVG rendering backend shared with the GUI canvas.
- **dc-ui**: the standalone native shell — ribbon, stencils, canvas, ShapeSheet inspector.

Key decisions: [ADR-001 Rendering strategy](../../4-Design/Architecture-Decisions/ADR-001-Rendering-Strategy), [ADR-002 Document model](../../4-Design/Architecture-Decisions/ADR-002-Document-Model), [ADR-003 File format](../../4-Design/Architecture-Decisions/ADR-003-File-Format).
