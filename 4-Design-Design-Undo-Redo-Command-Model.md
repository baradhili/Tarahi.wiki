> Distilled from the M4 section of `Design/build-plan.md`. Synced 2026-11-25.

# Undo/Redo — the command model

All document mutations in Tarahi go through the `dc-core` command layer; nothing edits the model directly.

## Shape

- **`Command` trait** over model mutations — one trait, many commands: set-cell, set-row-cell, set-text, add/remove shape, add/remove/rename/move page, add/remove connection, add/remove/rename layer, plus composites.
- **`History` / `Editor`** — undo/redo stacks with labels and limits (the analog of the reference application's undo manager). Composite gestures commit as a single **`Macro`** (one undo step), e.g. multi-select moves, resize with proportional LocPin, text edits that also refresh derived caches.
- **`Command::touched()`** — commands declare what they touched (ink bounds / move / membership / order), which the GUI uses for damage-region invalidation (see the [canvas engine doc](4-Design-Design-Canvas-Engine)).

## Invariants

1. **Surgical edits** — a command writes exactly the cells it names; untouched XML is not reformatted.
2. **Byte-exact undo** — undo restores the exact prior state (verbatim attribute lists), so a fully-undone session serializes **byte-identical** to a pure round-trip (verified on shipped stencils).
3. **Re-verified saves** — edited packages pass the round-trip gate themselves.
4. **Deferred reroute** — connector rerouting after a move/resize is a deferred command in the same undo step; glue writes go through the guard-waiving set-cell path.

## Consumers

- `dc edit` CLI (`--undo`, `--history`) exercises the same layer as the GUI.
- The GUI binds every gesture (drag, resize, connect, z-order, dialogs) to commands — there is no second editing path.
