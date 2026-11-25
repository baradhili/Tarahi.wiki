> **Adapted wiki copy.** Canonical source: `Analysis/stored-jump-reconciliation.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# Stored-jump reconciliation (#303 / #301)

2026-11-22 — the design record for the fix wave that made stored
line jumps track the page's crossings **in the file**, not just at
render time.

## The two defects

- **#303 item 1 (the diagonal):** `plan_connector_frame` clamped its
  planned route to the row IXs the connector already had; when the
  connector carried fewer rows than the route needed (the kreuzung
  master materializes three: MoveTo + LineTo + a deleted LineTo), the
  last planned row was overwritten with the raw endpoint — the last
  segment bent diagonally where Visio 2021 writes a four-row Z (the
  reporter's measured rows for the same move:
  `MoveTo(0,0) LineTo(0,1.1602) LineTo(0.5,1.1602) LineTo(0.5,2.3204)`).
- **#303 item 2 (the stale bump):** #294's strip is render-time only.
  A saved file kept the old `ArcTo` rows, so Visio drew the bump at
  the old crossing while nothing crossed there any more.
- **#301:** recognition compares the arc's sagitta against the page's
  LIVE radius (`is_stored_jump_arc`'s 5% band). After a
  `LineJumpFactorX`/`LineToLineX` edit, an imported stored arc fails
  the match: the old bump renders as ink again while the overlay
  draws a new hop — or, at factor 0, the bump comes back.

## The fix: two mechanisms

**1. Route-owned wholesale replace (`FramePlan.rows_replace`).** When
the route owns the connector's row set, the reroute replaces the rows
wholesale through the new dc-core `SetSectionRows` command (one
undoable step; undo restores the vector verbatim). Ownership
(`route_owned_rows` in `crates/dc-ui/src/cmd.rs`): every live row is
a straight run, or an `ArcTo` that classifies as a stored jump at the
page's CURRENT radius — the same `is_stored_jump_arc` evidence the
renderer strips with (partial rows read through the instance→master
chain; formula-driven arcs answer no). Growth also requires the
frame to span the new endpoints (both dim writes landed — the
line_frame override writes them behind band guards; a skipped
constant guard keeps the old clamp). Besides growing a three-row
instance to the Z, the wholesale normalizes a RECONCILED
hop-carrying row set (row count can exceed four) back to the bare
route on the next reroute — the per-row path would leave rows 5+
stale and the tail reconcile would read a corrupted skeleton.

**2. `ReconcileLineJumps` (dc-ui command).** The file-level twin of
the #294 strip: rewrite the page's stored jumps to the current
crossings — stale arcs drop; hops land as stored `ArcTo` rows with
`A = −radius` (the corpus-pinned form: the #294 repro's own row
`A = −0.0416667` at the No-Style radius) — so Visio opening a saved
file draws the hops Tarahi's overlay draws.

- **Hops:** `dc::jumps::page_jumps_stripping` (the jump engine lives
  in `crates/dc/src/jumps.rs` since #324 phase 1 — extracted from
  `geom.rs`, which re-exports it) — the overlay's own
  crossing walk, now carrying `Jump.jumper` (shape attribution) and a
  classification-radius override.
- **Eligibility (authored geometry is never touched):** one own
  Geometry section; every live row straight or a stripping ArcTo —
  proven by the RENDERER'S OWN WALK twice (`geometry_hit_segments`
  plain vs stripped: each stripped arc drops exactly 3 quad samples,
  so `plain == stripped + 3×ArcTo_count` means every arc strips);
  ArcTo A/X/Y literal through the chain; no live master-only rows;
  `FixedRoute` off; connector, non-Guide, LineWeight > 0.
- **Target rows:** the stripped skeleton (collinear stubs merged),
  split at the connector's own hops — `LineTo(cross−r)`,
  `ArcTo(cross+r, A=−r)`, `LineTo(end)` — mapped to row space through
  the shape's frame (`HitFrame::to_local`), which handles the corpus
  band frames (a horizontal connector's midline sits at local
  y = Height/2, not the begin corner). Idempotent: a connector whose
  rows already match the target is skipped (the kreuzung A→B keeps
  Visio's own authored rows — the fixed Z crosses at x=3.5, exactly
  where its hop already sits).
- **Hooks (all one undo step):** the `RerouteConnectors` tail (every
  move/resize/endpoint-drag/unglue), `apply_line_jump_factor` with
  the PRE-edit radius (`with_strip` — #301's normalize-on-edit;
  factor 0 straightens), `apply_line_jumps_shown` (hidden ⇒
  straighten), and `apply_connector_route_style`.

## Evidence

- The reporter's repro (`Sample/test files/kreuzung.vsdx`,
  untracked): `crates/dc-ui/tests/kreuzung.rs` moves box C to the
  measured Pin (3.0, 0.789) and pins Visio's measured Z rows, the
  current hop, one-undo restore, and save/reparse.
- The synthetic suite in `crates/dc-ui/src/cmd.rs`
  (`reconcile_jump_tests`) pins: stale→current, straighten without a
  crossing, factor edit, factor 0, hidden, the authored-semicircle
  preservation, the reroute-tail undo, idempotence.

## Known bounds

- Layer hiding is not persisted in the model (only `AddLayer` seeds
  `Visible=1`), so the reconcile uses no hidden filter — the file's
  own visibility set is what other readers see.
- `NOW()`-class formula rows and curve masters keep the #175
  translate path; connectors whose first Geometry section is partial
  against their master (live master-only rows) are skipped rather
  than absorbed.
- The overlay's near-endpoint hops (closer to a segment end than the
  radius) do not become stored arcs — they render as plain
  crossings in both engines.
