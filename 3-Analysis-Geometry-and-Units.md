> **Adapted wiki copy.** Canonical source: `Analysis/06-geometry-and-units.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# 06 — Geometry, units, and the formula language

Derived from shipped stencil/master XML (factual format observations) — this
is the specification-level input for the Rust renderer.

## Coordinate system

- Origin bottom-left, Y grows **upward** (Visio convention; `PinY` of the
  sample resistor is 6.76 on an 8.27×11.69 page). SVG/canvas backends must
  flip Y.
- Internal unit: **inch** (cells store unitless inch values; `U='MM'` marks
  the *authoring* unit of the value, e.g. `V='0.03937007874015748' U='MM'`
  = 1 mm expressed in inches).
- Page setup cells: `PageWidth`, `PageHeight`, `PageScale`,
  `DrawingScale`, `DrawingSizeType`, `DrawingScaleType`.

## Shape transform (ShapeSheet XForm cells)

| Cell | Meaning |
|------|---------|
| `PinX`, `PinY` | position of the shape's local origin in parent coords |
| `Width`, `Height` | local size |
| `LocPinX`, `LocPinY` | local rotation center (typically `Width*0.5`) |
| `Angle` | rotation, radians (unit `DEG` when authored in degrees) |
| `FlipX`, `FlipY`, `ResizeMode` | mirroring |

World transform: `T(PinX,PinY) · R(Angle) · T(-LocPinX,-LocPinY)` with flips —
identical structure to an SVG `transform`; maps 1:1.

## Geometry sections

`Section N='Geometry' IX='n'` on a sheet, with section-level cells
`NoFill`, `NoLine`, `NoShow`, `NoSnap`, `NoQuickDrag`, and typed rows:

| Row `T=` | Parameters (observed) | Path segment |
|----------|------------------------|--------------|
| `MoveTo` | X, Y | moveto |
| `LineTo` | X, Y | lineto |
| `ArcTo` | X, Y, A | circular arc to (A = bulge) |
| `EllipticalArcTo` | X, Y, A, B, C, D | elliptical arc: end (X,Y), center-ish control (A,B), angle C (`DA`), ratio D |
| `SplineStart`/`SplineKnot` | X, Y, A, … | control points |
| `Ellipse` | X, Y, A, B, C, D | center + 2 axis endpoints |
| `PolylineTo` | X, Y, A(B) | packed polyline (vertices array) |
| `NURBSTo` | X, Y, A…F | NURBS segment |
| `InfiniteLine` | X, Y, A, B | infinite construction line |
| `RelMoveTo`, `RelLineTo`, `RelQuadBezTo`, `RelCubBezTo`, `RelEllipticalArcTo` | same in *fractions of Width/Height* (2013+) |

Observed specimen (master8 junction — full circle from two elliptical arcs):

```xml
<Section N='Geometry' IX='0'>
  <Row T='MoveTo' IX='1'><Cell N='X' V='0' F='Width*0'/>…
  <Row T='EllipticalArcTo' IX='2'>
    <Cell N='X' V='0.03937007874015748' F='Width*1'/>
    <Cell N='A' V='0.01968…' F='Width*0.5'/><Cell N='B' V='0.039…' F='Height*1'/>
    <Cell N='C' V='0' U='DA'/><Cell N='D' V='1' F='Width/Height*1'/></Row>
  <Row T='EllipticalArcTo' IX='3'>…F='Geometry1.X1'…</Row>
</Section>
```

`Geometry1.X1` cross-references row 1 of Geometry section 1 — formulas may
address other cells by section-qualified names.

## Units (U attribute alphabet observed)

`MM`, `PT`, `DEG`, `DA` (angle), `DL` (drawn/local units), `STR` (string),
`BOOL`, `INT`, `DATE`, `GUID`, `COLOR`, `PER`, `PZ` (page units), `IN`, `FT`,
`CM`, `M`, `YD`, `HI`, `DA…` etc. Values are stored inch-normalized; `U`
records presentation/unit-of-authority. Cell evaluation must be unit-aware
for angle (`DEG` → radians) and boolean (`1`/`0`) conversions.

**Spec-confirmed (2026-10-15, [MS-VSDX] rev 251113 §2.5.7–2.5.8):** the `V`
attribute is **always** in internal units — `lengthInternalUnitNumber`
(inches) for distances, `angleInternalUnitNumber` (radians) for angles —
regardless of `U`. Empirical cross-check: `PageWidth V='11.6929' U='MM'` on
an A4 template is 11.6929 **inches** (297 mm), not 11.69 mm. So parsing
never converts `V`; conversion belongs in the **formula evaluator** for
literals like `0.24PT` (→ 1/72 in) or `90DEG` (→ π/2 rad) — implemented in
`vsdx::formula::unit_factor` (PT, PICA, DEG, RAD, MM/CM/M/KM, IN/FT/YD/MI,
HI, PER; unknown suffixes treated as unitless).

## EllipticalArcTo reconstruction (implemented 2026-10-15)

(A,B) is a **point on the arc**, C the major-axis angle (radians in `V`;
`U='DA'` is display-only), D the minor/major ratio. Center recovery: rotate
the three points (start, on-arc, end) by −C; the ellipse equation
`k²(x−ox)² + (y−oy)² = k²·rx²` yields two **linear** equations in (ox, oy)
by pairwise subtraction; `rx = √(k²Δx² + Δy²)/k`. Sweep/large-arc flags from
parametric angles; the SVG path frame is Y-mirrored, so math-CCW ⇒ sweep 0.
Anisotropic master→instance scaling of an ellipse goes through the
eigen-decomposition of `D·R·diag(rx²,ry²)·Rᵀ·D` (semi-axes = √eigenvalues).

The junction specimen (master8) is `MoveTo(0, W/2)` + two EllipticalArcTo
rows that reconstruct **one circle of radius W/2 as two exact half-arcs**
(end (W, W/2) via (W/2, W); back via (W/2, 0)) — locked in
`dc::svg::tests::elliptical_arc_junction_circle`.

## Formula language (subset observed in shipped content)

- Arithmetic: `Width*0.5`, `Width/Height*1`, `Width-0.23367304DL`
- String concat + quoting: `"R"&1` → `R1`
- Cross-references: `Inh` (inherit), `Geometry1.X1`, `Width*1`
- Functions seen: `THEMEVAL("LineWeight",0.24PT)`, `THEMEGUARD(…)`,
  `IF(ISTHEMED(),THEMEGUARD(THEMEVAL("VariantColor1")),RGB(0,0,0))`,
  `SHADE(color, LUMDIFF(c1,c2))`, `OPENTEXTWIN()`, `No Formula` sentinel.
- Design intent: `F` is the *expression* (author intent, re-evaluated);
  `V` is the cached evaluated value. Writers must keep both.

## Inheritance chain (critical for rendering)

A page `Shape` overrides only what differs; everything else resolves:

```
shape cells → master's shape (Master=) → master sub-shape (MasterShape=)
            → StyleSheet chain (LineStyle/FillStyle/TextStyle IDs)
            → document defaults
```

`F='Inh'` marks explicit pass-through. The Linux engine resolves this chain
at load time (materialized view) while keeping originals for round-trip.

## Style/format cells that drive rendering

Line: `LineWeight (PT)`, `LineColor`, `LinePattern`, `Rounding`,
`BeginArrow/EndArrow (+Size)`, `LineCap`, `CompoundType`, `LineColorTrans`.
Fill: `FillForegnd/Bkgnd`, `FillPattern`, `FillForegndTrans`, gradient
sections. Text: `Character` section rows (`Size PT`, Font, Color), `Para`
alignment, `TxtPinX/Y`, `TxtWidth/Height`, `TxtAngle`, `Field` rows for
auto-text. Effects: `ShapeShdw*` shadow cells, theme guards
(`QuickStyleType`, `FillGradientEnabled`…).

This cell set is the acceptance checklist for the SVG backend.
