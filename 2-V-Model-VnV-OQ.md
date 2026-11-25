# Operational Qualification (OQ)

**System GAMP category:** Category 5

## Contents

- [Domain SHELL](#domain-shell)
  - [OQ-006 — OQ: Visio-2016 shell, canvas chrome and packaging](#oq-006--oq-visio-2016-shell-canvas-chrome-and-packaging)
  - [OQ-018 — OQ: Shell depth and auxiliary windows (pending delivery)](#oq-018--oq-shell-depth-and-auxiliary-windows-pending-delivery)
  - [OQ-035 — OQ: Design ribbon — overall layout and behavior (pending delivery)](#oq-035--oq-design-ribbon--overall-layout-and-behavior-pending-delivery)
  - [OQ-036 — OQ: Design ribbon — Page Setup group (pending delivery)](#oq-036--oq-design-ribbon--page-setup-group-pending-delivery)
  - [OQ-037 — OQ: Design ribbon — Themes group (pending delivery)](#oq-037--oq-design-ribbon--themes-group-pending-delivery)
  - [OQ-038 — OQ: Design ribbon — Variants group (pending delivery)](#oq-038--oq-design-ribbon--variants-group-pending-delivery)
  - [OQ-039 — OQ: Design ribbon — Backgrounds group (pending delivery)](#oq-039--oq-design-ribbon--backgrounds-group-pending-delivery)
  - [OQ-040 — OQ: Design ribbon — Layout group (pending delivery)](#oq-040--oq-design-ribbon--layout-group-pending-delivery)
  - [OQ-SHELL-001 — OQ: Design ribbon — overall layout and behavior (pending delivery)](#oq-shell-001--oq-design-ribbon--overall-layout-and-behavior-pending-delivery)
  - [OQ-012 — OQ: Accessibility and OS integration (delivered slice)](#oq-012--oq-accessibility-and-os-integration-delivered-slice)
- [Domain CANVAS](#domain-canvas)
  - [OQ-015 — OQ: Snap and glue engine (pending delivery)](#oq-015--oq-snap-and-glue-engine-pending-delivery)
  - [OQ-019 — OQ: Canvas and interchange extras (pending delivery)](#oq-019--oq-canvas-and-interchange-extras-pending-delivery)
- [Domain EDITING](#domain-editing)
  - [OQ-007 — OQ: Selection and direct manipulation](#oq-007--oq-selection-and-direct-manipulation)
  - [OQ-008 — OQ: Context menu, dialogs and containers](#oq-008--oq-context-menu-dialogs-and-containers)
  - [OQ-016 — OQ: Alignment, distribute and selection utilities (pending delivery)](#oq-016--oq-alignment-distribute-and-selection-utilities-pending-delivery)
- [Domain CORE](#domain-core)
  - [OQ-005 — OQ: Editing core with multi-level undo/redo](#oq-005--oq-editing-core-with-multi-level-undoredo)
  - [OQ-004 — OQ: Page management](#oq-004--oq-page-management)
  - [OQ-013 — OQ: ShapeSheet inspection and Actions](#oq-013--oq-shapesheet-inspection-and-actions)
  - [OQ-033 — OQ: ShapeSheet language breadth and master authoring (pending delivery)](#oq-033--oq-shapesheet-language-breadth-and-master-authoring-pending-delivery)
- [Domain ROUTING](#domain-routing)
  - [OQ-014 — OQ: Connector authoring and routing (pending delivery)](#oq-014--oq-connector-authoring-and-routing-pending-delivery)
- [Domain TEXT](#domain-text)
  - [OQ-009 — OQ: Text editing and character formatting](#oq-009--oq-text-editing-and-character-formatting)
  - [OQ-021 — OQ: Find and replace (pending delivery)](#oq-021--oq-find-and-replace-pending-delivery)
  - [OQ-028 — OQ: Advanced text and fields (pending delivery)](#oq-028--oq-advanced-text-and-fields-pending-delivery)
- [Domain FORMAT](#domain-format)
  - [OQ-002 — OQ: SVG rendering of Visio geometry, text and theme colors](#oq-002--oq-svg-rendering-of-visio-geometry-text-and-theme-colors)
  - [OQ-011 — OQ: Theme system (delivered slice)](#oq-011--oq-theme-system-delivered-slice)
  - [OQ-020 — OQ: Theme and effects completion (pending delivery)](#oq-020--oq-theme-and-effects-completion-pending-delivery)
- [Domain DOCUMENTS](#domain-documents)
  - [OQ-001 — OQ: VSDX package open, save and lossless round-trip](#oq-001--oq-vsdx-package-open-save-and-lossless-round-trip)
  - [OQ-010 — OQ: Document/session management and stencil sources](#oq-010--oq-documentsession-management-and-stencil-sources)
  - [OQ-017 — OQ: Template flow and gallery (pending delivery)](#oq-017--oq-template-flow-and-gallery-pending-delivery)
- [Domain DATA](#domain-data)
  - [OQ-022 — OQ: External data linking (pending delivery)](#oq-022--oq-external-data-linking-pending-delivery)
  - [OQ-024 — OQ: Diagram validation and reports (pending delivery)](#oq-024--oq-diagram-validation-and-reports-pending-delivery)
- [Domain VISUALIZATION](#domain-visualization)
  - [OQ-023 — OQ: Data graphics and legends (pending delivery)](#oq-023--oq-data-graphics-and-legends-pending-delivery)
- [Domain OUTPUT](#domain-output)
  - [OQ-027 — OQ: Formats, printing and export completion (pending delivery)](#oq-027--oq-formats-printing-and-export-completion-pending-delivery)
- [Domain SECURITY](#domain-security)
  - [OQ-032 — OQ: Owner scope gate: Visio-online/service surfaces (pending delivery)](#oq-032--oq-owner-scope-gate-visio-onlineservice-surfaces-pending-delivery)
- [Domain EXTENSIBILITY](#domain-extensibility)
  - [OQ-029 — OQ: Macro platform (pending delivery)](#oq-029--oq-macro-platform-pending-delivery)
  - [OQ-030 — OQ: Add-in hosting and automation object model (pending delivery)](#oq-030--oq-add-in-hosting-and-automation-object-model-pending-delivery)
  - [OQ-031 — OQ: Plugin system and language imports (pending delivery)](#oq-031--oq-plugin-system-and-language-imports-pending-delivery)
- [Domain CONTENT](#domain-content)
  - [OQ-003 — OQ: Masters, stencils and shape placement](#oq-003--oq-masters-stencils-and-shape-placement)
  - [OQ-025 — OQ: Process structures: swimlanes, subprocess, callouts (pending delivery)](#oq-025--oq-process-structures-swimlanes-subprocess-callouts-pending-delivery)
  - [OQ-026 — OQ: Diagram-type content packs and layout engine (pending delivery)](#oq-026--oq-diagram-type-content-packs-and-layout-engine-pending-delivery)
- [OQ-034 — OQ: Rendering of embedded picture content (BMP, EMF, WMF)](#oq-034--oq-rendering-of-embedded-picture-content-bmp-emf-wmf)

## Domain SHELL

### OQ-006 — OQ: Visio-2016 shell, canvas chrome and packaging

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | — |

### SourceRef

FS-006

### AcceptanceCriteria

```text
Scenario: open the app on a clean desktop (verifies URS-001 slice, 1039, 1042) — ribbon tabs, QAT, status bar, page tabs render (19 goldens, light+dark) and painted controls carry accessible labels; Scenario: zoom, pan and resize the window (verifies URS-1004 slice, 1170, 1064, 1146) — fit follows resize, ruler tiers change with zoom; Scenario: install the deb/AppImage and launch (verifies URS-1038, 1212). Evidence: dc-ui tests/shell.rs + canvas.rs/units.rs unit tests green; release artifacts exist per tag. Open fidelity gaps: #50, #51, #67.
```

**Trace:** verified-by FS-006

### OQ-018 — OQ: Shell depth and auxiliary windows (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-018

### AcceptanceCriteria

```text
Background:
  Given the Shell depth and auxiliary windows capability is implemented per FS-018 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-018)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-018

### OQ-035 — OQ: Design ribbon — overall layout and behavior (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-035

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon tab capability is implemented per FS-035 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-035)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-035

### OQ-036 — OQ: Design ribbon — Page Setup group (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-036

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon Page Setup group capability is implemented per FS-036 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-036)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-036

### OQ-037 — OQ: Design ribbon — Themes group (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-037

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon Themes group capability is implemented per FS-037 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-037)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-037

### OQ-038 — OQ: Design ribbon — Variants group (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-038

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon Variants group capability is implemented per FS-038 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-038)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-038

### OQ-039 — OQ: Design ribbon — Backgrounds group (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-039

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon Backgrounds group capability is implemented per FS-039 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-039)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-039

### OQ-040 — OQ: Design ribbon — Layout group (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-040

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon Layout group capability is implemented per FS-040 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-040)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-040

### OQ-SHELL-001 — OQ: Design ribbon — overall layout and behavior (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| blocked | — | SHELL | Application Shell | TAG-IFACE | bret |

### SourceRef

FS-035

### AcceptanceCriteria

```text
Background:
  Given the Design ribbon tab capability is implemented per FS-035 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-035)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

### OQ-012 — OQ: Accessibility and OS integration (delivered slice)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Accessibility | TAG-IFACE | — |

### SourceRef

FS-012

### AcceptanceCriteria

```text
Scenario: inspect the painted shell (verifies URS-1033 slice) — all named controls expose labels, File click opens backstage; Scenario: flip the OS theme (verifies URS-1216 slice) — app follows within the watcher deadline. Evidence: shell.rs painted_shell_controls_carry_accessible_labels + os_theme.rs tests green. Screen-reader depth is an open residual.
```

**Trace:** verified-by FS-012

## Domain CANVAS

### OQ-015 — OQ: Snap and glue engine (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CANVAS | Canvas and Layout | TAG-IFACE | bret |

### SourceRef

FS-015

### AcceptanceCriteria

```text
Background:
  Given the Snap and glue engine capability is implemented per FS-015 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-015)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-015

### OQ-019 — OQ: Canvas and interchange extras (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CANVAS | Canvas and Layout | TAG-IFACE | bret |

### SourceRef

FS-019

### AcceptanceCriteria

```text
Background:
  Given the Canvas and interchange extras capability is implemented per FS-019 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-019)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-019

## Domain EDITING

### OQ-007 — OQ: Selection and direct manipulation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EDITING | Shape Manipulation | TAG-IFACE | — |

### SourceRef

FS-007

### AcceptanceCriteria

```text
Scenario: drag each of the four corners (verifies URS-1077) — shape grows, opposite corner anchored within 1 px; Scenario: guarded/Locked axis refuses with status note and no cell write (verifies URS-1077 guards); Scenario: marquee select and delete (verifies URS-1148 slice) — one undo restores all. Evidence: dc-ui tests/interactions.rs resize/marquee/guard tests green. Arbitrary-angle rotate handle is the open residual.
```

**Trace:** verified-by FS-007

### OQ-008 — OQ: Context menu, dialogs and containers

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EDITING | Shape Manipulation | TAG-IFACE | — |

### SourceRef

FS-008

### AcceptanceCriteria

```text
Scenario: insert a container and drag a member (verifies URS-1058, 1070 slice) — membership row follows, one undo removes both; Scenario: add/edit a hyperlink row and Ctrl+Click navigate (verifies URS-1115 slice); Scenario: define and edit shape-data rows (verifies URS-1019, 1159, 1165); Scenario: comment thread badge → reply → edit → delete (verifies URS-1203, 1031 slice). Evidence: dc-ui interactions.rs container/hyperlink/shape-data/comment tests green. Review workflow and Add-to-Underlying (#75) are open residuals.
```

**Trace:** verified-by FS-008

### OQ-016 — OQ: Alignment, distribute and selection utilities (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EDITING | Shape Manipulation | TAG-IFACE | bret |

### SourceRef

FS-016

### AcceptanceCriteria

```text
Background:
  Given the Alignment, distribute and selection utilities capability is implemented per FS-016 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-016)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-016

## Domain CORE

### OQ-005 — OQ: Editing core with multi-level undo/redo

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Application Shell | TAG-DI | — |

### SourceRef

FS-005

### AcceptanceCriteria

```text
Scenario: apply edits, undo all, compare packages (verifies URS-1046) — byte-identical to baseline; Scenario: duplicate and z-order then two undos (verifies URS-1101, 1125) — original order restored; Scenario: group/ungroup round-trip with undo (verifies URS-1137 slice; member-resize scaling tracked in #69/#95). Evidence: dc-core tests/editor.rs suite green (set_cell_is_surgical_and_undo_is_byte_exact, reorder/group tests).
```

**Trace:** verified-by FS-005

### OQ-004 — OQ: Page management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Canvas and Layout | TAG-IFACE | — |

### SourceRef

FS-004

### AcceptanceCriteria

```text
Scenario: add, duplicate, rename and move pages then save and re-parse (verifies URS-1110) — order, names and per-page edits survive; Scenario: switch tabs and return (verifies URS-1127 slice) — per-page selection and status restored. Evidence: dc-core editor.rs page tests + dc-ui shell.rs tab tests green. Background-page assignment is the open residual (tracked in the canvas-extras issue).
```

**Trace:** verified-by FS-004

### OQ-013 — OQ: ShapeSheet inspection and Actions

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Extensibility and Automation | TAG-IFACE | — |

### SourceRef

FS-013

### AcceptanceCriteria

```text
Scenario: select a shape with master Actions and invoke one (verifies URS-1201, 1015 slice) — User cell lands with the expression value, one undo restores inheritance; Scenario: open Show ShapeSheet (verifies inspection) — sections render with Visio names. Evidence: interactions.rs master_action_row_executes_setf_chain + shell.rs shapesheet golden + editor.rs action-builder tests green. Formula-language breadth and custom sections are open residuals.
```

**Trace:** verified-by FS-013

### OQ-033 — OQ: ShapeSheet language breadth and master authoring (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Extensibility and Automation | TAG-IFACE | bret |

### SourceRef

FS-033

### AcceptanceCriteria

```text
Background:
  Given the ShapeSheet language breadth and master authoring capability is implemented per FS-033 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-033)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-033

## Domain ROUTING

### OQ-014 — OQ: Connector authoring and routing (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | ROUTING | Connectors | TAG-IFACE | bret |

### SourceRef

FS-014

### AcceptanceCriteria

```text
Background:
  Given the Connector authoring and routing capability is implemented per FS-014 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-014)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-014

## Domain TEXT

### OQ-009 — OQ: Text editing and character formatting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | TEXT | Text | TAG-IFACE | — |

### SourceRef

FS-009

### AcceptanceCriteria

```text
Scenario: double-click a default-formula shape, edit text, undo (verifies URS-1102) — editor opens, text lands, one undo restores; Scenario: set font size/bold on a selection (verifies URS-1103 slice) — Character cells written, render updates. Evidence: dc-ui interactions.rs double-click test + dbl_click classifier unit tests + dc svg.rs font tests green. Open residuals: #21 real font metrics, #22 in-place WYSIWYG.
```

**Trace:** verified-by FS-009

### OQ-021 — OQ: Find and replace (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | TEXT | Text | TAG-IFACE | bret |

### SourceRef

FS-021

### AcceptanceCriteria

```text
Background:
  Given the Find and replace capability is implemented per FS-021 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-021)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-021

### OQ-028 — OQ: Advanced text and fields (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | TEXT | Text | TAG-IFACE | bret |

### SourceRef

FS-028

### AcceptanceCriteria

```text
Background:
  Given the Advanced text and fields capability is implemented per FS-028 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-028)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-028

## Domain FORMAT

### OQ-002 — OQ: SVG rendering of Visio geometry, text and theme colors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | FORMAT | Visual Formatting | TAG-IFACE | — |

### SourceRef

FS-002

### AcceptanceCriteria

```text
Scenario: render specimens with rotated/flipped groups and inherited text (verifies URS-1009, 1080, 1116) — emitted transforms pivot at pins, font chains follow the alias table, dash arrays match the calibration table; Scenario: theme-variant fills resolve through theme1.xml (verifies URS-1106 slice). Evidence: dc svg.rs 24 unit tests + vsdx formula.rs 9 tests green; known open residuals tracked separately (#21 real font metrics, #72 arrowheads, #73 text color).
```

**Trace:** verified-by FS-002

### OQ-011 — OQ: Theme system (delivered slice)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | FORMAT | Visual Formatting | TAG-IFACE | — |

### SourceRef

FS-011

### AcceptanceCriteria

```text
Scenario: render a themed template (verifies URS-1010 slice, 1130 slice) — variant colors match the gold thumbnail; Scenario: switch OS theme (verifies app theming) — tokens flip, dark luminance inequalities hold. Evidence: theme.rs unit tests + dual-theme goldens green. Open residuals: THEMEGUARD guard semantics, non-color THEMEVAL, ISTHEMED branches, variant switching.
```

**Trace:** verified-by FS-011

### OQ-020 — OQ: Theme and effects completion (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | FORMAT | Visual Formatting | TAG-IFACE | bret |

### SourceRef

FS-020

### AcceptanceCriteria

```text
Background:
  Given the Theme and effects completion capability is implemented per FS-020 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-020)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-020

## Domain DOCUMENTS

### OQ-001 — OQ: VSDX package open, save and lossless round-trip

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DOCUMENTS | Documents and File Formats | TAG-DI | — |

### SourceRef

FS-001

### AcceptanceCriteria

```text
Scenario: round-trip a messy synthetic package (verifies URS-1075, 1062, 1133) — part inventory identical, canonical XML equal on modeled parts, byte equality on untouched parts, model equality after re-parse; Scenario: render a page to SVG and inspect the file exists with non-empty content (verifies URS-1050). Evidence: vsdx tests/roundtrip.rs + tests/synthetic.rs green; dc roundtrip --verify over the 679-file local corpus (manual, corpus not tracked).
```

**Trace:** verified-by FS-001

### OQ-010 — OQ: Document/session management and stencil sources

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DOCUMENTS | Documents and File Formats | TAG-IFACE | — |

### SourceRef

FS-010

### AcceptanceCriteria

```text
Scenario: open a file, restart the app, reopen from Recent (verifies URS-1047 slice) — entry present, deduped; Scenario: close with unsaved edits (verifies dirty-prompt) — veto counted, cancel keeps doc; Scenario: open a .vssx into the pane and search it (verifies URS-1111 slice). Evidence: dc-ui recent.rs 10 unit tests + close_prompt.rs 9 tests + stencil pane tests green. Open residuals: MRU pinning, #104/#105.
```

**Trace:** verified-by FS-010

### OQ-017 — OQ: Template flow and gallery (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DOCUMENTS | Documents and File Formats | TAG-IFACE | bret |

### SourceRef

FS-017

### AcceptanceCriteria

```text
Background:
  Given the Template flow and gallery capability is implemented per FS-017 (M5 GUI)
Scenario: qualification of the delivered capability (verifies FS-017)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-017

## Domain DATA

### OQ-022 — OQ: External data linking (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DATA | Data Linking | TAG-DI | bret |

### SourceRef

FS-022

### AcceptanceCriteria

```text
Background:
  Given the External data linking capability is implemented per FS-022 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-022)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-022

### OQ-024 — OQ: Diagram validation and reports (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DATA | Diagram Validation | TAG-IFACE | bret |

### SourceRef

FS-024

### AcceptanceCriteria

```text
Background:
  Given the Diagram validation and reports capability is implemented per FS-024 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-024)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-024

## Domain VISUALIZATION

### OQ-023 — OQ: Data graphics and legends (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | VISUALIZATION | Data Visualization | TAG-IFACE | bret |

### SourceRef

FS-023

### AcceptanceCriteria

```text
Background:
  Given the Data graphics and legends capability is implemented per FS-023 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-023)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-023

## Domain OUTPUT

### OQ-027 — OQ: Formats, printing and export completion (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | OUTPUT | Output and Printing | TAG-DI | bret |

### SourceRef

FS-027

### AcceptanceCriteria

```text
Background:
  Given the Formats, printing and export completion capability is implemented per FS-027 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-027)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-027

## Domain SECURITY

### OQ-032 — OQ: Owner scope gate: Visio-online/service surfaces (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SECURITY | Security and Compliance | TAG-IFACE | bret |

### SourceRef

FS-032

### AcceptanceCriteria

```text
Background:
  Given the Owner scope gate: Visio-online/service surfaces capability is implemented per FS-032 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-032)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-032

## Domain EXTENSIBILITY

### OQ-029 — OQ: Macro platform (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### SourceRef

FS-029

### AcceptanceCriteria

```text
Background:
  Given the Macro platform capability is implemented per FS-029 (M7 - VBA and Macros)
Scenario: qualification of the delivered capability (verifies FS-029)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-029

### OQ-030 — OQ: Add-in hosting and automation object model (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | bret |

### SourceRef

FS-030

### AcceptanceCriteria

```text
Background:
  Given the Add-in hosting and automation object model capability is implemented per FS-030 (M8 - Real Visio add-in hosting)
Scenario: qualification of the delivered capability (verifies FS-030)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-030

### OQ-031 — OQ: Plugin system and language imports (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | bret |

### SourceRef

FS-031

### AcceptanceCriteria

```text
Background:
  Given the Plugin system and language imports capability is implemented per FS-031 (M9 - Plugin system + diagram-language imports)
Scenario: qualification of the delivered capability (verifies FS-031)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

## Domain CONTENT

### OQ-003 — OQ: Masters, stencils and shape placement

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CONTENT | Shape Manipulation | TAG-IFACE | — |

### SourceRef

FS-003

### AcceptanceCriteria

```text
Scenario: drag a master from the stencil onto the page and undo (verifies URS-1003) — exactly one master-backed shape appears and one undo removes it; Scenario: search filters masters across all open stencils (verifies URS-1002); Scenario: sub-shape with only MasterShape inherits through the group's master (verifies URS-1057). Evidence: dc-ui tests/interactions.rs stencil tests + vsdx tests/synthetic.rs inheritance tests green.
```

**Trace:** verified-by FS-003

### OQ-025 — OQ: Process structures: swimlanes, subprocess, callouts (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CONTENT | Process Modeling | TAG-IFACE | bret |

### SourceRef

FS-025

### AcceptanceCriteria

```text
Background:
  Given the Process structures: swimlanes, subprocess, callouts capability is implemented per FS-025 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-025)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-025

### OQ-026 — OQ: Diagram-type content packs and layout engine (pending delivery)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CONTENT | Organization Charts | TAG-IFACE | bret |

### SourceRef

FS-026

### AcceptanceCriteria

```text
Background:
  Given the Diagram-type content packs and layout engine capability is implemented per FS-026 (M6 - Ecosystem)
Scenario: qualification of the delivered capability (verifies FS-026)
  When its acceptance scenarios are executed against the delivered feature
  Then they pass and the evidence is retained per SNIP-RET-01
  # Evidence: captured when the feature lands
```

**Trace:** verified-by FS-026

### OQ-034 — OQ: Rendering of embedded picture content (BMP, EMF, WMF)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | medium | — | — | — | bret |

### Description

Operational qualification of FS-034: corpus stencils carrying EMF glyphs and BMP/WMF pictures render inside the shape box in SVG and PDF output. Evidence: PR #331 (issue #318).

### Statement

The OQ suite shall exercise embedded picture rendering (BMP re-encode; EMF/WMF replay as vector elements; instance and master ownership) when a package carrying ForeignData content is opened and exported, ensuring authored pictures display and export as authored.

**Trace:** verified-by FS-034

