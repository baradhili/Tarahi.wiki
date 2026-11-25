# Risk Register

> **Initial entries — draft.** Expanded and re-graded as the project evolves; owners and mitigations to be reviewed each milestone.

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | **IP / cleanroom exposure** — copied Microsoft content landing in the public repos | low | critical | standing cleanroom policy; untracked reference tree; synthetic-only fixtures; wiki/repo audits (adapted pages carry provenance headers) |
| R2 | **Behavioral parity drift** — Tarahi renders/edits VSDX differently from Visio in untested corners | medium | high | measured evidence notes under [Research Notes](3-Analysis-Research-Notes); 679-file round-trip gate; Visio-authored fixtures committed beside tests |
| R3 | **Dependency coupling** — renderer/text-shaping stack upgrades breaking measurement/raster agreement | medium | medium | the shaper pin moves in lockstep with the in-tree SVG stack (one shaper for measure and raster); upgrade waves are dedicated issues |
| R4 | **Single-maintainer bus factor** — the project advances largely through one owner + AI agents | high | medium | public issues as the tracker (external contributors can pick up work); narrow-PR policy; the docs/requirements set keeps the system legible |
| R5 | **M8 add-in hosting infeasible** — real Win32 COM add-ins may not load on Linux | unknown | medium (scope) | the milestone is **spike-gated**: the feasibility spike decides the host approach or falls back to a plugin API before any build effort |
