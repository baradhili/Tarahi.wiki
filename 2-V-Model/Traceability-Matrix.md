# Traceability Matrix

> **Status: maintained in the pack, exported per document.** This page explains where traceability lives and how to read it; the per-requirement links are inside the exports.

## Where traceability lives

The VeeTrace pack journals satisfies / verified-by / derived-from / references links between requirements, and a coverage-rules engine reports gaps (the 2026-11-23 export: **12 rules passed, 0 failed**).

| Link type | Where to look |
|---|---|
| URS → FS satisfaction | each FS item names its parent URS — [FS export](Requirements/FS) |
| FS → DS realization | the as-built DS is organized per requirement domain — [DS export](Design/DS) |
| FS → verification | per-item evidence named in the [OQ](Verification-Validation/OQ) / [IQ](Verification-Validation/IQ) exports |
| URS → acceptance | end-to-end scenarios per URS in the [PQ export](Verification-Validation/PQ) |

## Legacy matrix

Before the pack, requirements were tracked in a flat import matrix (`urs-matrix.csv` in the internal docs repo) with *Satisfied-by* / *Verified-by* columns; its numbering (URS-001…) is preserved in the current pack. The pack is the single source of truth today.
