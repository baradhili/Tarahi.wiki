# Performance Qualification (PQ)

**System GAMP category:** Category 5

## Contents

- [Domain SHELL](#domain-shell)
  - [PQ-001 — PQ: Visio-2016 replica shell qualification (URS-001)](#pq-001--pq-visio-2016-replica-shell-qualification-urs-001)
- [Domain EXTENSIBILITY](#domain-extensibility)
  - [PQ-002 — PQ: Real Visio add-in hosting qualification (URS-002)](#pq-002--pq-real-visio-add-in-hosting-qualification-urs-002)
  - [PQ-003 — PQ: d2/DOT/Mermaid plugin import-render qualification (URS-003)](#pq-003--pq-d2dotmermaid-plugin-import-render-qualification-urs-003)

## Domain SHELL

### PQ-001 — PQ: Visio-2016 replica shell qualification (URS-001)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | high | SHELL | Application Shell | TAG-IFACE | — |

### Objective

Demonstrate the delivered shell matches the Visio-2016 replica acceptance criteria of URS-001 (ribbon with standard tab set plus contextual tabs, Quick Access Toolbar, status bar, bottom page tabs, standalone native desktop process with no browser or web view).

### Preconditions

Workspace builds clean (cargo build --workspace); egui_kittest harness with pinned fonts available; packaged artifacts (deb/rpm/AppImage) buildable via the release workflow; headless pixel tests runnable via kittest (no Xvfb).

### Steps

1. Run cargo test -p dc-ui --test shell and --test interactions (kittest goldens cover ribbon/QAT/status/page-tabs in light and dark themes; label checks cover accessible shell controls). 2. Confirm the goldens render the full chrome (home, blank, View tab, backstage, shapesheet, multi-page tabs). 3. Launch the packaged desktop binary on a clean Linux desktop and confirm the ribbon tab set, QAT, status bar and page tabs appear; confirm no browser or web-view process hosts the UI (ps audit). 4. Record suite results, goldens and launch evidence against this PQ.

### Acceptance

Pass when every numbered check holds on a clean run: all listed kittest suites green, goldens match within budget, and the packaged binary shows the ribbon shell with no browser/web-view process in play.

### Retention

Executed suite output, snapshot goldens and release-workflow run logs retained per SNIP-RET-01 / Annex 11 §16; CI run URLs recorded with the qualification record.

### Statement

Qualification test for URS-001: verify the application presents the Visio-2016 replica shell — ribbon with the standard tab set and contextual tabs, Quick Access Toolbar, status bar, and bottom page tabs — and runs as a standalone native desktop process with no browser or web view.

**Trace:** verified-by URS-1039

## Domain EXTENSIBILITY

### PQ-002 — PQ: Real Visio add-in hosting qualification (URS-002)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | high | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | — |

### Objective

Demonstrate a real, unmodified Visio add-in — GraphVizio from Sample/graphvisio — loads into DiagramCraft and performs its function against the automation object model, per the acceptance criteria of URS-002.

### Preconditions

Automation object model surface sufficient for GraphVizio calls; GraphVizio add-in files available from Sample/graphvisio (untracked reference; cleanroom policy: behavior reimplemented, Microsoft content never committed); add-in loading path implemented and enabled.

### Steps

1. Load the unmodified GraphVizio add-in through the DiagramCraft add-in host. 2. Exercise its complete documented function end-to-end (graph construction through the automation object model). 3. Assert no source modification: compare add-in file digests before/after and record the automation calls issued. 4. Record load transcript, call trace and resulting diagram as evidence.

### Acceptance

Pass when GraphVizio loads without source modification, its complete documented function executes against the automation object model, and its output diagram is inspectable in the application; any deviation is a fail with recorded diagnostics.

### Retention

Add-in load/run transcripts, automation call traces and the produced diagram retained per SNIP-RET-01 / Annex 11 §16.

### Statement

Qualification test for URS-002: verify a real Visio add-in (GraphVizio from Sample/graphvisio) loads and runs inside DiagramCraft against the automation object model and performs its function without modification.

**Trace:** verified-by URS-1192

### PQ-003 — PQ: d2/DOT/Mermaid plugin import-render qualification (URS-003)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | low | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | — |

### Objective

Demonstrate d2, Graphviz DOT and Mermaid sources import through their language plugins and render diagrams whose node and edge shapes follow the configured mapping to masters/stencil shapes, per the acceptance criteria of URS-003.

### Preconditions

d2, DOT and Mermaid language plugins installed; mapping configuration (source construct to master/stencil shape) defined; reference source fixtures for each language available; render path produces inspectable shapes.

### Steps

1. Import a representative d2 source through the d2 plugin; assert rendered node/edge shapes match the configured mapping. 2. Repeat with a representative Graphviz DOT source through the DOT plugin. 3. Repeat with a representative Mermaid source through the Mermaid plugin. 4. Re-run each with a remapped configuration to show shapes follow the mapping rather than a fixed default. 5. Record sources, mapping and rendered evidence.

### Acceptance

Pass when each of the three sources imports and renders with node and edge shapes following the configured mapping for every fixture, and non-conforming mappings are reported as failures.

### Retention

Fixture sources, mapping configuration, rendered outputs and assertion logs retained per SNIP-RET-01 / Annex 11 §16.

### Statement

Qualification test for URS-003: verify d2, Graphviz DOT and Mermaid sources import through the corresponding language plugin and render as diagrams whose node and edge shapes follow the configured mapping to masters/stencil shapes.

