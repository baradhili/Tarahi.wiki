# ADR-001 — Rendering strategy: SVG intermediate + resvg raster

**Status:** Accepted · **Decided:** v0.1 era (2026-10-15), extended by the 0.2.2 performance wave · **Sources:** `Design/build-plan.md` (M1/M2, M5, #89–#93 notes)

## Context

Tarahi must render VSDX faithfully: XForm transforms, exact conic arc solving, instance÷master scaling, groups, wrapped shaped text, arrows, line patterns, themes. The same output must serve both the CLI (`dc render`) and the GUI canvas, and headless pixel tests need a deterministic path.

## Decision

- Model rendering emits an **SVG intermediate representation** from a shared renderer (`crates/dc`); the GUI rasterizes the identical SVG rather than maintaining a second painter.
- Rasterization uses the **resvg/usvg** stack, including its text shaping — the same shaper version is used for measuring wrapped text, so wrap decisions and drawn glyphs agree by construction.
- Text wrap measurement runs through the same shaped metrics (kerning/ligatures/bidi) the rasterizer uses.

## Consequences

**Positive:** one renderer to keep faithful; the CLI and GUI cannot drift; SVG is directly exportable (Copy-as-Picture vector flavor); headless tests are deterministic.

**Negative / managed:** the GUI initially re-serialized and re-parsed the page SVG every frame — resolved by the 0.2.2 performance wave: a **render-on-miss texture cache** (build closure runs only on key miss), **parsed-tree reuse** per part version (zoom steps re-render without re-parsing), an **off-thread raster pool** (UI thread never parses), and **per-shape layer textures** (a pure move re-renders nothing; an edit re-renders only the touched shape's layer, viewport-culled).

**Neutral:** damage-region patching and the invalidation catalogue are documented separately in the [canvas engine design doc](../Design-Documents/Canvas-Engine).
