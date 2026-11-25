> Distilled from the per-milestone sections of `Design/build-plan.md`. Synced 2026-11-25.

# Milestones

## M1 + M2 — Read & render (v0.1, done)

OPC reader over zip, typed model (Sheet/Shape/Section), master + stylesheet inheritance with `F='Inh'`, formula-evaluator subset, SVG renderer (XForm transforms, MoveTo/LineTo/ArcTo/Ellipse/EllipticalArcTo with exact conic solving, instance÷master scaling, groups, best-effort text), and the `dc info/inspect/render [--masters]` CLI. Gate met: recognizable rendering of shipped templates.

## M3 — Write / round-trip (v0.2, done)

Lossless ordered model (full attribute lists, raw inner XML for RefBy-bearing cells, section-level cells, interleaved `<Trigger>`s, verbatim Icon/FaceNames/DocumentSettings), an OPC writer that copies unmodeled parts byte-for-byte, generated packages for code-built documents, `dc roundtrip --verify`, and `Sheet::set_cell` as the editing seed. Gate met: **all 679 shipped templates/stencils pass** canonical/byte/model/render verification.

## M4 — Application core (v0.3, done)

`dc-core`: the `Command` trait with `History`/`Editor` (undo/redo stacks, labels, limits), surgical cell/text/shape/page/layer/connect edits, scope-string addressing with inheritance-aware reads, typed `Connects` and Layer rows, page-set reconciliation on the retained-package path, and the `dc edit` CLI with `--undo`/`--history`. Gate met: edited packages re-verify; a fully-undone session is **byte-identical** to a pure round-trip.

## M5 — GUI (`dc-ui`, active since v0.4/v0.1.0)

Standalone native desktop app — no web frontend. Visual target: as close to Visio 2016 as legally and practically possible, cleanroom. Toolkit: egui/eframe (immediate-mode canvas, custom ribbon widgets), headless kittest snapshots as the sanctioned pixel-test path.

Delivered so far: the full shell (ten ribbon tabs, QAT, status bar, page tabs), canvas with rulers/grid/zoom/drag/resize/1D-endpoint handles, stencil pane with drag-to-page placement, ShapeSheet inspector, context menus, multi-select, in-place text editing, snap & glue engine, drawing guides, connector authoring + reroute, align/distribute, containers, page setup, pictures, background pages, line jumps (render + stored reconciliation), curved routing, Alt keytips, a Fluent-based i18n framework with shipped translations, the Insert Field dialog, spell check (en/de/fa), and the line-jump parity set. Depth continues through the [wave order](5-Roadmap-Product-Roadmap).

## M6 — Ecosystem (planned)

Data linking (CSV/SQLite recordsets → shape data), validation rules, org-chart/auto-layout (`layout` crate), export filters beyond SVG/PNG (PDF, interactive HTML, PowerPoint), competitor-format import (draw.io, Gliffy, Lucidchart), document version history, LaTeX math typesetting, and the legacy `.vsd` reader (OLE compound + `VisioDocument` stream reversal — deep RE queued).

## M7 — VBA / `.vsdm` macro execution (planned)

Ladder, each step independently shippable: `.vsdm` package support (macro part carried verbatim) → VBA project reader (OLE + MS-OVBA decompression → macro inventory) → cleanroom VBA interpreter subset driven by the M8 automation surface → the macro security model (per-document enable/disable, trust prompts, macro-free vs macro-file save distinction).

## M8 — Real Visio add-in hosting (planned, spike-gated)

Goal: run **real** Visio add-ins, not reimplement them (first target: GraphVizio). Gate: a feasibility spike identifies the add-in binary type and its object-model surface before any commitment. Then: a cleanroom `Application`/`Document`/`Page`/`Shape` automation facade over `dc-core` (shared with M7's interpreter) and whichever host/loader the spike shows viable — a Win32 COM emulation host, or a Wine-side host bridging to the native core; fallback is a plugin API plus per-add-in reimplementation guides.

## M9 — Plugin system + diagram-language imports (nice-to-have)

Plugins (not core): out-of-tree diagram sources, shape mappers, command packs over a stable `dc-core` API; language import-renderers with configurable shape mapping for **d2**, **Graphviz DOT**, and **Mermaid**.
