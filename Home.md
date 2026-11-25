![Tarahi](images/tarahi-logo.svg)

# Tarahi

**Tarahi** is a Linux/Windows/macOS-native reimplementation of the Visio 2016 drawing experience in Rust: it reads and writes `.vsdx`/`.vstx`/`.vssx` packages losslessly, renders them to SVG/PNG, edits them through an undoable command layer, and works in a native desktop GUI with the Visio-style shell (ribbon, stencils, ShapeSheet).

Built clean-room from recorded file-format and application-behavior observations — no Microsoft code, content, or assets. The code lives at [baradhili/Tarahi](https://github.com/baradhili/Tarahi).

![Current app screenshot](https://raw.githubusercontent.com/baradhili/Tarahi/main/Screenshot.png)

## About this wiki

| Section | Contents |
|---|---|
| [1 — Project](1-Project/Vision-and-Scope) | vision & scope, glossary, stakeholders, metrics |
| [2 — V-Model](2-V-Model/Overview) | the requirements / design / qualification document set (URS · FS · DS · IQ · OQ · PQ) |
| [3 — Analysis](3-Analysis/Domain-Analysis) | Visio reverse-engineering findings, feasibility, risks, research notes |
| [4 — Design](4-Design/Architecture-Decisions/ADR-Index) | architecture decision records, design documents, UX, data model |
| [5 — Roadmap](5-Roadmap/Product-Roadmap) | milestones, release plan, epics & backlog |
| [6 — Process](6-Process/Documentation-Standards) | documentation standards, review process, branching, templates |
| [7 — Appendix](7-Appendix/References) | references, FAQ |

## Status snapshot

| Milestone | Scope | Status |
|---|---|---|
| M1–M4 | read VSDX · render SVG · lossless write · editing core | **done** (v0.1 – v0.3) |
| M5 | native GUI with the Visio-2016 look | **active** — v0.1.0 shipped, deepening through 0.2.x waves |
| M6–M9 | data linking & layout · VBA/macros · add-in hosting · plugins | planned |

See the [Product Roadmap](5-Roadmap/Product-Roadmap) and the [V-Model overview](2-V-Model/Overview) for the full picture.

## Requirements set

The formal requirements live in a VeeTrace requirements pack and are exported to this wiki under [2 — V-Model](2-V-Model/Overview): **URS** (user requirements) → **FS** (functional specification) → **DS** (as-built design) → **IQ / OQ / PQ** (installation, operational, performance qualification). The pack is the source of truth; these exports are snapshots.

---

*This wiki mirrors documentation from the project's internal docs repo (`Analysis/`, `Design/`). Carried pages carry a provenance header; the repo copies remain canonical.*
