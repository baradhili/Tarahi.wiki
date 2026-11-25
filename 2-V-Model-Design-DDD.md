> Pointer page — detailed design lives in the DS export plus the code-adjacent design documents.

# Detailed Design (DDD)

Detailed design for Tarahi is maintained in two places:

1. **[DS export](2-V-Model-Design-DS)** — the VeeTrace as-built design specification, per requirement domain.
2. **[4 — Design documents](4-Design-Design-Documents)** — mechanism-level deep dives with evidence:
   - [Canvas engine](4-Design-Design-Canvas-Engine) — layer invalidation and damage-region patching
   - [Connector routing](4-Design-Design-Connector-Reroute-Model) — reroute model and stored-jump reconciliation
   - [Undo/redo command model](4-Design-Design-Undo-Redo-Command-Model) — the dc-core command layer

Source-level truth remains the code itself (`crates/` in the [code repo](https://github.com/baradhili/Tarahi)); these documents explain the *why* and the *how* behind it.
