# Functional Specification (FS)

**System GAMP category:** Category 5

## Contents

- [Domain SHELL](#domain-shell)
  - [FS-006 — FS: Visio-2016 shell, canvas chrome and packaging](#fs-006--fs-visio-2016-shell-canvas-chrome-and-packaging)
  - [FS-018 — FS: Shell depth and auxiliary windows](#fs-018--fs-shell-depth-and-auxiliary-windows)
  - [FS-035 — FS: Design ribbon — overall layout and behavior](#fs-035--fs-design-ribbon--overall-layout-and-behavior)
  - [FS-036 — FS: Design ribbon — Page Setup group](#fs-036--fs-design-ribbon--page-setup-group)
  - [FS-037 — FS: Design ribbon — Themes group](#fs-037--fs-design-ribbon--themes-group)
  - [FS-038 — FS: Design ribbon — Variants group](#fs-038--fs-design-ribbon--variants-group)
  - [FS-039 — FS: Design ribbon — Backgrounds group](#fs-039--fs-design-ribbon--backgrounds-group)
  - [FS-040 — FS: Design ribbon — Layout group](#fs-040--fs-design-ribbon--layout-group)
  - [FS-012 — FS: Accessibility and OS integration (delivered slice)](#fs-012--fs-accessibility-and-os-integration-delivered-slice)
- [Domain CANVAS](#domain-canvas)
  - [FS-015 — FS: Snap and glue engine](#fs-015--fs-snap-and-glue-engine)
  - [FS-019 — FS: Canvas and interchange extras](#fs-019--fs-canvas-and-interchange-extras)
- [Domain EDITING](#domain-editing)
  - [FS-007 — FS: Selection and direct manipulation](#fs-007--fs-selection-and-direct-manipulation)
  - [FS-008 — FS: Context menu, dialogs and containers](#fs-008--fs-context-menu-dialogs-and-containers)
  - [FS-016 — FS: Alignment, distribute and selection utilities](#fs-016--fs-alignment-distribute-and-selection-utilities)
- [Domain CORE](#domain-core)
  - [FS-005 — FS: Editing core with multi-level undo/redo](#fs-005--fs-editing-core-with-multi-level-undoredo)
  - [FS-004 — FS: Page management](#fs-004--fs-page-management)
  - [FS-013 — FS: ShapeSheet inspection and Actions](#fs-013--fs-shapesheet-inspection-and-actions)
  - [FS-033 — FS: ShapeSheet language breadth and master authoring](#fs-033--fs-shapesheet-language-breadth-and-master-authoring)
- [Domain ROUTING](#domain-routing)
  - [FS-014 — FS: Connector authoring and routing](#fs-014--fs-connector-authoring-and-routing)
- [Domain TEXT](#domain-text)
  - [FS-009 — FS: Text editing and character formatting](#fs-009--fs-text-editing-and-character-formatting)
  - [FS-021 — FS: Find and replace](#fs-021--fs-find-and-replace)
  - [FS-028 — FS: Advanced text and fields](#fs-028--fs-advanced-text-and-fields)
- [Domain FORMAT](#domain-format)
  - [FS-002 — FS: SVG rendering of Visio geometry, text and theme colors](#fs-002--fs-svg-rendering-of-visio-geometry-text-and-theme-colors)
  - [FS-011 — FS: Theme system (delivered slice)](#fs-011--fs-theme-system-delivered-slice)
  - [FS-020 — FS: Theme and effects completion](#fs-020--fs-theme-and-effects-completion)
- [Domain DOCUMENTS](#domain-documents)
  - [FS-001 — FS: VSDX package open, save and lossless round-trip](#fs-001--fs-vsdx-package-open-save-and-lossless-round-trip)
  - [FS-010 — FS: Document/session management and stencil sources](#fs-010--fs-documentsession-management-and-stencil-sources)
  - [FS-017 — FS: Template flow and gallery](#fs-017--fs-template-flow-and-gallery)
- [Domain DATA](#domain-data)
  - [FS-022 — FS: External data linking](#fs-022--fs-external-data-linking)
  - [FS-024 — FS: Diagram validation and reports](#fs-024--fs-diagram-validation-and-reports)
- [Domain VISUALIZATION](#domain-visualization)
  - [FS-023 — FS: Data graphics and legends](#fs-023--fs-data-graphics-and-legends)
- [Domain OUTPUT](#domain-output)
  - [FS-027 — FS: Formats, printing and export completion](#fs-027--fs-formats-printing-and-export-completion)
- [Domain SECURITY](#domain-security)
  - [FS-032 — FS: Owner scope gate: Visio-online/service surfaces](#fs-032--fs-owner-scope-gate-visio-onlineservice-surfaces)
- [Domain EXTENSIBILITY](#domain-extensibility)
  - [FS-029 — FS: Macro platform](#fs-029--fs-macro-platform)
  - [FS-030 — FS: Add-in hosting and automation object model](#fs-030--fs-add-in-hosting-and-automation-object-model)
  - [FS-031 — FS: Plugin system and language imports](#fs-031--fs-plugin-system-and-language-imports)
- [Domain CONTENT](#domain-content)
  - [FS-003 — FS: Masters, stencils and shape placement](#fs-003--fs-masters-stencils-and-shape-placement)
  - [FS-025 — FS: Process structures: swimlanes, subprocess, callouts](#fs-025--fs-process-structures-swimlanes-subprocess-callouts)
  - [FS-026 — FS: Diagram-type content packs and layout engine](#fs-026--fs-diagram-type-content-packs-and-layout-engine)
- [FS-034 — FS: Rendering of embedded picture content (BMP, EMF, WMF)](#fs-034--fs-rendering-of-embedded-picture-content-bmp-emf-wmf)

## Domain SHELL

### FS-006 — FS: Visio-2016 shell, canvas chrome and packaging

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The application shall present a standalone native desktop shell replicating the Visio 2016 surface: ten standard ribbon tabs with per-tab content rows, Quick Access Toolbar, status bar, bottom page tabs, backstage File view (Info/New/Recent) with live thumbnail, mm rulers with tiered ticks (inch toggle), 5 mm grid, wheel zoom around the cursor, fit-to-window that follows resize until manual override, middle-drag pan, dark/light theme detection; packaged as native installers (deb/rpm/AppImage, Windows NSIS/zip, macOS dmg) with a pinned glibc floor.

### Description

As-built functional specification: Visio-2016 shell, canvas chrome and packaging. Covers URS-001, URS-1039, URS-1042, URS-1038, URS-1064, URS-1146, URS-1170, URS-1004, URS-1212, URS-1016. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** derived-from DS-006 · satisfies URS-1146 · satisfies URS-1064 · satisfies URS-1004 · satisfies URS-1212 · satisfies URS-1170 · satisfies URS-001 · satisfies URS-1042 · satisfies URS-1039 · satisfies URS-1016 · satisfies URS-1038 · verified-by OQ-006

### FS-018 — FS: Shell depth and auxiliary windows

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): Tell Me command search (box painted, non-functional), QAT/ribbon customization, Options dialog, key tips, status-bar view switches and zoom slider, touch mode, one-window-per-drawing, AutoRecover, verified High-DPI rendering, screen-reader accessibility, and the auxiliary windows (Size & Position, Pan & Zoom, Drawing Explorer, window layering).

### Description

Required (undelivered) functional specification: Shell depth and auxiliary windows (M5 GUI). Covers URS-1034, URS-1043, URS-1040, URS-1041, URS-1044, URS-1045, URS-1061, URS-1096, URS-1097, URS-1065, URS-1051, URS-1124, URS-1136, URS-1048, URS-1084, URS-1214.

**Trace:** verified-by OQ-018 · satisfies URS-1124 · satisfies URS-1051 · satisfies URS-1096 · satisfies URS-1214 · satisfies URS-1136 · satisfies URS-1043 · satisfies URS-1065 · satisfies URS-1034 · satisfies URS-1041 · satisfies URS-1044 · satisfies URS-1045 · satisfies URS-1097 · satisfies URS-1084 · satisfies URS-1040 · satisfies URS-1048 · satisfies URS-1061

### FS-035 — FS: Design ribbon — overall layout and behavior

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The application shall provide a Design ribbon tab that replicates the Visio 2021 Design tab surface, containing the standard group layout from left to right (Page Setup, Themes, Variants, Backgrounds, Layout), a contextual dialog launcher for page setup, and a vertical collapse/expand chevron, behaving as a native ribbon tab within the Tarahi shell.

### Description

As-built functional specification for the overall Design ribbon tab. This tab controls page formatting, visual themes, and diagram layout routing. It is accessed by clicking the "Design" tab in the main ribbon bar. **Ribbon Geometry & Composition** - Tab Position: Situated between the "Insert" and "Data" tabs (or as dictated by the active Tarahi ribbon layout). - Ribbon Height: Standard ribbon height (approx. 115 pixels at 100% scaling) with two distinct rows: the top row containing large icon buttons and the bottom row containing labels and smaller controls. - Group Order (left to right): Page Setup, Themes, Variants, Backgrounds, Layout. - Group Separators: Thin vertical lines separate each group. Group names ("Page Setup", "Themes", "Variants", "Backgrounds", "Layout") are centred at the bottom of the ribbon beneath their respective controls. - Collapse Chevron: A small upward-pointing chevron ^ is located at the bottom-right corner of the ribbon, collapsing the ribbon to a single row of tab names when clicked.

**Trace:** references FS-037 · references FS-036 · references FS-040 · satisfies URS-1039 · verified-by OQ-035 · references FS-039 · references FS-038

### FS-036 — FS: Design ribbon — Page Setup group

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The Page Setup group shall provide quick-access controls for changing page orientation, selecting predefined or custom page sizes, toggling auto-size behaviour, and launching the Page Setup dialog, matching the Visio 2021 visual geometry.

### Description

Like-for-like and behavioural specification for the Page Setup ribbon group. **Composition & Layout** - Orientation (Split Button): - Large icon showing a document with a curved arrow. - Label: "Orientation" with a dropdown chevron. - Dropdown menu: Vertical list containing "Portrait" (icon: tall document) and "Landscape" (icon: wide document). The active orientation is highlighted with a light blue background and a blue border. - Size (Split Button): - Large icon showing a document with a dimension bracket. - Label: "Size" with a dropdown chevron. - Dropdown menu: A scrollable vertical list grouped by paper sizes. Each entry shows the size name (e.g., "Letter", "A4") in bold and the dimensions beneath it (e.g., "21 cm x 29.7 cm"). - Bottom of menu: A separator, followed by "Fit to Drawing" and "More Page Sizes...". - Auto Size (Toggle Button): - Large icon showing a document with an expanding arrow. - Label: "Auto Size" (wraps to two lines). - Toggles the page to expand as needed. - Dialog Launcher: - A small square with an arrow pointing to the bottom-right, located at the bottom-right corner of the group. Clicking it opens the Page Setup dialog (see FS-019 and FS-020).

**Trace:** references FS-035 · satisfies URS-1122 · verified-by OQ-036

### FS-037 — FS: Design ribbon — Themes group

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The Themes group shall provide a horizontally scrolling gallery of built-in themes categorized by style (Professional, Modern, Trendy, Hand Drawn), a checkbox to apply the selected theme only to new shapes, and full hover/click preview behaviour.

### Description

Like-for-like and behavioural specification for the Themes ribbon group. **Composition & Layout** - Themes Gallery: - Occupies the largest horizontal space in the ribbon. - Displays large thumbnail icons representing a theme (two overlapping shapes with an "Aa" text sample). - Up/down scroll arrows on the right edge allow scrolling through the horizontal list. - Dropdown expansion: Clicking the gallery's bottom-right downward arrow expands a large flyout menu. The flyout is vertically scrolling and separated into sections: "Professional", "Modern", "Trendy", "Hand Drawn". - Each section displays a grid of theme thumbnails. Hovering over a thumbnail applies a live preview; clicking commits the selection. - Apply Theme to New Shapes Checkbox: - Located at the bottom of the Themes flyout menu (and applies immediately to the ribbon gallery). - When checked, changes to the theme will only affect newly dropped shapes, leaving existing shapes unchanged.

**Trace:** references FS-035 · satisfies URS-1010 · satisfies URS-1130 · verified-by OQ-037

### FS-038 — FS: Design ribbon — Variants group

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The Variants group shall provide a split-button control that opens a mega-menu flyout, allowing users to select sub-variants of the active theme across four categories: Colors, Effects, Connectors, and Embellishment.

### Description

Like-for-like and behavioural specification for the Variants ribbon group. **Composition & Layout** - Variants Button: - Large icon showing overlapping colored shapes (pink, blue, green). - Label: "Variants" with a dropdown chevron. - Flyout Menu: A complex two-pane flyout. The left pane is a vertical list of categories; the right pane is a grid of visual variants. - Flyout Left Pane (Categories): - Colors: Displays a grid of color palettes (Office, Linear, Zephyr, Integral, etc.) in the right pane. - Effects: Displays a grid of shape effects (Simple, Whip, Daybreak, etc.) in the right pane. - Connectors: Displays a grid of connector styles (straight, curved, arrows) in the right pane. - Embellishment: Displays an empty or minimal variant grid. - Each category has a right-facing chevron > indicating the active state. - Flyout Right Pane (Variant Grid): - Displays the available variants for the selected category. Each item shows a visual preview and a label. - Bottom of right pane: A "Create New Theme Colors..." link (when Colors is selected).

**Trace:** verified-by OQ-038 · references FS-035 · satisfies URS-1154 · satisfies URS-1010 · satisfies URS-1142

### FS-039 — FS: Design ribbon — Backgrounds group

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The Backgrounds group shall provide two gallery dropdowns: one for applying visual backgrounds to the current page, and one for applying page borders and titles, mirroring the Visio 2021 split-button galleries.

### Description

Like-for-like and behavioural specification for the Backgrounds ribbon group. **Composition & Layout** - Backgrounds (Split Button): - Large icon showing a page with a dotted grid pattern. - Label: "Backgrounds" with a dropdown chevron. - Dropdown menu: A vertically scrolling gallery. - The top section displays "No Background" with a plain white thumbnail. - The lower section is labelled "Backgrounds" and contains a two-column grid of thumbnail previews (e.g., solid blue, gradients, world map). - Bottom of menu: A "Background Color" option with a right-facing arrow. - Borders & Titles (Split Button): - Large icon showing a page with a border and a small title block. - Label: "Borders & Titles" with a dropdown chevron. - Dropdown menu: A vertically scrolling gallery. - The top section displays "No Border and Title" with a plain white thumbnail. - The lower section is labelled "Borders and Titles" and contains a two-column grid of thumbnail previews showing different border/title arrangements (title blocks, page numbers, date placement). - Dialog Launcher: - Located at the bottom-right of the group. Opens the background configuration dialog.

**Trace:** verified-by OQ-039 · references FS-035 · satisfies URS-1158

### FS-040 — FS: Design ribbon — Layout group

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-IFACE | bret |

### Statement

The Layout group shall provide controls for automatically re-laying out diagram pages and configuring connector routing, containing the Re-Layout Page dropdown and the Connectors dropdown with a line-jump toggle.

### Description

Like-for-like and behavioural specification for the Layout ribbon group. **Composition & Layout** - Re-Layout Page (Split Button): - Large icon showing connected squares with a curved arrow pointing down. - Label: "Re-Layout Page" (wraps to two lines) with a dropdown chevron. - Dropdown menu: A visually rich, vertically scrolling menu categorized into layout types: Flowchart (4 directional icons), Hierarchy (4 directional icons), Compact Tree (4 directional icons), Radial (1 icon), Circular (1 icon). - Bottom of menu: "More Layout Options..." link. - Each icon visually depicts how shapes will be connected and aligned. - Connectors (Split Button): - Large icon showing connected squares with orthogonal lines. - Label: "Connectors" with a dropdown chevron. - Dropdown menu: A simple vertical list. - "Right Angle" (with an icon of an orthogonal line). - "Straight Lines" (with an icon of a straight line). - "Curved Lines" (with an icon of a curved line). - A separator line. - "Show Line Jumps" (with a checkmark indicating toggle status). - Dialog Launcher: - Located at the bottom-right of the group. Clicking it opens the Page Setup dialog focused on the Layout and Routing tab (see FS-019).

**Trace:** verified-by OQ-040 · references FS-035 · satisfies URS-1006 · satisfies URS-1227 · satisfies URS-1126

### FS-012 — FS: Accessibility and OS integration (delivered slice)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Accessibility | TAG-IFACE | bret |

### Statement

Painted shell controls shall carry accessible labels (File tab, Tell-Me box, QAT buttons, ribbon captions), and the app theme shall follow the OS light/dark preference via the xdg settings portal (Linux) with gsettings fallback.

### Description

As-built functional specification: Accessibility and OS integration (delivered slice). Covers URS-1033, URS-1216. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** verified-by OQ-012 · satisfies URS-1216 · satisfies URS-1033 · derived-from DS-012

## Domain CANVAS

### FS-015 — FS: Snap and glue engine

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): snap engine (ruler subdivisions, grid, geometry, guides) with configurable snap/glue settings and dynamic-grid spacing feedback during drags.

### Description

Required (undelivered) functional specification: Snap and glue engine (M5 GUI). Covers URS-1088, URS-1100, URS-1112.

**Trace:** satisfies URS-1088 · satisfies URS-1100 · satisfies URS-1112 · verified-by OQ-015

### FS-019 — FS: Canvas and interchange extras

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): drawing guides and guide points, background-page assignment and rendering behind pages, picture insertion (foreign images), system-clipboard interchange (cut/copy/paste to other apps), copy-as-picture, and page-size/orientation setting UI (beyond #68's default-paper fix).

### Description

Required (undelivered) functional specification: Canvas and interchange extras (M5 GUI). Covers URS-1076, URS-1158, URS-1012, URS-1113, URS-1200, URS-1122.

**Trace:** satisfies URS-1076 · satisfies URS-1113 · satisfies URS-1200 · satisfies URS-1158 · satisfies URS-1012 · satisfies URS-1122 · verified-by OQ-019

## Domain EDITING

### FS-007 — FS: Selection and direct manipulation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-IFACE | bret |

### Statement

The application shall provide selection with corner resize handles (opposite corner anchored, proportional LocPin, one undo Macro), resize-guard refusals honoring GUARD formulas and LockWidth/LockHeight, 1D endpoint handles rewriting Begin/End with derived Width/Angle/Pin (honoring LockBegin/LockEnd), marquee multi-select with shift-toggle, drag-move with live ghost feedback, rotate ±90°/flip, and context-menu z-order/group/container/text commands acting on the whole selection as one undo step.

### Description

As-built functional specification: Selection and direct manipulation. Covers URS-1077, URS-1089, URS-1148. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** verified-by OQ-007 · derived-from DS-007 · satisfies URS-1077 · satisfies URS-1089 · satisfies URS-1148

### FS-008 — FS: Context menu, dialogs and containers

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-IFACE | bret |

### Statement

The shape context menu shall offer master ShapeSheet Actions (SETF chains), Show ShapeSheet, Cut/Copy/Paste, Duplicate/Delete, z-order, rotate/flip, Edit Text, and dialogs: Hyperlink (rows with Ctrl+Click navigation), Shape Data (Prop rows, type-aware fields, SortKey order), Format Shape pane (fill/line/font, selection-wide), Add Comment (Annotation layer, badge thread with reply/edit/delete); containers insertable from the flyout with heading labels and membership rows carried on drag, one undo for container+membership.

### Description

As-built functional specification: Context menu, dialogs and containers. Covers URS-1058, URS-1070, URS-1115, URS-1019, URS-1159, URS-1165, URS-1031, URS-1203, URS-1008. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** satisfies URS-1115 · satisfies URS-1008 · satisfies URS-1019 · satisfies URS-1058 · satisfies URS-1070 · satisfies URS-1031 · satisfies URS-1203 · satisfies URS-1159 · satisfies URS-1165 · derived-from DS-008 · verified-by OQ-008

### FS-016 — FS: Alignment, distribute and selection utilities

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): ribbon alignment commands (left/center/right/top/middle/bottom), distribute (horizontal/vertical), Select All / Select by Type, lasso and area-selection modes beyond marquee, full keyboard operation of every command, and Format Painter.

### Description

Required (undelivered) functional specification: Alignment, distribute and selection utilities (M5 GUI). Covers URS-1149, URS-1161, URS-1160, URS-1217, URS-1053.

**Trace:** satisfies URS-1217 · satisfies URS-1149 · satisfies URS-1161 · satisfies URS-1160 · satisfies URS-1053 · verified-by OQ-016

## Domain CORE

### FS-005 — FS: Editing core with multi-level undo/redo

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CORE | Application Shell | TAG-DI | bret |

### Statement

All model edits shall flow through a command layer with a multi-level undo/redo stack: set-cell/set-row-cell/set-text, add/remove/duplicate/reorder shapes, group/ungroup with geometry conversion, executed singly or as atomic macros (one undo step), with byte-exact undo (a fully undone session produces a package byte-identical to a pure round-trip) and human-readable history labels.

### Description

As-built functional specification: Editing core with multi-level undo/redo. Covers URS-1046, 1052, 1101, 1125, 1137, 1022. GUARD/Protection refusal semantics are part of the core contract (#97 item 6): dc edit and the GUI inherit identical protection. Open residuals: #69/#95 group member resize.

**Trace:** derived-from DS-005 · verified-by OQ-005 · satisfies URS-1022 · satisfies URS-1101 · satisfies URS-1052 · satisfies URS-1125 · satisfies URS-1046 · satisfies URS-1137

### FS-004 — FS: Page management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Canvas and Layout | TAG-IFACE | bret |

### Statement

The application shall manage multi-page drawings: add/remove/rename/reorder/duplicate pages with writer-side part/relationship/content-type reconciliation, per-page state (selection, zoom-fit, name) preserved across tab switches, page-tab context management (duplicate/delete/reorder/insert with last-page guard) and undo, with edits addressed by page ID so they follow reordering.

### Description

As-built functional specification: Page management. Covers URS-1110, URS-1005, URS-1127. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** satisfies URS-1005 · satisfies URS-1127 · satisfies URS-1110 · derived-from DS-004 · verified-by OQ-004

### FS-013 — FS: ShapeSheet inspection and Actions

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-IFACE | bret |

### Statement

The application shall expose the ShapeSheet of the selected shape with sections, rows, and per-cell Value + Formula under Visio display names, allow executing master-defined ShapeSheet Actions rows (SETF chains land on the instance sheet, one undo per chain) and defer RUNADDON-style actions with a status note; scope strings address any sheet (document/page/shape/style/master) with inheritance-aware reads.

### Description

As-built functional specification: ShapeSheet inspection and Actions. Covers URS-1201, URS-1015. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** satisfies URS-1201 · satisfies URS-1015 · verified-by OQ-013 · derived-from DS-013

### FS-033 — FS: ShapeSheet language breadth and master authoring

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-IFACE | bret |

### Statement

REQUIRED (partially delivered): widen the ShapeSheet formula subset (functions, THEMEGUARD guard semantics, string functions), ShapeSheet custom sections, and master-shape authoring UX (edit masters, matching in the document stencil). The evaluator subset with inheritance and Actions execution is delivered.

### Description

Required (undelivered) functional specification: ShapeSheet language breadth and master authoring (M6 - Ecosystem). Covers URS-1196, URS-1207, URS-1209.

**Trace:** satisfies URS-1207 · satisfies URS-1209 · satisfies URS-1196 · verified-by OQ-033

## Domain ROUTING

### FS-014 — FS: Connector authoring and routing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): interactive connector tool (drag between shapes with static glue to connection points and dynamic glue to whole shapes), smart rerouting on member move, AutoConnect/AutoAdd with Quick Shapes, connection-point editing on masters, line jumps at crossings, and line ends/arrowheads in the renderer plus Begin/End Arrow pickers. Static-glue Connects data is typed and editable in dc-core today; the interactive UX and routing engine are not built.

### Description

Required (undelivered) functional specification: Connector authoring and routing (M5 GUI). Covers URS-1006, URS-1067, URS-1078, URS-1079, URS-1090, URS-1091, URS-1114, URS-1126, URS-1138, URS-1162.

**Trace:** satisfies URS-1162 · satisfies URS-1090 · satisfies URS-1006 · satisfies URS-1079 · satisfies URS-1078 · satisfies URS-1114 · satisfies URS-1091 · satisfies URS-1067 · satisfies URS-1126 · satisfies URS-1138 · verified-by OQ-014

## Domain TEXT

### FS-009 — FS: Text editing and character formatting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-IFACE | bret |

### Statement

Double-clicking a shape shall open its text for editing (honoring EventDblClick resolved instance→master: OPENTEXTWIN/DEFAULTEVENT/no formula opens; RUNADDON defers with a status note), with XML-escaped round-trip of the edited text, character formatting (font family chains, size grow/shrink, bold via Char.Style), paragraph alignment (HorzAlign with master fallback), and connector labels placed along the line with rotation corrected for direction.

### Description

As-built functional specification: Text editing and character formatting. Covers URS-1102, URS-1011, URS-1103, URS-1104, URS-1150. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** derived-from DS-009 · verified-by OQ-009 · satisfies URS-1011 · satisfies URS-1103 · satisfies URS-1102 · satisfies URS-1150 · satisfies URS-1104

### FS-021 — FS: Find and replace

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): Find in drawing and Find & Replace over shape text with navigation between hits.

### Description

Required (undelivered) functional specification: Find and replace (M5 GUI). Covers URS-1152, URS-1164.

**Trace:** verified-by OQ-021 · satisfies URS-1164 · satisfies URS-1152

### FS-028 — FS: Advanced text and fields

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): spell check, text direction (RTL/bi-di), and Insert Field with Field-row rendering.

### Description

Required (undelivered) functional specification: Advanced text and fields (M6 - Ecosystem). Covers URS-1055, URS-1128, URS-1140.

**Trace:** verified-by OQ-028 · satisfies URS-1128 · satisfies URS-1140 · satisfies URS-1055

## Domain FORMAT

### FS-002 — FS: SVG rendering of Visio geometry, text and theme colors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-IFACE | bret |

### Statement

The renderer shall draw shapes from resolved sheet values: XForm transforms (rotate/flip/mirror, instance-over-master scaling), MoveTo/LineTo/ArcTo/Ellipse/EllipticalArcTo geometry with exact conic solving, text blocks placed from TxtPin/TxtLocPin with font-family chains and alignment, fill/line formatting including LinePattern 0 suppression, dash/dot patterns and FillPattern 2+ hatch backgrounds, and THEMEVAL variant colors through theme1.xml.

### Description

As-built functional specification: SVG rendering of Visio geometry, text and theme colors. Covers URS-1009, URS-1080, URS-1105, URS-1106, URS-1116, URS-1068. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** derived-from DS-002 · verified-by OQ-002 · satisfies URS-1116 · satisfies URS-1009 · satisfies URS-1068 · satisfies URS-1105 · satisfies URS-1080 · satisfies URS-1106

### FS-011 — FS: Theme system (delivered slice)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-IFACE | bret |

### Statement

The renderer shall resolve themed appearance from theme1.xml: THEMEVAL('VariantColorN') through the variant scheme rather than cached palette indexes, FillPattern 2+ as FillBkgnd hatch backgrounds, and the application shall provide light/dark visual themes with luminance-checked tokens.

### Description

As-built functional specification: Theme system (delivered slice). Covers URS-1010, URS-1130. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** derived-from DS-011 · satisfies URS-1010 · satisfies URS-1130 · verified-by OQ-011

### FS-020 — FS: Theme and effects completion

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): theme variant switching, custom theme colors, per-shape theme exclusion, Shape Styles/quick-style galleries, shadow and shape effects (bevel/glow/soft edges).

### Description

Required (undelivered) functional specification: Theme and effects completion (M5 GUI). Covers URS-1142, URS-1154, URS-1056, URS-1118, URS-1081, URS-1093.

**Trace:** verified-by OQ-020 · satisfies URS-1154 · satisfies URS-1118 · satisfies URS-1093 · satisfies URS-1081 · satisfies URS-1056 · satisfies URS-1142

## Domain DOCUMENTS

### FS-001 — FS: VSDX package open, save and lossless round-trip

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

The application shall open, parse, edit, save and round-trip the Visio 2016 XML package family (.vsdx/.vstx/.vssx) losslessly: modeled parts re-serialize to canonical XML, unmodeled parts are preserved byte-for-byte, and a blank multi-master document can be created and saved. SVG page export via the dc CLI render command is included in the delivered slice.

### Description

As-built functional specification: VSDX package open, save and lossless round-trip. Covers URS-1075, URS-1062, URS-1133, URS-1050. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** derived-from DS-001 · satisfies URS-1075 · satisfies URS-1133 · satisfies URS-1050 · satisfies URS-1062 · verified-by OQ-001

### FS-010 — FS: Document/session management and stencil sources

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-IFACE | bret |

### Statement

The application shall maintain a persistent recently-used list (dedup, cap, survives restarts, corrupt/future-schema files start empty, failed opens not recorded), open/save via native dialogs with unsaved-changes prompts (dirty close vetoed, Don't Save/Save/Cancel, close echo stays quiet), and manage stencil sources in the Shapes pane: multiple open .vssx stencils, document stencil entry handling, built-in catalog and My Shapes defaults.

### Description

As-built functional specification: Document/session management and stencil sources. Covers URS-1047, URS-1111, URS-1123, URS-1213. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** verified-by OQ-010 · derived-from DS-010 · satisfies URS-1111 · satisfies URS-1047 · satisfies URS-1213 · satisfies URS-1123

### FS-017 — FS: Template flow and gallery

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-IFACE | bret |

### Statement

REQUIRED (partially delivered): New-from-template flow (.vstx) with template categories, starter diagrams and per-template stencil sets; custom template creation (save as .vstx). Blank-document creation and package read of .vstx are delivered; the template gallery/flow is not.

### Description

Required (undelivered) functional specification: Template flow and gallery (M5 GUI). Covers URS-1001, URS-1099, URS-1145.

**Trace:** satisfies URS-1001 · satisfies URS-1145 · satisfies URS-1099 · verified-by OQ-017

## Domain DATA

### FS-022 — FS: External data linking

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

REQUIRED (not delivered): data crate linking CSV/SQLite recordsets to shape data — External Data window, one-step Excel import, manual row linking, AutoLink, create-shapes-from-rows, refresh with conflict handling, scheduled refresh, unlink, source connectivity/filtering.

### Description

Required (undelivered) functional specification: External data linking (M6 - Ecosystem). Covers URS-1020, URS-1026, URS-1069, URS-1082, URS-1094, URS-1095, URS-1139, URS-1151, URS-1163, URS-1166, URS-1172, URS-1178.

**Trace:** verified-by OQ-022 · satisfies URS-1020 · satisfies URS-1082 · satisfies URS-1172 · satisfies URS-1166 · satisfies URS-1094 · satisfies URS-1026 · satisfies URS-1163 · satisfies URS-1069 · satisfies URS-1178 · satisfies URS-1095 · satisfies URS-1151 · satisfies URS-1139

### FS-024 — FS: Diagram validation and reports

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Diagram Validation | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): Check Diagram validation with rule-set selection, issue navigation/resolution, and report definitions with output destinations.

### Description

Required (undelivered) functional specification: Diagram validation and reports (M6 - Ecosystem). Covers URS-1032, URS-1085, URS-1108, URS-1120, URS-1072, URS-1073.

**Trace:** verified-by OQ-024 · satisfies URS-1108 · satisfies URS-1085 · satisfies URS-1032 · satisfies URS-1072 · satisfies URS-1120 · satisfies URS-1073

## Domain VISUALIZATION

### FS-023 — FS: Data graphics and legends

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): data graphics (text callout, data bar, icon set, color-by-value items), application/editing and item placement, no-data handling, and data-graphic legends.

### Description

Required (undelivered) functional specification: Data graphics and legends (M6 - Ecosystem). Covers URS-1037, URS-1059, URS-1107, URS-1119, URS-1131, URS-1143, URS-1155, URS-1167, URS-1171, URS-1092.

**Trace:** verified-by OQ-023 · satisfies URS-1107 · satisfies URS-1155 · satisfies URS-1171 · satisfies URS-1059 · satisfies URS-1143 · satisfies URS-1119 · satisfies URS-1167 · satisfies URS-1092 · satisfies URS-1131 · satisfies URS-1037

## Domain OUTPUT

### FS-027 — FS: Formats, printing and export completion

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

REQUIRED (partially delivered): legacy .vsd reader (OLE compound + VisioDocument stream) and .vdx awareness, PDF/PNG/XPS/AutoCAD export filters, print support (preview, setup/scaling, tiling, headers/footers). SVG export and .vsdm-carried-verbatim are delivered; printing is not built.

### Description

Required (undelivered) functional specification: Formats, printing and export completion (M6 - Ecosystem). Covers URS-1023, URS-1063, URS-1074, URS-1135, URS-1147, URS-1198, URS-1205, URS-1210, URS-1215.

**Trace:** verified-by OQ-027 · satisfies URS-1205 · satisfies URS-1215 · satisfies URS-1198 · satisfies URS-1074 · satisfies URS-1135 · satisfies URS-1210 · satisfies URS-1023 · satisfies URS-1063 · satisfies URS-1147

## Domain SECURITY

### FS-032 — FS: Owner scope gate: Visio-online/service surfaces

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SECURITY | Security and Compliance | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered, owner scope decision pending): IRM protection suite (offline enforcement, permission application, Protected View), SharePoint/Visio Services publishing and workflow export, embedding in Office documents, send-as-email, edition capability gating, save-backward to Visio 2010 binary, online template search, localization, online help, open/repair of damaged drawings, and document-properties editing. Each item needs an explicit in-scope/out-of-scope owner decision before milestone planning.

### Description

Required (undelivered) functional specification: Owner scope gate: Visio-online/service surfaces (M6 - Ecosystem). Covers URS-1030, URS-1199, URS-1202, URS-1211, URS-1087, URS-1035, URS-1206, URS-1168, URS-1027, URS-1208, URS-1218, URS-1049, URS-1109, URS-1121, URS-1098, URS-1086.

**Trace:** satisfies URS-1199 · satisfies URS-1035 · satisfies URS-1027 · satisfies URS-1086 · satisfies URS-1030 · satisfies URS-1109 · satisfies URS-1087 · satisfies URS-1202 · satisfies URS-1218 · satisfies URS-1206 · satisfies URS-1168 · satisfies URS-1121 · satisfies URS-1098 · satisfies URS-1208 · satisfies URS-1211 · satisfies URS-1049 · verified-by OQ-032

## Domain EXTENSIBILITY

### FS-029 — FS: Macro platform

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

REQUIRED (not delivered): .vsdm package support, VBA project reader (MS-OVBA), cleanroom interpreter subset over the automation object model, and the macro security model (per-document enable/disable, trust prompts, trusted locations/publishers, vsdx/vsdm save distinction).

### Description

Required (undelivered) functional specification: Macro platform (M7 - VBA and Macros). Covers URS-1197, URS-1194, URS-1195.

**Trace:** verified-by OQ-029 · satisfies URS-1195 · satisfies URS-1197 · satisfies URS-1194

### FS-030 — FS: Add-in hosting and automation object model

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): cleanroom automation object model (Application/Document/Page/Shape facade over dc-core), add-in host/loader (COM emulation or Wine bridge, gate-decided), add-in loading and management. URS-002's qualification procedure is PQ-002.

### Description

Required (undelivered) functional specification: Add-in hosting and automation object model (M8 - Real Visio add-in hosting). Covers URS-002, URS-1192, URS-1204.

**Trace:** verified-by OQ-030 · satisfies URS-1204 · satisfies URS-1192 · satisfies URS-002

### FS-031 — FS: Plugin system and language imports

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| deprecated | medium | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): out-of-tree plugin architecture (sources, shape mappers, command packs) and import-renderers for d2, Graphviz DOT and Mermaid with configurable node/edge-to-master mapping. Qualification procedure is PQ-003.

### Description

Required (undelivered) functional specification: Plugin system and language imports (M9 - Plugin system + diagram-language imports). Covers URS-003.

**Trace:** satisfies URS-003

## Domain CONTENT

### FS-003 — FS: Masters, stencils and shape placement

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Shape Manipulation | TAG-IFACE | bret |

### Statement

The application shall resolve master inheritance for shapes (cells through instance to master chain, sub-shapes through the enclosing group's master), present document and open-stencil masters in a stencil pane with fingerprinted thumbnails, place instances by dragging onto the page (ImportMaster copies stencil masters into the document on first placement), search across open stencils, expose a Quick Shapes entry, and ship a built-in stencil catalog.

### Description

As-built functional specification: Masters, stencils and shape placement. Covers URS-1002, URS-1003, URS-1054, URS-1057, URS-1190. Open residuals recorded in the linked OQ/DS and the tracking issues.

**Trace:** derived-from DS-003 · verified-by OQ-003 · satisfies URS-1003 · satisfies URS-1054 · satisfies URS-1190 · satisfies URS-1057 · satisfies URS-1002

### FS-025 — FS: Process structures: swimlanes, subprocess, callouts

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Process Modeling | TAG-IFACE | bret |

### Statement

REQUIRED (partially delivered): cross-functional swimlane structures (band creation/management/orientation conversion, phase/separator shapes), list containers, callouts, subprocess creation and linking to pages, IDEF0/SDL notations, BPMN template/stencil authoring beyond rendering. Flowchart primitives (shapes, manual connectors) are delivered via the stencil system.

### Description

Required (undelivered) functional specification: Process structures: swimlanes, subprocess, callouts (M6 - Ecosystem). Covers URS-1007, URS-1014, URS-1018, URS-1036, URS-1060, URS-1071, URS-1083, URS-1117, URS-1129, URS-1132, URS-1141, URS-1144, URS-1153, URS-1156.

**Trace:** satisfies URS-1014 · satisfies URS-1144 · satisfies URS-1007 · satisfies URS-1141 · satisfies URS-1156 · satisfies URS-1060 · satisfies URS-1083 · satisfies URS-1132 · satisfies URS-1117 · satisfies URS-1153 · satisfies URS-1071 · satisfies URS-1129 · satisfies URS-1036 · satisfies URS-1018 · verified-by OQ-025

### FS-026 — FS: Diagram-type content packs and layout engine

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Organization Charts | TAG-IFACE | bret |

### Statement

REQUIRED (not delivered): layout crate (org-chart/wizard, Auto Align & Space), drawing scale, boolean shape operations, and diagram-type content packs: network/rack/datacenter, timelines/calendars, block/perspective, UML static+behavioral, website mapping, database modeling, office/floor/electrical/HVAC plans. Generic shapes and rendering exist; type-specific behaviors and wizards do not.

### Description

Required (undelivered) functional specification: Diagram-type content packs and layout engine (M6 - Ecosystem). Covers URS-1024, URS-1179, URS-1181, URS-1183, URS-1184, URS-1173, URS-1017, URS-1025, URS-1174, URS-1180, URS-1182, URS-1013, URS-1186, URS-1188, URS-1028, URS-1191, URS-1193, URS-1029, URS-1169, URS-1175, URS-1176, URS-1185, URS-1021, URS-1157, URS-1177, URS-1187, URS-1189, URS-1134, URS-1066.

**Trace:** verified-by OQ-026 · satisfies URS-1013 · satisfies URS-1028 · satisfies URS-1180 · satisfies URS-1184 · satisfies URS-1179 · satisfies URS-1025 · satisfies URS-1185 · satisfies URS-1173 · satisfies URS-1187 · satisfies URS-1066 · satisfies URS-1169 · satisfies URS-1134 · satisfies URS-1157 · satisfies URS-1182 · satisfies URS-1021 · satisfies URS-1024 · satisfies URS-1175 · satisfies URS-1017 · satisfies URS-1029 · satisfies URS-1177 · satisfies URS-1181 · satisfies URS-1183 · satisfies URS-1191 · satisfies URS-1189 · satisfies URS-1176 · satisfies URS-1193 · satisfies URS-1186 · satisfies URS-1174 · satisfies URS-1188

### FS-034 — FS: Rendering of embedded picture content (BMP, EMF, WMF)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | — | — | TAG-DI | bret |

### Statement

The renderer and PDF export shall reproduce embedded picture content (ForeignData BMP, EMF and WMF) in shapes and masters — BMP re-encoded, EMF/WMF replayed as vector elements mapped onto the shape box — when a .vsdx/.vstx/.vssx file carries such content, ensuring authored pictures display and export instead of being dropped or rastered.

### Description

Scope: picture ownership resolution (instance shape or master shape plus master part); BMP re-encoded to PNG; EMF (the GDI fallback of dual EMF+ files) and legacy WMF replayed as plain vector elements; content mapped onto the shape box with its transforms, also for pictures owned by masters. Out of scope: raster-op (SETROP2) subtleties, so some highlights and outlines may differ slightly. Evidence: corpus stencils carrying EMF glyphs; PR #331 (issue #318). Complements FS-002 (geometry, text, theme colors) for foreign-image content; proposed parent URS-1009, alternative URS-1062.

**Trace:** verified-by OQ-034 · satisfies URS-1009

