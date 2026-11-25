> Pointer page — system-level behavioral verification is realized as the OQ export.

# System Test Plan (STP)

System-level verification for Tarahi is the **Operational Qualification (OQ)** set.

➡️ **Read the [OQ export](2-V-Model-VnV-OQ)** — per-requirement behavioral verification, marked delivered or pending delivery, with the concrete evidence (test suites, corpus runs) named per item.

The three system-test pillars backing the OQ evidence:

1. **Workspace test suites** — `cargo test --workspace` over synthetic fixtures (no Microsoft content committed).
2. **Round-trip corpus verification** — `dc roundtrip --verify` across the 679-file shipped corpus: canonical XML, byte-level and render equality.
3. **Headless GUI pixel/interaction tests** — egui_kittest snapshots + interaction flows for the shell, canvas and dialogs.

See the [Unit Test Plan](2-V-Model-VnV-UTP) for how these suites are organized and run.
