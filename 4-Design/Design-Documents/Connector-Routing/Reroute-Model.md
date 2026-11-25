> **Adapted wiki copy.** Canonical source: `Analysis/connector-reroute-model.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# Connector reroute model (Visio 2016, #174–#176)

Evidence: owner-authored `Sample/test files/connector-test.vsdx` (two rects +
two Dynamic connectors) and `utilisation.vsdx` (48 arc connectors), plus the
corpus masters inside those packages.

## The two connector geometries in the wild

**Corpus line/straight master (connector-test master ID 4, file
`masters/master2.xml`):** every XForm cell is GUARDed and derives from the
endpoints — `PinX=GUARD((BeginX+EndX)/2)`, `Width=GUARD(EndX-BeginX)`,
`LocPinX=GUARD(Width*0.5)` … — and the master's own Geometry rows are the
**begin-corner frame**: `MoveTo(Width*0, Height*0)` → `LineTo(Width*1,
Height*1)`. I.e. local (0,0) IS the begin point and (Width, Height) IS the
end point (signed sizes; negative Height renders below the begin).

**Visio's instance snapshot (what an authored instance actually carries):**
literal rows in the *authoring pose* — for a horizontal draw that is
`MoveTo(0, H/2)` → `LineTo(W, H/2)` with an instance `Height =
GUARD(0.19685DL)` **constant band** override. So a freshly-authored
horizontal connector is a fixed-height band whose ink rides the midline —
NOT the master's begin-corner frame. Visio's own engine re-evaluates its
geometry regardless of GUARD when a glued target moves (GUARD blocks
ShapeSheet edits, not Visio's internal refresh).

## Reroute write model that follows from this (dc-ui `RerouteConnectors`)

* **Line-geometry instances** (all rows MoveTo/LineTo, #176): rewrite the
  frame to span the new endpoints — `MoveTo(0,0)`, last route row =
  `(dx, dy)`, Width/Height/LocPin/Pin refreshed through their guards
  (constant band guard INCLUDED: the formula is kept for the file, the
  cached V drives our render). This reproduces the master's own
  begin-corner semantics evaluated at the new endpoints.
* **Curve-geometry instances** (EllipticalArcTo/ArcTo/…, #175): never
  rewrite rows to a polyline — translate the existing literal rows by the
  endpoint's page delta per axis (only where that axis's size tracks), and
  refresh only the endpoint-tracking guard caches.
* Undo captures every cell/row write, so one undo returns the exact
  original bytes, including the band pose and `Inh` inherits.

Verified live on connector-test.vsdx: dragging rect 2 diagonally moves
EndX/EndY onto its connection point, Height cache = −1.083 in with the
`GUARD(0.19685DL)` formula intact, rows (0,0)→(2.756, −1.083), render
origin = begin point, origin + last row = end point on the moved rect;
Ctrl+Z restores everything byte-exact.
