# Review & Approval Process

## Code review

- **Narrow PRs**: one feature per PR — no oversized sweeps (the code repo's contributing notes ask for exactly this).
- **Machine review first**: PRs get an automated review pass (CodeRabbit or Greptile) before human eyes.
- **All findings fixed, none deferred**: review comments are verified against the current code and then fixed in the same round; the commits are the paper trail. A finding that turns out to be wrong is answered with evidence, and the code stays as it is.
- **One work item at a time**: fixes tracked as issues go from open to landed (commit + tracker comment) before the next starts.

## Requirement approval

- New or changed requirements enter the VeeTrace pack as **drafts**; a **human approves** them before they become real requirements.
- Approvals are journaled with attribution; the pack (not any export) is the source of truth.
- After substantive pack changes, the URS/FS/DS/IQ/OQ/PQ exports are re-published to this wiki.

## Milestone & release gates

- A milestone closes only on its definition-of-done gate (see [Phase Gates & Reviews](../2-V-Model/Phase-Gates-and-Reviews)).
- Every change passes the workspace test harness and the pre-push clippy gate before it leaves the machine.
- Releases are tag-cut (`v*`) and produce installers via CI — see the [Release Plan](../5-Roadmap/Release-Plan).
