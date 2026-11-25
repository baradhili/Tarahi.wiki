# Architecture Decision Records — Index

ADRs record the significant architectural decisions behind Tarahi, with context and consequences. Template: [ADR template](6-Process-Template-ADR).

| ADR | Title | Status |
|---|---|---|
| [ADR-001](4-Design-ADR-001-Rendering-Strategy) | Rendering strategy — SVG intermediate + resvg raster | Accepted |
| [ADR-002](4-Design-ADR-002-Document-Model) | Document model — lossless ordered model with verbatim parts | Accepted |
| [ADR-003](4-Design-ADR-003-File-Format) | File format — VSDX-family native, legacy VSD deferred | Accepted |

## De-facto decisions pending formal ADRs

These are settled in the build plan and recorded here for later promotion:

- **GUI toolkit**: egui/eframe on the 0.37 line (immediate-mode canvas, custom ribbon widgets, kittest headless snapshots) — native desktop only, no web stack.
- **Editing architecture**: all mutations through the `dc-core` command layer (`Command` trait + history), shared by CLI and GUI.
- **Text measurement**: one shaping stack for measure and raster, so wrap decisions and drawn glyphs agree by construction.
- **i18n**: Fluent-based catalogs at the workspace root with typed generated accessors; a catalog drifting from the reference locale fails the build.
