# References

## Format & protocol documentation

- **[MS-VSDX]** — Microsoft's published specification of the Visio Graphics Service / VSDX file format ([Microsoft Learn](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-vsdx/)). Secondary reference for the [format analysis](../3-Analysis/Research-Notes/Format-Interop-VSDX).
- Microsoft Learn Visio documentation — ribbon and feature reference for the shell reimplementation.

## Tooling & upstream

- **REA (Reverse Engineer Anything)** — [morluto/rea](https://github.com/morluto/rea): the RE evidence tooling used for the binary analyses.
- **Ghidra** — the disassembler behind the binary deep dives.
- **egui / eframe** — the GUI toolkit ([docs](https://docs.rs/egui)), with **egui_kittest** for headless pixel/interaction tests.
- **resvg / usvg** — the SVG rasterization stack ([resvg](https://github.com/linebender/resvg)); its text shaping stack is shared with measurement (see [ADR-001](../4-Design/Architecture-Decisions/ADR-001-Rendering-Strategy)).
- **Pictogrammers Material Design Icons** — the Apache-2.0 icon set used by the shell (provenance in the code repo's icon assets folder).
- **harfrust** — the text shaping library used for shaped text measurement.

## Peer projects

- **MisterDiagram** — an open-source Visio-parity project; its measured Visio-2021 behavior findings were harvested clean-room ([the parity harvest page](../3-Analysis/Competitive-Analysis)).

## Project artifacts

- **Code repo**: [baradhili/Tarahi](https://github.com/baradhili/Tarahi) — crates, tests, installers, README.
- **Requirements pack**: `Design/diagramcraft.veepack` in the internal docs repo — exported to this wiki under [2 — V-Model](../2-V-Model/Overview).
- **Build plan**: `Design/build-plan.md` — the consolidated planning document (mirror: [Product Roadmap](../5-Roadmap/Product-Roadmap)).
