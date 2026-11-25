> **Adapted wiki copy.** Canonical source: `Analysis/arrow-gallery-visio2016.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# Visio 2016 line-end arrow gallery (BeginArrow/EndArrow values)

Evidence collected 2026-10-31 while fixing GitHub #169 ("single Visio
arrows draw as double arrowheads"):

- The shipped Visio 2016 Line ▸ Arrows gallery screenshot (owner
  capture) — the numbered list `Arrow 0` … `Arrow 45+`.
- `Sample/test files/arrows.vsdx` — owner-authored **in Visio 2016**:
  51 labeled lines (`Arrow 0` … `Arrow 50`), each carrying
  `EndArrow = <n>`, two columns (left 0–25, right 26–50).
- `Sample/test files/arrows.png` — Visio 2016 **print of that page at
  600 dpi** (page 16.5354 × 11.6929 in; the export crops the gallery
  region; calibration from the known line endpoints gives
  ≈ 603.6 px/in, consistent with 600 dpi + print margins).

Method: glyph crops taken per value from the print via the vsdx
geometry (deterministic pixel↔inch mapping), classified by fill ratio
/ edge-run structure, cross-checked against two independent reads of
the gallery screenshot. Fine per-value *sizes* (the gallery carries
several width variants of the same triangle) were not pinned to the
pixel; see "Open refinements".

## Observed gallery (values that matter to the corpus)

| Value | Visio 2016 draws | Confidence |
|---|---|---|
| 0 | no arrowhead | certain |
| 1 | narrow **open** V (unfilled 2-prong) | high (2026-11-06 re-read) |
| 2 | small filled triangle | high |
| 3 | **open** wide V | high (2026-11-06 re-read) |
| 4 | **classic filled triangle** — the corpus default (most shipped masters) | high |
| 5 | filled triangle, wide (curved-in base) | high |
| 6 | narrow filled triangle, long | high (2026-11-06 re-read) |
| 7 | open fork (concave-back barbs, unfilled) | high |
| 8 | filled stealth dart (concave back) | high (2026-11-06 re-read) |
| 9 | slanted dimension tick (~45°) — dimension stencils (dimarc) use this | high |
| 10 | filled circle | high |
| 11 | filled **square** | high (2026-11-06 re-read) |
| 12 | open double chevron (`>>`, unfilled, shaft passes through) | high |
| 13 | **single filled arrowhead, plain base** — NOT a double | certain (the #169 report) |
| 22 | open diamond (dbidef1x) | high (2026-11-06 re-read) |
| 25 | double perpendicular tick (line passes through; dbcrow) | high (2026-11-06 re-read) |
| 34 | open diamond + open circle composite | high (2026-11-06 re-read) |
| 35 | tick + filled circle composite | high (2026-11-06 re-read) |
| 36–40 | tick/circle and double-head forms — see the full table below | (superseded there) |

Load-bearing facts:

1. **No value renders a stacked double below the chevron entries** —
   in particular `13` is a single head. Our pre-#169 renderer drew 13
   as two filled chevrons, which is exactly the reported "double
   arrows".
2. `4` — the value most shipped connector masters carry and the value
   our Connector Tool writes — is the **classic filled triangle** in
   Visio, not a stealth dart. (Our old stealth-at-4 with its 50 %-deep
   notch read as "two stacked triangles" at real sizes.)
3. The stealth dart lives at `8`; the filled circle at `10`; the
   filled square at `11`; the open diamond at `22`.

## What dc implemented after #169 (crates/dc/src/svg.rs)

The #169-era marker table; both later passes below superseded parts
of it (the #158 pass wrongly, the 2026-11-06 re-read correctly).
Unmapped values keep the filled-triangle fallback. The double chevron
glyph moved from 13 to 35 (filled) with the open variant at 12/34.
The Format pane dropdown relabels to match (and offers the true
double via 35).

Corpus sweep (679 shipped templates/stencils): 659 byte-identical, 24
differ **only** inside marker `<defs>` — the intended glyph swaps.

## #158 fixture pass (2026-10-31): values 7–45 pinned — SUPERSEDED

**Misread — superseded by the 2026-11-06 re-read below.** The pass's
crops/profiles mis-clustered the open heads; the "load-bearing
corrections" here are wrong (22 IS the open diamond, 25 IS the double
tick — the first-pass table had both right).

The 600 dpi fixture pass classified every value by glyph crops (the
shaft-masked head bbox, column profiles, and visual reads of labeled
contact sheets):

| Value(s) | Glyph (family) | Confidence |
|---|---|---|
| 8, 28 | small open chevron (thin V) | high |
| 14, 16–21, 29–31, 39 | **filled double chevron** (`>>` solid) | high (14/16–18 visual; family by profile) |
| 15 | plain filled triangle, medium | high |
| 22 | filled double chevron, longest | high |
| 23, 24, 32, 33, 36, 37, 43 | open double chevron (12's family) | medium-high |
| 25, 38, 45 | open double chevron, wide (34's glyph) | medium |
| 26 | small filled triangle | medium |
| 27 | **double hash/tick** (two parallel slanted ticks) | high |
| 35 | filled double chevron (already pinned) | high |
| 40 | **double open (hollow) diamond** | medium |
| 41, 42, 44 | open (hollow) diamond | medium-high |
| 46–50 | **no head — bare line end** | high |

Load-bearing corrections vs the earlier note:

- The old "no value below 34 is double-headed" claim (a #169-era
  over-generalization) is WRONG: the left-column fixture rows 14–22
  clearly stack two solid chevrons. 13 stays single (that part of
  #169 holds).
- The old medium-confidence read "22 = open diamond" was a misread —
  22 is the longest filled double; the open diamond lives at 41/42.

## Full gallery re-read (2026-11-06): all values 0–50 pinned from the print

Re-reading the 600 dpi Visio print at full resolution (3× head crops,
band-detected per row, both columns) superseded the 2026-10-31
"fixture pass" classifications above — that pass had mis-clustered
the open heads 14–22 into a "filled double chevron" family and moved
22/25 off their (correct) first-pass reads. The verified gallery:

| Value | Visio 2016 draws |
|---|---|
| 0 | bare line end |
| 1 | narrow open V (unfilled 2-prong) |
| 2 | small filled triangle |
| 3 | open wide V |
| 4 | classic filled triangle |
| 5 | filled triangle, wide (curved-in base) |
| 6 | narrow filled triangle, long |
| 7 | open fork (concave-back barbs) |
| 8 | filled stealth dart (concave back) |
| 9 | slanted tick (~45°, leaning "/" through the tip) |
| 10 | filled circle (centered ON the endpoint) |
| 11 | filled square (centered ON the endpoint) |
| 12 | ONE wide open V (len 3; the "double chevron" label here was a misread — corrected by the #185 re-measure) |
| 13 | filled triangle, plain base (single) |
| 14 | open triangle, large (flat base) |
| 15 | open triangle, small |
| 16 | open triangle, medium-large (flat base) |
| 17 | open triangle, medium (concave rear) |
| 18 | open triangle, convex rear (the base bulges AWAY from the tip; "concave" here was a misread — corrected by the #185 re-measure) |
| 19 | open barbed head (concave-back, pointed) |
| 20 | open circle (ring, centered ON the endpoint) |
| 21 | open square (centered ON the endpoint) |
| 22 | open diamond |
| 23 | single slanted tick (45°, leaning "\" behind the tip; line passes through) |
| 24 | single perpendicular tick |
| 25 | double perpendicular tick (line passes through) |
| 26 | triple perpendicular tick |
| 27 | three-pronged open fork (crow's foot) |
| 28 | crow's-foot fork + perpendicular tick |
| 29 | open fork barbs + open circle |
| 30 | open circle + perpendicular tick |
| 31 | perpendicular tick + open circle |
| 32 | double tick + open circle |
| 33 | triple tick + open circle |
| 34 | open diamond + open circle |
| 35 | perpendicular tick + filled circle |
| 36 | double tick + filled circle |
| 37 | triple tick + filled circle |
| 38 | open diamond + filled dot (#239 fixture pass: the 600 dpi print's center-line runs a hollow interior — the earlier "filled" read was the low-res gallery's) |
| 39 | double filled triangle (two solid heads) |
| 40 | double open triangle (two hollow heads) |
| 41 | open circle (line ends at the ring) |
| 42 | filled circle (line ends at the dot) |
| 43 | open double chevron (`>>`, shaft through; the true `>>` — 12 is the single wide V) |
| 44 | perpendicular tick + open chevron |
| 45 | perpendicular tick + open double chevron |
| 46–50 | bare line ends |

Load-bearing facts:

1. **13 is a single head** (the #169 report holds). The single filled
   triangle is the whole 13 story; no stacked double appears below
   the chevron/double entries (12, 39, 40, 43).
2. **The 2026-10-31 "corrections" were themselves wrong.** Rows
   14–22 do NOT stack chevrons — they are Visio's open-head set
   (large→small triangles, concave backs, ring, square, diamond).
   15 is an open triangle (not filled). 22 is the open diamond (the
   first-pass read was right). 25 is the double tick (the first-pass
   read was right). 23/24 are single ticks, not open chevrons.
3. `4` — the value most shipped connector masters carry and the value
   our Connector Tool writes — is the **classic filled triangle**.
4. Values 26–45 are the dimension/measure set: perpendicular tick
   counts (1–3), the crow's-foot fork, and tick/glyph composites
   read left-to-right with the glyph AT the line tip.

`crates/dc/src/svg.rs` currently implements the 2026-10-31 mapping —
which contradicts the print for the values above (filled doubles in
place of the open heads 14–22, chevrons in place of the ticks
23/24/25, and the composites 26–38 as plain families). The
correction is tracked in GitHub issue #199.

## Per-value sizes and physical unit law (#185/#170, 2026-11-07): DONE

The size refinement is implemented in `crates/dc/src/svg.rs`. The
authoritative evidence was the 600 dpi print re-measured
pixel-exactly (calibration: row spacing 210 px / 0.35 in = 600.0
px/in; lines at x 0.75–3.25 / 5.75–8.25 in; the fixture lines carry
LineWeight 0.02 in and EndArrowSize 2 → the head unit = 1.44 + 2.52
= 3.96 pt = 33.0 px), cross-checked against the #223 parity
witnesses (a 154-marker weight sweep + a 540 begin/end matrix
against Visio 2021). Where the two ever disagreed, the print won.

Adopted (all measured):

- **Unit law**: head unit = LineWeight + C[EndArrowSize], C =
  [1.44, 1.8, 2.52, 3.24, 3.96, 9, 18] pt for sizes 0–6 — verified
  in the print (the 0.75-unit dot of arrow 10 measures 24.6 px =
  0.75 × 33.0).
- **Per-kind geometry in that unit** — triangles 2 units tall with
  per-kind lengths (2/15: 1, 3/4/16: 2, 12/13/14: 3), ticks/bars
  1.5 tall at 1.5 + 0.75·i, circles r 0.75 (the 35–37 dots
  0.825), the diamond 4.5 × 2.25, chevrons as 2-unit V's. Print
  corrections the re-measure forced: **12 is ONE wide open V
  (len 3) and 43 is the true double chevron (len 4)** — the
  2026-11-06 table's "12 = open double chevron" was a misread;
  **9's tick leans "/" THROUGH the tip** while **23's leans "\"
  behind it** (the old glyphs had 9 reversed); **10/11/20/21
  straddle the tip centered** (the old glyphs trailed behind); the
  rears of 5/8 are concave circular arcs and of 6/18 CONVEX arcs
  centered at the tip (R = √5 through (2, ±1) — the old "18 =
  concave base" was a misread; rear-edge profiles measured).
- **Shaft setback** (how far the line stops short of the tip, in
  units): 0 for the pass-through set 1, 3, 7, 9, 12, 23–28,
  43–45; 0.75 for 10/11/20/21/42; 1 for 2/15; 1.5 for 31–33,
  35–37, 41; 1.65 for 19; 1.75 for 5/8/17; 2 for 4/16; 2.25 for
  6/18; 3 for 13/14/29/30; 4 for 39/40; 4.5 for 22; 6 for 34/38.
  The print confirms hollow interiors stay hollow (the shaft
  stops at the rear edge; 31–33's ticks float beyond the trimmed
  shaft). Implementation trims the path by arc length — single
  open contours only; closed loops and multi-subpath data never
  trim.
- **Diamond shaft trim (#239)**: the open diamonds (22, 34/38)
  trim TWO PENS short of their rear vertex, not at it — the
  ink-tangency rule. Refined fixture pass on the 600 dpi print
  (33.0 px = 1 unit, pen 12–13 px): the run-anatomy column scan
  puts 22's last on-axis shaft ink at 125 px ≈ 3.79 u of its
  4.5 u rear vertex (≈147 px), and 34/38's at ≈181 px ≈ 5.45 u
  of 6 (vertex ≈198 px) — both families fit ONE rule: the shaft
  stops where its ink would first touch the outline's ink, i.e.
  the outline center one full pen off-axis, which the slope-½
  rear halves double (`rear − 2 × pen`; geometric stops 3.77 u /
  5.27 u, butt-cap and AA residuals inside ±0.2 u). The
  flat-rear hollow heads (14 & family) keep the full extent:
  their trim lands UNDER the rear stroke (k14's on-axis ink runs
  into the rear stroke's x-range — the stop is invisible within
  ±1 pen), so the earlier "≈0.3 u short" read was stroke-ink
  geometry, not a different trim. Implemented as
  `diamond_shaft_trim` (floored at half the setback so a fat pen
  never pushes the stop past the widest point).
- **Begin setback** = end setback − max(1% of it, 0.36 pt),
  floored at zero (the witness formula; the fixture carries no
  begin arrows, so this is witness-only evidence).
- **Zero-weight exception** (SVG): the head draws with the 0.75 pt
  nominal pen, so its unit is C[size] + 0.75 pt.
- **Rendering mechanics**: heads are inline
  translate·rotate·scale groups of the unit-space parts (no
  `<marker>` defs, so the additive unit law needs no
  markerUnits scaling); begin heads face outward along the
  reversed start tangent; open parts stroke with the head pen,
  round caps/joins; filled parts fill only (the print shows no
  pen inflation on filled glyphs).

## Open refinements

- **Diamond shaft trim**: RESOLVED by #239's fixture pass — see
  the "Diamond shaft trim (#239)" bullet above (one ink-tangency
  rule, `rear − 2 × pen`, fits both families; the previously
  irreconcilable ≈3.65/≈5.35 reads were center-line ink ends that
  bracket the geometric stops once the merged rear-vertex ink is
  separated by a run-anatomy scan). The originally-proposed
  second-size pass (to separate pen from geometry at a different
  unit) died with the oracle removal — the rule stands on the
  single-size evidence plus its physical derivation; revisit if
  an oracle prints a second size.

(Also probed while here: VISIO.EXE carries only icon resources;
VISLIB.DLL has a single bitmap and no gallery strip — the gallery is
drawn procedurally from code/data in VISLIB.DLL, not shipped as
images. The REA/Ghidra route on the 27 MB DLL still times out at MCP
import; the owner-supplied Visio-authored fixture is the better
evidence source anyway.)
