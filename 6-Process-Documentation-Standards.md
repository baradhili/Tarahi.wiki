# Documentation Standards

## Where documentation lives

| Location | Contents | Audience |
|---|---|---|
| **Code repo** ([baradhili/Tarahi](https://github.com/baradhili/Tarahi)) | README (overview, build/test/usage, roadmap, license), `docs/test-metrics.md` (suite budgets + platform-failure ledger), crate-level docs | users & contributors |
| **Internal docs repo** | `Analysis/` — reverse-engineering evidence notes; `Design/` — the consolidated build plan, requirements assets, brand kit | project-internal |
| **This wiki** | the published mirror: project/V-model/analysis/design/roadmap/process pages | everyone |

## Wiki conventions

- **Wiki pages are adapted copies**, never forks: every carried page opens with a provenance header naming its canonical source file and sync date; the repo copy remains the source of truth.
- Sections are numbered directories (`1-Project/` … `7-Appendix/`) with kebab-case page files; `Home.md` and `_Sidebar.md` sit at the root.
- A page in the sidebar must exist — skeletons (marked **draft**) are created rather than left dangling.
- Evidence notes keep their measured tables and provenance; wiki adaptation fixes links and path references, not content.
- The VeeTrace requirement exports (URS/FS/DS/IQ/OQ/PQ) are regenerated artifacts: re-exported to the wiki after substantive pack changes, never hand-edited.

## Writing rules

- Durable notes record *evidence and reasoning* (what was observed, how it was measured, what it implies) so future work can re-verify rather than re-derive.
- Status statements are dated ("as of 2026-11-25"); living documents state their consolidation date.
- Requirements language is reserved for the pack; wiki prose describes, it does not re-specify.
