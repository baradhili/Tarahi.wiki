# Glossary

Working vocabulary for Tarahi and the VSDX format, as used across this wiki. Sources: the [format analysis](../3-Analysis/Research-Notes/Format-Interop-VSDX), the [geometry reference](../3-Analysis/Geometry-and-Units) and the code repo's crate docs.

| Term | Meaning |
|---|---|
| **VSDX family** | The OPC/XML drawing formats: `.vsdx` (drawing), `.vstx` (template), `.vssx` (stencil); `.vsdm` adds a macro part (planned, M7). The legacy binary `.vsd`/`.vsd?` OLE formats are a separate, later milestone (M6). |
| **OPC** | Open Packaging Conventions — the zip-package + rels + content-types container VSDX is built on. A package is divided into **parts**. |
| **Part** | One file-like member of an OPC package (page XML, masters XML, window layout, media…). Tarahi's writer copies unmodeled parts byte-for-byte. |
| **ShapeSheet** | Visio's spreadsheet-like property model: every shape (and page, document, master, style) is a sheet of **sections** containing **rows** of named **cells**. Tarahi treats the ShapeSheet as the load-bearing abstraction. |
| **Cell** | One named property slot with up to four attributes: `N` (name), `V` (value), `U` (unit), `F` (formula). `F='Inh'` means "inherit from the master/style chain". |
| **XForm** | The transform cell group (`PinX`, `PinY`, `Width`, `Height`, `LocPinX`, `LocPinY`, `Angle`) positioning a shape on the page. |
| **Geometry section** | The row list (`MoveTo`, `LineTo`, `ArcTo`, `EllipticalArcTo`, `SplineTo`, …) describing a shape's outline in shape-local coordinates. |
| **Master** | A reusable shape definition carried by a **stencil**; instances on a page inherit cells from their master unless overridden. |
| **Stencil** | A `.vssx` package of masters. Tarahi ships a built-in catalog derived from the reference stencils' observed structure. |
| **Instance** | A shape on a page that references a master and inherits from it. |
| **Glue / connection** | The relationship between a connector endpoint and a shape or connection point, persisted as `Connects` part entries plus `PAR(PNT(...))` / `_WALKGLUE` cell formulas. |
| **Dynamic connector** | Visio's auto-routable connector master: endpoints glue dynamically to whole shapes and the route is recomputed on move/resize. |
| **Line jump** | A hop (arc/gap/square/polygon) drawn where one connector crosses another, controlled by page `LineJumpCode`/`LineJumpStyle` and per-connector `ConLineJump*` cells. |
| **Snap & glue** | The canvas assists that align dragged geometry to rulers, grid, guides and connection points, and stick 1D endpoints to targets. |
| **Guide** | A dashed alignment line/point dragged from a ruler; shapes can glue to it with `PinX = Sheet.N!PinX` formulas. |
| **Round-trip** | Parse → re-write → verify: canonical XML equality for modeled parts, byte equality for untouched parts, and equal renders. The release gate is a 679-file shipped-corpus pass. |
| **Cleanroom** | The project's IP posture: reimplement observed behavior from evidence; never copy Microsoft code or content. |
| **dc / dc-core / dc-ui / vsdx** | The Rust workspace crates: format layer (`vsdx`), editing command core (`dc-core`), CLI + renderer (`dc`), native GUI (`dc-ui`). |
| **VeeTrace** | The requirements tool used to author and journal the URS/FS/DS/IQ/OQ/PQ set exported to this wiki. |
| **IQ / OQ / PQ** | Installation, Operational, Performance Qualification — the GAMP-style verification documents paired with the requirements. |
