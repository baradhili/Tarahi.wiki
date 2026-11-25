> Distilled from `Design/build-plan.md` (Goal, scope evolution, non-goals) in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# Vision & Scope

## Vision

A Linux-native diagramming application whose v1 interoperates with Visio 2016 by reading and writing the VSDX family (`.vsdx` / `.vstx` / `.vssx`) and rendering it faithfully — built in Rust, shipped for Linux, Windows and macOS.

**Tarahi** (طراحی) is Persian for *design*.

## Scope

| Wave | Scope |
|---|---|
| **v1 core (M1–M5)** | lossless VSDX read/write, faithful SVG rendering, an undoable editing command layer, and a native desktop GUI replicating the Visio 2016 shell (ribbon, stencils, ShapeSheet) |
| **Ecosystem (M6)** | data linking, automatic layout, validation, export filters, competitor-format import, legacy `.vsd` read |
| **Automation (M7/M8)** | VBA / `.vsdm` macro execution and real Visio add-in hosting (spike-gated) |
| **Extensibility (M9)** | plugin system plus d2 / Graphviz DOT / Mermaid import-renderers |

Key scope rulings (2026-10-16, owner direction): the GUI is a **standalone native desktop app — no web stack**; VBA/macros and add-in hosting were restored from the non-goals list to planned milestones (the legacy URS always required them); d2/DOT/Mermaid imports are a nice-to-have plugin milestone, not core.

## Cleanroom posture

The implementation is written against the behavioral and format observations recorded in the project's `Analysis/` documentation (with public protocol documentation such as [MS-VSDX] as secondary reference) — not from decompiled Visio code — and ships none of the reference material's bytes. The local reference install stays untracked; tests use synthetic fixtures only. See [3 — Analysis](../3-Analysis/Domain-Analysis) for the evidence base.

## Explicit non-goals (v1)

- Co-authoring
- Office telemetry / licensing paths
- OLE *object embedding* inside diagrams (the COM automation surface for add-ins/macros **is** in scope — M7/M8)

## What is explicitly in scope

- VBA / `.vsdm` macro execution (M7)
- Real Visio add-in hosting (M8, GraphVizio first)
- The Visio-2016 ribbon, reimplemented clean-room (M5)
- Render-fidelity items as a standing backlog that can ride along with any milestone
