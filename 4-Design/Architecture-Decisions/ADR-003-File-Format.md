# ADR-003 — File format: VSDX-family native, legacy VSD deferred

**Status:** Accepted · **Decided:** v0.1 planning (2026-10-15), reaffirmed 2026-10-16 · **Sources:** `Design/build-plan.md` (Goal, M6); [format analysis](../../3-Analysis/Research-Notes/Format-Interop-VSDX); [target identity](../../3-Analysis/Research-Notes/Target-Identity)

## Context

Visio ships two format generations: the legacy binary OLE `.vsd` family and the modern OPC/XML VSDX family (`.vsdx`/`.vstx`/`.vssx`, `.vsdm` with macros). The reference Visio 2016 install ships hundreds of VSDX-family templates and stencils, giving a large verifiable corpus.

## Decision

- **v1 targets the VSDX family only**: read, write, and round-trip `.vsdx` / `.vstx` / `.vssx` losslessly; render faithfully.
- The legacy binary `.vsd` reader is **deferred to M6** (ecosystem), requiring OLE-compound and `VisioDocument` stream reverse engineering — the deep-RE queue holds the resumable dossier work for it.
- `.vsdm` package support is scoped into **M7** with the VBA/macro work: the v0.2 writer already preserves unknown parts, so the macro part can be carried verbatim until macro execution lands.

## Consequences

**Positive:** the corpus is immediately machine-verifiable (the round-trip gate runs over 679 shipped files); the modern format is XML — observable, documentable and cleanroom-safe.

**Negative / accepted:** users with only-legacy `.vsd` files need the M6 reader or an external conversion first; coexistence features that only make sense on legacy formats are out of scope until then.
