# Competitive Landscape

> Condensed; the 2026-10-27 competitor review lives as requirements URS-1219…1228 in the VeeTrace pack, and the peer-parity harvest lives in [3 — Analysis / Competitive Analysis](../3-Analysis/Competitive-Analysis).

## Positioning

Tarahi's reference target is **Microsoft Visio 2016** — the goal is behavioral and format interop with it, not to out-feature every diagramming tool. The competitive set below was reviewed to seed the M6-era feature backlog (what users expect a modern diagramming tool to have).

| Product | Relevance to Tarahi |
|---|---|
| **Microsoft Visio** | the interop target: VSDX family fidelity, ShapeSheet model, ribbon shell |
| **draw.io (diagrams.net)** | free cross-platform baseline; M6 import target |
| **Lucidchart / Creately / ProcessOn** | web-collab expectations (co-authoring is a v1 non-goal, but M6 reviews their shape/UX conventions) |
| **ConceptDraw / SmartDraw / EdrawMax / OmniGraffle** | desktop-native feature depth; M6 review inputs (URS-1219…1228) |
| **MisterDiagram** | an open-source Visio-parity peer project whose measured Visio-2021 behavior findings were harvested clean-room — see the [parity harvest page](../3-Analysis/Competitive-Analysis) |

## Where Tarahi deliberately differs

- **Native desktop, no web stack** (owner scope ruling, 2026-10-16).
- **Lossless VSDX round-trip as a release gate** — most competitors import VSDX approximately; Tarahi verifies byte-level fidelity.
- **Automation surface in scope** (VBA macros M7, real add-in hosting M8) — rare outside Visio itself.
