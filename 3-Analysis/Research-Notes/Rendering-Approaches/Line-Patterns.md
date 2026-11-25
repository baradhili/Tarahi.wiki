> **Adapted wiki copy.** Canonical source: `Analysis/line-patterns-visio2016.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# Visio 2016 line patterns (LinePattern values 0–23)

Evidence collected 2026-10-31 while fixing GitHub #171 (dash arrays
didn't match Visio; patterns 6–23 rendered solid):

- `Sample/test files/lines.vsdx` — owner-authored **in Visio 2016**:
  24 labeled lines (`Pattern 0` … `Pattern 23`), each carrying
  `LinePattern = n`, `LineWeight = 0.02 in`, two columns (left 0–11,
  right 12–23), page 16.5354 × 11.6929 in.
- `Sample/test files/lines.png` — Visio 2016 **print at 600 dpi**
  (5294 × 2475 px; calibration from the solid pattern-1 line:
  ≈ 604.4 px/in).

Method: each line's stroke row located by max-ink search around its
expected PinY; run/gap sequence extracted along x; values normalized
by the stroke width (0.02 in ≈ 12.1 px). Runs/gaps land on clean
integers (±0.1 unit), so the table below is the repeating unit with
high confidence. Leading partial segments (e.g. a 14-unit lead-in on
patterns 20–22) are the pattern's start offset — not expressible in a
plain SVG dasharray and ignored.

## Measured gallery (units of stroke width)

| LinePattern | runs · gaps | dasharray | name (descriptive) |
|---|---|---|---|
| 0 | — | — | no line |
| 1 | — | — | solid |
| 2 | 8 · 4 | `8 4` | dash |
| 3 | 1 · 4 | `1 4` | dot |
| 4 | 8,1 · 4,4 | `8 4 1 4` | dash-dot |
| 5 | 8,1,1 · 4,4,4 | `8 4 1 4 1 4` | dash-dot-dot |
| 6 | 8,8,1 · 4,4,4 | `8 4 8 4 1 4` | dash-dash-dot |
| 7 | 20,8 · 4,4 | `20 4 8 4` | long + short dash |
| 8 | 20,8,8 · 4,4,4 | `20 4 8 4 8 4` | long + two short |
| 9 | 4 · 2 | `4 2` | short dash (sysDash) |
| 10 | 1 · 2 | `1 2` | fine dot (sysDot) |
| 11 | 4,1 · 2,2 | `4 2 1 2` | short dash-dot |
| 12 | 4,1,1 · 2,2,2 | `4 2 1 2 1 2` | short dash-dot-dot |
| 13 | 4,4,1 · 2,2,2 | `4 2 4 2 1 2` | short dash-dash-dot |
| 14 | 10,4 · 2,2 | `10 2 4 2` | medium + short |
| 15 | 10,4,4 · 2,2,2 | `10 2 4 2 4 2` | medium + two short |
| 16 | 16 · 8 | `16 8` | long dash |
| 17 | 1 · 8 | `1 8` | sparse dot |
| 18 | 16,1 · 8,8 | `16 8 1 8` | long dash-dot |
| 19 | 16,1,1 · 8,8,8 | `16 8 1 8 1 8` | long dash-dot-dot |
| 20 | 16,16,1 · 8,8,8 | `16 8 16 8 1 8` | long dash-dash-dot |
| 21 | 40,16 · 8,8 | `40 8 16 8` | extra-long + long |
| 22 | 40,16,16 · 8,8,8 | `40 8 16 8 16 8` | extra-long + two long |
| 23 | 2 · 1 | `2 1` | fine dash |

Notes:

- Values >23 exist in Visio's dialog (compound/hatched patterns) but
  are not covered by the fixture; they keep the solid fallback.
- Our previous table had gaps of 3 where Visio uses 4, dash lengths of
  4 where Visio uses 8, `7/8` as `8 3 4 3` vs the measured `20 4 8 4`,
  and 6–23 unmapped (solid).
- The corpus's own labels misled the old Format-pane dropdown: legend
  masters call pattern 9 "long dash" in their gallery position, but
  the measured 9 is the short `4 2` dash; the true long dash is 16.

## What dc implements (crates/dc/src/svg.rs `line_dasharray`, #171)

The measured table verbatim for 2–23; 0/1/out-of-gallery → None.
Format pane dropdown relabeled (Dash/Dot/Dash-dot/…, Short Dash 9,
Long Dash 16, Fine Dash 23).

Corpus sweep (679 shipped templates/stencils, before = post-#169
build): 601 byte-identical, 82 differ **only** in `stroke-dasharray`
values or newly-added dasharrays on previously-solid lines.

## Cap-aware reconciliation (#235 adoption, 0.2.14 wave 3)

The table above is **painted ink** (what the 600 dpi print shows).
MisterDiagram's Visio 2021 grammar (#223/#235) quotes the same
patterns as canonical **geometry** — pattern 2 = `7/5`, 14 = `9/3/3`,
21 = `39/9/15/9` (× weight) — and the two reconcile exactly once the
line cap is accounted for: Visio strokes dashes with ROUND caps, a
round cap extends each mark by one weight (half at each end) and eats
one weight from the gap. So `geometry on = ink − 1w`, `geometry gap =
ink + 1w` (8/4 ink → 7/5 geometry; 10/2/4/2 → 9/3/3/3; 40/8/16/8 →
39/9/15/9 — all three witnessed entries match).

Dots are the degenerate mark: ink `1w` → geometry `0` → a
weight-diameter circle under the round cap. Rasterizers drop
zero-length subpaths that have no tangent, so a dot emits a `0.0001w`
lead and the following gap returns it (period unchanged) — their
missing-dots fix.

`line_dasharray` keeps the measured ink table as the evidence and
converts at emission; strokes carrying a dasharray emit
`stroke-linecap="round"`. Verified: 600 dpi re-render of `lines.vsdx`
differs from the pre-change render only inside the dash rows (0.09 %
of pixels — cap/dot shape), the painted run/gap lengths unchanged.
