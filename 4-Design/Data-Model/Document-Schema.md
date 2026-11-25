# Document Schema

> Source of truth: the `vsdx` crate in the [code repo](https://github.com/baradhili/Tarahi) (`crates/vsdx/src/model.rs`); the domain evidence is in the [Object Model](../../3-Analysis/Object-Model) and [Format Interop](../../3-Analysis/Research-Notes/Format-Interop-VSDX) analyses.

## The model in one paragraph

A document is an **OPC package** of parts. The typed model wraps it losslessly and order-preserving:

- **Document** → pages, masters, stylesheets, window layout, plus every unmodeled part retained verbatim.
- **Page / Master** → a sheet of **sections**; a shape is itself a sheet with geometry, transforms, text, and characteristic sections.
- **Section** → named rows of **cells**; a cell carries `N` (name), `V` (value), `U` (unit), `F` (formula) — `F='Inh'` defers to the master/style inheritance chain.
- **Geometry** → row lists (`MoveTo`, `LineTo`, `ArcTo`, `EllipticalArcTo`, …) in shape-local coordinates, resolved through the XForm transform.
- **Connects / Layers / Hyperlinks / Fields** → typed surfaces added incrementally; anything not yet typed stays raw and round-trips byte-for-byte.

## Inheritance

Instances inherit from their master; masters and shapes inherit through the style chain. The resolver walks that chain per cell (`Document::resolve_cell`), which is what makes an instance look right without storing every resolved value.

## Editing surface

Mutations go through [`dc-core` commands](../Design-Documents/Undo-Redo-Command-Model) — set-cell/set-row-cell/set-text and structural edits — keeping edits surgical and undo byte-exact. See [ADR-002](../Architecture-Decisions/ADR-002-Document-Model) for why the model is shaped this way.
