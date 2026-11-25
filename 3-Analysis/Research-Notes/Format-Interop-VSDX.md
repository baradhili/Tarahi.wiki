> **Adapted wiki copy.** Canonical source: `Analysis/05-file-formats.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# 05 — File formats

Characterized from shipped specimens (`Visio Content/1033/*.VSTX|.VSSX`)
by direct OPC inspection, cross-checked against VISLIB.DLL strings/classes.
Extensions observed in VISLIB: `.vsd`, `.vsdm`, `.vsdx` (+ `.VSDX`), i.e.
legacy binary, macro-enabled XML, and plain XML families.

## VSDX family (Visio 2013+; what 2016 writes) — verified structure

Container: standard OPC ZIP with `[Content_Types].xml` and `_rels/.rels`.

Observed part layout (BASICCIRCUIT_DIAGRAM_M.VSTX, 26 entries):

```
[Content_Types].xml
_rels/.rels
docProps/app.xml, core.xml, custom.xml, thumbnail.emf
visio/document.xml                 ← VisioDocument root part
visio/_rels/document.xml.rels
visio/masters/masters.xml          ← master index
visio/masters/_rels/masters.xml.rels
visio/masters/master1..8.xml       ← one part per master
visio/pages/pages.xml              ← page index (PageSheet cells)
visio/pages/_rels/pages.xml.rels
visio/pages/page1.xml              ← shapes
visio/windows.xml                  ← window/view state
visio/media/image1..3.png
```

Observed content types (ADO_M.VSSX):

- `application/vnd.ms-visio.stencil.main+xml` for `/visio/document.xml`
  (drawing/template variants: `…drawing.main+xml` / `…template.main+xml`)
- `application/vnd.ms-visio.masters+xml`, `…master+xml`
- `application/vnd.ms-visio.pages+xml`
- `application/vnd.ms-visio.windows+xml`
- standard OPC/docProps defaults (`application/xml`, rels, core/extended/
  custom properties)

XML namespace: `http://schemas.microsoft.com/office/visio/2012/main`
(prefix `r` = officeDocument/2006/relationships).
A `User` row `visVersion = 15` marks the 2013+ model.

### document.xml

`VisioDocument` → `DocumentSettings` (TopPage, glue/snap settings,
protections), `Colors` (`ColorEntry IX RGB`), `FaceNames`, `StyleSheets`
(cascading style sheets of `Cell N/V` entries: LineWeight, LineColor,
FillForegnd, FillPattern, …), `EventList`, `DataConnections`/

### pages.xml / pageN.xml

`Pages` → `Page ID NameU ViewScale…` → `PageSheet` with page cells
(`PageWidth`, `PageHeight`, `PageScale`, `DrawingScale`, `DrawingSizeType`,
`DrawingScaleType`, shadow cells, `Section N='User'`). pageN.xml carries
`Shapes` trees.

Verified against shipped content (2026-10-15, confirmed by [MS-VSDX]
rev 251113):

- The page's relationship to its page part is a **`<Rel r:id='…'/>` child**
  of `<Page>`; the `r:id` attribute form on `<Page>` also occurs. Both must
  be accepted.
- **Stencils** (`.vssx`) have a single empty `<Page>` — no `r:id`, no `<Rel>`,
  no page part. A page must survive parsing with an empty shape tree.
- `masters.xml` `<Master>` elements likewise carry an **inline `PageSheet`**
  (the master's own cells) plus a base64 `<Icon>` and a `<Rel>` child; the
  master part (`masterN.xml`, `MasterContents`) holds only the shape tree.
- Group instances place sub-shapes carrying **only `MasterShape='6'`** (no
  `Master`): they inherit from that sub-shape of the *enclosing group's*
  master. Bare sub-shapes (neither attribute) match by shape ID in the
  master tree.
- Master geometry rows are authored in **master-local units**: the renderer
  must scale by (instance W/H ÷ master source shape W/H). Master heights can
  be negative (built-in Y flip — e.g. the Dynamic connector master at
  −1.1811in); the signed scale handles it.

### Color tables

[MS-VSDX] "Color Table": integer color values **0–23 resolve to a fixed
standard palette** (0 `#000000`, 1 `#FFFFFF`, 2 `#FF0000`, 3 `#00FF00`,
4 `#0000FF`, 5 `#FFFF00`, 6 `#FF00FF`, 7 `#00FFFF`, 8 `#800000`,
9 `#008000`, 10 `#000080`, 11 `#808000`, 12 `#800080`, 13 `#008080`,
14 `#C0C0C0`, 15 `#E6E6E6`, 16 `#CDCDCD`, 17 `#B3B3B3`, 18 `#9A9A9A`,
19 `#808080`, 20 `#666666`, 21 `#4D4D4D`, 22 `#333333`, 23 `#1A1A1A`).
Values **≥ 24 resolve through `document.xml` `Colors`** — shipped tables
start at IX 24 (e.g. `24 #7F7F7F`, `25 #FFFFFF`, …). `#rrggbb` strings are
used verbatim.

### Shape XML (the core encoding)

```xml
<Shape ID='20' NameU='Resistor' Type='Group' Master='8'>
  <Cell N='PinX' V='5.882…'/>            <!-- placement -->
  <Cell N='Angle' V='-1.5707…'/>          <!-- radians -->
  <Cell N='LineWeight' V='0.0204…' F='Inh'/>  <!-- inherited from master -->
  <Section N='User'><Row N='Label'><Cell N='Value' V='R1' U='STR'
     F='"R"&amp;1'/></Row></Section>
  <Section N='Field'>…</Section>
  <Shapes>                                <!-- sub-shapes of a group -->
    <Shape ID='21' Type='Shape' MasterShape='6'/>
  </Shapes>
</Shape>
```

- Cell attributes: `N` (name), `V` (value), `U` (unit), `F` (formula;
  `Inh` = inherit, `No Formula`, or expression text).
- `Master='8'` links a shape to masters.xml#master8; `MasterShape='6'`
  links group members to a master's sub-shape — inheritance flows
  shape → master → master sub-shape → stylesheet (see doc 06).
- Sections seen in specimens: `User`, `Character` (text runs), `Connection`,
  `Control` (handles), `Field` (text fields), `Geometry`, `Scratch`,
  `CustomProperty`/`Prop`, `Action`, `Layer`, `Para`, `Tabs`, `FillGradient`,
  `LineGradient`, `TextXForm`, `Hyperlink`, `Annotation`.

### masters/masterN.xml

Same sheet encoding, root `MasterContents`, plus `Connects` and icon
(`Icon` part / preview). Geometry for inherited shapes lives here, not in
the page instance.

### windows.xml

View state (window type, selected cells, stencil docking) — cosmetic for v1
interop; safe to ignore/read-only.

## Legacy `.vsd` (pre-2013) — survey level

OLE/compound-file container (OLE2 signature in any .vsd; not present in this
tree's content folder — only templates shipped). VISLIB machinery observed:
`CDMConvert*` family converts old documents on open; wide strings include
`.vsd`. The binary `VisioDocument` stream serialization (versioned
sub-records, zlib-compressed streams) is **not** characterized here —
deferred; v1 interop targets VSDX only. A converter is a separate milestone
(doc 07).

## Co-authoring artifacts

VISLIB strings `base.vsdx`, `working.vsdx`, `coauthWorking.vsdx`,
`coauthOutBase.vsdx`, `coauthOutDownload.vsdx`, `upload.vsdx`,
`download.vsdx`, `working_premerge.vsdx` (+ `cpprest140_2_6.dll` HTTP
client) show file-level coauthoring merge flows. Linux v1: single-writer;
document the merge-merge semantics as a later milestone.

## Import/export filters present in the install

DWG/DXF (`DWGDP.DLL`, `DWGCNV.DLL`), SVG/PNG/EMF export (strings in
VISLIB/VISWEB), org-chart generation (`ORGCHART.EXE`), web publishing
(`VISWEB.DLL`). v1 Linux scope: **SVG export** (native renderer backend);
PNG/PDF via headless rasterization of the SVG backend.
