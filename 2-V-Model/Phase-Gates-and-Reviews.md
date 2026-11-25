# Phase Gates & Reviews

> Distilled from the milestone definitions of done in `Design/build-plan.md` and the review conventions published in the code repo. Synced 2026-11-25.

## Milestone gates

Each milestone carries an explicit definition of done; a milestone is **done** only when its gate passes:

| Milestone | Gate (definition of done) | Status |
|---|---|---|
| M1 Read VSDX | recognizable rendering of shipped templates + green tests | ✅ v0.1 (2026-10-15) |
| M2 Render SVG | same gate, per-milestone fidelity | ✅ v0.1 (2026-10-15) |
| M3 Write / round-trip | **all 679 shipped templates/stencils pass** canonical/byte/model/render verification | ✅ v0.2 (2026-10-16) |
| M4 Application core | an edited package opens valid (round-trip clean); a fully-undone session is byte-identical to a pure round-trip | ✅ v0.3 (2026-10-16) |
| M5 GUI | v0.1.0 shipped (installers on tags); depth continues as 0.2.x waves in open-issue order | 🔄 active |
| M6–M9 | defined per milestone as their sections mature | planned |

The authoritative status table lives in `Design/build-plan.md` and the [Product Roadmap](../5-Roadmap/Product-Roadmap) snapshot.

## Review gates

- **Every change** passes the workspace test harness and the pre-push clippy gate (`-D warnings`).
- **PRs** are kept narrow (single feature) and machine-reviewed — the code repo's contributing notes ask for CodeRabbit (or Greptile) checks before human review.
- **Review findings are fixed before close**: all review comments get verified and fixed in the same round — the commits are the paper trail.
- **Wave branches** accumulate several landed waves; `main` advances when the owner merges the branch (e.g. the 0.2.x wave branches).
- **Requirements**: new requirement drafts are proposals until a human approves them in the pack; only then do they appear in exports.
