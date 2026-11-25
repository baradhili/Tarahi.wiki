> **Adapted wiki copy.** Canonical source: `Analysis/dynamic-connector-ms-docs.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# Dynamic connector vs Microsoft documentation (#179 verification)

Source: Microsoft's "Glue or unglue connectors" (support.microsoft.com,
fetched 2026-10-30) — documentation study is inside the cleanroom policy
(no Microsoft content copied into the repo; behavior re-implemented).

## Documented behavior and where we stand

| Documented | Our implementation |
|---|---|
| Glue keeps connectors attached when shapes move | #174/#175/#176 reroute in the same undo step |
| **Static connection** = glued to a shape's connection point | `PAR(PNT(Sheet.N!Connections.Xn,...))` + `<Connect ToPart=100+row>` |
| **Dynamic connection** = glued to the shape itself | `GUARD(_WALKGLUE(...))` + trigger cells + `<Connect ToPart=3>` |
| Select a connector: glued ends show **green dots/circles**, unglued ends white/grey | #177's green-circle glued sites on the selected connector |
| Drag an endpoint near a target: the target **highlights green** when it will attach | #177's green-square live glue-target highlight |
| Unglue one end by dragging the endpoint away | #108 endpoint lifecycle (drop on empty page releases) |
| Reglue by dragging onto a shape or connection point | `commit_connector_endpoint` + (#179) frame-refresh reroute tail |
| Snap & Glue dialog toggles glue for new connectors | #109 settings, persisted per document |
| Select connectors + arrow key = unglue ALL ends | NOT implemented — tracked as #180 |

## Hit-testing notes (#179)

The canvas render transform is `translate(Pin) rotate(−Angle)
scale(FlipX,FlipY)` around the pin; the connector hit walk now mirrors
it (`HitFrame`), resolves geometry-row cells through inheritance
(instance literal → instance formula → master formula in instance
terms → master cached value scaled), merges master-only rows, and
gates on the rotated corner union. 2D shapes with a non-zero resolved
Angle also claim clicks through their ROTATED bounds — an unrotated
Pin/Width/Height rect of a rotated box is much larger than the ink and
steals clicks from thin connectors crossing its corners
(utilisation.vsdx's −56° boxes).
