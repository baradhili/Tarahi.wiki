> **Adapted wiki copy.** Canonical source: `Analysis/rtl-text-direction.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# RTL shape-text direction in VSDX — cell evidence and renderer semantics

#257 (2026-11-13, owner re-cut from #121): canvas text direction as part of
the RTL wave. This note pins the cell set and semantics from ms-docs before
renderer work, in the `dynamic-connector-ms-docs.md` pattern. Everything here
is evidence-derived; no Microsoft content is copied.

## The headline finding: VSDX carries NO direction cell

The issue's working assumption named a Character-section `RTLText` cell
(+ `LocalizeFont`). **The VSDX schema does not have them.** [MS-VSDX]
(November 13, 2025 release) defines the complete Character-row cell set in
§2.2.8.1 ("Character Properties") as exactly:

> AsianFont, Case, Color, ColorTrans, ComplexScriptFont, ComplexScriptSize,
> DblUnderline, DoubleStrikethrough, Font, FontScale, LangID, Letterspace,
> Overline, Pos, Size, Strikethru, and Style

The published Visio XML schema reference agrees (the "Cell element
(Character Section)" page lists the same seventeen). `RTLText` and
`LocalizeFont` are **legacy VSD (binary format) cells** — `Char.RTLText`
(`visCharacterRTL`) and `Char.LocalizeFont` exist in the Visio 2003–2010
ShapeSheet/type library, and the shipped-2016 measurement (0 `RTLText` hits
across all 679 templates/stencils, 2026-11-13) is consistent with them not
surviving the VSDX writer at all.

**Consequence:** a VSDX paragraph's base direction is carried by the TEXT
ITSELF — the Unicode bidi classes of its characters (plus any explicit
bidi control characters a producer embedded). There is no per-shape or
per-run direction flag to read. (The SVG `TextDirection` cell lives in the
Text Block Format section and controls vertical-stack writing modes
(0 = horizontal; 1/2/3 = vertical stack variants), not RTL/LTR run order.)

This matches what the writer's corpus shows: Arabic-script shape text
(when it appears at all) renders direction-correctly in Visio through the
standard Unicode bidi algorithm with an implied paragraph base direction.

## Base-direction model (what our renderer reconstructs)

Visio derives a paragraph's base direction from its content — the
first-strong-character rule editors use when no explicit flag exists,
overridable by explicit embedding marks a producer may have written into
the text. Our reconstruction (`dc::svg`, 2026-11-13):

1. **Explicit override first.** A paragraph beginning with U+202B (RLE) is
   RTL-base; U+202A (LRE) is LTR-base. (The #257 direction toggle writes
   these — see below.)
2. **First strong character otherwise.** Scan the paragraph for the first
   character with bidi class R or AL (→ RTL base) or L (→ LTR base);
   neutrals (spaces, punctuation, numbers EN/AN, marks) are skipped.
   No strong character → LTR base.

This is `unicode_bidi::BidiInfo::new(text, None)` semantics (per-paragraph
first-strong), which is also what the 0.2.9 shaping floor can compute —
`textmetrics::shape_width_em` moved from the hardcoded `Some(Level::ltr())`
base to `None` for exactly this agreement. Total advance is invariant under
base level (the visual-run permutation sums the same glyph advances), so
wrap decisions and the cached `TEXTHEIGHT` values do not move; the *visual
segment order* is what the base decides.

## Complex-script cells (Character section, per the spec)

Quoted verbatim from [MS-VSDX] §2.4.4.61/§2.4.4.62:

> **ComplexScriptFont** — The ComplexScriptFont cell is a vFont structure
> that specifies the font used for complex script characters in a text run.
> … If the value of the structure is equal to zero or if the font specified
> does not include complex script characters, the font specified by the
> sibling Font Cell_Type element is used in its place.

> **ComplexScriptSize** — … specifies the font size used for complex script
> characters in a text run. … If the value of the structure is greater than
> zero, the font size is equal to the value of the structure. If the value
> of the structure is equal to zero, the font size is equal to the value of
> the sibling Size Cell_Type element. If the value of the structure is less
> than zero, the font size is equal to the absolute value of the structure
> multiplied by the value of the sibling Size Cell_Type element divided by
> 100.

Implementation cut: paragraph granularity — a paragraph whose base is RTL
resolves `ComplexScriptFont`/`ComplexScriptSize` (first Character row,
instance→master chain, same resolution path as `Font`/`Size`) and uses them
for the whole paragraph. Per-RUN styling exists in the format (Character
rows + `<cp IX=…>` run-boundary markers inside `<Text>`), but the corpus
carries no multi-run RTL text and the renderer is already first-row-only
for Latin runs — the run-boundary model stays out until a fixture shows
one. `LocalizeFont` does not exist in VSDX and is not modeled.

## HorzAlign semantics under an RTL base

[MS-VSDX] §2.4.4.147 (`HorzAlign`, Paragraph row):

> 0 — Specifies that the paragraph is left aligned. · 1 — centered ·
> 2 — right aligned · 3 — justified · 4 — distributed.

Visio's RTL editions read 0/2 as *start/end* relative to the reading order
(a right-aligned Visio RTL paragraph carries HorzAlign=0). Under an RTL
base paragraph our renderer therefore maps: **0 → visual right edge, 2 →
visual left edge, 1/3 unchanged (center; justify renders as center-side
start)**. This is the one semantics this note cannot yet pin from a
fixture — see below.

## SVG export (the usvg-0.49 constraint)

resvg/usvg 0.49 hardcodes the bidi base to LTR (`BidiInfo::new(text,
Some(Level::ltr()))` in `usvg-0.49.0/src/text/layout.rs`) and ignores the
SVG `direction`/`unicode-bidi` presentation attributes — the only lever is
Unicode bidi control characters in the text content. The measured export
shape (#35 approach, raster-validated):

- the `<text>` element keeps `text-anchor` semantics as **visual-left
  start**: the renderer computes each line's visual LEFT edge itself and
  emits `x` there with `text-anchor="start"`, plus `direction="ltr"` on
  the element when an RTL line is present;
- an RTL-base line's content is wrapped in U+2067 (RIGHT-TO-LEFT ISOLATE)
  … U+2069 (POP DIRECTIONAL ISOLATE), which makes usvg's LTR-base algorithm
  lay the line out with the correct RTL segment order inside the isolate;
- per-line `<tspan x= y=>` positioning is unchanged; PNG and SVG agree by
  construction because wrap metrics and raster shaping both sum the same
  harfrust advances (isolates are zero-width).

## The direction toggle (dc-ui context menu)

Visio's RTL editions carry "Right-to-Left text" in the Paragraph group of
the text UI. Since VSDX has no `RTLText` cell, Tarahi's undoable toggle
(right-click ▸ Right-to-Left Text) persists the direction the only way the
format can carry it: **explicit embedding marks in the text** — it
prepends U+202B to every paragraph of the shape's text (or strips leading
U+202A/U+202B to toggle back) through the existing `SetText` command path,
one undo step. The renderer's explicit-override rule (above) is what makes
that state visible; plain text without marks keeps first-strong behavior,
so ordinary Arabic text needs no toggle to render correctly.

## Pending fixture confirmation

Both CrossOver Visio bottles were removed 2026-11-09, so nothing is
measurable live. When the owner can produce a Visio-authored RTL fixture
(an Arabic/Hebrew Visio edition saving a .vsdx with mixed-direction shape
text), confirm: (a) whether the writer emits any bidi control characters
or a direction-hinting cell our cell inventory missed; (b) the
HorzAlign start/end reading under an explicit RTL paragraph; (c) whether
multi-run `<cp>` boundaries with differing ComplexScriptFont occur in
practice. Until then the first-strong + explicit-marks model and the
paragraph-granularity cut stand as the evidence-backed reconstruction.
