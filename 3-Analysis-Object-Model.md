> **Adapted wiki copy.** Canonical source: `Analysis/04-object-model.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# 04 — Object model and automation surface

Source: MSVC RTTI type-descriptor names and embedded identifier strings in
`VISLIB.DLL` shipped bytes (2,430 unique class names enumerated; see evidence
log). These are *observed identifiers*, not decompiled logic — but they
enumerate the domain model a compatible implementation must cover.

## COM automation surface (58 `IV*` dual interfaces observed)

Application/document hierarchy:

- `IVApplicationSettings`, `IVClientSite` (hosting)
- `IVDocument` (+ documents collection), `IVPage`/`IVPages`, `IVWindow`
- `IVMaster`/`IVMasters`/`IVMasterShortcuts` — stencil masters
- `IVShape`, `IVSection` — ShapeSheet access from automation
- `IVStyle`/`IVStyles`, `IVColor`/`IVColors`
- `IVLayer`/`IVLayers`, `IVHyperlink`/`IVHyperlinks`
- `IVComment`/`IVComments`
- `IVDataConnection`, `IVDataRecordsets` — **data linking** (matches the
  DiagramCraft URS category)
- `IVContainerProperties` — structured diagrams (containers/lists)
- `IVValidationRules`/`IVValidationRuleSet(s)` — diagram validation rules
- UI extensibility: `IVToolbar(s)/Item`, `IVMenu(s)/Items`, `IVMenuSets`,
  `IVStatusBar(s)/Items`, `IVAccelTable`, `IVAddon(s)`
- `IVPath`, `IVExtender`, `IVBUndoManager`

Events (connection-point machinery): `IVEvent`, `IVKeyboardEvent`,
`IVMouseEvent`, `IVMovedSelectionEvent`, `IVDataRecordsetChangedEvent`,
`IVRelatedShapePairEvent`, `IVReplaceShapesEvent`, `IVCoauthMergeEvent`.

ProgIDs observed (wide strings): `Visio.Application.11`,
`Visio.Drawing`, `Visio.Drawing.11`, `Visio.Drawing.15`, plus the runtime
string `A running instance of Visio. ProgId: "Visio.Application"`.
`Visio.Drawing.15` is the OLE embedding object for the 2016 line.

## Internal class families (selection from 2,430 RTTI names)

- **Sheet/cell core**: `CCell`, `CCellPro`, `CConnect`, `CConnects`,
  `CConnectPro` — the "Pro" suffix family appears consistently, suggesting
  property-bag/tearoff companions per object.
- **Document conversion**: `CDMConvertDocument`, `CDMConvertMaster`,
  `CDMConvertPageSheet`, `CDMConvertCharPropSection`,
  `CDMConvertDocumentLast`, `CDMConversionUserInfo_NewCellInfo` … —
  migration of pre-2013 documents into the current model.
- **XML persistence**: `CXMLReader`, `CXMLParserInterface`,
  `CXMLInfoSetParserImpl`, `CXMLWriter`-family, `CXMLObjKey`,
  `CXMLObjKey_Cell`, `CXMLObjKey_ColorEntry`, `CXMLObjKey_Sheet`,
  `CXMLOpenWarnings`, `CXMLSaveWarnings`, `XmlToken`.
- **Auto-layout/routing** (`@Visgrf`, 50 classes): `ArcLayoutConnector`,
  `ArcLayoutContainer`, `ArcLayoutLine`, `ArcLayoutLink`, `ArcLayoutNode`,
  `ArcLayoutRegion(Heading)`, `ArcConnectionPoint`, `ArcLineSegment`,
  `ArcObjList/Map` … — graph layout subsystem for connector routing and
  container packing.
- **Replace/fixup pipeline** (`C*Fixup@ReplaceShape`):
  `AnnotationSectionMergeHelper`, `CCommentsFixup@ReplaceShape`,
  `CContainerFixup@ReplaceShape`, `CDataLinkFixup@ReplaceShape`,
  `CDGFixup@ReplaceShape` — shape-replacement (change shape) fixups that
  migrate annotations/comments/data-links onto the new shape.
- **Selection/interaction**: `CAnnotatedShape`, `CAnnotMarkedPageIterator`,
  `CCropShapeTrack`, `CDimLineAnimLayer`, `CAlignBoxAnimLayer` …
- **Co-authoring**: `CCoauthMergeEvent(Pro)` plus temp-file strings
  (`base.vsdx`, `working.vsdx`, `coauthOutBase.vsdx`, `upload.vsdx`,
  `download.vsdx`) — OPC-file-level merge flows over the shared Office
  coauth stack.

Connection semantics (user-visible documentation strings embedded in
VISLIB): `Connect.FromPart` values are: begin/end of 1-D shape, begin/end x/y
variants, edge of shape, control point (+row index) — the glue model for the
Linux connector implementation.

## Linux replacement mapping

| Windows concept | Linux/Rust replacement (plan) |
|-----------------|-------------------------------|
| COM dual interfaces `IV*` | Native Rust API (`dc::model`) + JSON-RPC facade |
| Connection points / events | callback registry / channel subscriptions |
| OLE embedding (`Visio.Drawing.15`) | out of scope v1; SVG/PNG export instead |
| `IVDataRecordsets` data linking | `data` crate: CSV/DB recordsets bound to shapes |
| Add-ons (`IVAddons`, .VSL) | v2: scripting/plugin API |
| Registry ProgIDs | `application/x-visio` MIME + `.desktop` file associations |

The ShapeSheet (`IVShape` + `IVSection` + `CCell`) is the load-bearing
abstraction: it is simultaneously the persistence format, the automation
surface, and the rendering input — see
[05-file-formats.md](3-Analysis-Research-Format-Interop-VSDX) and
[06-geometry-and-units.md](3-Analysis-Geometry-and-Units).
