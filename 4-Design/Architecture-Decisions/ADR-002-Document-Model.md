# ADR-002 — Document model: lossless ordered model with verbatim parts

**Status:** Accepted · **Decided:** v0.2 (2026-10-16) · **Sources:** `Design/build-plan.md` (M3/M4 sections); [format analysis](../../3-Analysis/Research-Notes/Format-Interop-VSDX)

## Context

Visio-authored packages contain constructs an early model would silently drop or reorder: full attribute lists, raw inner XML on `RefBy`-bearing cells, section-level cells, interleaved `<Trigger>` elements, shape child flow, verbatim `<Icon>`/`FaceNames`/`DocumentSettings`. Losing or reordering any of them breaks interop with the real application.

## Decision

- The `vsdx` model is **lossless and order-preserving**: typed structures carry every attribute in document order; anything unmodeled is retained as raw and written back verbatim.
- The OPC writer **copies unmodeled parts byte-for-byte**; generated packages are produced only for documents built in code.
- Verification is built in: `dc roundtrip --verify` asserts canonical XML equality for re-serialized parts, byte equality for untouched parts, and render equality — the release gate over the 679-file shipped corpus.
- Editing mutates the model surgically through `dc-core` commands; an edit touches exactly the cells it names, and a fully-undone edit session yields a package **byte-identical** to a pure round-trip.

## Consequences

**Positive:** round-trip fidelity is a property of the model, not a best effort; Visio opens saved files unchanged apart from the edit; undo is invisible in the serialized output.

**Negative / managed:** the model carries more structure than a "clean" object model would (ordered attribute lists, raw XML islands); new features must extend the typed surface (e.g. typed `Connects`, `Layer` rows, `MediaRef` reconcile for pictures) rather than free-form edits, so rels and content-types grow only when media actually exists.
