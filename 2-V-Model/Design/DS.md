# Design Specification (DS)

**System GAMP category:** Category 5

## Contents

- [Domain SHELL](#domain-shell)
  - [DS-006 — DS: Visio-2016 shell, canvas chrome and packaging — as-built design](#ds-006--ds-visio-2016-shell-canvas-chrome-and-packaging--as-built-design)
  - [DS-012 — DS: Accessibility and OS integration (delivered slice) — as-built design](#ds-012--ds-accessibility-and-os-integration-delivered-slice--as-built-design)
- [Domain EDITING](#domain-editing)
  - [DS-007 — DS: Selection and direct manipulation — as-built design](#ds-007--ds-selection-and-direct-manipulation--as-built-design)
  - [DS-008 — DS: Context menu, dialogs and containers — as-built design](#ds-008--ds-context-menu-dialogs-and-containers--as-built-design)
- [Domain CORE](#domain-core)
  - [DS-005 — DS: Editing core with multi-level undo/redo — as-built design](#ds-005--ds-editing-core-with-multi-level-undoredo--as-built-design)
  - [DS-004 — DS: Page management — as-built design](#ds-004--ds-page-management--as-built-design)
  - [DS-013 — DS: ShapeSheet inspection and Actions — as-built design](#ds-013--ds-shapesheet-inspection-and-actions--as-built-design)
- [Domain TEXT](#domain-text)
  - [DS-009 — DS: Text editing and character formatting — as-built design](#ds-009--ds-text-editing-and-character-formatting--as-built-design)
- [Domain FORMAT](#domain-format)
  - [DS-002 — DS: SVG rendering of Visio geometry, text and theme colors — as-built design](#ds-002--ds-svg-rendering-of-visio-geometry-text-and-theme-colors--as-built-design)
  - [DS-011 — DS: Theme system (delivered slice) — as-built design](#ds-011--ds-theme-system-delivered-slice--as-built-design)
- [Domain DOCUMENTS](#domain-documents)
  - [DS-001 — DS: VSDX package open, save and lossless round-trip — as-built design](#ds-001--ds-vsdx-package-open-save-and-lossless-round-trip--as-built-design)
  - [DS-010 — DS: Document/session management and stencil sources — as-built design](#ds-010--ds-documentsession-management-and-stencil-sources--as-built-design)
- [Domain CONTENT](#domain-content)
  - [DS-003 — DS: Masters, stencils and shape placement — as-built design](#ds-003--ds-masters-stencils-and-shape-placement--as-built-design)

## Domain SHELL

### DS-006 — DS: Visio-2016 shell, canvas chrome and packaging — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The D6 design implements FS-006 via dc-ui egui/eframe 0.37 app (app.rs shell glue + decomposed modules), epaint-drawn MDI icon set, canvas.rs fit/zoom state machine, units.rs display-unit layer over inch-internal units, os_theme.rs portal/gsettings watcher; release workflow builds installers per platform.

### Description

dc-ui egui/eframe 0.37 app (app.rs shell glue + decomposed modules), epaint-drawn MDI icon set, canvas.rs fit/zoom state machine, units.rs display-unit layer over inch-internal units, os_theme.rs portal/gsettings watcher; release workflow builds installers per platform.

**Trace:** derived-from FS-006 · verified-by IQ-006

### DS-012 — DS: Accessibility and OS integration (delivered slice) — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Accessibility | TAG-IFACE | bret |

### Statement

The D12 design implements FS-012 via dc-ui egui accesskit labeling (#56); os_theme.rs portal/gsettings watcher with a race-avoiding initial-probe handshake.

### Description

dc-ui egui accesskit labeling (#56); os_theme.rs portal/gsettings watcher with a race-avoiding initial-probe handshake.

**Trace:** verified-by IQ-012 · derived-from FS-012

## Domain EDITING

### DS-007 — DS: Selection and direct manipulation — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-IFACE | bret |

### Statement

The D7 design implements FS-007 via dc-ui gesture arming on the press frame (egui click-vs-drag disambiguation), per-shape layer textures translated as ghost quads during drags (#96), dc-core Macro + MoveShape/AddMasterInstance commands; shapesheet guard resolution before writes.

### Description

dc-ui gesture arming on the press frame (egui click-vs-drag disambiguation), per-shape layer textures translated as ghost quads during drags (#96), dc-core Macro + MoveShape/AddMasterInstance commands; shapesheet guard resolution before writes.

**Trace:** verified-by IQ-007 · derived-from FS-007

### DS-008 — DS: Context menu, dialogs and containers — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-IFACE | bret |

### Statement

The D8 design implements FS-008 via dc-ui context menu + dialog panels over dc-core commands (hyperlink row materialization via SetRowCell, add_container macro, comment layer); props.rs field-kind mapping; #94 case-folding SortKey.

### Description

dc-ui context menu + dialog panels over dc-core commands (hyperlink row materialization via SetRowCell, add_container macro, comment layer); props.rs field-kind mapping; #94 case-folding SortKey.

**Trace:** derived-from FS-008 · verified-by IQ-008

## Domain CORE

### DS-005 — DS: Editing core with multi-level undo/redo — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Application Shell | TAG-DI | bret |

### Statement

The D5 design implements FS-005 via dc-core Command trait + History/Editor (undo/redo stacks, labels, limit); Macro for atomic multi-command edits; GUARD/Protection refusals enforced at the UI gesture layer (resize guards, LockWidth/Height/Begin/End).

### Description

dc-core Command trait + History/Editor (undo/redo stacks, labels, limit); Macro for atomic multi-command edits. GUARD/Protection refusals enforced IN the command layer since #97 item 6 (2026-10-27): SetCell refuses plain value writes to GUARDed cells and Protection-locked axes, resolved instance-to-master; formula writes are the escape hatch. GUI gestures keep status-note UX in front of the same semantics.

**Trace:** derived-from FS-005 · verified-by IQ-005

### DS-004 — DS: Page management — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Canvas and Layout | TAG-IFACE | bret |

### Statement

The D4 design implements FS-004 via dc-core page commands (AddPage/RemovePage/RenamePage/MovePage/DuplicatePage) over Scope addressing by page ID; vsdx writer page-set reconciliation; dc-ui page tab strip with per-page selection restore.

### Description

dc-core page commands (AddPage/RemovePage/RenamePage/MovePage/DuplicatePage) over Scope addressing by page ID; vsdx writer page-set reconciliation; dc-ui page tab strip with per-page selection restore.

**Trace:** verified-by IQ-004 · derived-from FS-004

### DS-013 — DS: ShapeSheet inspection and Actions — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-IFACE | bret |

### Statement

The D14 design implements FS-013 via dc-ui props.rs section/field display mapping and units; dc-core shape_action_commands builder (SETF parsing, dotted/qualified targets, deferral) + inspector scope resolution over Document::resolve_cell.

### Description

dc-ui props.rs section/field display mapping and units; dc-core shape_action_commands builder (SETF parsing, dotted/qualified targets, deferral) + inspector scope resolution over Document::resolve_cell.

**Trace:** verified-by IQ-013 · derived-from FS-013

## Domain TEXT

### DS-009 — DS: Text editing and character formatting — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-IFACE | bret |

### Statement

The D9 design implements FS-009 via dc-ui Edit Text dialog committing SetText through history; dc svg.rs char_cell inheritance, font-family alias chains, TxtPin placement; #19 label rotation fix; #20 EventDblClick classifier unit-tested.

### Description

dc-ui Edit Text dialog committing SetText through history; dc svg.rs char_cell inheritance, font-family alias chains, TxtPin placement; #19 label rotation fix; #20 EventDblClick classifier unit-tested.

**Trace:** verified-by IQ-009 · derived-from FS-009

## Domain FORMAT

### DS-002 — DS: SVG rendering of Visio geometry, text and theme colors — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-IFACE | bret |

### Statement

The D2 design implements FS-002 via dc/src/svg.rs render pipeline over the vsdx model: env built from instance dims, per-cell inheritance order, unit factors, elliptical-arc solver, theme1.xml variant evaluation (started 2026-10-18); rasterized in dc-ui via resvg with a pinned-font determinism seam.

### Description

dc/src/svg.rs render pipeline over the vsdx model: env built from instance dims, per-cell inheritance order, unit factors, elliptical-arc solver, theme1.xml variant evaluation (started 2026-10-18); rasterized in dc-ui via resvg with a pinned-font determinism seam.

**Trace:** verified-by IQ-002 · derived-from FS-002

### DS-011 — DS: Theme system (delivered slice) — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-IFACE | bret |

### Statement

The D11 design implements FS-011 via dc svg.rs theme evaluation (started 2026-10-18, verified against the BPMN template's embedded thumbnail); dc-ui theme.rs token sets with light constants pinned and dark contrast asserted by inequality.

### Description

dc svg.rs theme evaluation (started 2026-10-18, verified against the BPMN template's embedded thumbnail); dc-ui theme.rs token sets with light constants pinned and dark contrast asserted by inequality.

**Trace:** derived-from FS-011 · verified-by IQ-011

## Domain DOCUMENTS

### DS-001 — DS: VSDX package open, save and lossless round-trip — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

The D1 design implements FS-001 via vsdx crate: OPC reader/writer over zip, typed model with full attribute lists and raw inner XML for RefBy-bearing cells, master/stylesheet inheritance with F='Inh', writer that copies unmodeled parts verbatim and reconciles page sets/rels/content-types; dc CLI render/roundtrip/verify over the same model.

### Description

vsdx crate: OPC reader/writer over zip, typed model with full attribute lists and raw inner XML for RefBy-bearing cells, master/stylesheet inheritance with F='Inh', writer that copies unmodeled parts verbatim and reconciles page sets/rels/content-types; dc CLI render/roundtrip/verify over the same model.

**Trace:** derived-from FS-001 · verified-by IQ-001

### DS-010 — DS: Document/session management and stencil sources — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-IFACE | bret |

### Statement

The D10 design implements FS-010 via dc-ui recent.rs (JSON store under config base, atomic write), close-prompt state machine with preset-dialog test seam, stencil pane open-set state (stencil/ module).

### Description

dc-ui recent.rs (JSON store under config base, atomic write), close-prompt state machine with preset-dialog test seam, stencil pane open-set state (stencil/ module).

**Trace:** verified-by IQ-010 · derived-from FS-010

## Domain CONTENT

### DS-003 — DS: Masters, stencils and shape placement — as-built design

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Shape Manipulation | TAG-IFACE | bret |

### Statement

The D3 design implements FS-003 via vsdx resolve_cell/effective_sheet/instance_source inheritance; dc-ui stencil management (stencil/ module, per #63 wave) with Sense::click_and_drag master cells; dc-core AddMasterInstance command (1D XForm snapshot); built-in catalog of Visio-derived masters in synthetic .vssx groupings (#87 exception).

### Description

vsdx resolve_cell/effective_sheet/instance_source inheritance; dc-ui stencil management (stencil/ module, per #63 wave) with Sense::click_and_drag master cells; dc-core AddMasterInstance command (1D XForm snapshot); built-in catalog of Visio-derived masters in synthetic .vssx groupings (#87 exception).

**Trace:** derived-from FS-003 · verified-by IQ-003

