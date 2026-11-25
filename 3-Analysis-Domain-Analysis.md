# Domain Analysis — what a diagramming tool *is*

Tarahi's domain analysis rests on reverse-engineering how Visio 2016 actually models a diagram. The three reference documents below are the durable extraction of that domain: the process architecture, the object model, and the geometry/formula language.

| Document | What it establishes |
|---|---|
| [Visio Architecture](3-Analysis-Visio-Architecture) | process/module decomposition: the launcher stub vs the engine DLL, satellite modules, internal subsystems — and the Rust mapping derived from it |
| [Object Model](3-Analysis-Object-Model) | the recovered C++ class inventory and COM automation surface; the **ShapeSheet as the load-bearing abstraction** and its Rust replacement table |
| [Geometry & Units](3-Analysis-Geometry-and-Units) | the coordinate system, XForm transforms, all geometry row types, the unit alphabet, and the formula-language subset the evaluator implements |

## Headline findings

1. Visio separates a thin launcher from a large engine DLL; the entire product logic lives in the engine.
2. The ShapeSheet (sections → rows → cells with `N/V/U/F` attributes and `F='Inh'` inheritance) is the model everything else hangs off.
3. Geometry is inch-internal with a bottom-left origin; rendering reduces to XForm transforms over geometry-row walks.
4. The formula language is a small, closed expression set — practical to implement as a cleanroom evaluator subset.

These findings feed the [format analysis](3-Analysis-Research-Format-Interop-VSDX) and the workspace design recorded in the [technical feasibility study](3-Analysis-Feasibility-Technical).
