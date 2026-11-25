> **Adapted wiki copy.** Canonical source: `Analysis/layer-invalidation.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# Layer invalidation catalogue (GitHub #124, item 5)

The #93 per-shape layer cache invalidates through `dc_core::TouchList`
routed by `dc_ui::layers::ShapeLayers::touch`. This note is the
conservative-invalidation catalogue the issue asks for — which touches
re-render what, and which global changes force full repaints — mirroring
DesignCraft's `damage.rs` conservative list (`storytold/designcraft`,
commit `ded7c7a`). Every row is pinned by a test named below; a change
that alters a row's decision should update the pin in the same commit.

## Per-touch decisions (`ShapeLayers::touch`, `crates/dc-ui/src/layers.rs`)

| Touch | Effect on the layer store | Raster cost | Pinned by |
| --- | --- | --- | --- |
| `Ink` (content edit) | touched shape's version bumps; its SVG/tree re-serialize + re-render — or, when the edit is a localized sub-shape edit (#219, below), a damage-region patch composites into the existing texture | O(shape), or O(damage) for a patch | `render_perf::idle_frames_are_free_and_commits_scale_with_the_shape` — a resize commit runs each `page/*` stage exactly once at n=500 and n=2000 |
| `Move` (pure translation) | bounds recomputed; version untouched — the texture is translation-invariant | zero raster | same test — a move commit runs zero `page/*` stages |
| `Membership` (added/removed) | entry + bounds + version dropped (byte accounting released, #124 item 4) | zero (recreated on demand) | `layers::membership_and_clear_release_their_bytes` |
| `Order` (z-order change) | nothing — paint order is read live at composite time | zero | (behavior asserted by z-order interaction tests, `tests/interactions.rs`) |
| page-scoped touch (any `touched.pages` entry for the current page) | whole store cleared | full re-fill (progressive, off-thread) | `layers::clear` monotonicity pins in `layers::superseded…`/`stale_completions…` |

## Damage-region patching (`Touched::sub`, #219)

The cell-edit commands (`SetCell`, `SetText`, `SetRowCell`, `SetGluedCell`,
`SetCellCache`, `SetSectionRowType`, `RemoveSectionRow`) name the EDITED
(possibly nested) shape in `Touched::sub` when it differs from the
top-level ancestor. The layer store pairs that sub-shape's pre- and
post-edit focused ink bounds (`dc::svg::shape_ink_bounds_focused` — the
same walk the renderer uses; the App harvests the pre half on the
pre-apply document, undo/redo pair against a per-transition cache) into
a damage rect and, when the patch rules hold, re-renders just that rect
of the existing texture and composites it with `set_partial`:

- the patch serializes the layer CULLED to the shapes whose ink can
  reach the patch rect (#236 — see below), parses it, and rasterizes
  the damage rect through `render_tree`'s own scale for the existing
  texture's dimensions plus an INTEGER-pixel translate — an integer
  shift moves the sample grid by whole pixels, so the patch is
  pixel-identical to the corresponding region of a full re-render.
  Pinned: `layers::patch_region_pixels_equal_the_full_layer_render`
  (full-serialization crop comparison) and
  `layers::culled_patch_pixels_match_the_full_layer_render` (#236,
  byte-exact crop comparison for the CULLED tree — the per-shape-set
  pin the cull needs).
- the patch greeks at the TEXTURE's own ppi (the pixels around it are
  the texture's, not the current zoom's intent).
- a patch never moves the texture's size, id, or byte accounting; the
  entry's svg/tree stay keyed to their own (pre-edit) serialization, so
  the next full re-render (e.g. a bucket change) re-serializes as it
  already would have.

Patch fallbacks — each a deliberate decision, pinned in
`crates/dc-ui/src/layers.rs` tests:

1. **Damage exceeds half the texture area** (DesignCraft's rule) ⇒
   full re-render (`damage_beyond_half_the_texture_falls_back_to_full_rerender`).
2. **The model's ink bounds moved off the texture's grid** (a member
   edit that grows/moves the top-level subtree) ⇒ full re-render — the
   quad would stretch patched content otherwise
   (`a_bounds_moving_edit_falls_back_to_full_rerender`).
3. **The edit cannot pin its damage** — a sub-less Ink touch, an
   unresolvable bounds walk, a missing pre record (cache dropped, or a
   sub the store has never seen), or a touch naming a sub that hangs
   under the top on neither side ⇒ full re-render (the `pending_full`
   set). The connector-family commands used to sit here wholesale;
   #236 gives them scoped touches (below).
4. **A pending damage region is stale** — a `Move` of the top-level
   shape between the edit and the composite maps the region in
   pre-move space ⇒ full re-render.
5. **The damage unions across edits** that land before one composite
   (the texture still shows the first edit's pre-state) —
   `damages_union_across_edits_before_the_next_composite`.
6. **Stale completions never overwrite a fresh patch**: a patch lands
   only against its exact (version, bucket) inflight identity — a
   bucket crossing or a newer edit supersedes it;
   `a_superseded_patch_completion_never_touches_the_texture`. A patch
   whose texture was evicted mid-flight is dropped (the next frame
   re-fills).
7. **Undo/redo pair against the transition cache**: the apply writes
   each edited sub's post-bounds; a later undo/redo of the same shape
   reverts to exactly that state, so its damage stays bounded —
   `undo_pairs_against_the_transition_cache`. The cache drops a top's
   entries on any touch that cannot pin its damage (sub-less Ink,
   Move, Membership, page touches, clears).

## The #236 refinements (per-shape cull + connector damage capture)

Two refinements to the rows above, from #236 (no v1 skips):

**The patch serialization culls per shape.** The patch's SVG carries
only the subtree nodes whose ink box intersects the padded damage
rect — omitted nodes lie entirely outside it and paint nothing inside
(the full render's own viewBox clips anything beyond the ink boxes, so
the cull cannot change a pixel the patch shows). The rect pads the
damage by the max stroke half-width (0.08 in) plus 4 device px of
anti-aliasing reach at the texture's own scale. The serialize +
usvg-parse cost drops from O(subtree) to O(culled set); the ink-box
pre-pass (`dc::svg::subtree_ink_boxes`) is one O(subtree) walk of
plain cell resolution, far under the string-build + XML/usvg parse it
saves. Identity is no longer by-construction (different tree, same
viewBox) — it is pinned empirically per shape set:
`svg::culled_serialization_omits_shapes_outside_the_cull_rect` (the far
leaf's ink is absent from the patch SVG, the covered leaf's present)
and `layers::culled_patch_pixels_match_the_full_layer_render` (byte
comparison against the full render, with shaped text on BOTH the kept
and the omitted side).

**The damage capture reaches the command families #219 left
conservative.** The store's pairing upgraded from bare rects to a
tri-state per side — `Bounded(rect)` / `Absent` / `Unbounded` — so a
transition that CREATES a sub pairs its post bounds alone and one that
REMOVES it pairs its pre bounds alone (both were indistinguishable
from "unresolvable" before and fell back to full re-renders). The
commands:

| Command | Touch now | Was |
| --- | --- | --- |
| `AddConnect` / `RemoveConnect` (glue records) | Ink on the connector's top-level ancestor, `sub` = the connector when nested; master-owned records keep the doc-wide default | trait default = every page dirty |
| `RerouteConnectors` | pre-apply `touched()` discovers the candidate connectors read-only (the static half of apply's pass 1) and names each with `sub` when nested; post-apply/undo already carried `sub` via the inner cell writes | pre-apply list empty ⇒ no pre rect ⇒ full re-render |
| `RemoveShape` (nested) | Ink on the former container, `sub` = the removed shape (post resolves `Absent` ⇒ the old region is the damage); its undo pairs the cached `Absent` with the restored bounds | sub-less Ink ⇒ full re-render |
| `ReorderShape` (nested) | `sub` = the reordered member (pre == post bounds — the pixels that change are where its ink overlaps the siblings it swaps with) | sub-less Ink ⇒ full re-render |
| `DuplicateShape` (nested source) | `Membership` for the clone id — apply pushes the clone TOP-LEVEL, so the containing group's ink never changes | sub-less Ink on the group (a pointless full re-render) |

Pinned: `layers::nested_removal_and_its_undo_pair_tri_state_damage`
(both `Absent` arms through a real command and its undo),
`editor::duplicate_nested_member_reports_membership_not_group_ink`,
`editor::reorder_touched_names_the_nested_member`,
`editor::connector_touch_scopes_glue_records_to_the_connector`, and
`cmd::reroute_pre_apply_touched_harvests_a_nested_connectors_damage`
(harvest → apply → pair for a connector nested in a group). Top-level
connectors are unchanged by design: a reroute resizes the connector's
own frame, so its whole texture re-renders either way, and a
top-level layer has no sub-rect to patch.

The `Move`-renders-nothing and `Ink`-renders-one rows are the #93
flatness contract; they stay pinned headlessly under the sync seam in
`crates/dc-ui/tests/render_perf.rs` (both `n` legs, plus the ignored
release twins).

## Global / conservative decisions

These behave like DesignCraft's conservative full-repaint list: the
store cannot cheaply prove which pixels changed, so it re-renders
conservatively. Each is a deliberate decision, not an oversight.

1. **A page-level touch clears everything** (row above). Commands that
   touch a page rather than a shape (resize page, reorder pages, page
   setup) accept the full re-fill; per-shape identity across such
   edits is not worth the tracking.
2. **Page or document switch clears everything** (`ShapeLayers::set_page`
   + `App::load`). Shape ids collide across pages, so per-entry identity
   does not survive a switch; the version base advances monotonically so
   a stale in-flight completion can never land in the new page's entries
   (pinned: `layers::stale_completions_across_clear_and_page_switch_are_rejected`).
3. **Text-suppression toggle (#22) re-renders exactly two layers** — the
   previously and newly suppressed shapes — by bumping their content
   versions (the `Ink` discipline), leaving the rest of the store cached.
4. **A bucket change re-renders but never re-serializes or re-parses**
   (#124 item 6.3): the parsed tree is retained per content version and
   re-rendered at the new width — unless the greek profile changed
   (#124 item 2), in which case the layer re-serializes (and parses)
   once. Pinned: `render_perf` — a 4-bucket zoom sweep runs zero
   `page/parse` stages; the fit-settle parses each shape exactly once.
5. **A bucket change mid-gesture defers until the bucket holds for
   `SETTLE_FRAMES` (3) consecutive frames** (#124 item 6.2); first fills
   and content edits never defer. Stale-bucket textures keep showing,
   scaled, in the meantime.
6. **Texture memory is bounded twice** (#124 item 4): spatially by the
   2 in `EVICT_MARGIN` release (SVG/tree retained), volumetrically by
   the 768 MiB LRU budget — LRU = last-shown stamp, and the budget
   never evicts the just-landed texture or one drawn this frame.
   Pinned: `layers::texture_budget_evicts_lru_first`.

## Open: master-edit invalidation (future work)

Master *content* is not editable through the GUI today (the ShapeSheet
inspector edits through the instance), so no invalidation path for
"master edited → every instance's layer is stale" exists yet. When
master editing lands, it must emit either a page-level touch or per-
instance `Ink` touches for every instance of the edited master —
adding the touch at the command layer (not a composite-time master
serial check, which would cost O(page) per frame). Tracked as part of
the master-editing work when it is filed; until then this row is the
catalogue's explicit conservative gap, matching DesignCraft's
"parent/style change ⇒ conservative" rule.
