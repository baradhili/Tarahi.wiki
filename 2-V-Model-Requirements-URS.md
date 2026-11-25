# User Requirements Specification (URS)

**System GAMP category:** Category 5

## Contents

- [Domain SHELL](#domain-shell)
  - [URS-001 — Visio-2016 replica desktop shell with ribbon](#urs-001--visio-2016-replica-desktop-shell-with-ribbon)
  - [URS-1034 — Tell Me command search (new in 2016)](#urs-1034--tell-me-command-search-new-in-2016)
  - [URS-1038 — Application installation and bitness](#urs-1038--application-installation-and-bitness)
  - [URS-1039 — Ribbon command surface](#urs-1039--ribbon-command-surface)
  - [URS-1040 — Quick Access Toolbar customization](#urs-1040--quick-access-toolbar-customization)
  - [URS-1041 — Ribbon customization](#urs-1041--ribbon-customization)
  - [URS-1042 — Backstage File view](#urs-1042--backstage-file-view)
  - [URS-1043 — Tell Me command search](#urs-1043--tell-me-command-search)
  - [URS-1044 — One window per drawing (SDI)](#urs-1044--one-window-per-drawing-sdi)
  - [URS-1045 — Touch mode toggle](#urs-1045--touch-mode-toggle)
  - [URS-1046 — Multi-level undo and redo](#urs-1046--multi-level-undo-and-redo)
  - [URS-1047 — Recent files and pinning](#urs-1047--recent-files-and-pinning)
  - [URS-1048 — AutoRecover and document recovery](#urs-1048--autorecover-and-document-recovery)
  - [URS-1061 — Options dialog](#urs-1061--options-dialog)
  - [URS-1084 — High-DPI rendering](#urs-1084--high-dpi-rendering)
  - [URS-1096 — Keyboard shortcuts and key tips](#urs-1096--keyboard-shortcuts-and-key-tips)
  - [URS-1097 — Status bar switches and zoom slider](#urs-1097--status-bar-switches-and-zoom-slider)
  - [URS-1109 — Localization](#urs-1109--localization)
  - [URS-1121 — Online help](#urs-1121--online-help)
  - [URS-1223 — Full-screen presentation mode](#urs-1223--full-screen-presentation-mode)
  - [URS-1033 — Accessibility support](#urs-1033--accessibility-support)
  - [URS-1214 — Screen reader accessibility](#urs-1214--screen-reader-accessibility)
  - [URS-1216 — High contrast and visual accessibility](#urs-1216--high-contrast-and-visual-accessibility)
  - [URS-1217 — Full keyboard operation](#urs-1217--full-keyboard-operation)
  - [URS-1016 — Edition and platform packaging](#urs-1016--edition-and-platform-packaging)
  - [URS-1212 — Platform scope](#urs-1212--platform-scope)
  - [URS-1218 — Edition capability gating](#urs-1218--edition-capability-gating)
- [Domain CANVAS](#domain-canvas)
  - [URS-1004 — Canvas navigation and layout aids](#urs-1004--canvas-navigation-and-layout-aids)
  - [URS-1005 — Multi-page drawings with background pages](#urs-1005--multi-page-drawings-with-background-pages)
  - [URS-1022 — Layer management](#urs-1022--layer-management)
  - [URS-1051 — Pan & Zoom window](#urs-1051--pan--zoom-window)
  - [URS-1064 — Rulers and grid](#urs-1064--rulers-and-grid)
  - [URS-1076 — Guides and guide points](#urs-1076--guides-and-guide-points)
  - [URS-1088 — Dynamic grid](#urs-1088--dynamic-grid)
  - [URS-1100 — Snap configuration](#urs-1100--snap-configuration)
  - [URS-1110 — Page management](#urs-1110--page-management)
  - [URS-1112 — Glue configuration](#urs-1112--glue-configuration)
  - [URS-1122 — Page size and orientation](#urs-1122--page-size-and-orientation)
  - [URS-1124 — Drawing Explorer](#urs-1124--drawing-explorer)
  - [URS-1134 — Drawing scale](#urs-1134--drawing-scale)
  - [URS-1136 — View layering of windows](#urs-1136--view-layering-of-windows)
  - [URS-1146 — Measurement units](#urs-1146--measurement-units)
  - [URS-1158 — Background pages](#urs-1158--background-pages)
  - [URS-1170 — Zoom controls](#urs-1170--zoom-controls)
  - [URS-1227 — Automatic diagram layout (tree/flow arrangement)](#urs-1227--automatic-diagram-layout-treeflow-arrangement)
  - [URS-1127 — Multi-page navigation aids](#urs-1127--multi-page-navigation-aids)
- [Domain EDITING](#domain-editing)
  - [URS-1003 — Stencil-based shape placement](#urs-1003--stencil-based-shape-placement)
  - [URS-1052 — Move and nudge](#urs-1052--move-and-nudge)
  - [URS-1053 — Format Painter](#urs-1053--format-painter)
  - [URS-1065 — Size & Position window](#urs-1065--size--position-window)
  - [URS-1066 — Boolean shape operations](#urs-1066--boolean-shape-operations)
  - [URS-1077 — Resize with handles](#urs-1077--resize-with-handles)
  - [URS-1089 — Rotation and flipping](#urs-1089--rotation-and-flipping)
  - [URS-1101 — Duplicate behaviors](#urs-1101--duplicate-behaviors)
  - [URS-1113 — Clipboard interchange](#urs-1113--clipboard-interchange)
  - [URS-1125 — Z-order commands](#urs-1125--z-order-commands)
  - [URS-1137 — Grouping](#urs-1137--grouping)
  - [URS-1148 — Selection modes](#urs-1148--selection-modes)
  - [URS-1149 — Alignment commands](#urs-1149--alignment-commands)
  - [URS-1160 — Select All and Select by Type](#urs-1160--select-all-and-select-by-type)
  - [URS-1161 — Distribute commands](#urs-1161--distribute-commands)
  - [URS-1173 — Auto Align & Space](#urs-1173--auto-align--space)
  - [URS-1224 — Change Shape (master swap preserving content and connections)](#urs-1224--change-shape-master-swap-preserving-content-and-connections)
  - [URS-1225 — Freeform geometry drawing tool](#urs-1225--freeform-geometry-drawing-tool)
  - [URS-1012 — Picture insertion](#urs-1012--picture-insertion)
  - [URS-1228 — Native table shapes (rows/columns of cells)](#urs-1228--native-table-shapes-rowscolumns-of-cells)
- [Domain CORE](#domain-core)
  - [URS-1007 — Cross-functional flowcharts (swimlanes)](#urs-1007--cross-functional-flowcharts-swimlanes)
  - [URS-1008 — Containers, lists and callouts](#urs-1008--containers-lists-and-callouts)
  - [URS-1058 — Container insertion and headings](#urs-1058--container-insertion-and-headings)
  - [URS-1070 — Container membership behaviors](#urs-1070--container-membership-behaviors)
  - [URS-1071 — List containers](#urs-1071--list-containers)
  - [URS-1083 — Callouts](#urs-1083--callouts)
  - [URS-1117 — Swimlane band creation](#urs-1117--swimlane-band-creation)
  - [URS-1129 — Swimlane band management](#urs-1129--swimlane-band-management)
  - [URS-1141 — Swimlane orientation conversion](#urs-1141--swimlane-orientation-conversion)
  - [URS-1153 — Phase and separator shapes](#urs-1153--phase-and-separator-shapes)
  - [URS-1115 — Shape and page hyperlinks](#urs-1115--shape-and-page-hyperlinks)
  - [URS-1032 — Diagram validation and rules (Professional)](#urs-1032--diagram-validation-and-rules-professional)
  - [URS-1085 — Check Diagram (Professional)](#urs-1085--check-diagram-professional)
  - [URS-1108 — Rule set selection (Professional)](#urs-1108--rule-set-selection-professional)
  - [URS-1120 — Issue navigation and resolution (Professional)](#urs-1120--issue-navigation-and-resolution-professional)
  - [URS-1014 — Subprocess creation and management (Professional)](#urs-1014--subprocess-creation-and-management-professional)
  - [URS-1144 — Subprocess linking to existing pages (Professional)](#urs-1144--subprocess-linking-to-existing-pages-professional)
  - [URS-1196 — ShapeSheet formula language](#urs-1196--shapesheet-formula-language)
  - [URS-1201 — ShapeSheet inspection and editing](#urs-1201--shapesheet-inspection-and-editing)
  - [URS-1207 — ShapeSheet custom sections](#urs-1207--shapesheet-custom-sections)
  - [URS-1209 — Master shape authoring](#urs-1209--master-shape-authoring)
- [Domain ROUTING](#domain-routing)
  - [URS-1006 — Smart connectors and AutoConnect](#urs-1006--smart-connectors-and-autoconnect)
  - [URS-1054 — Quick Shapes pinning](#urs-1054--quick-shapes-pinning)
  - [URS-1067 — Connector Tool drawing](#urs-1067--connector-tool-drawing)
  - [URS-1078 — AutoAdd on connector drop](#urs-1078--autoadd-on-connector-drop)
  - [URS-1079 — Connection point editing](#urs-1079--connection-point-editing)
  - [URS-1090 — Static glue to connection points](#urs-1090--static-glue-to-connection-points)
  - [URS-1091 — Dynamic glue to whole shapes](#urs-1091--dynamic-glue-to-whole-shapes)
  - [URS-1114 — Rerouting behavior](#urs-1114--rerouting-behavior)
  - [URS-1126 — Line jumps at crossings](#urs-1126--line-jumps-at-crossings)
  - [URS-1138 — Line ends and arrowheads](#urs-1138--line-ends-and-arrowheads)
  - [URS-1150 — Connector text](#urs-1150--connector-text)
  - [URS-1162 — AutoConnect with Quick Shapes](#urs-1162--autoconnect-with-quick-shapes)
- [Domain TEXT](#domain-text)
  - [URS-1011 — Rich text on shapes and connectors](#urs-1011--rich-text-on-shapes-and-connectors)
  - [URS-1055 — Spell check](#urs-1055--spell-check)
  - [URS-1102 — Shape text editing](#urs-1102--shape-text-editing)
  - [URS-1103 — Character formatting](#urs-1103--character-formatting)
  - [URS-1104 — Paragraph formatting and lists](#urs-1104--paragraph-formatting-and-lists)
  - [URS-1116 — Text block geometry](#urs-1116--text-block-geometry)
  - [URS-1128 — Text direction](#urs-1128--text-direction)
  - [URS-1140 — Insert Field](#urs-1140--insert-field)
  - [URS-1152 — Find in drawing](#urs-1152--find-in-drawing)
  - [URS-1164 — Find and Replace](#urs-1164--find-and-replace)
  - [URS-1222 — Mathematical typesetting (LaTeX) in shape text](#urs-1222--mathematical-typesetting-latex-in-shape-text)
- [Domain FORMAT](#domain-format)
  - [URS-1009 — Shape formatting and effects](#urs-1009--shape-formatting-and-effects)
  - [URS-1010 — Themes and variants (new in 2016)](#urs-1010--themes-and-variants-new-in-2016)
  - [URS-1056 — Theme exclusion per shape](#urs-1056--theme-exclusion-per-shape)
  - [URS-1068 — Fill formatting](#urs-1068--fill-formatting)
  - [URS-1080 — Line formatting](#urs-1080--line-formatting)
  - [URS-1081 — Shadow formatting](#urs-1081--shadow-formatting)
  - [URS-1093 — Shape effects](#urs-1093--shape-effects)
  - [URS-1105 — Corner rounding](#urs-1105--corner-rounding)
  - [URS-1106 — Custom colors](#urs-1106--custom-colors)
  - [URS-1118 — Shape Styles gallery](#urs-1118--shape-styles-gallery)
  - [URS-1130 — Theme application](#urs-1130--theme-application)
  - [URS-1142 — Theme variants](#urs-1142--theme-variants)
  - [URS-1154 — Custom theme colors](#urs-1154--custom-theme-colors)
- [Domain DOCUMENTS](#domain-documents)
  - [URS-1001 — Template-based diagram creation](#urs-1001--template-based-diagram-creation)
  - [URS-1049 — Online template search](#urs-1049--online-template-search)
  - [URS-1050 — Save as SVG and images](#urs-1050--save-as-svg-and-images)
  - [URS-1062 — Open Visio XML format family](#urs-1062--open-visio-xml-format-family)
  - [URS-1063 — Open legacy Visio formats](#urs-1063--open-legacy-visio-formats)
  - [URS-1074 — Save as AutoCAD (Professional)](#urs-1074--save-as-autocad-professional)
  - [URS-1075 — Save in current formats](#urs-1075--save-in-current-formats)
  - [URS-1086 — Document properties](#urs-1086--document-properties)
  - [URS-1087 — Save backwards to Visio 2010 binary](#urs-1087--save-backwards-to-visio-2010-binary)
  - [URS-1098 — Open/repair of damaged drawings](#urs-1098--openrepair-of-damaged-drawings)
  - [URS-1099 — Custom template creation](#urs-1099--custom-template-creation)
  - [URS-1111 — Custom stencils and My Shapes](#urs-1111--custom-stencils-and-my-shapes)
  - [URS-1123 — Document stencil management](#urs-1123--document-stencil-management)
  - [URS-1133 — Blank drawing creation](#urs-1133--blank-drawing-creation)
  - [URS-1135 — Save as PDF](#urs-1135--save-as-pdf)
  - [URS-1145 — Template categories and starter diagrams](#urs-1145--template-categories-and-starter-diagrams)
  - [URS-1147 — Save as XPS](#urs-1147--save-as-xps)
  - [URS-1219 — Import from competitor diagram formats (draw.io, Gliffy, Lucidchart)](#urs-1219--import-from-competitor-diagram-formats-drawio-gliffy-lucidchart)
  - [URS-1226 — Document version history and restore](#urs-1226--document-version-history-and-restore)
  - [URS-1002 — Shape search across stencils](#urs-1002--shape-search-across-stencils)
- [Domain DATA](#domain-data)
  - [URS-1019 — Shape data (custom properties)](#urs-1019--shape-data-custom-properties)
  - [URS-1057 — Shape data inheritance](#urs-1057--shape-data-inheritance)
  - [URS-1092 — Shape data on the drawing surface](#urs-1092--shape-data-on-the-drawing-surface)
  - [URS-1159 — Shape data field definition](#urs-1159--shape-data-field-definition)
  - [URS-1165 — Shape data editing](#urs-1165--shape-data-editing)
  - [URS-1020 — External data linking (Professional, one-step Excel new in 2016)](#urs-1020--external-data-linking-professional-one-step-excel-new-in-2016)
  - [URS-1026 — Data refresh and connection management (Professional)](#urs-1026--data-refresh-and-connection-management-professional)
  - [URS-1069 — External Data window (Professional)](#urs-1069--external-data-window-professional)
  - [URS-1082 — Data refresh and conflict handling (Professional)](#urs-1082--data-refresh-and-conflict-handling-professional)
  - [URS-1094 — Automatic refresh scheduling (Professional)](#urs-1094--automatic-refresh-scheduling-professional)
  - [URS-1095 — Unlinking and connection removal (Professional)](#urs-1095--unlinking-and-connection-removal-professional)
  - [URS-1139 — Data source connectivity (Professional)](#urs-1139--data-source-connectivity-professional)
  - [URS-1151 — One-step Excel data import (Professional)](#urs-1151--one-step-excel-data-import-professional)
  - [URS-1163 — Data selection and filtering (Professional)](#urs-1163--data-selection-and-filtering-professional)
  - [URS-1166 — Manual row linking (Professional)](#urs-1166--manual-row-linking-professional)
  - [URS-1172 — Shape creation from data rows (Professional)](#urs-1172--shape-creation-from-data-rows-professional)
  - [URS-1178 — AutoLink (Professional)](#urs-1178--autolink-professional)
  - [URS-1072 — Report definitions (Professional)](#urs-1072--report-definitions-professional)
  - [URS-1073 — Report output destinations (Professional)](#urs-1073--report-output-destinations-professional)
  - [URS-1181 — Organization Chart Wizard data import](#urs-1181--organization-chart-wizard-data-import)
  - [URS-1183 — Organization Chart Wizard options](#urs-1183--organization-chart-wizard-options)
  - [URS-1184 — Org chart shape data sync](#urs-1184--org-chart-shape-data-sync)
  - [URS-1176 — Website mapping (Professional)](#urs-1176--website-mapping-professional)
- [Domain VISUALIZATION](#domain-visualization)
  - [URS-1037 — Data graphics and legends (Professional)](#urs-1037--data-graphics-and-legends-professional)
  - [URS-1059 — Data graphic no-data handling (Professional)](#urs-1059--data-graphic-no-data-handling-professional)
  - [URS-1107 — Data graphic application (Professional)](#urs-1107--data-graphic-application-professional)
  - [URS-1119 — Text callout items (Professional)](#urs-1119--text-callout-items-professional)
  - [URS-1131 — Data bar items (Professional)](#urs-1131--data-bar-items-professional)
  - [URS-1143 — Icon set items (Professional)](#urs-1143--icon-set-items-professional)
  - [URS-1155 — Color by value items (Professional)](#urs-1155--color-by-value-items-professional)
  - [URS-1167 — Data graphic editing and item placement (Professional)](#urs-1167--data-graphic-editing-and-item-placement-professional)
  - [URS-1171 — Data graphic legend (Professional)](#urs-1171--data-graphic-legend-professional)
- [Domain COLLAB](#domain-collab)
  - [URS-1168 — SharePoint workflow authoring and export (Professional)](#urs-1168--sharepoint-workflow-authoring-and-export-professional)
  - [URS-1027 — Embedding diagrams in Office documents](#urs-1027--embedding-diagrams-in-office-documents)
  - [URS-1031 — Comments and review](#urs-1031--comments-and-review)
  - [URS-1035 — SharePoint publishing and browser viewing](#urs-1035--sharepoint-publishing-and-browser-viewing)
  - [URS-1203 — Shape comments](#urs-1203--shape-comments)
  - [URS-1206 — SharePoint/Visio Services publishing](#urs-1206--sharepointvisio-services-publishing)
  - [URS-1208 — Send as email](#urs-1208--send-as-email)
- [Domain OUTPUT](#domain-output)
  - [URS-1023 — File formats, export and printing](#urs-1023--file-formats-export-and-printing)
  - [URS-1198 — Print preview](#urs-1198--print-preview)
  - [URS-1200 — Copy as picture](#urs-1200--copy-as-picture)
  - [URS-1205 — Print tiling and alignment](#urs-1205--print-tiling-and-alignment)
  - [URS-1210 — Print headers and footers](#urs-1210--print-headers-and-footers)
  - [URS-1215 — Print setup and scaling](#urs-1215--print-setup-and-scaling)
  - [URS-1220 — Interactive HTML export](#urs-1220--interactive-html-export)
  - [URS-1221 — PowerPoint (.pptx) export](#urs-1221--powerpoint-pptx-export)
- [Domain SECURITY](#domain-security)
  - [URS-1030 — Information Rights Management (new in 2016)](#urs-1030--information-rights-management-new-in-2016)
  - [URS-1194 — Macro security](#urs-1194--macro-security)
  - [URS-1195 — Trusted locations and publishers](#urs-1195--trusted-locations-and-publishers)
  - [URS-1199 — Protected View](#urs-1199--protected-view)
  - [URS-1202 — IRM offline enforcement](#urs-1202--irm-offline-enforcement)
  - [URS-1211 — IRM permission application](#urs-1211--irm-permission-application)
- [Domain EXTENSIBILITY](#domain-extensibility)
  - [URS-002 — Host real Visio add-ins](#urs-002--host-real-visio-add-ins)
  - [URS-003 — Import and render d2, DOT and Mermaid diagrams via plugins](#urs-003--import-and-render-d2-dot-and-mermaid-diagrams-via-plugins)
  - [URS-1015 — Extensibility: ShapeSheet, macros and add-ins](#urs-1015--extensibility-shapesheet-macros-and-add-ins)
  - [URS-1192 — Add-in loading and management](#urs-1192--add-in-loading-and-management)
  - [URS-1197 — VBA macro support](#urs-1197--vba-macro-support)
  - [URS-1204 — COM automation object model](#urs-1204--com-automation-object-model)
  - [URS-1213 — Custom stencils as solution packaging](#urs-1213--custom-stencils-as-solution-packaging)
- [Domain CONTENT](#domain-content)
  - [URS-1018 — Flowchart authoring](#urs-1018--flowchart-authoring)
  - [URS-1036 — BPMN 2.0 diagramming (Professional)](#urs-1036--bpmn-20-diagramming-professional)
  - [URS-1060 — IDEF0 and SDL process notations (Professional)](#urs-1060--idef0-and-sdl-process-notations-professional)
  - [URS-1132 — Subprocess creation (Professional)](#urs-1132--subprocess-creation-professional)
  - [URS-1156 — BPMN template and stencil (Professional)](#urs-1156--bpmn-template-and-stencil-professional)
  - [URS-1190 — Basic flowcharting](#urs-1190--basic-flowcharting)
  - [URS-1024 — Organization charts and Org Chart Wizard](#urs-1024--organization-charts-and-org-chart-wizard)
  - [URS-1179 — Organization chart manual authoring](#urs-1179--organization-chart-manual-authoring)
  - [URS-1017 — Detailed network, datacenter and rack diagrams (Professional)](#urs-1017--detailed-network-datacenter-and-rack-diagrams-professional)
  - [URS-1025 — Basic network diagrams](#urs-1025--basic-network-diagrams)
  - [URS-1174 — Rack diagramming (Professional)](#urs-1174--rack-diagramming-professional)
  - [URS-1180 — Detailed network and datacenter diagramming (Professional)](#urs-1180--detailed-network-and-datacenter-diagramming-professional)
  - [URS-1182 — Basic network diagramming (Standard)](#urs-1182--basic-network-diagramming-standard)
  - [URS-1013 — Calendars, timelines and schedules](#urs-1013--calendars-timelines-and-schedules)
  - [URS-1186 — Timeline diagrams](#urs-1186--timeline-diagrams)
  - [URS-1188 — Calendar diagrams](#urs-1188--calendar-diagrams)
  - [URS-1028 — Block and perspective block diagrams](#urs-1028--block-and-perspective-block-diagrams)
  - [URS-1191 — Block diagrams](#urs-1191--block-diagrams)
  - [URS-1193 — Marketing/idea shapes](#urs-1193--marketingidea-shapes)
  - [URS-1029 — Software and database diagrams (Professional)](#urs-1029--software-and-database-diagrams-professional)
  - [URS-1169 — UML static structure modeling (Professional)](#urs-1169--uml-static-structure-modeling-professional)
  - [URS-1175 — UML behavioral modeling (Professional)](#urs-1175--uml-behavioral-modeling-professional)
  - [URS-1185 — Database model diagramming (Professional)](#urs-1185--database-model-diagramming-professional)
  - [URS-1021 — Engineering and building plans (Professional, shapes modernized in 2016)](#urs-1021--engineering-and-building-plans-professional-shapes-modernized-in-2016)
  - [URS-1157 — Basic office layout (Standard)](#urs-1157--basic-office-layout-standard)
  - [URS-1177 — Building plans and floor plans (Professional, 2016 shapes)](#urs-1177--building-plans-and-floor-plans-professional-2016-shapes)
  - [URS-1187 — Electrical and telecom plans (Professional, 2016 shapes)](#urs-1187--electrical-and-telecom-plans-professional-2016-shapes)
  - [URS-1189 — HVAC, plumbing and process engineering (Professional)](#urs-1189--hvac-plumbing-and-process-engineering-professional)

## Domain SHELL

### URS-001 — Visio-2016 replica desktop shell with ribbon

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| deprecated | high | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a Visio 2016 user migrating to Linux, I want DiagramCraft's standalone native desktop application to replicate the Visio 2016 shell — ribbon with the standard tabs, Quick Access Toolbar, status bar, page tabs — so that my workflow carries over without relearning.

### Rationale

The GUI is the migration surface: fidelity to the familiar shell is what lets a Visio 2016 user switch to Linux without relearning (refines legacy URS-039/040/041; owner direction 2026-10-16: standalone native desktop, no web, Visio-2016 look including ribbon).

### AcceptanceCriteria

```text
Given the application is opened
When the user inspects the shell
Then the ribbon presents the standard Visio 2016 tab set with contextual tabs, a Quick Access Toolbar, status bar and bottom page tabs, and the application runs as a standalone desktop process with no browser or web view
```

### Description

Standalone native desktop shell (no web stack) replicating Visio 2016: ribbon with standard + contextual tabs, Quick Access Toolbar, status bar, page tabs, rulers, grid, snap/glue indicators. Build plan M5.

**Trace:** satisfies FS-006

### URS-1034 — Tell Me command search (new in 2016)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want the Tell Me box to find commands by natural language, so that features are reachable without knowing the ribbon location.

### Rationale

Tell Me was added across Office 2016 applications including Visio, per Microsoft's version comparison.

### AcceptanceCriteria

```text
Given Visio 2016 is running
When the author types a feature description into Tell Me
Then matching commands are offered and selectable directly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Tell Me command search (new in 2016). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-034; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1038 — Application installation and bitness

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | SHELL | Application Shell | TAG-DI | bret |

### Statement

As an IT administrator, I want to install Visio 2016 via MSI or Click-to-Run in 32-bit or 64-bit builds that coexist with other Office 2016 applications, so that deployment matches enterprise standards.

### Rationale

The product ships as a Windows desktop application in two bitnesses with two deployment technologies; licensing is retail, volume or Office 365 subscription.

### AcceptanceCriteria

```text
Given supported Windows hardware
When the administrator runs the chosen installer for a bitness
Then Visio 2016 installs alongside Office 2016 applications without breaking them and activates per its license channel.
```

### Description

Clean-room URS for Microsoft Visio 2016: Application installation and bitness. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-038; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1039 — Ribbon command surface

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want a tabbed ribbon (Home, Insert, Design, Data where licensed, Process, Review, View, Developer) with contextual tabs appearing for selected object types, so that commands are grouped by task and only relevant tools appear.

### Rationale

Visio 2010+ uses the Office ribbon; contextual tabs (e.g., container tools, picture tools) reduce command surface clutter.

### AcceptanceCriteria

```text
Given a drawing is open
When the author selects a shape type with a contextual tab (e.g., a container)
Then the contextual tab appears, and disappears again when the selection changes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Ribbon command surface. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-039; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-035 · satisfies FS-006 · verified-by PQ-001

### URS-1040 — Quick Access Toolbar customization

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want to pin frequently used commands to a Quick Access Toolbar that can sit above or below the ribbon, so that one-click commands are always available.

### Rationale

Standard Office shell customization for high-frequency commands.

### AcceptanceCriteria

```text
Given any ribbon command
When the author adds it to the Quick Access Toolbar
Then the command is reachable in one click from every tab.
```

### Description

Clean-room URS for Microsoft Visio 2016: Quick Access Toolbar customization. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-040; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1041 — Ribbon customization

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want to create custom ribbon tabs and groups and show/hide built-in tabs, so that the workspace matches my workflow.

### Rationale

Standard Office shell customization of tabs and groups.

### AcceptanceCriteria

```text
Given the Options dialog
When the author builds a custom tab with chosen commands and hides an unused built-in tab
Then the ribbon reflects the customization in all drawings.
```

### Description

Clean-room URS for Microsoft Visio 2016: Ribbon customization. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-041; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1042 — Backstage File view

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want a Backstage view under the File tab (Info, New, Open, Save, Save As, Print, Share, Export, Account, Options), so that document-level and account-level operations are separated from drawing editing.

### Rationale

The Office 2010+ backstage hosts file management, printing and account/licensing information.

### AcceptanceCriteria

```text
Given the application is running
When the author clicks the File tab
Then the Backstage opens with document info, templates, recent files, print, share/export, account and options.
```

### Description

Clean-room URS for Microsoft Visio 2016: Backstage File view. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-042; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1043 — Tell Me command search

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want a Tell Me text box on the ribbon that lists matching commands, definitions and help as I type, so that I can reach features without knowing their ribbon location.

### Rationale

Tell Me was the signature Office 2016 usability addition, included in Visio 2016.

### AcceptanceCriteria

```text
Given the ribbon is displayed
When the author types a feature phrase into Tell Me
Then commands, related actions and help topics are offered and selecting one performs or opens it.
```

### Description

Clean-room URS for Microsoft Visio 2016: Tell Me command search. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-043; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1044 — One window per drawing (SDI)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want each open drawing in its own top-level window (single-document interface), so that drawings can be arranged side by side on one or more monitors.

### Rationale

Visio uses SDI: every .vsdx open gets a window; windows behave independently.

### AcceptanceCriteria

```text
Given two drawings are open
When the author drags one window to a second monitor
Then each drawing keeps its own window, ribbon state and zoom.
```

### Description

Clean-room URS for Microsoft Visio 2016: One window per drawing (SDI). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-044; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1045 — Touch mode toggle

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a touch-screen user, I want a touch/mouse mode switch that increases spacing of ribbon and dialog controls, so that the application is operable by finger.

### Rationale

Office 2013-era touch mode spacing toggle carried into 2016.

### AcceptanceCriteria

```text
Given a touch-enabled device
When the author switches to Touch mode
Then ribbon and command spacing increases and commands remain clickable by finger.
```

### Description

Clean-room URS for Microsoft Visio 2016: Touch mode toggle. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-045; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1046 — Multi-level undo and redo

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want a multi-level undo/redo stack covering shape, formatting and page operations, so that mistakes and experiments are reversible.

### Rationale

Undo/redo is fundamental to safe editing; the stack spans most document mutations.

### AcceptanceCriteria

```text
Given the author has performed a series of edits
When the author invokes Undo repeatedly
Then edits revert one at a time in reverse order and Redo restores them until a new edit.
```

### Description

Clean-room URS for Microsoft Visio 2016: Multi-level undo and redo. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-046; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-005

### URS-1047 — Recent files and pinning

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want a recent-files list with pinning on the Open and New screens, so that frequently used drawings are one click away.

### Rationale

Standard Office recent-document management.

### AcceptanceCriteria

```text
Given files have been opened
When the author pins a recent file
Then it stays at the top of the list across sessions.
```

### Description

Clean-room URS for Microsoft Visio 2016: Recent files and pinning. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-047; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-010

### URS-1048 — AutoRecover and document recovery

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want AutoRecover snapshots at a configurable interval and recovery of unsaved changes after a crash, so that work is not lost.

### Rationale

AutoRecover is the standard Office crash-safety mechanism.

### AcceptanceCriteria

```text
Given AutoRecover is enabled with interval N minutes
When the application terminates abnormally
Then on next launch the recovered version is offered for saving.
```

### Description

Clean-room URS for Microsoft Visio 2016: AutoRecover and document recovery. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-048; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1061 — Options dialog

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want an Options dialog covering general settings, save locations and formats, display, proofing, language, customize ribbon/QAT, add-ins and trust center, plus Visio-specific advanced settings, so that the application is configurable.

### Rationale

The Options dialog centralizes user-level configuration including Visio-specific editing, save and drawing-window options.

### AcceptanceCriteria

```text
Given the Options dialog
When the author changes a setting (e.g., default save format or editing behavior)
Then subsequent behavior reflects the setting without requiring reinstallation.
```

### Description

Clean-room URS for Microsoft Visio 2016: Options dialog. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-061; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1084 — High-DPI rendering

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a user of high-resolution displays, I want correct scaling of the ribbon, dialogs and drawing canvas at high DPI, so that the UI and drawings are sharp and correctly sized.

### Rationale

Office 2016-generation applications are DPI-aware; canvas text and shapes must render crisply when the OS scales.

### AcceptanceCriteria

```text
Given a high-DPI display with OS scaling above 100%
When the author opens a drawing
Then UI and diagram content render sharp without clipped controls.
```

### Description

Clean-room URS for Microsoft Visio 2016: High-DPI rendering. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-084; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1096 — Keyboard shortcuts and key tips

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a keyboard-only user, I want standard shortcuts (Ctrl+S/N/O/Z/Y, Ctrl+D duplicate, F2 text) and Alt key-tip navigation of the ribbon, so that all core operations are keyboard-reachable.

### Rationale

Office-convention keyboard operation underpins both efficiency and accessibility.

### AcceptanceCriteria

```text
Given the application is focused
When the user presses Alt and follows key tips or a direct shortcut
Then the corresponding command executes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Keyboard shortcuts and key tips. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-096; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1097 — Status bar switches and zoom slider

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want a status bar with a zoom slider/percentage and one-click toggles for Snap, Glue and other view options, so that common modes are switchable without dialogs.

### Rationale

The Visio status bar exposes snap/glue toggles and zoom, which are changed constantly while editing.

### AcceptanceCriteria

```text
Given a drawing is open
When the author clicks Snap or Glue on the status bar (or drags the zoom slider)
Then the mode toggles (or zoom changes) immediately with visual confirmation.
```

### Description

Clean-room URS for Microsoft Visio 2016: Status bar switches and zoom slider. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-097; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1109 — Localization

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a non-English user, I want the UI, templates and shape names localized via language packs with per-user display language choice, so that the product works in my language.

### Rationale

Office-convention multi-language UI support.

### AcceptanceCriteria

```text
Given a language pack is installed
When the user selects the display language in Options
Then menus, dialogs and template names render in that language after restart.
```

### Description

Clean-room URS for Microsoft Visio 2016: Localization. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-109; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1121 — Online help

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a diagram author, I want F1 context-sensitive help backed by online documentation, so that task help is reachable in place.

### Rationale

Standard Office help integration.

### AcceptanceCriteria

```text
Given any dialog or command
When the user presses F1
Then the corresponding help topic opens.
```

### Description

Clean-room URS for Microsoft Visio 2016: Online help. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-121; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1223 — Full-screen presentation mode

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Application Shell | TAG-DI | bret |

### Statement

As a presenter, I want a full-screen presentation mode that shows drawing pages as a slide show with keyboard and hyperlink navigation, so that diagrams can be presented directly without exporting a slide deck.

### Rationale

ConceptDraw DIAGRAM ships a presentation mode that shows multipage documents as a full-screen slide show. The shell requirements cover ribbon, status bar, windows and zoom (URS-1039/1097/1136/1170) but no full-screen presentation view.

### AcceptanceCriteria

```text
Given a multi-page document, When the author starts presentation mode, Then pages display full-screen one at a time in page order, next/previous and hyperlink jumps work by keyboard and mouse, and Esc returns to the editing shell with the document unchanged.
```

### Description

A presentation mode shows diagram pages full-screen for review and presentation.

### URS-1033 — Accessibility support

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Accessibility | TAG-DI | bret |

### Statement

As a user of assistive technology, I want Visio to work with screen readers (Narrator), high-contrast mode and full keyboard operation, so that diagrams are authored and consumed accessibly.

### Rationale

Microsoft documents Visio accessibility support including Narrator, Accessibility Checker guidance and high-contrast rendering.

### AcceptanceCriteria

```text
Given Windows assistive features are enabled
When the user operates Visio 2016 by keyboard and screen reader
Then shapes, menus and dialogs are announced, reachable and rendered in high contrast.
```

### Description

Clean-room URS for Microsoft Visio 2016: Accessibility support. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-033; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-012

### URS-1214 — Screen reader accessibility

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Accessibility | TAG-DI | bret |

### Statement

As a blind user, I want Visio operable with screen readers (including Narrator) exposing UI, dialogs and drawing structure (shape names/roles) programmatically, so that diagrams are authored and reviewed non-visually.

### Rationale

UI Automation-based exposure is Microsoft's documented accessibility commitment for Visio.

### AcceptanceCriteria

```text
Given Narrator running
When the user navigates the ribbon and a drawing's shapes
Then controls and shapes are announced with names and roles.
```

### Description

Clean-room URS for Microsoft Visio 2016: Screen reader accessibility. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-214; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1216 — High contrast and visual accessibility

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Accessibility | TAG-DI | bret |

### Statement

As a low-vision user, I want high-contrast mode support and zoom up to high percentages with crisp rendering, so that the application and drawings are readable.

### Rationale

Windows high-contrast plus deep zoom support visual accessibility.

### AcceptanceCriteria

```text
Given Windows high-contrast theme active
When the user opens a drawing
Then UI and canvas adopt high-contrast rendering.
```

### Description

Clean-room URS for Microsoft Visio 2016: High contrast and visual accessibility. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-216; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-012

### URS-1217 — Full keyboard operation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Accessibility | TAG-DI | bret |

### Statement

As a motor-impaired user, I want every command and authoring gesture reachable by keyboard (tab order, shortcuts, key tips, dialog equivalents), so that no interaction requires a mouse.

### Rationale

Keyboard completeness is both an accessibility requirement and a power-user path.

### AcceptanceCriteria

```text
Given keyboard-only operation
When the user builds a small diagram end-to-end
Then placing, connecting, formatting and saving all complete without pointer input.
```

### Description

Clean-room URS for Microsoft Visio 2016: Full keyboard operation. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-217; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-016

### URS-1016 — Edition and platform packaging

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Packaging and Editions | TAG-DI | bret |

### Statement

As a purchasing stakeholder, I want clearly tiered editions (Standard and Professional share the interface; Professional adds advanced templates, data connectivity, subprocess, validation and extra diagram types) on the Windows desktop, so that licensing matches need.

### Rationale

Visio 2016 shipped September 2015 in Standard and Professional (plus Office 365 plans), Windows-only; Pro's deltas are data connection, intelligent rules/validation, subprocess and additional diagram types.

### AcceptanceCriteria

```text
Given the two 2016 editions
When features are compared
Then Professional includes everything in Standard plus data linking/graphics, subprocess, validation and the additional engineering/software/network templates, and no macOS version exists.
```

### Description

Clean-room URS for Microsoft Visio 2016: Edition and platform packaging. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-016; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1212 — Platform scope

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | SHELL | Packaging and Editions | TAG-DI | bret |

### Statement

As a purchaser, I want the supported platform scope explicit — a Windows desktop application (32/64-bit) with no macOS build, interoperating through file formats instead — so that deployment planning is accurate.

### Rationale

Visio 2016 is Windows-only; cross-platform consumption relies on exports and (server-side) services.

### AcceptanceCriteria

```text
Given the 2016 product matrix
When a macOS user receives a .vsdx
Then no first-party editor exists; they use exported formats or third-party viewers.
```

### Description

Clean-room URS for Microsoft Visio 2016: Platform scope. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-212; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1218 — Edition capability gating

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SHELL | Packaging and Editions | TAG-DI | bret |

### Statement

As a purchaser, I want capability tiers enforced predictably — Standard and Professional share the interface and core authoring; Professional alone enables data linking, data graphics, validation, subprocess, reports and the extended template set — so that licensing maps to need.

### Rationale

The documented edition delta defines what a clean-room duplicate must gate per edition.

### AcceptanceCriteria

```text
Given Standard 2016
When the user attempts a Professional capability (e.g., Link Data to Shapes)
Then it is absent/unavailable, while the same file opened in Professional exposes it.
```

### Description

Clean-room URS for Microsoft Visio 2016: Edition capability gating. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-218; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

## Domain CANVAS

### URS-1004 — Canvas navigation and layout aids

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want pan/zoom plus rulers, grid, guides, snap-and-glue, dynamic grid and automatic align-and-space, so that shapes are positioned precisely and evenly without manual measurement.

### Rationale

Precision layout aids (snap/glue, dynamic grid, auto align & space) distinguish Visio from freeform drawing tools.

### AcceptanceCriteria

```text
Given shapes are placed on a page
When the author moves a shape with snap enabled and then invokes Auto Align & Space
Then the shape snaps to grid/guides/connection points and the selected shapes are re-spaced evenly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Canvas navigation and layout aids. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-004; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1005 — Multi-page drawings with background pages

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want multi-page drawings that can share background pages, so that large works stay organized and common content (borders, titles, logos) repeats automatically.

### Rationale

Multi-page support with reusable background pages and per-page size/orientation is core to professional diagram documents.

### AcceptanceCriteria

```text
Given a drawing is open
When the author adds foreground pages and assigns a background page
Then every foreground page displays the background content and each page keeps its own size, orientation and scale.
```

### Description

Clean-room URS for Microsoft Visio 2016: Multi-page drawings with background pages. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-005; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-004

### URS-1022 — Layer management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want to assign shapes to named layers with per-layer visibility, print and lock controls, so that one file can serve multiple views of the same drawing.

### Rationale

Layering (from CAD heritage) lets floor plans and network diagrams show/hide discipline-specific content.

### AcceptanceCriteria

```text
Given shapes are assigned to layers
When the author toggles a layer's visibility/print/lock in the Layers dialog
Then only the enabled layers are displayed/printed and locked layers resist editing.
```

### Description

Clean-room URS for Microsoft Visio 2016: Layer management. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-022; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-005

### URS-1051 — Pan & Zoom window

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want a Pan & Zoom auxiliary window with a draggable viewport rectangle over a page thumbnail, so that large drawings are navigated without losing orientation.

### Rationale

The Pan & Zoom window is the signature Visio navigation aid for big drawings.

### AcceptanceCriteria

```text
Given the Pan & Zoom window open
When the author drags or resizes the red viewport rectangle
Then the main window scrolls/zooms to match in real time.
```

### Description

Clean-room URS for Microsoft Visio 2016: Pan & Zoom window. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-051; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1064 — Rulers and grid

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want horizontal/vertical rulers with adjustable origin and subdivisions, plus a configurable grid (fixed, fine, coarse, custom spacing), so that positions can be judged and snapped precisely.

### Rationale

Ruler/grid configuration with subdivision snapping is the base precision system.

### AcceptanceCriteria

```text
Given Ruler & Grid settings
When the author sets grid spacing and ruler subdivisions
Then the grid pattern and snap increments change on the page.
```

### Description

Clean-room URS for Microsoft Visio 2016: Rulers and grid. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-064; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1076 — Guides and guide points

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want to drag guides (lines) and guide points from rulers, reposition and delete them, and optionally glue shapes to them, so that alignment persists across many shapes.

### Rationale

Guides are repositionable alignment infrastructure; shapes glued to guides move when the guide moves.

### AcceptanceCriteria

```text
Given a guide dragged from the ruler
When shapes are snapped/glued to it and the guide is moved
Then the glued shapes move with the guide while others stay.
```

### Description

Clean-room URS for Microsoft Visio 2016: Guides and guide points. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-076; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-019

### URS-1088 — Dynamic grid

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want dynamic grid alignment hints that appear while dragging a shape relative to other shapes (centers, edges, spacing), so that I can align and space shapes visually without dialogs.

### Rationale

The dynamic grid gives live alignment/spacing feedback during drag, complementing the static grid.

### AcceptanceCriteria

```text
Given dynamic grid enabled
When the author drags a shape near another shape's alignment position
Then alignment arrows/spacing cues appear and the shape snaps when released on a cue.
```

### Description

Clean-room URS for Microsoft Visio 2016: Dynamic grid. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-088; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-015

### URS-1100 — Snap configuration

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want snap toggles per snapping target (ruler subdivisions, grid, guides, alignment boxes, shape extensions, shape intersections, connection points), so that drag behavior matches the task.

### Rationale

Fine-grained snap target selection prevents fighting the tool during precise layout.

### AcceptanceCriteria

```text
Given Snap & Glue settings
When the author disables grid snap and enables only guides
Then dragging snaps exclusively to guide positions.
```

### Description

Clean-room URS for Microsoft Visio 2016: Snap configuration. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-100; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-015

### URS-1110 — Page management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want to insert, delete, duplicate, rename and reorder foreground pages via page tabs, so that multi-page drawings stay organized.

### Rationale

Multi-page documents are core to real-world diagrams; tab-level management is the primary navigation.

### AcceptanceCriteria

```text
Given a drawing
When the author inserts a page, duplicates one and reorders tabs
Then the new page follows (or copies) the previous page's setup and tab order changes accordingly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Page management. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-110; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-004

### URS-1112 — Glue configuration

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want glue toggles per target (guides, shape handles, shape vertices, connection points), so that sticky attachment happens only where intended.

### Rationale

Glue target configuration separates alignment snapping from attachment behavior.

### AcceptanceCriteria

```text
Given Glue to connection points enabled only
When the author drags an endpoint over a shape
Then gluing occurs only on connection points and the connection is indicated.
```

### Description

Clean-room URS for Microsoft Visio 2016: Glue configuration. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-112; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-015

### URS-1122 — Page size and orientation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want per-page size selection (predefined ISO/ANSI printer sizes, custom dimensions) and portrait/landscape orientation, so that output matches its intended printer or medium.

### Rationale

Page setup decouples drawing size from printer defaults; every page chooses size and orientation independently.

### AcceptanceCriteria

```text
Given Page Setup
When the author sets a custom size and landscape orientation for a page
Then only that page changes and rulers/grid reflect the new extents.
```

### Description

Clean-room URS for Microsoft Visio 2016: Page size and orientation. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-122; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-036 · satisfies FS-019

### URS-1124 — Drawing Explorer

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a power user, I want a Drawing Explorer tree of the document (pages, layers, masters, styles, add-ons), so that document structure is inspectable and objects reachable.

### Rationale

The Drawing Explorer exposes the document object tree for navigation and editing.

### AcceptanceCriteria

```text
Given the Drawing Explorer window
When the user expands pages and selects a shape entry
Then the shape is selected on the page and its entry supports rename/properties.
```

### Description

Clean-room URS for Microsoft Visio 2016: Drawing Explorer. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-124; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1134 — Drawing scale

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a technical author, I want predefined (architectural, engineering, metric) and fully custom drawing scales per page, so that real-world dimensions map correctly to the page.

### Rationale

Scaled drawing underpins floor plans, network racks and engineering diagrams; shapes with measurement semantics resize to scale automatically.

### AcceptanceCriteria

```text
Given a floor-plan page with 1:50 scale
When the author drops a door shape
Then the door renders at its real-world size at that scale and dimension feedback uses drawing units.
```

### Description

Clean-room URS for Microsoft Visio 2016: Drawing scale. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-134; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1136 — View layering of windows

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want to open multiple auxiliary windows (Shapes, Shape Data, Pan & Zoom, Size & Position, External Data) docked or floating, so that my workspace is personalized.

### Rationale

Dockable tool-window management is standard for the editing panes.

### AcceptanceCriteria

```text
Given several task windows open
When the author docks, floats or closes them
Then layout persists across sessions for the document.
```

### Description

Clean-room URS for Microsoft Visio 2016: View layering of windows. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-136; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1146 — Measurement units

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As an author in any region, I want per-document measurement units (inches, millimeters, feet, etc.) driving rulers, dialog fields and shape defaults, so that measurements read naturally.

### Rationale

Unit selection changes all size/position UI and default shape dimensions.

### AcceptanceCriteria

```text
Given Options or Page Setup
When the author switches units to millimeters
Then rulers, Size & Position values and new-shape defaults express in millimeters.
```

### Description

Clean-room URS for Microsoft Visio 2016: Measurement units. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-146; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1158 — Background pages

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want to designate pages as backgrounds and assign them to foreground pages (with chained inheritance), so that borders, title blocks and legends repeat without duplication.

### Rationale

Background/foreground page layering is the Visio mechanism for shared page furniture.

### AcceptanceCriteria

```text
Given a background page with a title block
When it is assigned to several foreground pages
Then all of them display the background content and edits to the background propagate immediately.
```

### Description

Clean-room URS for Microsoft Visio 2016: Background pages. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-158; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-039 · satisfies FS-019

### URS-1170 — Zoom controls

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want zoom via percentage box, zoom slider, Ctrl+mouse-wheel, zoom-to-selection, page-width and whole-page presets, so that I can work at any detail level.

### Rationale

Zoom is continuous and non-destructive with many entry points, including keyboard and wheel.

### AcceptanceCriteria

```text
Given a drawing with content
When the author selects shapes and invokes Zoom Selection
Then the view scales to bound the selection; Ctrl+wheel zooms about the pointer.
```

### Description

Clean-room URS for Microsoft Visio 2016: Zoom controls. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-170; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-006

### URS-1227 — Automatic diagram layout (tree/flow arrangement)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CANVAS | Canvas and Layout | TAG-DI | bret |

### Statement

As a diagram author, I want one-command automatic layout of a selection or whole page (tree and flow/layered arrangements), so that diagram structure stays clean without manual positioning.

### Rationale

SmartDraw's automatic-formatting engine is its core differentiator, draw.io ships auto-layouts for flowcharts and tree diagrams, and ProcessOn offers one-click layout/beautification. The pack has one-shot Align & Space and Distribute (URS-1173/1161) and the M6 plan's layout crate, but no requirement for full automatic arrangement.

### AcceptanceCriteria

```text
Given a connected selection or a whole page, When the author applies an automatic layout mode, Then shapes are repositioned and connectors rerouted per the chosen arrangement (tree direction or flow direction), the operation completes as a single undo step, and locked shapes and glue constraints are honored or reported rather than silently broken.
```

### Description

Users can arrange connected diagrams automatically (tree/flow layouts).

**Trace:** satisfies FS-040

### URS-1127 — Multi-page navigation aids

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CANVAS | Navigation and Links | TAG-DI | bret |

### Statement

As a diagram author, I want page-tab navigation, Ctrl+Page Up/Down page cycling, and back/forward view history, so that moving around large documents is browser-like.

### Rationale

Standard multi-page navigation gestures.

### AcceptanceCriteria

```text
Given a multi-page drawing
When the author presses Ctrl+Page Down repeatedly
Then pages are visited in order and view history lets you step back.
```

### Description

Clean-room URS for Microsoft Visio 2016: Multi-page navigation aids. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-127; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-004

## Domain EDITING

### URS-1003 — Stencil-based shape placement

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want to drag shapes from categorized stencils onto the drawing page, so that I can compose any diagram from a library of purpose-built shapes.

### Rationale

Stencils hold the shape vocabulary for each diagram type; drag-and-drop placement is the fundamental Visio authoring interaction, complemented in 2016 by modernized shape sets.

### AcceptanceCriteria

```text
Given a diagram is open with its stencils loaded
When the author drags a shape from a stencil onto the page
Then the shape is placed at the drop point and can be selected, moved, resized and rotated.
```

### Description

Clean-room URS for Microsoft Visio 2016: Stencil-based shape placement. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-003; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-003

### URS-1052 — Move and nudge

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want to move shapes by dragging and to nudge with arrow keys (small step; larger with Shift), so that placement is adjustable at two precisions.

### Rationale

Dual-precision nudging is the standard fine-positioning gesture.

### AcceptanceCriteria

```text
Given a selected shape
When the author presses an arrow key versus Shift+arrow
Then the shape moves by the small versus large nudge distance.
```

### Description

Clean-room URS for Microsoft Visio 2016: Move and nudge. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-052; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-005

### URS-1053 — Format Painter

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want a Format Painter that copies visual formatting from one shape to others (single or persistent mode), so that styling is propagated without dialogs.

### Rationale

Office-convention format propagation for shape appearance.

### AcceptanceCriteria

```text
Given a formatted shape
When the author double-clicks Format Painter and clicks three other shapes
Then all three adopt the source formatting and the painter stays active until Esc.
```

### Description

Clean-room URS for Microsoft Visio 2016: Format Painter. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-053; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-016

### URS-1065 — Size & Position window

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want a Size & Position window exposing X, Y, width, height, angle (and pin position) as editable numeric fields with units, so that geometry is set exactly.

### Rationale

Direct numeric geometry entry is the precision counterpart to dragging.

### AcceptanceCriteria

```text
Given a selected shape
When the author types 100 mm into the width field
Then the shape resizes accordingly and dependent fields update consistently.
```

### Description

Clean-room URS for Microsoft Visio 2016: Size & Position window. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-065; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-018

### URS-1066 — Boolean shape operations

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a shape designer, I want boolean operations on 2D shapes — Union, Combine, Fragment, Intersect, Subtract, Offset, Join and Trim — so that custom geometry is built from primitives.

### Rationale

Developer-tab operations construct new geometry from existing shapes (fragments become new shapes).

### AcceptanceCriteria

```text
Given two overlapping closed shapes
When the author applies Fragment
Then the intersections/unions become separate editable shapes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Boolean shape operations. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-066; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1077 — Resize with handles

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want selection-frame handles for resizing, with Shift preserving aspect ratio, so that common resizing is direct-manipulation.

### Rationale

Handle-based resizing with aspect lock is the baseline interaction.

### AcceptanceCriteria

```text
Given a selected shape
When the author drags a corner handle with Shift held
Then the shape resizes preserving aspect ratio.
```

### Description

Clean-room URS for Microsoft Visio 2016: Resize with handles. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-077; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-007

### URS-1089 — Rotation and flipping

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want a rotation handle for free rotation, a movable rotation pin, and Flip Horizontal/Vertical commands, so that orientation is fully controllable.

### Rationale

Rotation about a repositionable pin plus flips cover all orientation needs; angle also settable in Size & Position.

### AcceptanceCriteria

```text
Given a selected shape
When the author drags the rotation handle after moving the pin
Then the shape rotates about the new pin, and Flip commands mirror it.
```

### Description

Clean-room URS for Microsoft Visio 2016: Rotation and flipping. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-089; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-007

### URS-1101 — Duplicate behaviors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want Ctrl+drag duplication, Ctrl+D duplicate, and repeated Ctrl+D to repeat the last offset (linear arrays), so that repeated elements are fast to produce.

### Rationale

Offset-repeating duplicate creates evenly spaced series without copy/paste loops.

### AcceptanceCriteria

```text
Given a shape duplicated and moved
When the author presses Ctrl+D again
Then a new copy appears at the same offset from the first duplicate.
```

### Description

Clean-room URS for Microsoft Visio 2016: Duplicate behaviors. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-101; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-005

### URS-1113 — Clipboard interchange

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want copy/cut/paste within Visio and to/from other applications via the clipboard (with metafile/vector formats preserved), so that content moves between documents and apps.

### Rationale

Clipboard fidelity (including vector formats for Office apps) is a daily interchange path.

### AcceptanceCriteria

```text
Given a selection
When the author copies and pastes into Word
Then the diagram content pastes as an editable/vector representation.
```

### Description

Clean-room URS for Microsoft Visio 2016: Clipboard interchange. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-113; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-019

### URS-1125 — Z-order commands

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want Bring Forward/Send Backward and Bring to Front/Send to Back, so that overlapping shapes stack as intended.

### Rationale

Layered ordering is essential for overlays, backgrounds and callouts.

### AcceptanceCriteria

```text
Given overlapping shapes
When the author applies Bring to Front to one
Then it renders above all others on the page.
```

### Description

Clean-room URS for Microsoft Visio 2016: Z-order commands. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-125; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-005

### URS-1137 — Grouping

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want to group selections (including nested groups), enter/leave groups for sub-selection, and ungroup, so that composite shapes act as one while remaining editable.

### Rationale

Grouping with sub-selection preserves editability of members.

### AcceptanceCriteria

```text
Given a grouped shape
When the author double-clicks into the group and moves a member
Then only that member moves and the group re-bounds.
```

### Description

Clean-room URS for Microsoft Visio 2016: Grouping. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-137; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-005

### URS-1148 — Selection modes

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want click selection, Shift/Ctrl multi-selection, rubber-band area selection and lasso selection, so that any set of shapes can be gathered.

### Rationale

Multiple complementary selection gestures cover sparse and dense selections.

### AcceptanceCriteria

```text
Given shapes on a page
When the author Ctrl+clicks several shapes or drags a rubber band around others
Then the union of shapes is selected and group commands apply to it.
```

### Description

Clean-room URS for Microsoft Visio 2016: Selection modes. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-148; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-007

### URS-1149 — Alignment commands

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want Align commands (left, center, right, top, middle, bottom) with an option to align to the first-selected shape or the page, so that sets of shapes line up deterministically.

### Rationale

Six-way alignment with an explicit anchor model is the standard layout primitive.

### AcceptanceCriteria

```text
Given three shapes selected in order
When the author aligns left with 'first selected' anchor
Then all shapes align their left edges to the first-selected shape's left edge.
```

### Description

Clean-room URS for Microsoft Visio 2016: Alignment commands. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-149; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-016

### URS-1160 — Select All and Select by Type

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want Select All plus a Select by Type dialog (by shape type, master, or layer), so that bulk operations target whole classes of shapes.

### Rationale

Type-based selection powers bulk restyling and cleanup.

### AcceptanceCriteria

```text
Given a mixed drawing
When the author selects all shapes of one master via Select by Type
Then only instances of that master are selected.
```

### Description

Clean-room URS for Microsoft Visio 2016: Select All and Select by Type. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-160; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-016

### URS-1161 — Distribute commands

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want Distribute Horizontal/Vertical over three or more shapes so spacing between centers or boundaries becomes even, so that series are evenly laid out.

### Rationale

Distribution evens spacing along an axis between the extremes.

### AcceptanceCriteria

```text
Given four shapes at uneven positions
When the author distributes horizontally
Then horizontal gaps between them become equal.
```

### Description

Clean-room URS for Microsoft Visio 2016: Distribute commands. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-161; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-016

### URS-1173 — Auto Align & Space

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want a one-click Auto Align & Space that tidies a connected diagram (aligning, evening spacing, keeping flow direction), with configurable spacing values, so that layout cleanup is automatic.

### Rationale

Auto Align & Space is the signature Visio layout-tidying command for connected diagrams.

### AcceptanceCriteria

```text
Given a messy flowchart selection
When the author clicks Auto Align & Space
Then shapes align and space cleanly without breaking connections, and settings allow adjusting spacing.
```

### Description

Clean-room URS for Microsoft Visio 2016: Auto Align & Space. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-173; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1224 — Change Shape (master swap preserving content and connections)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want to swap a selected shape for a different master (Change Shape) while preserving its text, shape data, formatting, connections and position, so that a diagram's visual language can be revised without re-glueing or re-entering content.

### Rationale

Visio 2013+ provides Change Shape on the Home tab for exactly this revision flow, and both reviewed tools expose shape-swap/replace. The pack's Shape Manipulation items end at z-order, rotate/flip and resize (URS-1089/1125/1077) — no swap requirement exists, making this also a Visio-parity gap surfaced by the review.

### AcceptanceCriteria

```text
Given a connected shape carrying text, shape data and local formatting, When the author applies Change Shape with a chosen master, Then the master and geometry switch while text, data, connections and size persist, connection points remap by name where possible, and the operation is a single undo step.
```

### Description

Users can swap a shape's master (Change Shape) while preserving its content, formatting and connections.

### URS-1225 — Freeform geometry drawing tool

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want to draw custom geometry freehand (pen) and as freeform line/arc segments that become editable shape geometry, so that shapes beyond the stencil set can be authored in-app.

### Rationale

Visio's Freeform tool and draw.io's freehand sketching both provide in-app custom-geometry authoring. The pack covers stencil placement and boolean shape operations (URS-1003/1066) but no freehand/freeform input path, making this also a Visio-parity gap surfaced by the review.

### AcceptanceCriteria

```text
Given a blank page, When the author draws with the freeform tool, Then strokes convert to editable geometry rows (LineTo/ArcTo/spline as drawn) on a new shape, the resulting geometry is editable like any other, and it saves and round-trips in the VSDX package.
```

### Description

Users can draw freeform geometry (lines, curves, closed outlines) with a dedicated tool.

### URS-1012 — Picture insertion

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | EDITING | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want to insert pictures and images into diagrams, so that real-world imagery (photos, logos, screenshots) complements shapes.

### Rationale

Pictures can be placed, resized, cropped and formatted like other shapes; used heavily in org charts and floor plans.

### AcceptanceCriteria

```text
Given a diagram is open
When the author inserts an image file
Then the picture is placed on the page and can be resized, cropped and formatted like other shapes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Picture insertion. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-012; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-019

### URS-1228 — Native table shapes (rows/columns of cells)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EDITING | Diagram Structure | TAG-DI | bret |

### Statement

As a diagram author, I want native table shapes — rows and columns of editable canvas cells with per-cell formatting and merged cells — so that tabular information lives inside diagrams without OLE object embedding.

### Rationale

OmniGraffle Pro lists tables among its professional features, draw.io provides table shapes, and EdrawMax and ProcessOn ship table support. Visio 2016 has no native table (it embeds Excel objects, and OLE object embedding is an explicit v1 non-goal in the build plan), so this is a deliberate cross-tool capability rather than Visio parity.

### AcceptanceCriteria

```text
Given a page, When the author inserts a table shape and types into cells, Then rows and columns resize to content, cells hold text and formatting individually, adjacent cells can merge, the table is selectable and groupable like other shapes, and it serializes losslessly in the VSDX package so it round-trips and renders outside DiagramCraft.
```

### Description

Documents can contain native table shapes with rows and columns of cells.

## Domain CORE

### URS-1007 — Cross-functional flowcharts (swimlanes)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a process analyst, I want cross-functional flowcharts with horizontal or vertical swimlanes, so that process steps are shown against the functional units responsible for them.

### Rationale

Swimlane diagrams are the standard for process mapping across roles; Visio provides a dedicated diagram type with banded containers.

### AcceptanceCriteria

```text
Given a Cross-Functional Flowchart diagram is created
When the author adds bands and drops steps into lanes
Then steps belong to a lane, lanes reflow as they are added/removed/resized, and the diagram stays consistent.
```

### Description

Clean-room URS for Microsoft Visio 2016: Cross-functional flowcharts (swimlanes). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-007; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1008 — Containers, lists and callouts

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a diagram author, I want containers, lists and callouts that keep member shapes visually and logically grouped, so that diagrams convey structure and annotations that move with their contents.

### Rationale

Containers and lists maintain shape membership (move, copy, delete together); callouts attach annotations to shapes. Introduced in Visio 2010 and carried through 2016.

### AcceptanceCriteria

```text
Given a container or list is on the page
When the author drops shapes into it or attaches a callout to a shape
Then the container treats the shapes as members (moving/deleting with the container) and the callout tracks its target shape.
```

### Description

Clean-room URS for Microsoft Visio 2016: Containers, lists and callouts. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-008; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1058 — Container insertion and headings

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a diagram author, I want to insert containers in selectable styles with editable headings, so that groups of shapes are visually and logically enclosed.

### Rationale

Containers (2010+) wrap member sets with a labeled border.

### AcceptanceCriteria

```text
Given a selection
When the author inserts a container around it
Then the shapes become members and the heading text is editable.
```

### Description

Clean-room URS for Microsoft Visio 2016: Container insertion and headings. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-058; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1070 — Container membership behaviors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a diagram author, I want container membership semantics — moving the container moves members, dropping inside adds membership, deleting offers to delete contents, membership lockable — so that groups behave as units.

### Rationale

Membership rules are the point of containers vs. simple grouping.

### AcceptanceCriteria

```text
Given a container with lock disabled
When the author drags a shape out and later moves the container
Then the removed shape stays behind while remaining members move with it.
```

### Description

Clean-room URS for Microsoft Visio 2016: Container membership behaviors. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-070; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1071 — List containers

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a diagram author, I want list containers that order member shapes (drop-between inserts at position, members auto-space and re-flow), so that ordered sets (steps, items) behave like structured lists.

### Rationale

Lists are ordered containers; insertion point matters and reflow is automatic.

### AcceptanceCriteria

```text
Given a list with three items
When the author drops a shape between two items
Then it inserts at that position and all items re-space.
```

### Description

Clean-room URS for Microsoft Visio 2016: List containers. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-071; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1083 — Callouts

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a diagram author, I want callouts in selectable styles that attach to shapes with a leader line and follow them, so that annotations are visually anchored.

### Rationale

Callouts are annotation shapes with target tracking.

### AcceptanceCriteria

```text
Given a callout attached to a shape
When the shape moves
Then the callout and its leader follow the shape.
```

### Description

Clean-room URS for Microsoft Visio 2016: Callouts. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-083; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1117 — Swimlane band creation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a process analyst, I want cross-functional flowcharts with horizontal or vertical bands (orientation chosen at creation, convertible later), so that process steps are grouped by responsible function.

### Rationale

The cross-functional container type is the swimlane diagram backbone.

### AcceptanceCriteria

```text
Given the Cross-Functional Flowchart template
When the author chooses horizontal orientation and adds bands
Then lanes render horizontally and can be titled per function.
```

### Description

Clean-room URS for Microsoft Visio 2016: Swimlane band creation. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-117; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1129 — Swimlane band management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a process analyst, I want to add, delete, reorder, resize and retitle bands, with shapes staying in their lane, so that the process structure evolves without orphaned steps.

### Rationale

Band operations must preserve lane membership of contained steps.

### AcceptanceCriteria

```text
Given a swimlane with steps
When the author reorders a band and widens another
Then steps move with their band and re-space within the resized lane.
```

### Description

Clean-room URS for Microsoft Visio 2016: Swimlane band management. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-129; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1141 — Swimlane orientation conversion

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a process analyst, I want to convert an existing cross-functional diagram between horizontal and vertical orientation in place, so that layout direction can change without rebuilding.

### Rationale

Orientation conversion re-lays-out lanes and contents.

### AcceptanceCriteria

```text
Given a horizontal swimlane diagram
When the author converts to vertical
Then bands and contents rotate to the vertical arrangement without data loss.
```

### Description

Clean-room URS for Microsoft Visio 2016: Swimlane orientation conversion. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-141; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1153 — Phase and separator shapes

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CORE | Diagram Structure | TAG-DI | bret |

### Statement

As a process analyst, I want phase labels/separators across swimlanes to divide the process in time or stage, so that sequential stages are visible across functions.

### Rationale

Phases span the full band height/width dividing the diagram.

### AcceptanceCriteria

```text
Given a cross-functional diagram
When the author drops a separator between stages
Then it spans all lanes and can be titled.
```

### Description

Clean-room URS for Microsoft Visio 2016: Phase and separator shapes. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-153; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1115 — Shape and page hyperlinks

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Navigation and Links | TAG-DI | bret |

### Statement

As a diagram author, I want to attach multiple hyperlinks to shapes (targets: URLs, files, other pages in the document, named positions) with Ctrl+Click navigation and a right-click menu, so that diagrams become navigable dashboards.

### Rationale

Hyperlinks turn drawings into interactive front-ends to documents and systems.

### AcceptanceCriteria

```text
Given a shape with two hyperlinks (a URL and a page link)
When the author Ctrl+Clicks the page link
Then the drawing navigates to that page (and the right-click menu lists both).
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape and page hyperlinks. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-115; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1032 — Diagram validation and rules (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Validation | TAG-DI | bret |

### Statement

As a process analyst, I want diagram validation against rule sets (flowchart rules, BPMN 2.0, SharePoint workflow), so that diagrams are checked for structural and notation errors before use.

### Rationale

Professional adds intelligent rules and validation (including SharePoint workflow export validation) beyond Standard; issues are listed and navigable.

### AcceptanceCriteria

```text
Given a diagram in Visio Professional 2016
When the author runs Check Diagram
Then rule violations are listed in an issues window and clicking an issue navigates to the offending shape.
```

### Description

Clean-room URS for Microsoft Visio 2016: Diagram validation and rules (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-032; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-024

### URS-1085 — Check Diagram (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Validation | TAG-DI | bret |

### Statement

As a process analyst, I want an on-demand Check Diagram that runs the active rule set(s) and lists issues in an Issues window, so that diagram correctness is verifiable before publication.

### Rationale

Validation is Professional's intelligent-rules capability.

### AcceptanceCriteria

```text
Given a diagram with a rule violation
When the author runs Check Diagram
Then the issue is listed with rule and shape identity.
```

### Description

Clean-room URS for Microsoft Visio 2016: Check Diagram (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-085; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-024

### URS-1108 — Rule set selection (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Validation | TAG-DI | bret |

### Statement

As a process analyst, I want to choose which rule sets run — Basic Flowchart, BPMN 2.0, SharePoint Workflow (and other installed/custom sets) — with per-set activation, so that validation matches the diagram's notation.

### Rationale

Multiple shipped rule sets cover the notations Professional supports.

### AcceptanceCriteria

```text
Given a BPMN diagram
When the author activates only the BPMN rule set and re-checks
Then only BPMN rules are evaluated.
```

### Description

Clean-room URS for Microsoft Visio 2016: Rule set selection (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-108; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-024

### URS-1120 — Issue navigation and resolution (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Diagram Validation | TAG-DI | bret |

### Statement

As a process analyst, I want to navigate from each issue to its shape, mark issues resolved/ignored, and re-run after fixes, so that the check cycle converges.

### Rationale

The issues window drives the corrective loop.

### AcceptanceCriteria

```text
Given an open issue
When the author double-clicks it and then fixes the shape and re-checks
Then the view jumps to the shape and the issue disappears after re-validation.
```

### Description

Clean-room URS for Microsoft Visio 2016: Issue navigation and resolution (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-120; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-024

### URS-1014 — Subprocess creation and management (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Process Modeling | TAG-DI | bret |

### Statement

As a process analyst, I want to create, collapse and link subprocesses, so that a complex process can be decomposed into navigable detail levels.

### Rationale

Professional's subprocess capability (create from selection, collapse/expand, link to pages) is one of its three additional diagram capabilities beyond Standard.

### AcceptanceCriteria

```text
Given a selection of process steps in Visio Professional 2016
When the author converts them to a subprocess (or collapses an existing one)
Then the steps are replaced/represented by a single subprocess shape linked to the detail, navigable by hyperlink.
```

### Description

Clean-room URS for Microsoft Visio 2016: Subprocess creation and management (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-014; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1144 — Subprocess linking to existing pages (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CORE | Process Modeling | TAG-DI | bret |

### Statement

As a process analyst, I want to link a subprocess shape to an existing page (or relink), so that reuse and restructuring avoid duplication.

### Rationale

Subprocess links are re-targetable navigation edges.

### AcceptanceCriteria

```text
Given a subprocess shape
When the author links it to an existing page
Then Ctrl+Click navigates there and the link is re-targetable.
```

### Description

Clean-room URS for Microsoft Visio 2016: Subprocess linking to existing pages (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-144; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1196 — ShapeSheet formula language

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-DI | bret |

### Statement

As a shape designer, I want the ShapeSheet formula language (functions, operators, units, references to other cells/shapes/pages, guard patterns), so that smart parametric shapes can be authored.

### Rationale

The formula language (with dependency recalculation) is the authoring surface for shape intelligence.

### AcceptanceCriteria

```text
Given a master under edit
When the designer guards a formula and references another cell
Then edits elsewhere cannot overwrite the guarded cell and values track dependencies.
```

### Description

Clean-room URS for Microsoft Visio 2016: ShapeSheet formula language. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-196; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-033

### URS-1201 — ShapeSheet inspection and editing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-DI | bret |

### Statement

As a shape designer, I want a ShapeSheet window per shape/section showing formulas, values and units with formula editing and recalculation, so that shape behavior is inspectable and modifiable at the cell level.

### Rationale

Every Visio shape is a formula-driven ShapeSheet; this is the engine behind all intelligent behavior.

### AcceptanceCriteria

```text
Given a selected shape
When the designer opens its ShapeSheet and changes the Width formula
Then the shape's width follows the new formula immediately.
```

### Description

Clean-room URS for Microsoft Visio 2016: ShapeSheet inspection and editing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-201; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-013

### URS-1207 — ShapeSheet custom sections

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-DI | bret |

### Statement

As a shape designer, I want custom ShapeSheet sections — user-defined cells, scratch, control handles, actions (right-click menu items) — so that shapes expose parameters, working storage, direct manipulation handles and context commands.

### Rationale

User/Action/Controls/Scratch sections turn static shapes into mini-applications.

### AcceptanceCriteria

```text
Given a master with a control handle and an action row
When a user drags the handle and right-clicks the shape
Then geometry follows the handle and the custom menu item performs its formula.
```

### Description

Clean-room URS for Microsoft Visio 2016: ShapeSheet custom sections. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-207; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-033

### URS-1209 — Master shape authoring

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CORE | Extensibility and Automation | TAG-DI | bret |

### Statement

As a shape designer, I want to edit masters (geometry, behavior, icon), create new masters from selections, and save masters to custom stencils for reuse, so that organizational shape libraries are built.

### Rationale

Master editing is the path from drawn geometry to reusable intelligent shapes.

### AcceptanceCriteria

```text
Given a styled shape
When the designer creates a master from it in a custom stencil
Then dragging that master produces fully-behaving instances.
```

### Description

Clean-room URS for Microsoft Visio 2016: Master shape authoring. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-209; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-033

## Domain ROUTING

### URS-1006 — Smart connectors and AutoConnect

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want connectors that glue to shapes, reroute automatically when shapes move, and offer Quick Shapes from a hover mini-toolbar via AutoConnect, so that relationships stay attached and tidy with minimal effort.

### Rationale

One-dimensional connectors with dynamic glue and AutoConnect/Quick Shapes are the signature time-savers of Visio diagram editing.

### AcceptanceCriteria

```text
Given two shapes are on the page
When the author hovers a shape and picks a Quick Shape from the AutoConnect mini-toolbar, or drags a connector between shapes
Then the new shape is added and connected, and the connector stays glued and reroutes when either shape moves.
```

### Description

Clean-room URS for Microsoft Visio 2016: Smart connectors and AutoConnect. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-006; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014 · satisfies FS-040

### URS-1054 — Quick Shapes pinning

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want to pin favorite shapes to a persistent Quick Shapes set used by AutoConnect, so that my most-used shapes are always on the hover toolbar regardless of stencil.

### Rationale

Pinned Quick Shapes personalize the AutoConnect palette.

### AcceptanceCriteria

```text
Given the Quick Shapes view of a stencil
When the author pins two shapes
Then the hover mini-toolbar offers those two in every diagram.
```

### Description

Clean-room URS for Microsoft Visio 2016: Quick Shapes pinning. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-054; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-003

### URS-1067 — Connector Tool drawing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want a Connector Tool that draws a one-dimensional connector between shapes or points by dragging, so that relationships are expressed as lines.

### Rationale

The Connector Tool is the manual path to relationships; the resulting 1D shape has begin/end points.

### AcceptanceCriteria

```text
Given two shapes
When the author drags the Connector Tool from one to the other
Then a connector is created joining them.
```

### Description

Clean-room URS for Microsoft Visio 2016: Connector Tool drawing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-067; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1078 — AutoAdd on connector drop

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want dropping a shape onto an existing connector to insert it into the sequence (AutoAdd), so that inserting a step rewires links automatically.

### Rationale

AutoAdd splits the underlying connection around the dropped shape without manual rewiring.

### AcceptanceCriteria

```text
Given a connector between shapes A and B
When the author drops shape C onto the connector
Then A connects to C and C connects to B, replacing the single connection.
```

### Description

Clean-room URS for Microsoft Visio 2016: AutoAdd on connector drop. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-078; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1079 — Connection point editing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a shape designer, I want to add, move, and delete connection points on shapes (inward/outward direction), so that attachment locations suit the shape's use.

### Rationale

Connection points are shape-defined glue targets with optional directionality (in/out for 1D-to-1D).

### AcceptanceCriteria

```text
Given a shape in connection-point edit mode
When the designer adds an outward point at the top
Then connectors can glue there, including direction-sensitive 1D attachments.
```

### Description

Clean-room URS for Microsoft Visio 2016: Connection point editing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-079; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1090 — Static glue to connection points

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want connectors to glue statically to specific connection points on shapes, so that attachment stays at a chosen point when shapes move.

### Rationale

Point gluing (blue control on connection point) pins endpoints deterministically.

### AcceptanceCriteria

```text
Given a connector endpoint glued to a shape's connection point
When the shape moves
Then the endpoint stays attached to that specific point.
```

### Description

Clean-room URS for Microsoft Visio 2016: Static glue to connection points. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-090; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1091 — Dynamic glue to whole shapes

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want connectors to glue dynamically to whole shapes (glue to shape), so that Visio chooses the best attachment points and reroutes as shapes move.

### Rationale

Dynamic (shape-to-shape) gluing lets routing float to the shortest/cleanest path, the default modern behavior.

### AcceptanceCriteria

```text
Given a connector glued shape-to-shape
When either shape moves across the other
Then the connector re-attaches to the facing sides and reroutes cleanly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Dynamic glue to whole shapes. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-091; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1114 — Rerouting behavior

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want per-connector routing style — straight, curved, or right-angle — and reroute frequency (as needed, never, always), so that line appearance and stability match intent.

### Rationale

Routing styles change the connector geometry class; reroute frequency trades stability for freshness.

### AcceptanceCriteria

```text
Given a right-angle connector set to reroute as needed
When shapes move so a cleaner orthogonal path exists
Then the connector re-bends to the new best path; style changes to curved re-render it smoothly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Rerouting behavior. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-114; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1126 — Line jumps at crossings

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want line jumps (arc, gap, square or none, with size control) where connectors cross, so that crossing lines are readable as non-connecting.

### Rationale

Line jump rendering is the classic readability device for dense right-angle diagrams.

### AcceptanceCriteria

```text
Given two crossing horizontal-style connectors and line jumps set to arc
When the drawing renders
Then the later connector hops over the earlier with the configured jump size.
```

### Description

Clean-room URS for Microsoft Visio 2016: Line jumps at crossings. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-126; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014 · satisfies FS-040

### URS-1138 — Line ends and arrowheads

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want configurable line ends (begin/end arrowheads and ornament types and sizes) on 1D shapes, so that directionality is expressed.

### Rationale

Line-end ornaments encode flow direction and semantics (e.g., inheritance arrows).

### AcceptanceCriteria

```text
Given a selected connector
When the author sets end arrow type and size
Then the ornament renders at the endpoint and scales with the setting.
```

### Description

Clean-room URS for Microsoft Visio 2016: Line ends and arrowheads. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-138; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

### URS-1150 — Connector text

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want to attach text to connectors (with the same text-block controls as shapes), so that relationships are labelled.

### Rationale

1D shapes carry text blocks identically to 2D shapes.

### AcceptanceCriteria

```text
Given a selected connector
When the author types a label
Then the text belongs to the connector, follows rerouting, and its block can be repositioned.
```

### Description

Clean-room URS for Microsoft Visio 2016: Connector text. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-150; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-009

### URS-1162 — AutoConnect with Quick Shapes

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | ROUTING | Connectors | TAG-DI | bret |

### Statement

As a diagram author, I want hovering a shape to reveal an AutoConnect mini-toolbar of up-to-five Quick Shapes (from the current stencil or pinned favorites) that create-and-connect in one click in the hovered direction, so that building a chain takes seconds.

### Rationale

AutoConnect plus per-stencil Quick Shapes is Visio's signature rapid authoring interaction.

### AcceptanceCriteria

```text
Given a shape hovered with AutoConnect enabled
When the author clicks a Quick Shape on the mini-toolbar's right arrow
Then a new connected shape appears to the right, joined by a glued connector.
```

### Description

Clean-room URS for Microsoft Visio 2016: AutoConnect with Quick Shapes. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-162; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-014

## Domain TEXT

### URS-1011 — Rich text on shapes and connectors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want formatted text on shapes and connectors (font, size, bullets, text-block position and WordArt-style effects), so that every element can be labelled clearly.

### Rationale

Text blocks are attached to shapes and connectors with independent positioning and full text formatting; text on connectors labels the relationship.

### AcceptanceCriteria

```text
Given a shape or connector is selected
When the author types text and formats it (including bullets and effects)
Then the text belongs to the shape/connector, moves with it, and its text block can be repositioned.
```

### Description

Clean-room URS for Microsoft Visio 2016: Rich text on shapes and connectors. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-011; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-009

### URS-1055 — Spell check

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want on-demand and as-you-type spell check with ignore/add-to-dictionary and custom dictionaries, so that diagram text is professional.

### Rationale

Office shared proofing services power spell check in Visio.

### AcceptanceCriteria

```text
Given a shape containing a misspelling
When the author runs spell check
Then the error is flagged with suggestion, ignore and add options.
```

### Description

Clean-room URS for Microsoft Visio 2016: Spell check. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-055; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-028

### URS-1102 — Shape text editing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want to enter and edit text on any shape or connector (double-click or F2 focus), so that every element can be labelled in place.

### Rationale

In-place text editing with automatic re-render (and shape auto-grow where designed) is the baseline text behavior.

### AcceptanceCriteria

```text
Given an unlabelled shape
When the author double-clicks and types
Then the text appears centered on the shape per its text-block defaults.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape text editing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-102; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-009

### URS-1103 — Character formatting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want character formatting on shape text — font family, size, bold/italic/underline, color, case, position — applied to selections within the text, so that labels are typographically controlled.

### Rationale

Full character-level formatting matches Office text conventions.

### AcceptanceCriteria

```text
Given a text selection inside a shape
When the author sets a different font and color
Then only the selection changes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Character formatting. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-103; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-009

### URS-1104 — Paragraph formatting and lists

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want paragraph formatting — alignment, indentation, line spacing, space before/after, and bulleted lists — in shape text blocks, so that multi-line labels read well.

### Rationale

Block-level formatting controls multi-paragraph shape text (e.g., descriptions).

### AcceptanceCriteria

```text
Given a multi-line shape label
When the author applies bullets and centering
Then each line becomes a centered bulleted item.
```

### Description

Clean-room URS for Microsoft Visio 2016: Paragraph formatting and lists. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-104; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-009

### URS-1116 — Text block geometry

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want each shape's text block independently positionable (offset from the shape), rotatable, and resizable with its own margins, so that label placement never fights the shape.

### Rationale

The text block is a separate geometry owned by the shape; text transform is independent of shape transform.

### AcceptanceCriteria

```text
Given a shape with a label
When the author rotates the text block 90 degrees and nudges it above the shape
Then only the text placement changes, not the shape.
```

### Description

Clean-room URS for Microsoft Visio 2016: Text block geometry. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-116; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-002

### URS-1128 — Text direction

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want horizontal, vertical and rotated text direction options in text blocks, so that labels fit narrow shapes and vertical axes.

### Rationale

Direction control complements block rotation for axis labels and tall shapes.

### AcceptanceCriteria

```text
Given a narrow shape
When the author sets vertical text direction
Then characters stack or rotate per the chosen direction mode.
```

### Description

Clean-room URS for Microsoft Visio 2016: Text direction. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-128; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-028

### URS-1140 — Insert Field

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want to insert live text fields — date/time (with format), page number, total pages, document info, and shape data values — into shape text, so that labels update automatically.

### Rationale

Field text is formula-driven and refreshes when its source changes (page renumbering, data refresh).

### AcceptanceCriteria

```text
Given a shape label
When the author inserts the page-number field and the page is reordered
Then the label shows the new page number.
```

### Description

Clean-room URS for Microsoft Visio 2016: Insert Field. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-140; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-028

### URS-1152 — Find in drawing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want to search all shape text (and shape names) across the document with navigation to hits, so that content is locatable in large drawings.

### Rationale

Drawing-wide find is the basic lookup mechanism.

### AcceptanceCriteria

```text
Given a multi-page drawing
When the author finds a term
Then occurrences are listed and navigating them selects and zooms to each shape.
```

### Description

Clean-room URS for Microsoft Visio 2016: Find in drawing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-152; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-021

### URS-1164 — Find and Replace

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | TEXT | Text | TAG-DI | bret |

### Statement

As a diagram author, I want to replace text across all shapes or a filtered subset, so that renames propagate in one operation.

### Rationale

Batch replace keeps terminology consistent after reviews.

### AcceptanceCriteria

```text
Given the Replace dialog scoped to all pages
When the author replaces a term
Then every occurrence updates and the count is reported.
```

### Description

Clean-room URS for Microsoft Visio 2016: Find and Replace. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-164; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-021

### URS-1222 — Mathematical typesetting (LaTeX) in shape text

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | TEXT | Text | TAG-DI | bret |

### Statement

As a technical author, I want LaTeX-formatted equations inside shape text, so that scientific and engineering diagrams carry publication-quality mathematics.

### Rationale

ConceptDraw DIAGRAM advertises LaTeX support for formatted equations and draw.io ships MathJax-based mathematical typesetting. The pack's Text requirements (rich text, character/paragraph formatting, text direction) contain no math support.

### AcceptanceCriteria

```text
Given a shape whose text contains a LaTeX fragment in the supported delimiter, When the page renders or exports, Then the fragment typesets as an equation consistently across canvas, SVG and PDF output, and the fragment round-trips unchanged in the VSDX package.
```

### Description

Shape text can contain LaTeX notation that renders as typeset mathematics.

## Domain FORMAT

### URS-1009 — Shape formatting and effects

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want per-shape formatting for fill, line, shadow, glow, bevel and rotation plus shape styles, so that individual shapes can be emphasized and styled precisely.

### Rationale

Rich per-shape formatting (Office-style effects engine) lets authors direct attention and match corporate style.

### AcceptanceCriteria

```text
Given a shape is selected
When the author applies fill/line/effects from the Format task panes
Then the shape renders with the applied formatting and the formatting can be copied to other shapes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape formatting and effects. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-009; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-034 · satisfies FS-002

### URS-1010 — Themes and variants (new in 2016)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want to apply Office themes and variants to the whole diagram, so that colors, fonts and effects are coordinated diagram-wide and match other Office documents.

### Rationale

Visio 2016 delivered updated interface themes and theme variants so diagrams match the Office 2016 suite look.

### AcceptanceCriteria

```text
Given a diagram is open
When the author applies a theme and chooses a variant
Then all shapes adopt the coordinated formatting and later shape additions follow the same theme.
```

### Description

Clean-room URS for Microsoft Visio 2016: Themes and variants (new in 2016). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-010; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-037 · satisfies FS-011 · satisfies FS-038

### URS-1056 — Theme exclusion per shape

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want to exclude individual shapes from theme application, so that fixed-color elements (e.g., status colors) survive re-theming.

### Rationale

Per-shape theme opt-out prevents unwanted restyling.

### AcceptanceCriteria

```text
Given a shape marked 'do not apply theme after'
When the page theme changes
Then that shape keeps its explicit colors.
```

### Description

Clean-room URS for Microsoft Visio 2016: Theme exclusion per shape. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-056; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-020

### URS-1068 — Fill formatting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want shape fill control — solid color, pattern, gradient fills, and transparency percentage — so that shape interiors carry visual meaning.

### Rationale

Fill properties (color/pattern/transparency, gradient support in the 2013+ effects model) are the primary shape coding channel.

### AcceptanceCriteria

```text
Given a selected shape
When the author applies a gradient fill at 30% transparency
Then the shape renders the gradient and underlying shapes show through.
```

### Description

Fill formatting covers the Fill-section cells, including fill transparency: FillForegndTrans for solid fills and FillBkgndTrans for a pattern's background, honored by the renderer as alpha (paint at 100% transparency is dropped) and by PDF export through constant-alpha ExtGStates.

**Trace:** satisfies FS-002

### URS-1080 — Line formatting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want shape/connector line control — color, dash pattern, weight, cap style, corner style (round/miter/bevel), and transparency — so that outlines encode meaning.

### Rationale

Complete line property set applies to both 2D outlines and 1D connectors.

### AcceptanceCriteria

```text
Given a selected connector
When the author sets a dashed pattern, 2.5 pt weight and round corners
Then the line renders with all three properties.
```

### Description

Line formatting covers the Line-section cells, including line transparency: LineColorTrans, honored by the renderer as stroke alpha — a fully transparent line hides its shaft and arrowheads, partial transparency fades them — and by PDF export through constant-alpha ExtGStates.

**Trace:** satisfies FS-002

### URS-1081 — Shadow formatting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want shape shadows (toggle, with configurable offset/size options), so that shapes lift off the page.

### Rationale

Shadow adds depth coding to shapes.

### AcceptanceCriteria

```text
Given a selected shape
When the author enables a shadow and adjusts its options
Then the shadow renders per settings.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shadow formatting. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-081; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-020

### URS-1093 — Shape effects

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want Office-style shape effects — bevel, glow, reflection, soft edges and 3-D rotation — applied per shape with presets and fine control, so that emphasis shapes look polished.

### Rationale

The 2013+ Office effects engine brought these to Visio shape formatting (Format Shape pane).

### AcceptanceCriteria

```text
Given a selected shape
When the author applies a bevel preset and 3-D rotation
Then the shape renders with the effect live on the canvas.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape effects. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-093; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-020

### URS-1105 — Corner rounding

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want a rounding property on rectangular shapes so corners render at a chosen radius, so that stylistic conventions (e.g., rounded process boxes) are met.

### Rationale

Rounding is a first-class geometry property on boxes.

### AcceptanceCriteria

```text
Given a rectangle
When the author sets rounding to a positive value
Then corners render at that radius without changing width/height.
```

### Description

Clean-room URS for Microsoft Visio 2016: Corner rounding. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-105; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-002

### URS-1106 — Custom colors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want a full color dialog (RGB and HSL, with theme and standard palettes, recent colors), so that exact brand colors are usable.

### Rationale

Standard Office color-picking infrastructure.

### AcceptanceCriteria

```text
Given any color drop-down
When the author opens More Colors and enters an RGB value
Then that exact color is applied and remembered in recent colors.
```

### Description

Clean-room URS for Microsoft Visio 2016: Custom colors. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-106; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-002

### URS-1118 — Shape Styles gallery

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want a Shape Styles gallery of coordinated fill/line/text styles derived from the current theme, so that one click styles a shape consistently.

### Rationale

Style galleries give theme-coordinated one-click styling.

### AcceptanceCriteria

```text
Given a selected shape and an applied theme
When the author picks a Shape Style
Then fill, line and text colors change together in theme coordinates.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape Styles gallery. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-118; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-020

### URS-1130 — Theme application

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want to apply a theme (coordinated colors, fonts and effects) to a page so the whole diagram restyles consistently, with 2016's refreshed theme set.

### Rationale

Themes re-skin every themed shape on the page in one operation; 2016 modernized the theme collection.

### AcceptanceCriteria

```text
Given a themed drawing
When the author applies a different theme
Then all themed shapes adopt the new colors/fonts/effects immediately.
```

### Description

Clean-room URS for Microsoft Visio 2016: Theme application. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-130; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-037 · satisfies FS-011

### URS-1142 — Theme variants

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a diagram author, I want variants of each theme (alternate coordinated palettes) to fine-tune the diagram's look in one click.

### Rationale

Variants provide curated variations of a theme (introduced in the Office 2013 generation).

### AcceptanceCriteria

```text
Given a theme applied
When the author picks a variant
Then the palette shifts across the diagram while keeping coordination.
```

### Description

Clean-room URS for Microsoft Visio 2016: Theme variants. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-142; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-020 · satisfies FS-038

### URS-1154 — Custom theme colors

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | FORMAT | Visual Formatting | TAG-DI | bret |

### Statement

As a brand owner, I want to build custom theme color sets (mapping accent slots to brand colors) and save them, so that diagrams follow corporate identity.

### Rationale

Custom theme colors extend the theme system to organizational palettes.

### AcceptanceCriteria

```text
Given the Colors gallery
When the author creates a custom color set
Then it is saved and selectable as a theme for any drawing.
```

### Description

Clean-room URS for Microsoft Visio 2016: Custom theme colors. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-154; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-020 · satisfies FS-038

## Domain DOCUMENTS

### URS-1001 — Template-based diagram creation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to create new diagrams from built-in and online starter templates grouped by category, so that each new drawing opens with the correct page setup, stencils and starter content for the chosen diagram type.

### Rationale

Templates are the primary entry point to every Visio diagram type (flowchart, org chart, network, floor plan, etc.) and pre-configure the tools and shapes needed for that type. Visio 2016 expanded the starter-diagram range with new interface themes.

### AcceptanceCriteria

```text
Given the Visio 2016 application is running
When the author opens the New pane and picks a template from a category (or searches Office.com for an online template)
Then a new drawing is created with that template's page setup, stencil set and starter diagram, ready to edit.
```

### Description

Clean-room URS for Microsoft Visio 2016: Template-based diagram creation. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-001; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-017

### URS-1049 — Online template search

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to search and download templates from Office.com within the New pane, so that the template library extends beyond the local installation.

### Rationale

Office-convention online template integration.

### AcceptanceCriteria

```text
Given internet connectivity
When the author searches Office.com templates from the New pane and picks one
Then it downloads and opens as a new drawing.
```

### Description

Clean-room URS for Microsoft Visio 2016: Online template search. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-049; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1050 — Save as SVG and images

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram owner, I want to export drawings or selections to SVG, PNG, JPEG, GIF, BMP and TIFF with configurable resolution/size, so that diagrams embed in other media at controlled quality.

### Rationale

Vector (SVG) and raster image export with resolution control covers web and document embedding.

### AcceptanceCriteria

```text
Given a drawing
When the author Save As SVG or an image format with a chosen resolution
Then the export matches the page content at that resolution and preserves transparency where the format allows.
```

### Description

Clean-room URS for Microsoft Visio 2016: Save as SVG and images. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-050; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-001

### URS-1062 — Open Visio XML format family

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to open the Visio 2013+ OPC/XML format family (.vsdx drawings, .vsdm macro drawings, .vstx/.vstm templates, .vssx/.vssm stencils), so that current documents round-trip.

### Rationale

The .vsdx family (ISO 29500-2 based zipped XML) is the default format from Visio 2013 through 2016, including macro-enabled variants.

### AcceptanceCriteria

```text
Given a file in the .vsdx family
When the author opens it
Then the drawing loads with full fidelity for content, data and (where enabled) macros.
```

### Description

Clean-room URS for Microsoft Visio 2016: Open Visio XML format family. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-062; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-001

### URS-1063 — Open legacy Visio formats

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to open legacy binary formats (.vsd/.vss/.vst) and XML-era formats (.vdx/.vsx/.vtx) for viewing and editing, so that archives remain usable.

### Rationale

2016 reads the older binary format and the 2003-2010 XML formats (writing of the XML-era formats was dropped in 2013).

### AcceptanceCriteria

```text
Given a legacy .vsd or .vdx file
When the author opens it
Then the drawing loads for editing and can be saved in a current format.
```

### Description

Clean-room URS for Microsoft Visio 2016: Open legacy Visio formats. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-063; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1074 — Save as AutoCAD (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a CAD collaborator, I want to export drawings to AutoCAD .dwg/.dxf, so that scaled drawings exchange with CAD workflows (Professional only).

### Rationale

AutoCAD export is a Professional-only interchange capability for building/engineering drawings.

### AcceptanceCriteria

```text
Given a scaled drawing in Visio Professional 2016
When the author Save As DWG/DXF with mapping options
Then the CAD file opens in AutoCAD with geometry and scale mapped.
```

### Description

Clean-room URS for Microsoft Visio 2016: Save as AutoCAD (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-074; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1075 — Save in current formats

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to save drawings as .vsdx and macro-enabled .vsdm, and stencils/templates as .vssx/.vssm/.vstx/.vstm, so that content and macros persist in the default XML family.

### Rationale

The OPC/XML family is the default save format; macro-enabled variants carry VBA projects.

### AcceptanceCriteria

```text
Given an edited drawing
When the author saves (Ctrl+S) or Save As .vsdx/.vsdm
Then all pages, shapes, data, comments and (for .vsdm) macros persist across close/reopen.
```

### Description

Clean-room URS for Microsoft Visio 2016: Save in current formats. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-075; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-001

### URS-1086 — Document properties

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a document manager, I want to view and edit document properties (title, subject, author, manager, company, category, keywords, comments, status, hyperlink base), so that drawings carry searchable metadata.

### Rationale

Standard Office document properties support search and records workflows.

### AcceptanceCriteria

```text
Given the Backstage Info pane
When the user edits properties
Then values persist in the file and are visible to SharePoint/Explorer property views.
```

### Description

Clean-room URS for Microsoft Visio 2016: Document properties. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-086; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1087 — Save backwards to Visio 2010 binary

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author sharing with Visio 2010 users, I want Save As to the legacy .vsd binary format, so that downstream users on old versions can open my files.

### Rationale

Save-to-legacy maintains interoperability with the installed base of pre-2013 Visio.

### AcceptanceCriteria

```text
Given a .vsdx drawing
When the author Save As .vsd
Then the file is written in binary format and opens in Visio 2010 with content intact (modulo features introduced later).
```

### Description

Clean-room URS for Microsoft Visio 2016: Save backwards to Visio 2010 binary. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-087; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1098 — Open/repair of damaged drawings

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to attempt opening a damaged drawing file, so that partially corrupt work is recoverable.

### Rationale

File corruption recovery (Open and Repair path) is standard document-application behavior.

### AcceptanceCriteria

```text
Given a truncated or damaged .vsdx
When the author attempts to open it
Then the application attempts recovery and either presents recoverable content or a specific failure message.
```

### Description

Clean-room URS for Microsoft Visio 2016: Open/repair of damaged drawings. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-098; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1099 — Custom template creation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a power user, I want to save any drawing as a reusable template (.vstx or macro-enabled .vstm) preserving stencils, page setup, styles and starter content, so that my team gets a consistent starting point.

### Rationale

User-authored templates replicate organizational standards.

### AcceptanceCriteria

```text
Given a configured drawing
When the author saves it as a template and later creates a new drawing from it
Then the new drawing reproduces the template's setup without altering the template file.
```

### Description

Clean-room URS for Microsoft Visio 2016: Custom template creation. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-099; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-017

### URS-1111 — Custom stencils and My Shapes

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a power user, I want to create my own stencil files (.vssx), add masters to them, and have a My Shapes folder appear in the Shapes window for quick loading, so that custom shape libraries are first-class.

### Rationale

Custom stencils are the standard distribution vehicle for organizational shapes; the Shapes window lists My Shapes for one-click open.

### AcceptanceCriteria

```text
Given a new stencil in edit mode
When the author adds masters and saves it under My Shapes
Then the stencil appears in the Shapes window and can be opened in any session.
```

### Description

Clean-room URS for Microsoft Visio 2016: Custom stencils and My Shapes. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-111; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-010

### URS-1123 — Document stencil management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a power user, I want each drawing to carry a document stencil of the masters it uses, editable in place, so that a drawing's shapes stay self-contained and modifiable.

### Rationale

Every Visio document embeds the masters in use; editing the document stencil updates all instances in that file.

### AcceptanceCriteria

```text
Given a drawing with placed shapes
When the user edits a master in its document stencil
Then every instance of that master in the drawing updates accordingly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Document stencil management. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-123; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-010

### URS-1133 — Blank drawing creation

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want to create a blank drawing with default page setup and a general-purpose starter stencil set, so that freeform diagrams need no template.

### Rationale

Blank document creation is the minimal path into the product.

### AcceptanceCriteria

```text
Given the Backstage New view
When the author creates a blank drawing
Then an empty page opens with default units, US-letter or metric defaults per locale, and basic stencils.
```

### Description

Clean-room URS for Microsoft Visio 2016: Blank drawing creation. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-133; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-001

### URS-1135 — Save as PDF

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram owner, I want to export drawings to PDF with options (page range, current page, ISO compliance), so that diagrams are distributed in a fixed-layout standard format.

### Rationale

PDF export is a core distribution path for Visio drawings.

### AcceptanceCriteria

```text
Given a drawing
When the author Save As PDF with chosen options
Then the PDF renders pages at correct scale with selectable shape text.
```

### Description

Clean-room URS for Microsoft Visio 2016: Save as PDF. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-135; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1145 — Template categories and starter diagrams

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want built-in templates organized by category (Featured, Business, Network, Engineering, Flowchart, Floor Plans, General, Maps and Floor Plans, Schedule, Software and Database where licensed) with preview thumbnails and starter diagrams, so that each new drawing begins with correct stencils, page settings and example content.

### Rationale

Templates pre-configure the entire authoring context; 2016 expanded starter diagrams and refreshed categories.

### AcceptanceCriteria

```text
Given the New pane
When the author browses a category and selects a template
Then previews and starter diagrams are shown and the created drawing carries the template's stencils and page setup.
```

### Description

Clean-room URS for Microsoft Visio 2016: Template categories and starter diagrams. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-145; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-017

### URS-1147 — Save as XPS

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram owner, I want to export drawings to XPS, so that diagrams are distributed in the Windows fixed-layout format.

### Rationale

XPS is the Office-convention alternate fixed-format export.

### AcceptanceCriteria

```text
Given a drawing
When the author Save As XPS
Then an .xps file is produced with the same pagination as print.
```

### Description

Clean-room URS for Microsoft Visio 2016: Save as XPS. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-147; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1219 — Import from competitor diagram formats (draw.io, Gliffy, Lucidchart)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Documents and File Formats | TAG-IFACE | bret |

### Statement

As a diagram author migrating from other tools, I want to import diagrams from draw.io/diagrams.net (mxGraph XML), Gliffy, and Lucidchart formats into a VSDX document, so that existing work can move to DiagramCraft without redrawing.

### Rationale

draw.io positions competitor-format import (including mass Gliffy import for Confluence) as a primary switching path, and ConceptDraw opens Visio formats for the same reason. Existing requirements cover only the Visio format family (URS-1062/1063) and the planned d2/DOT/Mermaid language imports; these web-tool formats are uncovered.

### AcceptanceCriteria

```text
Given a draw.io .drawio/.xml (mxGraph), Gliffy, or Lucidchart file, When the author opens it for import, Then pages, shapes, text, connectors and layers map to a valid VSDX model that saves losslessly and renders, with unmapped constructs reported rather than silently dropped.
```

### Description

Users can import diagrams authored in competitor tools (draw.io, Gliffy, Lucidchart), converting their content into Tarahi documents.

### URS-1226 — Document version history and restore

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### Statement

As a diagram author, I want named and automatic version snapshots of my document with the ability to inspect and restore any prior version, so that mistakes are recoverable beyond a single session's undo stack.

### Rationale

draw.io, Lucidchart, Creately and ProcessOn all ship revision history with restore as a standard authoring safeguard. URS-1048 covers only crash AutoRecover and the undo stack is session-scoped, so recovery beyond a session has no requirement; a desktop realization stores snapshots locally alongside the document.

### AcceptanceCriteria

```text
Given a document under edit, When the author saves or a configured interval elapses, Then a timestamped (optionally named) version snapshot is recorded, the version history lists snapshots for the open document, and restoring a snapshot reopens that exact state as a new undoable action without silently discarding the current file.
```

### Description

Users can review a document's version history and restore a prior version.

### URS-1002 — Shape search across stencils

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DOCUMENTS | Shape Manipulation | TAG-DI | bret |

### Statement

As a diagram author, I want to search for shapes by keyword across all loaded and online stencils, so that I can locate the correct shape without browsing category by category.

### Rationale

Visio ships thousands of shapes; keyword search across stencils (including Office.com content) is the primary discovery mechanism.

### AcceptanceCriteria

```text
Given stencils are available
When the author types a keyword into the shape search box
Then matching shapes from local and online stencils are listed and can be dragged onto the page.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape search across stencils. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-002; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-003

## Domain DATA

### URS-1019 — Shape data (custom properties)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Shape Data | TAG-DI | bret |

### Statement

As a diagram author, I want to define and fill structured data fields on shapes, so that each shape carries metadata beyond its appearance.

### Rationale

Shape Data (custom properties) makes shapes information-bearing; both editions define and edit shape data, and Professional links it to external sources.

### AcceptanceCriteria

```text
Given a shape is selected
When the author defines Shape Data fields and enters values
Then the values persist in the file, are visible in the Shape Data pane, and can be reported on.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape data (custom properties). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-019; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1057 — Shape data inheritance

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Shape Data | TAG-DI | bret |

### Statement

As a shape designer, I want shape data defined at master/page/document levels with instance-level override, so that libraries share definitions but instances can differ.

### Rationale

Definition inheritance follows shape → master → page → document with override at each level.

### AcceptanceCriteria

```text
Given a master with a default value
When an instance overrides it
Then the instance value shows in the pane and other instances keep the master default.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape data inheritance. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-057; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-003

### URS-1092 — Shape data on the drawing surface

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Shape Data | TAG-DI | bret |

### Statement

As a diagram author, I want to expose shape data values as text on the shape via Insert Field, so that metadata is visible without data graphics.

### Rationale

Field text bound to shape data renders values in place (both editions).

### AcceptanceCriteria

```text
Given a shape with a data field
When the author inserts that field into its label
Then the current value displays and tracks edits.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape data on the drawing surface. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-092; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1159 — Shape data field definition

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Shape Data | TAG-DI | bret |

### Statement

As a diagram author, I want to define Shape Data fields per shape/master with type (string, number, fixed list, variable list, currency, date, duration, boolean), value lists, formats, prompts and defaults, so that shapes carry structured metadata.

### Rationale

Shape Data is the metadata system feeding reports, data linking and data graphics.

### AcceptanceCriteria

```text
Given a shape's Shape Data definition
When the author adds a variable-list field with allowed values and a default
Then the Shape Data pane offers the list with the default preselected.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape data field definition. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-159; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1165 — Shape data editing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Shape Data | TAG-DI | bret |

### Statement

As a diagram author, I want a Shape Data window showing one shape's or all shapes' data with inline editing, so that metadata maintenance is spreadsheet-like.

### Rationale

The Shape Data window supports both single-shape and multi-shape (all) modes.

### AcceptanceCriteria

```text
Given several shapes with data fields
When the author opens 'all shapes' mode and edits one cell
Then the value persists in that shape immediately.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape data editing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-165; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1020 — External data linking (Professional, one-step Excel new in 2016)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data-savvy analyst, I want to link shapes to external data sources — Excel (one-step, new in 2016), SQL Server, SharePoint lists and OLE DB/ODBC providers — with AutoLink matching, so that diagrams reflect live source data.

### Rationale

Professional connects diagrams to enterprise data; 2016 added one-step Excel connectivity and AutoLink by matching shape text to columns.

### AcceptanceCriteria

```text
Given Visio Professional 2016 and an accessible data source
When the author links the drawing to it and AutoLinks shapes by matching column values
Then shape data is populated from the source and refreshable without redrawing.
```

### Description

Clean-room URS for Microsoft Visio 2016: External data linking (Professional, one-step Excel new in 2016). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-020; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1026 — Data refresh and connection management (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a diagram owner, I want to manage data connections and refresh linked data on demand or on configured intervals, so that diagrams stay current with their sources.

### Rationale

The External Data window manages connections; refresh can be manual or scheduled via configurable intervals.

### AcceptanceCriteria

```text
Given a drawing with linked data
When the author refreshes from the External Data window
Then shape data updates to current source values and connection details are inspectable.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data refresh and connection management (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-026; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1069 — External Data window (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data analyst, I want an External Data window listing connections as tabs with a grid of rows (link status, refresh commands, per-row navigation), so that linked data is manageable.

### Rationale

The grid is the hub for all linked-data operations.

### AcceptanceCriteria

```text
Given multiple connections
When the analyst switches tabs and double-clicks a linked row
Then the linked shape is selected and zoomed on its page.
```

### Description

Clean-room URS for Microsoft Visio 2016: External Data window (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-069; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1082 — Data refresh and conflict handling (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a diagram owner, I want on-demand refresh (all connections or one) with configurable conflict behavior when source and shape-local values diverge, so that updates are controlled.

### Rationale

Refresh policy decides whether source overwrites local edits.

### AcceptanceCriteria

```text
Given a connection whose source values changed
When the owner refreshes with overwrite-if-source-changed
Then shape data adopts source values and changed shapes are reported.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data refresh and conflict handling (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-082; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1094 — Automatic refresh scheduling (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As an operations user, I want per-connection automatic refresh intervals, so that monitoring diagrams stay current without manual refresh.

### Rationale

Timed refresh serves dashboard-style usage of linked diagrams.

### AcceptanceCriteria

```text
Given a connection configured to refresh every N minutes
When the interval elapses
Then the data refreshes automatically and dependent graphics update.
```

### Description

Clean-room URS for Microsoft Visio 2016: Automatic refresh scheduling (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-094; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1095 — Unlinking and connection removal (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a diagram owner, I want to remove row links (keeping data as local values) and delete connections entirely, so that diagrams can be decoupled from sources.

### Rationale

Decoupling allows distribution of snapshots and source retirement.

### AcceptanceCriteria

```text
Given a linked shape
When the owner removes the link but keeps data
Then shape data remains editable locally and the row shows unlinked.
```

### Description

Clean-room URS for Microsoft Visio 2016: Unlinking and connection removal (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-095; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1139 — Data source connectivity (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data-savvy analyst, I want Link Data to Shapes to connect drawings to Excel workbooks, Access databases, SQL Server databases, SharePoint lists, and generic OLE DB/ODBC sources, so that diagrams reflect enterprise data.

### Rationale

Professional's data feature set is built on broad provider connectivity.

### AcceptanceCriteria

```text
Given Visio Professional 2016 and reachable sources
When the author runs Link Data to Shapes against each source type
Then each connects and presents its rows/columns in the External Data window.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data source connectivity (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-139; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1151 — One-step Excel data import (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DATA | Data Linking | TAG-DI | bret |

### Statement

As an Excel-oriented analyst, I want to link a drawing to an Excel table/range in one action from the Data menu, so that data-connected diagrams require no wizard round trip.

### Rationale

One-step Excel connectivity is the headline 2016 data feature.

### AcceptanceCriteria

```text
Given a workbook with a table
When the author invokes the one-step Excel link
Then the data appears in the External Data window without further configuration.
```

### Description

Clean-room URS for Microsoft Visio 2016: One-step Excel data import (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-151; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1163 — Data selection and filtering (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data analyst, I want to choose tables/queries and select/filter the columns imported, so that only relevant fields become linkable.

### Rationale

Source shaping happens at link time to keep diagrams lean.

### AcceptanceCriteria

```text
Given a connected database with many columns
When the author deselects unneeded columns
Then only selected columns appear in the External Data grid and link options.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data selection and filtering (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-163; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1166 — Manual row linking (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data analyst, I want to drag a data row onto a shape to link it (one row per shape per source) and see link status icons in the grid, so that exceptions are handled by hand.

### Rationale

Row-to-shape dragging with visible link state covers what AutoLink misses.

### AcceptanceCriteria

```text
Given a row in the External Data window
When the analyst drags it onto a shape
Then the row's columns populate the shape's linked data and the row shows as linked.
```

### Description

Clean-room URS for Microsoft Visio 2016: Manual row linking (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-166; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1172 — Shape creation from data rows (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data analyst, I want to select a shape and drag data rows onto empty page space to create linked copies of that shape, so that data-driven diagrams are generated by drag.

### Rationale

Row-to-page drag instantiates copies of the selected master, each linked to its row.

### AcceptanceCriteria

```text
Given a master selected and 10 rows in the grid
When the analyst drags the rows to empty canvas
Then 10 linked instances are placed, each carrying its row's data.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape creation from data rows (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-172; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1178 — AutoLink (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DATA | Data Linking | TAG-DI | bret |

### Statement

As a data analyst, I want AutoLink to match rows to shapes automatically by comparing a chosen column against shape text or a shape data field, so that bulk linking is automatic.

### Rationale

AutoLink removes per-shape manual linking when a natural key exists.

### AcceptanceCriteria

```text
Given unlinked shapes whose text matches a data column
When the author runs AutoLink on that column
Then matching rows link to their shapes in one pass.
```

### Description

Clean-room URS for Microsoft Visio 2016: AutoLink (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-178; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-022

### URS-1072 — Report definitions (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Reports | TAG-DI | bret |

### Statement

As a data analyst, I want to define reports that select shapes (all, by type, by layer) and choose data fields/columns, saved as reusable definitions in the drawing, so that inventory extractions are repeatable.

### Rationale

Report definitions capture selection + field projections for shape data.

### AcceptanceCriteria

```text
Given a drawing with inventoried shapes
When the author defines a report over all shapes' selected fields
Then the definition is stored and re-runnable.
```

### Description

Clean-room URS for Microsoft Visio 2016: Report definitions (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-072; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-024

### URS-1073 — Report output destinations (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Reports | TAG-DI | bret |

### Statement

As a data analyst, I want to run reports to Excel, HTML and XML destinations (with formatting options), so that shape data lands in analysis and publication channels.

### Rationale

Report execution materializes current data to the chosen format.

### AcceptanceCriteria

```text
Given a saved definition
When the author runs it to Excel
Then a workbook is produced containing the selected shapes' field values.
```

### Description

Clean-room URS for Microsoft Visio 2016: Report output destinations (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-073; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-024

### URS-1181 — Organization Chart Wizard data import

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | DATA | Organization Charts | TAG-DI | bret |

### Statement

As an HR user, I want the Organization Chart Wizard to generate charts from Excel worksheets, Exchange directories or text files with column mapping (name, reports-to, custom display fields), so that charts are data-driven and refreshable.

### Rationale

The wizard reads structured people data and lays out the hierarchy automatically.

### AcceptanceCriteria

```text
Given an Excel sheet mapping Name and Reports_To
When the author runs the wizard choosing those columns
Then a complete org chart is generated with chosen fields shown on shapes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Organization Chart Wizard data import. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-181; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1183 — Organization Chart Wizard options

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | DATA | Organization Charts | TAG-DI | bret |

### Statement

As an HR user, I want wizard options for shape display fields, photo import, spacing/style and automatic splitting of large organizations across hyperlinked pages, so that generated charts are presentation-ready.

### Rationale

Wizard options control presentation and pagination of large hierarchies.

### AcceptanceCriteria

```text
Given a 200-person organization
When the author enables sub-page splitting and photo import
Then the chart splits into linked pages at chosen levels with photos on shapes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Organization Chart Wizard options. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-183; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1184 — Org chart shape data sync

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DATA | Organization Charts | TAG-DI | bret |

### Statement

As an HR user, I want org chart shapes carrying custom data columns from the wizard, editable via Shape Data and re-shown via 'show/hide fields on shapes', so that charts double as data views.

### Rationale

Imported columns become shape data with display control.

### AcceptanceCriteria

```text
Given shapes generated with phone columns
When the author toggles field visibility
Then labels add/remove the chosen fields across the chart.
```

### Description

Clean-room URS for Microsoft Visio 2016: Org chart shape data sync. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-184; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1176 — Website mapping (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | DATA | Software and Database Modeling | TAG-DI | bret |

### Statement

As a web analyst, I want the Website Map template to import a site by crawling it into pages/links with error/link status, so that site structure is documented automatically.

### Rationale

The site-mapping wizard crawls and lays out discovered structure.

### AcceptanceCriteria

```text
Given a reachable site
When the author runs the website map import
Then discovered pages and hyperlink structure appear as a navigable diagram with link status.
```

### Description

Clean-room URS for Microsoft Visio 2016: Website mapping (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-176; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

## Domain VISUALIZATION

### URS-1037 — Data graphics and legends (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As an operations analyst, I want data graphics that visualize shape data as icons, data bars, color-by-value and text callouts, plus an automatic legend, so that data status is readable directly on the diagram.

### Rationale

Data Graphics are Professional's conditional-formatting layer over shape data; legends explain the graphical encoding.

### AcceptanceCriteria

```text
Given shapes carry linked data
When the author applies a data graphic with icon sets/data bars/color rules and inserts a legend
Then each shape displays its data visually and the legend decodes the graphics.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data graphics and legends (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-037; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1059 — Data graphic no-data handling (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As a diagram author, I want control over what data graphics show for shapes without matching data (default item visibility), so that unlinked shapes do not render misleading markers.

### Rationale

No-data behavior prevents false status readings.

### AcceptanceCriteria

```text
Given a graphic applied page-wide
When a shape lacks the referenced field
Then the shape shows the configured no-data presentation instead of an item.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data graphic no-data handling (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-059; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1107 — Data graphic application (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As an operations analyst, I want to apply a data graphic (built-in or custom) to a selection, a page or all pages, so that data becomes visible on shapes at chosen scope.

### Rationale

Data graphics are the presentation layer over linked/stored shape data.

### AcceptanceCriteria

```text
Given shapes with data
When the author applies a data graphic to the page
Then every data-bearing shape on it displays the graphic's items.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data graphic application (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-107; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1119 — Text callout items (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As an operations analyst, I want text callout graphic items that display a chosen data field (with label, value format and style), so that key values read directly on the shape.

### Rationale

Text callouts are the simplest data graphic item type.

### AcceptanceCriteria

```text
Given a shape with linked data
When the author adds a text callout for a field
Then the value renders in the callout and updates on refresh.
```

### Description

Clean-room URS for Microsoft Visio 2016: Text callout items (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-119; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1131 — Data bar items (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As an operations analyst, I want data bar items (progress bars and meters) with configurable min/max and labels, so that quantitative fields display proportionally.

### Rationale

Data bars visualize numeric ranges on the shape.

### AcceptanceCriteria

```text
Given a numeric field 0-100
When the author applies a data bar with min 0 max 100
Then the bar fills proportionally to the value.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data bar items (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-131; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1143 — Icon set items (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As an operations analyst, I want icon set items choosing an icon by value rules (ranges/conditions per icon), so that status reads at a glance.

### Rationale

Icon-by-rule is the conditional status encoding.

### AcceptanceCriteria

```text
Given a status field with ranges
When the author configures icons (red ≤ 25, yellow ≤ 75, green > 75)
Then each shape shows the icon its value falls in.
```

### Description

Clean-room URS for Microsoft Visio 2016: Icon set items (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-143; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1155 — Color by value items (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As an operations analyst, I want color-by-value items assigning fill/text colors to discrete values or ranges, so that categorical data color-codes the diagram.

### Rationale

Color assignments map data values to fill colors.

### AcceptanceCriteria

```text
Given a categorical field
When the author assigns colors per value
Then shapes fill with their category's color.
```

### Description

Clean-room URS for Microsoft Visio 2016: Color by value items (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-155; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1167 — Data graphic editing and item placement (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As a diagram author, I want to create/edit data graphics composed of multiple items, each positioned at a chosen location around/on the shape (with callout style control), so that composite visualizations are readable.

### Rationale

Graphics compose multiple items with per-item geometry control.

### AcceptanceCriteria

```text
Given an applied data graphic
When the author adds an icon at top-right and a text callout below
Then both render at their assigned positions without overlap.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data graphic editing and item placement (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-167; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

### URS-1171 — Data graphic legend (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | VISUALIZATION | Data Visualization | TAG-DI | bret |

### Statement

As a diagram reader, I want an auto-generated legend decoding icon sets and color-by-value assignments, so that graphical encoding is self-explanatory.

### Rationale

Legends accompany data graphics for interpretability.

### AcceptanceCriteria

```text
Given shapes with icon/color graphics
When the author inserts a legend
Then the legend lists the icons/colors and their value ranges, updating with edits.
```

### Description

Clean-room URS for Microsoft Visio 2016: Data graphic legend (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-171; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-023

## Domain COLLAB

### URS-1168 — SharePoint workflow authoring and export (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | COLLAB | Process Modeling | TAG-DI | bret |

### Statement

As a SharePoint developer, I want a SharePoint Workflow template with validation and export of the workflow to SharePoint Designer, so that workflow logic is designed visually and handed off executable.

### Rationale

The Visio-to-SharePoint-Designer round trip (2013-generation workflows) is a Professional capability.

### AcceptanceCriteria

```text
Given a validated workflow diagram
When the author exports it for SharePoint Designer
Then the workflow opens there for publishing with stages/steps mapped.
```

### Description

Clean-room URS for Microsoft Visio 2016: SharePoint workflow authoring and export (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-168; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1027 — Embedding diagrams in Office documents

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | COLLAB | Collaboration and Sharing | TAG-DI | bret |

### Statement

As an Office user, I want to embed Visio diagrams in Word, PowerPoint and Excel documents with full fidelity, so that diagrams appear inside reports and presentations.

### Rationale

Visio is part of the Office 2016 suite and shares its interface, themes and embedding behavior across applications.

### AcceptanceCriteria

```text
Given Visio 2016 and an Office document
When the author embeds or pastes a diagram
Then the diagram renders at full fidelity inside the Office application.
```

### Description

Clean-room URS for Microsoft Visio 2016: Embedding diagrams in Office documents. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-027; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1031 — Comments and review

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | COLLAB | Collaboration and Sharing | TAG-DI | bret |

### Statement

As a reviewer, I want to attach comments to shapes and pages, so that feedback is anchored to the exact element it concerns.

### Rationale

Shape-level comments (introduced in the Visio 2013 generation) support review workflows in both editions.

### AcceptanceCriteria

```text
Given a diagram is open
When a reviewer adds a comment to a shape or page
Then the comment is stored in the file with author identity and is visible to subsequent editors.
```

### Description

Clean-room URS for Microsoft Visio 2016: Comments and review. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-031; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1035 — SharePoint publishing and browser viewing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | COLLAB | Collaboration and Sharing | TAG-DI | bret |

### Statement

As a diagram publisher, I want to publish diagrams to SharePoint so that stakeholders without Visio can view them in the browser via Visio Services, so that consumption requires no license.

### Rationale

Visio Services on SharePoint renders .vsdx diagrams in the browser, including data-connected diagrams (with refresh on the server), for read-only consumers.

### AcceptanceCriteria

```text
Given a published diagram on SharePoint with Visio Services
When a stakeholder opens it in a browser
Then the diagram renders without a Visio installation and any connected data refreshes per configuration.
```

### Description

Clean-room URS for Microsoft Visio 2016: SharePoint publishing and browser viewing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-035; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1203 — Shape comments

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | COLLAB | Collaboration and Sharing | TAG-DI | bret |

### Statement

As a reviewer, I want to add comments to specific shapes and pages with author identity, show/hide all comments, and resolve by deletion, so that review feedback is anchored and auditable in the file.

### Rationale

Shape-anchored comments (2013 generation onward) support multi-author review rounds.

### AcceptanceCriteria

```text
Given a shape under review
When a reviewer adds a comment
Then it is stored with author and date, indicated on the shape, and listed until deleted.
```

### Description

Clean-room URS for Microsoft Visio 2016: Shape comments. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-203; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-008

### URS-1206 — SharePoint/Visio Services publishing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | COLLAB | Collaboration and Sharing | TAG-DI | bret |

### Statement

As a site owner, I want to publish .vsdx drawings to SharePoint where Visio Services renders them read-only in the browser (data-connected diagrams refreshing server-side), so that consumers need no Visio license.

### Rationale

Visio Services browser rendering is the server-side consumption path for the 2016 generation.

### AcceptanceCriteria

```text
Given a published diagram (data-connected) on SharePoint with Visio Services
When a browser user opens it
Then the diagram renders without Visio installed and data refreshes per configuration.
```

### Description

Clean-room URS for Microsoft Visio 2016: SharePoint/Visio Services publishing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-206; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1208 — Send as email

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | COLLAB | Collaboration and Sharing | TAG-DI | bret |

### Statement

As a diagram author, I want Share→Email commands sending the drawing as attachment, PDF or XPS, so that distribution is one action.

### Rationale

Office-convention share-to-email integration.

### AcceptanceCriteria

```text
Given an open drawing
When the author sends it as PDF via email
Then a mail message opens with the PDF attached.
```

### Description

Clean-room URS for Microsoft Visio 2016: Send as email. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-208; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

## Domain OUTPUT

### URS-1023 — File formats, export and printing

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

As a diagram owner, I want the Visio 2013+ XML format family (.vsdx/.vssx/.vstx and macro-enabled .vsdm/.vssm/.vstm), opening/saving of legacy .vsd binaries, export to PDF/XPS/SVG and image formats, and scaled/tiled printing, so that diagrams interoperate widely.

### Rationale

The OPC/XML format family became default in the Visio 2013 generation and carries into 2016; export and print settings (adjust to fit, tiled) cover distribution.

### AcceptanceCriteria

```text
Given a diagram is saved
When the author saves as .vsdx (or opens a legacy .vsd) and exports to PDF/SVG/PNG or prints with scaling
Then round-trip fidelity is preserved in Visio formats and output matches the chosen format/print scale.
```

### Description

Clean-room URS for Microsoft Visio 2016: File formats, export and printing. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-023; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1198 — Print preview

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

As a diagram owner, I want print preview with page navigation, so that output is verified before paper/PDF.

### Rationale

Standard preview-before-print.

### AcceptanceCriteria

```text
Given a drawing
When the author opens Print Preview
Then paginated output is shown per the current print scaling.
```

### Description

Clean-room URS for Microsoft Visio 2016: Print preview. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-198; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1200 — Copy as picture

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

As a diagram author, I want Copy as Picture with appearance (screen/print) and resolution/quality choices for selections, so that diagram excerpts are embedded elsewhere at controlled fidelity.

### Rationale

Picture-copy options control raster quality vs. file size when pasting.

### AcceptanceCriteria

```text
Given a selection
When the author copies as picture at print quality and pastes into PowerPoint
Then the excerpt renders at print resolution.
```

### Description

Clean-room URS for Microsoft Visio 2016: Copy as picture. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-200; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-019

### URS-1205 — Print tiling and alignment

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

As a large-format author, I want multi-sheet tiling with overlap and corner crop/alignment marks, so that big drawings assemble from standard paper.

### Rationale

Tiled printing with alignment marks enables poster-size assembly.

### AcceptanceCriteria

```text
Given a wall-size drawing
When the author prints across 3x2 sheets with overlap
Then sheets print with alignment marks to reassemble accurately.
```

### Description

Clean-room URS for Microsoft Visio 2016: Print tiling and alignment. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-205; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1210 — Print headers and footers

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

As a document controller, I want per-print headers/footers with margin positions, and text including fields (title, page number, date, file name), so that printed output carries traceability context.

### Rationale

Header/footer fields mirror standard Office print conventions.

### AcceptanceCriteria

```text
Given a multi-page drawing
When the author sets a footer with 'Page &P of &N — &d'
Then each printed sheet shows the corresponding page and date.
```

### Description

Clean-room URS for Microsoft Visio 2016: Print headers and footers. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-210; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1215 — Print setup and scaling

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | OUTPUT | Output and Printing | TAG-DI | bret |

### Statement

As a diagram owner, I want print control — printer/page-range selection, copies, and scaling (fit to 1 sheet or N wide/tall, or percentage zoom) — so that oversized diagrams print predictably.

### Rationale

Print scaling to fit sheets is the everyday output path for large drawings.

### AcceptanceCriteria

```text
Given a diagram larger than one sheet
When the author prints with 'fit to 1 sheet'
Then output scales proportionally onto a single sheet.
```

### Description

Clean-room URS for Microsoft Visio 2016: Print setup and scaling. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-215; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-027

### URS-1220 — Interactive HTML export

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | OUTPUT | Output and Printing | TAG-IFACE | bret |

### Statement

As a diagram publisher, I want to export a multi-page drawing as a self-contained HTML file with working shape hyperlinks and page navigation, so that reviewers can browse the diagram in any browser without DiagramCraft installed.

### Rationale

draw.io's HTML export and viewer links deliver share-anywhere output with working links and navigation; Visio's Save as Web Page was retired after 2010. Existing output requirements cover SVG/images (URS-1050), PDF (URS-1135), XPS (URS-1147) and SharePoint browser viewing (URS-1035/1206) — not standalone HTML.

### AcceptanceCriteria

```text
Given a saved multi-page document with shape and page hyperlinks, When the author exports to HTML, Then a single self-contained file presents all pages with navigation controls and clickable hyperlinks, with no network dependency and no diagram data stored server-side.
```

### Description

Users can export a diagram as an interactive HTML page that preserves structure and navigation.

### URS-1221 — PowerPoint (.pptx) export

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | OUTPUT | Output and Printing | TAG-IFACE | bret |

### Statement

As a presenter, I want to export a drawing to a PowerPoint (.pptx) file with one slide per page at a chosen resolution, so that diagrams slot into existing slide decks without copy-paste.

### Rationale

ConceptDraw DIAGRAM lists PowerPoint among its export targets. The pack covers embedding diagrams into Office documents (URS-1027) and copy-as-picture into PowerPoint (URS-1200) — generating a .pptx presentation file is a distinct output format with no requirement.

### AcceptanceCriteria

```text
Given a multi-page document, When the author exports to .pptx, Then each page becomes one slide sized to the page setup containing the page rendered at the chosen resolution (vector where supported), and the file opens in PowerPoint and LibreOffice Impress.
```

### Description

Users can export diagram pages as PowerPoint (.pptx) slides.

## Domain SECURITY

### URS-1030 — Information Rights Management (new in 2016)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | SECURITY | Security and Compliance | TAG-DI | bret |

### Statement

As a security-conscious owner, I want Information Rights Management protection for Visio files (online and offline), so that sensitive diagrams restrict access by policy even after distribution.

### Rationale

IRM protection for Visio files was added in 2016, enforcing usage restrictions persistently per Microsoft's version comparison.

### AcceptanceCriteria

```text
Given a diagram containing sensitive content
When the owner applies IRM permissions
Then recipients are restricted (view/edit/print/expire) online and offline even when the file is redistributed.
```

### Description

Clean-room URS for Microsoft Visio 2016: Information Rights Management (new in 2016). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-030; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1194 — Macro security

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SECURITY | Security and Compliance | TAG-DI | bret |

### Statement

As an IT administrator, I want macro security levels (disable all, disable with notification, trust digitally signed only) plus distinct macro-enabled file types, so that macro-borne risk is controlled.

### Rationale

Macro-bearing .vsdm/.vssm/.vstm files are gated by Trust Center policy.

### AcceptanceCriteria

```text
Given macro security set to notify
When a user opens a .vsdm with macros
Then the user is warned and macros stay disabled until explicitly enabled.
```

### Description

Clean-room URS for Microsoft Visio 2016: Macro security. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-194; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-029

### URS-1195 — Trusted locations and publishers

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SECURITY | Security and Compliance | TAG-DI | bret |

### Statement

As an IT administrator, I want Trust Center configuration of trusted locations (folders opened without gates) and trusted publishers (signature-based macro trust), so that legitimate workflows are not blocked.

### Rationale

Standard Office trust infrastructure.

### AcceptanceCriteria

```text
Given a folder marked trusted
When drawings in it are opened
Then Protected View and macro prompts are bypassed.
```

### Description

Clean-room URS for Microsoft Visio 2016: Trusted locations and publishers. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-195; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-029

### URS-1199 — Protected View

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SECURITY | Security and Compliance | TAG-DI | bret |

### Statement

As a user, I want files originating from the internet/unsafe zones to open in read-only Protected View until Enable Editing is chosen, so that potentially unsafe content cannot execute on open.

### Rationale

Standard Office protected-view gating.

### AcceptanceCriteria

```text
Given a diagram downloaded from the web
When the user opens it
Then it opens read-only with an Enable Editing gate.
```

### Description

Clean-room URS for Microsoft Visio 2016: Protected View. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-199; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1202 — IRM offline enforcement

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | SECURITY | Security and Compliance | TAG-DI | bret |

### Statement

As a content owner, I want IRM permissions enforced online and offline (credentials cached per policy), so that protection survives disconnected use.

### Rationale

2016's IRM support is persistent rather than connection-dependent.

### AcceptanceCriteria

```text
Given an IRM-restricted file on an offline machine with cached credentials
When the user attempts to open it
Then the same restrictions apply as online.
```

### Description

Clean-room URS for Microsoft Visio 2016: IRM offline enforcement. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-202; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

### URS-1211 — IRM permission application

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | SECURITY | Security and Compliance | TAG-DI | bret |

### Statement

As a content owner, I want to apply Information Rights Management to Visio files granting restricted permissions (read/change, print, expiry) per user/group, so that sensitive diagrams stay controlled after distribution (added in 2016).

### Rationale

IRM was the headline 2016 security addition for Visio files.

### AcceptanceCriteria

```text
Given a diagram with sensitive content
When the owner applies IRM granting read-only without print
Then other users can view but not print or edit the file.
```

### Description

Clean-room URS for Microsoft Visio 2016: IRM permission application. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-211; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-032

## Domain EXTENSIBILITY

### URS-002 — Host real Visio add-ins

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| deprecated | high | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

As a Visio add-in user, I want my existing add-ins — GraphVizio first — to load and run inside DiagramCraft, so that my installed toolchain keeps working on Linux.

### Rationale

Add-ins are the deepest part of the Visio ecosystem lock-in: hosting the real binaries rather than reimplementing them preserves user investment (extends legacy URS-015; reference target GraphVizio, feasibility-gated per build plan M8).

### AcceptanceCriteria

```text
Given a real Visio add-in (GraphVizio from Sample/graphvisio)
When it is loaded into DiagramCraft
Then it runs against the automation object model and performs its function without modification
```

### Description

Load and run real Visio add-in binaries against a cleanroom automation object model over dc-core. Reference target: GraphVizio (Sample/graphvisio). Feasibility-gated: build plan M8.

**Trace:** satisfies FS-030

### URS-003 — Import and render d2, DOT and Mermaid diagrams via plugins

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| deprecated | low | EXTENSIBILITY | Extensibility and Automation | TAG-IFACE | bret |

### Statement

As a diagram author using text-based tools, I want d2, Graphviz DOT and Mermaid sources rendered as DiagramCraft diagrams with configurable shape mapping, so that I can adopt DiagramCraft without leaving my toolchain.

### Rationale

Text-based diagram ecosystems are large and largely Unix-native; rendering them via plugins (not core, owner direction 2026-10-16) broadens adoption while keeping the core focused on VSDX fidelity.

### AcceptanceCriteria

```text
Given a d2, Graphviz DOT or Mermaid source
When it is imported through the corresponding language plugin
Then a diagram is rendered whose node and edge shapes follow the configured mapping to masters/stencil shapes
```

### Description

Plugin-scope import-renderers for d2, Graphviz DOT and Mermaid with configurable mapping of language node/edge types to masters/stencil shapes. Build plan M9.

**Trace:** satisfies FS-031

### URS-1015 — Extensibility: ShapeSheet, macros and add-ins

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

As a power user or developer, I want the ShapeSheet formula system, VBA macro recording/editing and a COM automation/add-in API, so that custom shapes and automated workflows extend the product.

### Rationale

Every shape is backed by an editable ShapeSheet; macro-enabled formats (.vsdm family) and the object model allow programmatic control.

### AcceptanceCriteria

```text
Given Visio 2016
When the developer edits a ShapeSheet formula, records/runs VBA, or drives Visio via COM
Then shape behavior changes accordingly, macros persist in macro-enabled formats, and automation executes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Extensibility: ShapeSheet, macros and add-ins. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-015; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-013

### URS-1192 — Add-in loading and management

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

As an IT administrator, I want COM add-ins (and solutions) loadable with per-add-in enable/disable and load-behavior control in Options, so that extensions integrate and troubleshoot cleanly.

### Rationale

Add-in management is the supported extension hosting mechanism.

### AcceptanceCriteria

```text
Given an installed add-in
When the user disables it in Options
Then it stops loading on startup and the UI reflects the state.
```

### Description

Clean-room URS for Microsoft Visio 2016: Add-in loading and management. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-192; migrated as an individual item, not consolidated.]

**Trace:** verified-by PQ-002 · satisfies FS-030

### URS-1197 — VBA macro support

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

As an automator, I want to record, edit, run and organize VBA macros stored in macro-enabled documents (.vsdm/.vstm/.vssm), so that repetitive drawing tasks are automated.

### Rationale

VBA with the macro recorder (where supported) and IDE automates document tasks.

### AcceptanceCriteria

```text
Given a task performed while recording
When the recorded macro is replayed on another document
Then the same operations execute programmatically.
```

### Description

Clean-room URS for Microsoft Visio 2016: VBA macro support. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-197; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-029

### URS-1204 — COM automation object model

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

As a developer, I want a scriptable/programmable COM object model over documents, pages, shapes, cells and events (with before/after notification), so that Visio is embeddable in enterprise automation.

### Rationale

The automation API exposes the full document model with event sinking.

### AcceptanceCriteria

```text
Given an external COM client
When code iterates pages/shapes and subscribes to ShapeAdded
Then structure is read/modified and events fire on changes.
```

### Description

Clean-room URS for Microsoft Visio 2016: COM automation object model. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-204; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-030

### URS-1213 — Custom stencils as solution packaging

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | EXTENSIBILITY | Extensibility and Automation | TAG-DI | bret |

### Statement

As a solution developer, I want templates bundling stencils, styles, macros and document settings that install into the Templates hierarchy, so that solutions ship as first-class 'new from template' experiences.

### Rationale

Solution packaging via template + stencil (+VBA) is the classic Visio ISV distribution model.

### AcceptanceCriteria

```text
Given a solution template installed under My Templates
When a user creates a new drawing from it
Then stencils, macros and defaults arrive configured together.
```

### Description

Clean-room URS for Microsoft Visio 2016: Custom stencils as solution packaging. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-213; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-010

## Domain CONTENT

### URS-1018 — Flowchart authoring

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CONTENT | Process Modeling | TAG-DI | bret |

### Statement

As a process analyst, I want to author basic and workflow flowcharts from dedicated stencils, so that processes are documented with standard flowchart symbology.

### Rationale

Flowcharts are Visio's defining use case; Standard includes the flowchart templates and shapes every edition is built around.

### AcceptanceCriteria

```text
Given a flowchart template is opened
When the author connects standard flowchart shapes into a process
Then the resulting diagram uses conventional symbology and is saved/reopened without loss.
```

### Description

Clean-room URS for Microsoft Visio 2016: Flowchart authoring. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-018; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1036 — BPMN 2.0 diagramming (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CONTENT | Process Modeling | TAG-DI | bret |

### Statement

As a business process analyst, I want BPMN 2.0 stencils and shapes, so that processes are documented in the OMG Business Process Model and Notation standard.

### Rationale

BPMN 2.0 support (introduced in the Visio 2013 generation) ships with Professional for standards-compliant process documentation.

### AcceptanceCriteria

```text
Given Visio Professional 2016
When the author opens the BPMN template and composes a process
Then BPMN 2.0 elements (events, activities, gateways, pools) are available for compliant modeling.
```

### Description

Clean-room URS for Microsoft Visio 2016: BPMN 2.0 diagramming (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-036; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1060 — IDEF0 and SDL process notations (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CONTENT | Process Modeling | TAG-DI | bret |

### Statement

As a systems engineer, I want IDEF0 function modeling and SDL (Specification and Description Language) templates, so that formal analysis notations are supported.

### Rationale

Professional retains these formal process-notation templates.

### AcceptanceCriteria

```text
Given the IDEF0 template
When the author builds functions with ICOM arrows
Then the diagram follows IDEF0 semantics.
```

### Description

Clean-room URS for Microsoft Visio 2016: IDEF0 and SDL process notations (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-060; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1132 — Subprocess creation (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Process Modeling | TAG-DI | bret |

### Statement

As a process analyst, I want to create a subprocess from a selection (moves steps to a linked child page behind a single shape) and to collapse/expand existing subprocesses, so that detail is layered.

### Rationale

Subprocess is one of Professional's three added diagram capabilities.

### AcceptanceCriteria

```text
Given a selection of process steps
When the author creates a subprocess from selection
Then a single subprocess shape replaces them, hyperlinked to the new child page containing the steps.
```

### Description

Clean-room URS for Microsoft Visio 2016: Subprocess creation (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-132; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1156 — BPMN template and stencil (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CONTENT | Process Modeling | TAG-DI | bret |

### Statement

As a process analyst, I want a BPMN 2.0 template with the full element stencil (events, activities, gateways, pools/lanes, artifacts), so that processes are modeled in OMG BPMN 2.0 notation.

### Rationale

Professional ships the BPMN 2.0 shape set (introduced in the 2013 generation).

### AcceptanceCriteria

```text
Given the BPMN template
When the author composes start event, task, gateway and pool elements
Then the diagram uses standard BPMN 2.0 symbology.
```

### Description

Clean-room URS for Microsoft Visio 2016: BPMN template and stencil (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-156; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-025

### URS-1190 — Basic flowcharting

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CONTENT | Process Modeling | TAG-DI | bret |

### Statement

As a process analyst, I want the Basic Flowchart template with standard symbology shapes (terminator, process, decision, document, data, connector, off-page reference), so that processes are documented conventionally.

### Rationale

The flagship Standard diagram type; its shapes are the vocabulary of process mapping.

### AcceptanceCriteria

```text
Given the Basic Flowchart template
When the author composes a start, decisions and terminators
Then the diagram follows conventional flowchart symbology and off-page connectors link pages.
```

### Description

Clean-room URS for Microsoft Visio 2016: Basic flowcharting. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-190; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-003

### URS-1024 — Organization charts and Org Chart Wizard

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CONTENT | Organization Charts | TAG-DI | bret |

### Statement

As an HR or org designer, I want organization charts drawn manually or generated by the Organization Chart Wizard from Excel/Exchange data with photo import, so that reporting structures are produced quickly and stay data-driven.

### Rationale

The Org Chart Wizard reads employee data sources and lays out the hierarchy automatically, including pictures.

### AcceptanceCriteria

```text
Given an Excel/Exchange data source with reporting relationships
When the author runs the Organization Chart Wizard and maps columns (and a photo field)
Then an org chart is generated with placement options, photos and data-driven reporting lines.
```

### Description

Clean-room URS for Microsoft Visio 2016: Organization charts and Org Chart Wizard. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-024; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1179 — Organization chart manual authoring

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Organization Charts | TAG-DI | bret |

### Statement

As an HR user, I want manual org-chart authoring with executive/manager/position/assistant shapes, dynamic (one-to-many) connectors and layout commands (horizontal/vertical/staggered arrangements), so that org structures are drawn by hand when needed.

### Rationale

Org chart shapes carry hierarchy semantics (one drop re-arranges subordinates).

### AcceptanceCriteria

```text
Given an executive shape
When the author drops three manager shapes beneath it
Then they arrange automatically and re-layout on changes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Organization chart manual authoring. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-179; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1017 — Detailed network, datacenter and rack diagrams (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Network Diagrams | TAG-DI | bret |

### Statement

As a datacenter engineer, I want detailed network and rack diagram templates with manufacturer shape sets, so that datacenter and rack-level infrastructure can be documented accurately.

### Rationale

Professional's additional templates cover detailed networks, datacenters and rack units beyond Standard's basic set.

### AcceptanceCriteria

```text
Given Visio Professional 2016
When the author opens the detailed network/rack templates
Then rack and device shapes are available to document the datacenter layout.
```

### Description

Clean-room URS for Microsoft Visio 2016: Detailed network, datacenter and rack diagrams (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-017; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1025 — Basic network diagrams

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Network Diagrams | TAG-DI | bret |

### Statement

As an IT administrator, I want basic network diagram templates and shapes (servers, clients, printers, links), so that network topology can be documented.

### Rationale

Standard edition ships the basic network shapes; Professional extends to detailed/rack diagrams.

### AcceptanceCriteria

```text
Given the Basic Network Diagram template
When the author places and connects network shapes
Then a network topology diagram is produced and editable.
```

### Description

Clean-room URS for Microsoft Visio 2016: Basic network diagrams. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-025; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1174 — Rack diagramming (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Network Diagrams | TAG-DI | bret |

### Statement

As a datacenter engineer, I want rack diagram templates where rack units and equipment snap to U-space with sizes honored, so that physical installations are planned accurately.

### Rationale

Rack shapes dimension in rack units and fit-check against the rack geometry.

### AcceptanceCriteria

```text
Given a 42U rack shape
When the author drops equipment shapes inside
Then they occupy the correct number of rack units in order.
```

### Description

Clean-room URS for Microsoft Visio 2016: Rack diagramming (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-174; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1180 — Detailed network and datacenter diagramming (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Network Diagrams | TAG-DI | bret |

### Statement

As a network engineer, I want detailed network diagram shapes (full device taxonomy, configurable port-level detail) and datacenter layouts beyond Standard's basic set, so that production infrastructure is documented.

### Rationale

Professional extends network documentation depth versus Standard's basic shapes.

### AcceptanceCriteria

```text
Given the detailed network template
When the author documents a topology
Then the richer Professional shape set is available.
```

### Description

Clean-room URS for Microsoft Visio 2016: Detailed network and datacenter diagramming (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-180; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1182 — Basic network diagramming (Standard)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Network Diagrams | TAG-DI | bret |

### Statement

As an IT administrator, I want the Basic Network Diagram template with common topology shapes (servers, clients, printers, switches, links) and Ethernet-style connector shapes, so that network overviews are documented.

### Rationale

Standard's network coverage addresses overview topologies (detailed sets are Professional).

### AcceptanceCriteria

```text
Given the basic network template
When the author documents a small topology
Then devices link with network connectors and the diagram saves/reopens cleanly.
```

### Description

Clean-room URS for Microsoft Visio 2016: Basic network diagramming (Standard). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-182; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1013 — Calendars, timelines and schedules

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CONTENT | Schedule Diagrams | TAG-DI | bret |

### Statement

As a project planner, I want calendar, timeline and schedule diagram templates, so that project and event timelines can be visualized.

### Rationale

Standard includes calendar and timeline templates with milestone/task shapes driven by date shape data.

### AcceptanceCriteria

```text
Given a timeline template
When the author adds intervals and milestones with dates
Then timeline shapes render against the date scale automatically.
```

### Description

Clean-room URS for Microsoft Visio 2016: Calendars, timelines and schedules. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-013; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1186 — Timeline diagrams

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Schedule Diagrams | TAG-DI | bret |

### Statement

As a project planner, I want timeline diagrams with configurable interval/format (choose start/end and scale), milestone, interval and 'today' marker shapes driven by date shape data, so that project schedules are visualized.

### Rationale

Timeline shapes are date-driven and re-scale when the span or format changes.

### AcceptanceCriteria

```text
Given a timeline spanning a quarter
When the author adds milestones with dates and changes the scale
Then milestones re-position to their dates on the new scale.
```

### Description

Clean-room URS for Microsoft Visio 2016: Timeline diagrams. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-186; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1188 — Calendar diagrams

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CONTENT | Schedule Diagrams | TAG-DI | bret |

### Statement

As a coordinator, I want calendar templates (day/week/month) with appointment/event shapes that snap to date cells and carry time data, so that schedules are visualized.

### Rationale

Calendar shapes are date-aware and align to the calendar grid.

### AcceptanceCriteria

```text
Given a month calendar
When the author places an appointment on the 14th
Then it snaps to that date cell and displays its label.
```

### Description

Clean-room URS for Microsoft Visio 2016: Calendar diagrams. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-188; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1028 — Block and perspective block diagrams

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CONTENT | Conceptual Diagrams | TAG-DI | bret |

### Statement

As a business analyst, I want block and 3D perspective block diagram shapes, so that high-level concepts and structures can be sketched without formal notation.

### Rationale

Block diagrams are the general-purpose diagram type for conceptual sketches in Standard.

### AcceptanceCriteria

```text
Given a block diagram template
When the author combines 2D/3D block shapes
Then conceptual diagrams are produced and formatted like any other drawing.
```

### Description

Clean-room URS for Microsoft Visio 2016: Block and perspective block diagrams. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-028; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1191 — Block diagrams

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CONTENT | Conceptual Diagrams | TAG-DI | bret |

### Statement

As a business analyst, I want block diagram shapes (2D blocks, 3D/perspective blocks, raised and shadowed variants) with one-dimensional connectors, so that conceptual structures are sketched quickly.

### Rationale

General-purpose conceptual diagramming is the everyman Standard template.

### AcceptanceCriteria

```text
Given a block diagram
When the author stacks 3D blocks
Then the perspective renders consistently and connects with block arrows.
```

### Description

Clean-room URS for Microsoft Visio 2016: Block diagrams. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-191; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1193 — Marketing/idea shapes

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | low | CONTENT | Conceptual Diagrams | TAG-DI | bret |

### Statement

As a business user, I want general-purpose library shapes for charts and graphics (arrows, banners, accents, frames, clip-art-style shapes), so that business visuals and posters are composed.

### Rationale

The charts-and-graphing shape library supports lightweight business graphics.

### AcceptanceCriteria

```text
Given the marketing shapes stencil
When the author composes a banner with accents
Then the elements render and format like standard shapes.
```

### Description

Clean-room URS for Microsoft Visio 2016: Marketing/idea shapes. [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-193; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1029 — Software and database diagrams (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | high | CONTENT | Software and Database Modeling | TAG-DI | bret |

### Statement

As a software architect, I want UML and database model diagrams (including crow's-foot ER notation and website maps), so that software designs are documented in industry-standard notations.

### Rationale

Professional adds software/database diagramming beyond Standard's set: UML model diagrams, database model diagrams and website mapping.

### AcceptanceCriteria

```text
Given Visio Professional 2016
When the author opens the software/database template category
Then UML and database model diagrams (ER, crow's foot) can be authored, which Standard cannot open for editing.
```

### Description

Clean-room URS for Microsoft Visio 2016: Software and database diagrams (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-029; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1169 — UML static structure modeling (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Software and Database Modeling | TAG-DI | bret |

### Statement

As a software architect, I want UML static-structure diagramming (class/object/component/deployment diagrams with model explorer-managed elements, attributes, operations and typed relationships), so that software structure is documented in UML 2.x.

### Rationale

The UML Model Diagram template carries the static UML diagram types.

### AcceptanceCriteria

```text
Given the UML model diagram
When the author defines classes with attributes/operations and draws associations
Then the model explorer lists elements and the diagram renders UML 2.x notation.
```

### Description

Clean-room URS for Microsoft Visio 2016: UML static structure modeling (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-169; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1175 — UML behavioral modeling (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Software and Database Modeling | TAG-DI | bret |

### Statement

As a software architect, I want UML behavioral diagramming (use case, sequence, activity, state machine diagrams with message/lifeline/guard constructs), so that software behavior is documented in UML 2.x.

### Rationale

Behavioral UML diagram types complement static structure in the same model.

### AcceptanceCriteria

```text
Given a sequence diagram
When the author places lifelines and ordered messages with guards
Then the interaction renders per UML sequence semantics.
```

### Description

Clean-room URS for Microsoft Visio 2016: UML behavioral modeling (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-175; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1185 — Database model diagramming (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Software and Database Modeling | TAG-DI | bret |

### Statement

As a data modeler, I want database model diagrams with entity tables, columns, data types, primary/foreign keys and relationships in crow's-foot, IDEF1X or relational notation, so that database schemas are designed visually.

### Rationale

The Database Model Diagram template supports multiple ER notations with full relational vocabulary.

### AcceptanceCriteria

```text
Given the database model template
When the author creates entities with PK columns and a 1-to-many relationship
Then the FK appears and the relationship renders in the chosen notation.
```

### Description

Clean-room URS for Microsoft Visio 2016: Database model diagramming (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-185; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1021 — Engineering and building plans (Professional, shapes modernized in 2016)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Building and Engineering Diagrams | TAG-DI | bret |

### Statement

As a facilities or electrical engineer, I want scaled building plans (floor, site, home) and engineering diagrams (IEEE-compliant electrical, HVAC, plumbing, process), so that technical drawings are produced with measurement-accurate shapes.

### Rationale

Visio 2016 modernized office layout, site plan, floor/home plan shapes and added IEEE-compliant electrical shapes; the full engineering set is Professional-only.

### AcceptanceCriteria

```text
Given Visio Professional 2016 with a building plan template
When the author draws with scaled walls, doors and windows (or IEEE electrical shapes)
Then shapes resize to drawing scale automatically and dimensions are consistent.
```

### Description

Clean-room URS for Microsoft Visio 2016: Engineering and building plans (Professional, shapes modernized in 2016). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-021; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1157 — Basic office layout (Standard)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Building and Engineering Diagrams | TAG-DI | bret |

### Statement

As an office planner, I want the office layout template with scaled walls, doors, windows, furniture and equipment shapes, so that space planning is documented without the Professional building-plan depth.

### Rationale

Standard includes scaled office-layout basics; deeper building-plan sets are Professional.

### AcceptanceCriteria

```text
Given an office layout at scale
When the author places furniture
Then shapes render at correct real-world size for the page scale.
```

### Description

Clean-room URS for Microsoft Visio 2016: Basic office layout (Standard). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-157; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1177 — Building plans and floor plans (Professional, 2016 shapes)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Building and Engineering Diagrams | TAG-DI | bret |

### Statement

As a facilities planner, I want building-plan templates (floor plans, site plans, home plans, office layouts) with 2016-modernized shapes, scaled walls that join and heal, and door/window shapes that cut walls, so that accurate floor documentation is quick.

### Rationale

2016 modernized the office layout, floor, site and home plan shape sets; wall/door interaction is measurement-aware.

### AcceptanceCriteria

```text
Given a floor plan at scale
When the author drags a door onto a wall
Then the wall receives the door opening and the door sizes to the wall thickness and scale.
```

### Description

Clean-room URS for Microsoft Visio 2016: Building plans and floor plans (Professional, 2016 shapes). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-177; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1187 — Electrical and telecom plans (Professional, 2016 shapes)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Building and Engineering Diagrams | TAG-DI | bret |

### Statement

As an electrical engineer, I want electrical and telecom plan templates with IEEE-compliant electrical shapes (updated in 2016), so that installations are documented to standard symbology.

### Rationale

2016 added updated IEEE-compliant electrical shapes to the engineering set.

### AcceptanceCriteria

```text
Given the electrical template
When the author draws circuits with IEEE shapes
Then symbols match IEEE representation.
```

### Description

Clean-room URS for Microsoft Visio 2016: Electrical and telecom plans (Professional, 2016 shapes). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-187; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

### URS-1189 — HVAC, plumbing and process engineering (Professional)

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| draft | medium | CONTENT | Building and Engineering Diagrams | TAG-DI | bret |

### Statement

As a building-services engineer, I want HVAC, plumbing and process-engineering (P&ID/process flow) templates with discipline shape sets, so that building services and process plants are documented.

### Rationale

Professional's engineering coverage extends to building services and process diagrams.

### AcceptanceCriteria

```text
Given the HVAC template
When the author lays out ducts and equipment
Then the diagram renders with HVAC symbology at drawing scale.
```

### Description

Clean-room URS for Microsoft Visio 2016: HVAC, plumbing and process engineering (Professional). [Migrated 2026-10-26 from diagramcraft-old.veepack, legacy VeeTrace-ID URS-189; migrated as an individual item, not consolidated.]

**Trace:** satisfies FS-026

