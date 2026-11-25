> Pointer page — the format deep-dive is the research note.

# Persistence Format

How a Tarahi document persists: **the VSDX family itself** — the same OPC/XML packages Visio writes. There is no proprietary intermediate format.

➡️ **Full package anatomy, cell encoding, and color tables:** [Format Interop — VSDX](../../3-Analysis/Research-Notes/Format-Interop-VSDX)

Key persistence properties:

- **Lossless writer** — modeled parts re-serialize canonically; unmodeled parts copy byte-for-byte; rels and content-types change only when content actually changes (e.g. a picture insertion adds its media part and relationship).
- **Round-trip verification** — `dc roundtrip --verify` gates releases over the 679-file shipped corpus (canonical XML + byte + model + render equality).
- **Format decisions** — VSDX-family scope and the legacy-`.vsd` deferral are recorded in [ADR-003](../Architecture-Decisions/ADR-003-File-Format).
