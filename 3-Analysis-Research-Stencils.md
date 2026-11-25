> **Adapted wiki copy.** Canonical source: `Analysis/container-stencil-sdcont.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# The container gallery's built-in stencil (SDCONT_U.VSSX) — evidence for #156

Evidence collected 2026-10-31/11-01 while building #156 (container
style gallery + Container Tools tab + member highlight).

## Where the gallery comes from

Visio 2016's Design ▸ Containers gallery is populated from a
**built-in hidden stencil** — the automation surface is
`Application.GetBuiltInStencilFile(visBuiltInStencilContainers, …)`
(Microsoft Learn; owner-supplied reference). On the shipped install
the file exists in the open:

- `Sample/Office16/Visio Content/1033/SDCONT_U.VSSX` — US units —
  and `SDCONT_M.VSSX`, the **metric twin** (embedded in this repo as
  the built-in catalog's `sdcont.vssx` / `sdcont-m.vssx`; owner note
  2026-11-01: style application matches the twin to the PAPER — ISO
  A-size pages take the metric masters, ANSI/Letter pages the US
  ones). Both carry the same **14 masters**, exactly the 2016
  gallery's style set (in gallery order):

  | # | Master ID | Name | Heading edge | Margin | Family |
  |---|---|---|---|---|---|
  | 1 | 2 | Plain | Bottom | 0.125 | flat border, white fill |
  | 2 | 4 | Notch | Right | 0.25 | clipped-corner outline |
  | 3 | 5 | Waves | Bottom | 0.25 | arc scallops (×6 wave panels) |
  | 4 | 6 | Wire | Bottom | 0.15 | 3 thin bands + 2 ellipse ends |
  | 5 | 7 | Belt | Bottom | 0.125 | arc-cornered band, filled |
  | 6 | 8 | Classic | Bottom | 0.125 | arc-cornered band, white |
  | 7 | 9 | Full sail | Bottom | 0.25 | stacked ellipse arcs |
  | 8 | 10 | Corners | Bottom | 0.125 | 4 corner brackets |
  | 9 | 11 | Alternating | Bottom | 0.125 | dash-arrayed band, filled |
  | 10 | 12 | Banner | Bottom | 0.125 | banner ribbon |
  | 11 | 13 | Picture Frame | Bottom | 0.375 | double frame outline |
  | 12 | 14 | Snapshot | Bottom | 0.25 | photo-corner mounts (5 outlines) |
  | 13 | 15 | Intersection | Bottom | 0.125 | two crossing bands |
  | 14 | 16 | Translucent | Bottom | 0.125 | arc band, #cccccc fill |

  (file map: masters.xml `<Master ID>…<Rel r:id>` → `_rels` →
  `masterN.xml`; ID 2→master1.xml, 4→2, 5→3, … 16→14.)

Two geometry families stand out (per-sub-shape section shapes):

- **Waves / Wire / Full sail / Corners / Picture Frame / Snapshot** —
  the container root draws arc-based decorative panels
  (`EllipticalArcTo` chains, `Ellipse` end caps for Wire).
- **Belt / Classic / Alternating / Banner / Intersection /
  Translucent / (Notch)** — one shared arc-cornered-band family that
  differs by FILL/theme only (white vs filled `1` vs `#cccccc`).

## The msvSDContainer metadata (the whole set, not just #138's rows)

Every root carries the full `User.msvSD*` row set — this is what the
Container Tools contextual tab drives:

| User row | Observed values | Meaning (Container Tools surface) |
|---|---|---|
| `msvStructureType` | `Container` | marks the root |
| `msvSDContainerMargin` | 0.125 / 0.15 / 0.25 / 0.375 | member inset margin |
| `msvSDContainerResize` | 1 | auto-grow with members |
| `msvSDContainerLocked` | 0 | Lock Container toggle |
| `msvSDContainerNoHighlight` | 0 | member-highlight toggle |
| `msvSDContainerNoRibbon` | 0 | suppress the contextual tab |
| `msvSDContainerHeadingEdge` | Bottom (Right on Notch) | heading position (Auto/Top/…/Right) |
| `msvSDContainerRequiredCategories` | 0 | membership rules |
| `msvSDContainerExcludedCategories` | `DoNotContain` | ditto |
| `msvSDContainerStyle` | 1, 2, 6, 7, 10, 11, 12 (per master) | style index into the gallery |
| `msvSDContainerStyleCount` | **14** everywhere | gallery size |
| `msvSDHeadingStyle` | 1 | heading glyph index |
| `msvSDHeadingStyleCount` | 2 or 4 | heading glyph cycle size |
| `msvShapeCategories` | `ContainerStyleDefaults` | how the gallery filters |
| `msvThemeColors` / `msvThemeEffects` | 0 on the filled family | theme-follow opt-outs |

Load-bearing observations:

1. **The style index, not the master, is the switch.** Masters of the
   shared band family differ only by fill/theme while carrying
   different `msvSDContainerStyle` indexes — Visio's style commands
   cycle `msvSDContainerStyle` within `StyleCount` (and
   `msvSDHeadingStyle` within `HeadingStyleCount`) rather than
   re-parenting to another master. A fresh DROP from the gallery uses
   the master; a style CHANGE on an existing container rewrites the
   index (+ fill) cells.
2. **Heading structure is a sub-shape** — every master has a
   `msvStructureType=Heading` child (text "Heading"), often a GROUP
   of its own (the 7-section family). #138's synthetic band is the
   same shape of thing (one heading sub-shape + NoFill body).
3. **Member highlight is metadata-driven** — `msvSDContainerNoHighlight`
   is the switch Visio's Container Tools tab toggles; the highlight
   paints members when the container is selected.
4. Default size 3×2 in; fills are `#ffffff`, `1` (accent), or
   `#cccccc`; margins vary per style (the wrap-pad should honor the
   master's margin, not a constant).

## The wider census (same mechanism, other galleries)

84 corpus files carry `msvSDContainer` masters — beyond SDCONT, the
gallery-populating built-ins include:

- `BCKGRN_U.VSSX` — **Backgrounds** gallery (Design ▸ Backgrounds;
  ties into #113's background pages).
- `BORDRS_U.VSSX` — **Borders and Titles** (15 masters).
- `LEGEND_U.VSSX`, `DBCROW/DBIDEF1X/DBUML` (crow's-foot containers),
  `BPMN` pools/lanes, plus every template embedding containers
  (UML interaction frames, CFF charts, network diagrams, …).

## What this means for #156 (implementation notes)

- The style gallery should be **master-backed** (the stencil-master
  exception of 2026-10-25 covers SDCONT): embed SDCONT's 14 masters
  as a built-in stencil (the #87 catalog precedent) and offer them in
  the gallery; a fresh container = `AddMasterInstance`-style drop.
- Restyling an EXISTING container per observation 1 = rewrite the
  `msvSDContainer*` index/fill cells — for our synthetic #138
  containers (no master), the gallery can equivalently wrap the
  members in a new styled container (Visio's behavior when the
  selection isn't a container).
- The **Container Tools tab** maps 1:1 onto the metadata rows:
  Lock Container (`…Locked`), member highlight
  (`…NoHighlight`), heading-edge picker (`…HeadingEdge`), heading
  style cycler (`msvSDHeadingStyle`), and the style gallery
  (`msvSDContainerStyle`).
- Wrap padding should read the master's `msvSDContainerMargin`
  (0.125–0.375) instead of the constant 0.25 `wrap_selection_in_
  container` uses today.
