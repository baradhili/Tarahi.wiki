> The requirement exports on this wiki are generated from the VeeTrace requirements pack `Design/diagramcraft.veepack` (GAMP 5 Category 5). The pack is the source of truth; wiki pages are snapshots (last re-export 2026-11-23).

# V-Model Overview

Tarahi's specification set follows a V-model: stakeholder-level user requirements cascade down through a functional specification into an as-built design, and a matching qualification ladder verifies each level on the way back up.

## The document set

| Level | Document | Wiki export | Covers |
|---|---|---|---|
| Stakeholder requirements | **URS** — User Requirements Specification | [Requirements/URS](Requirements/URS) | the Visio-2016 replica behavior, format interop, automation, extensibility — the "what" |
| Software requirements | **FS** — Functional Specification | [Requirements/FS](Requirements/FS) | testable functional requirements derived from the URS — the "what, precisely" |
| Design | **DS** — Design Specification (as-built) | [Design/DS](Design/DS) | how the delivered code satisfies the FS, crate by crate |
| Installation qualification | **IQ** | [Verification-Validation/IQ](Verification-Validation/IQ) | build and suite presence per requirement |
| Operational qualification | **OQ** | [Verification-Validation/OQ](Verification-Validation/OQ) | behavioral verification per requirement |
| Performance qualification | **PQ** | [Verification-Validation/PQ](Verification-Validation/PQ) | end-to-end acceptance scenarios per URS |

Supporting pages: [Traceability Matrix](Traceability-Matrix) and [Phase Gates & Reviews](Phase-Gates-and-Reviews).

## How it maps to delivery

The V-model's left side (requirements → design) is maintained in the VeeTrace pack; the right side (verification) is realized by the project's test strategy — see the [Unit Test Plan](Verification-Validation/Unit-Test-Plan) for how `cargo test`, the 679-file round-trip corpus and the headless GUI pixel tests back the IQ/OQ evidence. Delivery itself is sequenced by milestones M1–M9; see the [Product Roadmap](../5-Roadmap/Product-Roadmap).

## Working with the pack

The pack journals every requirement change; exports are re-published to this wiki after substantive changes (the current snapshot: 2026-11-23, coverage 12 rules passed / 0 failed). Requirements are graded by **Risk** (high/medium/low). New requirement drafts are proposed through the tooling and become real only after human approval.
