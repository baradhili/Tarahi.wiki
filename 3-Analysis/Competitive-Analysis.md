> **Adapted wiki copy.** Canonical source: `Analysis/misterdiagram-parity-harvest.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# MisterDiagram parity harvest (#223, 2026-11-07)

Review of https://github.com/MisterDiagram/MisterDiagram (headless Rust .vsdx
engine, clean-room validated against a local Visio 2021 build 20527; intro to
us in #172). Sources read: their `docs/gaps.md`, `docs/engine.md`,
`docs/file-format-parity.md` and closed issues #66, #36, #44, #42, #104,
#105, #45, #70, #117. Their findings are **observed-behavior evidence** under
the 2026-10-19 cleanroom policy — reimplement from evidence, never paste
their code or Microsoft content.

## Adopted (filed)

| Issue | Finding (measured) |
|---|---|
| #225 | Orthogonal router: 0.1875 in perpendicular entry stub (constant, not LineToLine-derived); obstacle clearance = 1.5 × LineToLine; endpoint-inside-obstacle passable; lane recurrence (first trunk 0.1875 in from the source-facing edge, 0.0625 step, halving on exhaustion, 1/1024 floor); jump radius = half LineToLine × LineJumpFactor (1/24 in default — ours is hardcoded 0.12); LineJumpCode 1 = horizontal / 2 = vertical; plain ObjType-0 lines never jump. Their router: 28/29 witnesses within 1e-6. |
| #226 | Reroute triggers: glued-end move, or a **placeable** shape crossing a route (witnessed only for ConFixedCode 0); code 2 = never reroute but ends still track (their W4); non-placeable label moves trigger nothing; ownership: reroute writes only route rows — user cells, geometry flags, non-route ArcTo/PolylineTo/NURBSTo survive; endpoint cells are literal (`F=Inh` corrupts, their #36 root cause). |
| #227 | No Begin/End arrowheads on closed geometry paths (their #105; our renderer emits markers whenever arrow cells are set — svg.rs marker closure). |
| #228 | Fills: all eligible Geometry sections form one alternate (even-odd) fill; NoFill/NoShow/NoLine per-section semantics; open contours close implicitly for fill; shadow = even-odd fill + nonzero stroke unioned before blur. We emit no `fill-rule` at all. |
| #229 | TextBkgnd 0/255 paint nothing, 1–24 = palette 0–23, RGB()+1, theme-default formula; TextBkgndTrans → 8-bit alpha (50% → 128/255); one rectangle over logical line extents, no margin padding, above geometry below text. |
| #230 | Char.Pos: reduced em Calibri 0.667 / Arial 1331/2048, truncated on the 18-fractional-bit grid; super ≈ +0.3em (Calibri) / +0.477 (Arial), sub ≈ −0.14em; TEXTWIDTH keeps the terminal run's space at normal size; TEXTHEIGHT keeps nominal size. |
| #231 | Bullets: tab-stop placement rule (TextPosAfterBullet if past bullet start, else hanging indent / next DefaultTabStop, whichever first); MS docs' "added to IndFirst" is wrong per measurement; glyph set 1–7 = Word's (Symbol U+00B7, Courier "o", Wingdings §/q/v/Ø/ü); bullet inherits the paragraph font at BulletFont 0; SVG round bullet as a path. |
| #232 | Missing fonts lay out in **Calibri** (Visio's substitution rule; their importer carries Visio's 273-font stock table). Our look-alike fallback (Arimo for Helvetica) wraps differently than Visio. Rebuild the stock-font rule from our own probes; resolve misses to Carlito. |
| #233 | Curves: EllipticalArcTo with D=0 draws the **chord** even with an off-chord control; zero-width arcs stay visible (887 masters / 18,860 rows in their vendor scan). Ours falls back to a quadratic through the on-arc point. Secondary: NURBS knot precision split (16 vs 14 significant digits), RelEllipticalArcTo units (D 32, C 81). |
| #234 | TEXTWIDTH/TEXTHEIGHT: 0.00005 in composed slack (nonempty only); 18-fractional-bit size grid before metrics; terminal-run advance (one terminal space incl. empty `fld`); whitespace-only newline+space nodes excluded; first 12 pt baseline at 14.8 pt incl. 4 pt top margin. |

## Evidence comments left on open issues

- **#185/#170** — arrow unit law `LineWeight + C[size]`, C = [1.44, 1.8,
  2.52, 3.24, 3.96, 9, 18] pt; per-type setback multiples (0 → 6 × unit);
  begin setback − max(1%, 0.36 pt); SVG aliases 8→5, 35–38→31–34; 35–37
  circle radius 0.825 unit; zero-weight backend exceptions. Supersedes our
  arbitrary `2.5 + sz*1.5` scale (svg.rs:2683); we have no setback today.
- **#35** — SVG: no background element (their #101; ours emits white,
  svg.rs:601), nominal pens (zero-weight = 0.75 pt), one `<text>`/block +
  `<tspan>`/line at absolute baselines, metric-twin font naming. PDF:
  0.375 pt zero pen, 0.14 pt floor, pattern-2 = [7p,5p] / pattern-4 = [7p,5p,0,5p],
  double-line envelope, physical page size. PNG: centerline-transform-first
  pen expansion, 1-px minimum, bicubic +2-px border sampling, empty = 480×288.
- **#121** — RTL export: per-line `direction="ltr" text-anchor="start"` +
  U+2067/U+2069 RLI/PDI isolate tspans (usvg runs bidi LTR-base regardless
  of `direction`); FIELDPICTURE(0) = general format (MS page wrong).
- **#114** — legacy THEME line defaults (arrows 0, sizes 2, weight 0.25 pt,
  pattern 1 — eight properties, pre-modern-theme); V="Themed" Character
  marker; QuickStyleVariation contrast on every Character row; THEMEVAL
  colour-index tables; QuickStyleType 1/3 = connector styles, 2 = normal
  (MS-VSDX table wrong); colour-transform rounding at sequence boundaries;
  65534 style-chain sentinel; 7 extension line-style slots (slot 0 = none).
- **#122** — INTERSECTX/INTERSECTY (guide alignment cells use them);
  evaluator capacity/invalidation design notes; TINT/SHADE/HSL endpoint
  rules.
- **#33** — their `layout.check` rule-h (collinear shared segments > 1e-6 in
  + RouteStyle 5–8/12–15/style-17 bus exemptions) as validation-rule prior
  art.

## Deferral tracking

#235 carries everything not adopted now: terminal-NBSP hang, symbol-face
line metrics, **cap-aware dash intervals** (reconciles their 7/19/5 grammar
with our #171 table — periods agree, the split is cap-dependent), dot-tangent
mechanics, explicit-zero LineWeight, Visio save-elision behaviors (route-cell
elision, `F="0"` removal, package repair), gradient/ClippingPath/shadow/PDF/
PNG-pipeline items, their router residuals, and the out-of-scope surface
(MCP/headless authoring, the skipped optional render-diff step).

## Already matching (no action)

- **Flipped-shape text** (their #45/W5): our renderer never mirrors the text
  block under FlipX/FlipY (svg.rs:1354) — matches their counter-flip rule.
- **Guide shapes** (their #107): we already exclude `Type="Guide"` from
  export (svg.rs:619).
- **Line patterns 0–23** (their #70/M5.30): our #171 table's periods agree
  with their grammar; only the cap-dependent split (above) is new.
- **Arrow glyphs 0–50** (our 2026-11-06 re-read, #199): their setback table
  corroborates the value set; glyphs stay ours (cleanroom).
- **Dash/dot rendering**: their mark-count methodology (count marks per line
  at 96/300 dpi, ±1 per end) is the check to reuse when we touch patterns.
