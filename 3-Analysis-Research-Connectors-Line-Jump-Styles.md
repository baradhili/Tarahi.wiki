> **Adapted wiki copy.** Canonical source: `Analysis/line-jump-styles.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# Line jump styles — the evidence table (#324 phase 4)

The style ↔ cell ↔ row-encoding table behind `dc::jumps::JumpStyle`,
the overlay/export painters and `ReconcileLineJumps`'s row writer.
Recorded BEFORE the code, per the phase plan. No live oracle — the
witnesses are [MS-Learn]'s enumeration, MisterDiagram's
Visio-2021-measured parity dumps (their `docs/file-format-parity.md`,
cleanroom: observed-behavior evidence, nothing copied), and our own
Visio-authored fixtures.

## Cells

- **Page `LineJumpStyle`** (Page Layout section, `resolve_page_layout_cell`,
  absent = 0). Corpus: `Theme_u.vssx`/`orgico_u.vssx` carry `LineJumpStyle 0`
  on the PageSheet — the cell name is corpus-confirmed.
- **Connector `ConLineJumpStyle`** (Shape Layout section, chain-resolved).
  Corpus: value 0 on the same stencils' connectors. `0` = the page
  default (the `ConLineJumpCode` convention); a nonzero value is that
  connector's own style.

## Values ([MS-Learn] LineJumpStyle cell)

| Value | Display name | Automation constant | Style |
|---:|---|---|---|
| 0 | Arc | `visLOJumpStyleDefault` | the semicircle (Default = Arc) |
| 1 | Arc | `visLOJumpStyleArc` | the semicircle |
| 2 | Gap | `visLOJumpStyleGap` | the line breaks; nothing bridges |
| 3 | Square | `visLOJumpStyleSquare` | rectangular hump |
| 4 | 2 sides | `visLOJumpStyleTriangle` | triangular hump |
| 5 | 3 sides | `visLOJumpStyle2Point` | polygonal hump |
| 6 | 4 sides | `visLOJumpStyle3Point` | polygonal hump |
| 7 | 5 sides | `visLOJumpStyle4Point` | polygonal hump |
| 8 | 6 sides | `visLOJumpStyle5Point` | polygonal hump |
| 9 | 7 sides | `visLOJumpStyle6Point` | polygonal hump |

Unknown values fall back to Arc (the safe default family).

## Row encodings — MisterDiagram's Visio-2021 witnesses

All styles live in the SAME bounding box over the slot: **2·r wide
along the run, r tall** (`r` = the page's resolved jump radius, the
#294 identity). The slot is centered on the crossing; the witness rows
(default radii, r = 1/24 in, crossing at local x 2.5 on a 5 in × 0.25 in
connector whose line runs at local y = Height/2):

| Style | Mid-run rows | Bump geometry |
|---|---|---|
| Arc (0/1) | `LineTo(at−r) · ArcTo(at+r, A=−r) · LineTo` | semicircle, apex r — our corpus-pinned form (#294) |
| Gap (2) | `LineTo(at−r) · MoveTo(at+r) · LineTo` | none — the row set is two strokes |
| Square (3) | `LineTo(at−r) · PolylineTo(at+r, A=POLYLINE(0,0, fxₐ,fy, fxᵦ,fy)) · LineTo` | rectangle: risers AT the slot ends, flat top at line+r |
| 2 sides (4) | `LineTo(at−r) · PolylineTo(at+r, A=POLYLINE(0,0, 0.5,fy)) · LineTo` | triangle: single apex at the crossing, line+r |

Witness values (`route/jump-square`, `route/jump-two-sides`):

- square: `A = POLYLINE(0, 0, 0.49166666666667, 0.66666666666667,
  0.50833333333333, 0.66666666666667)`
- 2 sides: `A = POLYLINE(0, 0, 0.5, 0.66666666666667)`

### The POLYLINE normalization

[MS-Learn] POLYLINE(xType, yType, …): the leading type flags say how
to read the pairs — `0` = a **percentage of the shape's Width /
Height**, `1` = local coordinates. Both witnesses use `(0, 0)` —
fractions of the SHAPE's `Width`/`Height` cells. Denormalized:

- 2-sides apex = (0.5·W, 0.6667·H) = (2.5, 0.16667) = the crossing,
  line(0.125) + r(1/24) ✓ — a base-2r, height-r triangle.
- square risers = (0.49167·W, 0.6667·H) and (0.50833·W, …) = exactly
  the slot ends (2.4583, 2.5417), flat top at line + r.

(The 0.6667 fy is NOT LineJumpFactor — it is (H/2 + r)/H for that
shape, where r happens to be H/6. The fractions are shape-relative by
construction.)

### Unwitnessed: 3–7 sides (values 5–9)

No witness exists for the polygonal family. Implemented as the
natural reading of the display names — an N-segment hump INSCRIBED in
the semicircle (vertices at angles π·i/N, i = 1..N−1; N = 2 reduces to
the witnessed triangle). Marked unwitnessed; a corpus or reporter
fixture that pins these replaces the construction.

## Strip / rewrite semantics (why no classifier change is needed)

The hit walk treats a `PolylineTo` row as its straight chord and a
mid-route `MoveTo` as a pen-up break — both forms are ALREADY their
"stripped" equivalent for crossing math (a stored gap's fake
slot-start→slot-end window lies ON the run and crosses nothing).
`ReconcileLineJumps` therefore:

- accepts `PolylineTo` rows whose `A` is a `POLYLINE(0,0,…)` whose
  denormalized controls stay inside the 2r × r box over the row's
  chord (a stored hop; authored polyline art keeps its rows), and
  mid-route `MoveTo` skips that are collinear with the run and
  ≈ 2·r long (a stored gap), as route-owned;
- writes the page/connector style's rows per hop (`A = −r` arc, the
  `MoveTo` break, or the `POLYLINE(0,0,…)` fractions);
- is idempotent per style: the walk sees every written form as the
  straight run, and the write-skip comparison matches the target's
  X/Y — Visio's own stored styled hops at current crossings are kept.

The reconcile's old `axis_aligned` gate (PR #305: the classifier once
required an axis-aligned chord) is retired — phase 3 dropped that
condition and the d04 fixture proves diagonal recognition end to end.
