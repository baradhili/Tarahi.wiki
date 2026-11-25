# Design Documents

Mechanism-level design documents for the implemented system. The as-built requirement-by-requirement design lives in the [DS export](../2-V-Model/Design/DS); this section holds the cross-cutting deep dives.

| Document | Covers |
|---|---|
| [Canvas engine](Design-Documents/Canvas-Engine) | layer invalidation catalogue: per-touch decisions, damage-region patching and its fallback rules, per-shape culls, texture budgeting — every row pinned to a named test |
| [Connector routing](Design-Documents/Connector-Routing/Reroute-Model) | the connector reroute write model (frame rewrite vs curve translation) and [stored-jump reconciliation](Design-Documents/Connector-Routing/Stored-Jump-Reconciliation) (jumps tracked in the saved file) |
| [Undo/redo command model](Design-Documents/Undo-Redo-Command-Model) | the dc-core `Command` trait, history semantics, byte-exact undo |
| [Interaction model](UX/Interaction-Model) | the Visio-2016 ribbon reference: per-tab command dispositions with screenshots |
| [Icon inventory](UX/Icon-Inventory) | the shell's icon set and licensing choices |
| [Document schema](Data-Model/Document-Schema) | the typed document model and persistence format pointers |
