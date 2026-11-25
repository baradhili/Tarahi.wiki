> **Adapted wiki copy.** Canonical source: `Analysis/connector-families-238.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# #238 — connector families: the drag & glue sweep (2026-11-08)

The investigation swept **every master of both built-in connector
stencils** (US `connec.vssx` = 68 masters, metric `connec-m.vssx` = 69 —
`Bottom to side 1` exists only in the metric set) through the exact
write sets the GUI runs on drag & glue: `AddMasterInstance` (the
stencil drop), the endpoint-drop glue commit (glue formulas +
`AddConnect` records + the #179 reroute-by-ID), the move of a glued
target (`MoveShape` + the deferred `RerouteConnectors`), and undo of
every phase — verifying the plan (resolved endpoints, no local rows
materialized) and the render (ink bounds covering the glue sites) at
each step.

Tooling (committed on `0.2.11`):

- `cargo run -p vsdx --example connec_inventory -- <stencil>` —
  per-master classification dump (row types, frame formulas, guards,
  triggers, connection points).
- `cargo run -p dc-ui --example connec_exercise -- <stencil>` — the
  sweep (`STATIC_ONLY=1` probes the no-trigger glue path;
  `DEBUG_MASTERS=` dumps per-phase cell state).
- `crates/dc-ui/tests/connec_families.rs` — the permanent regression
  net (green set pinned; the broken classes are `#[ignore]`d
  acceptance tests for the fix issues).
- `cargo run -p dc-ui --example jump_probe` — the line-jump hop cases
  (#238 comments 2–3).

## Family classification (US = metric except where noted)

| family | count | frame signature | masters |
|---|---|---|---|
| route-frame | 1 | `ObjType=2`, all XForm cells `GUARD(EndX-BeginX)`-style | Dynamic connector |
| signed | 27/28 | `Width=GUARD(EndX-BeginX)` (or `GUARD(ABS(…))`), rows MoveTo/LineTo | Elbow 1/2, Side to side 1/2, fixed directional, trees (square), Universal, Layout, Angled… |
| chord | 37/38 | `Width=SQRT((EndX-BeginX)^2+(EndY-BeginY)^2)`, `Angle=ATAN2(EndY-BeginY,EndX-BeginX)` | Line-arc/Line/Line-curve connector, Curve connect 1/2/3, Wavy 1/2, Directed line 1/2, Flow director 1/2, 1-D single/double/open, trees (sloped), Bus, Ethernet, Comm-link, arrowheads… |
| 2D non-connector | 1 | no `BeginX` | Star |

Only `Dynamic connector` carries `ObjType=2`; **14 masters carry
`BegTrigger`/`EndTrigger`+`WalkPreference` on the master** (the glue
signature `is_connector_in` resolves through the chain).

## Sweep verdict (identical on both stencils; 39 green / 30 red US)

1. **Drop + render is healthy for all 67 1D masters** (both stencils):
   the `AddMasterInstance` XForm1D snapshot renders ink everywhere.
   But the snapshot **materializes every XForm cell as a literal**
   (`Height=0`, `Angle=0`, `f=None`), masking the master's guarded /
   formula cells from the moment of the drop.
2. **Signed-frame masters (27) glue, track and undo byte-exact.**
   Their guarded formulas reference `BEGINX/ENDX/WIDTH/HEIGHT`, the
   reroute's `formula_tracks` re-evaluates them through
   `SetGluedCell`, and the render follows. This is the corpus
   dynamic-connector model working across the surface — pinned by
   `signed_frame_masters_glue_track_and_undo`.
3. **25 chord masters refuse endpoint glue outright** (#248). Their
   master `Height` is a plain locked literal (`LockHeight=1`,
   `Height` has no formula). The reroute plan's fallthrough writes
   `Height` as a plain literal (`SetCell`), `protection_refusal`
   refuses it, and the **transactional glue `Macro` rolls back** —
   the user drags an endpoint onto a shape and nothing glues.
   Affects: Line connector, Line-arc connector, Line-curve connector,
   Curve connect 1/2/3, Wavy 1/2, Directed line 1/2, Flow director
   1/2, Jumper, Flexi-arrow, Dotted line, Dot & arrow, Mid-arrow,
   Mid-arrow dotted, Single/Double arrowhead, Hollow connect 1, the
   sloped trees (Double/Multi-tree sloped AND square).
4. **5 masters glue but the ink never tracks the far end** (#248 for
   the chord members, #249 for the signed ones): `2 lines`,
   `4 lines` (chord — Height is `GUARD(Controls.Row_1.Y)`, the band
   separation; the plan never refreshes it and `Angle` stays 0, so
   the ink renders flat and unrotated from the begin pin),
   `Arced arrow` (same chord class), and `2-line elbow` /
   `4-line elbow` (signed frame but the authored band ignores
   `Height` — the knee formulas reference `Scratch`/cross-rows the
   render env can't evaluate).
5. **9 chord masters pass by accident** (#248's distortions): their
   `Height` is an unlocked literal, so the plan writes the endpoint
   box (`Height = dy`, `Angle` stays 0) and the master ink **stretches
   unrotated** by `(w/mw, h/mh)` — e.g. Ethernet's band stretched
   10.8× vertically. They cover both glue sites (harness-green) but
   are visually wrong; Visio rotates the chord frame and keeps the
   authored Height. Root causes for the whole chord class:
   - `plan_connector_frame`'s `chord_frame` detector requires local
     `F="Inh"` geometry rows (#226's corpus pattern) — a fresh
     instance has **no local rows**, so chord framing never engages;
   - the plan's literal-frame fallthrough writes dims the master
     owns (formula-driven or locked), instead of refreshing only
     formula-driven caches and skipping master-owned literals.

## Line jumps (#238 comments 2–3) — #251

- The hop pass runs **unconditionally** (canvas overlay
  `app.rs` jump_fx and the export walk) — Visio gates jumps behind
  Page Setup ▸ Layout and Routing ▸ Show Line Jumps (owner comment 3;
  the corpus page carries `RouteStyle=3` but no explicit jump cells —
  all defaults).
- The "hit more than once" screenshot: `line_jumps` walks **segment
  windows of flattened polylines**, so one geometric crossing of two
  curves can hop per sample-window pair — for shallow arcs the
  entry/exit hops converge and overlap (`jump_probe`: line vs arc
  belly = 2 hops at (0.57, 0.90)/(1.43, 0.90); flatten a shallower
  arc and the pair converges). Visio hops a crossing region once.
- Vertex/T-touch cases are already deduped by the epsilon rules
  (probe cases 2–4 all yield ≤1 hop).

## Connector detection (#238 comment 4) — #250

`is_connector_in` = `ObjType=2` (local or chain) OR (`BeginX` +
`BegTrigger`/`EndTrigger`). Confirmed gap: a connector whose glue is
**static-only** (`PAR(PNT(...))`, no trigger cells — exactly what the
endpoint tool writes when only connection-point glue is involved) and
which lacks `ObjType=2` (54 of the stencil masters) is **invisible to
`RerouteConnectors`** — the endpoint caches keep the pre-move pose
forever (probe: `STATIC_ONLY=1` on `Elbow 1`). The ObjType=2 Dynamic
connector reroutes fine static-only, and dynamically-glued shapes get
triggers written, so the exposure is: stencil-master connectors
statically glued in our app + user-authored connectors that mimic
Visio's #226 trigger-less pattern. The rule should key on glue
ownership (XForm1D + `PAR(PNT)`/`_WALKGLUE` formulas or Connect
records), not per-master cell filters.

## Visio 2010 oracle (what each fix issue must pin)

The live-bottle spot checks belong with the fixes (save-as after a
glue/move; toggle Show Line Jumps and diff the PageSheet):

- #248: drop a chord master (Line connector, Curve connect 1), glue
  both ends in Visio, move a shape, Save As — inspect what Visio
  writes on the instance (which caches refresh; whether Height/Angle
  materialize) — that pins the cache-refresh semantics.
- #251: toggle Show Line Jumps off/on; diff the PageSheet cells
  (expected: the PageLayout/`PageLineJumpDirX/Y` + jump-size factor
  cells and the display switch).
- Corpus-authored evidence already in hand: `utilisation.vsdx`'s
  glued Line-arc instances carry `F="Inh"` rows + trigger cells (the
  #226 chord pattern), i.e. Visio materializes inherited rows on
  glue-driven edits — the fresh-instance case differs only in NOT
  having them yet.

Related: #108, #157, #202, #219, #226, #104/#105.
