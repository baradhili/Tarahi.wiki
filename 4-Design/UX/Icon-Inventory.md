> **Adapted wiki copy.** Canonical source: `Design/icon-list.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# Icon inventory — DiagramCraft UI (v0.4)

Every icon used by the shell (ribbon, QAT, File backstage), plus the
icon-set state, as of commit `b6c6b3a` (2026-10-17). Source of truth:
`crates/dc-ui/src/ribbon.rs` (`Icon` enum + `Icon::paint` glyphs) and
the usage sites in `crates/dc-ui/src/app.rs`.

**Icon set (2026-10-18):** the shell now uses the vendored
**Pictogrammers Material Design Icons (MDI)** — Apache-2.0, solid
filled style closest to Office's solid glyphs — rendered through our
resvg pipeline (`crates/dc-ui/assets/icons/`, see its README for the
file→MDI-name mapping and license). Icons are tinted at raster time:
dark charcoal when enabled, muted gray when disabled (Office dims,
never hides). The epaint glyphs below remain as the offline fallback.

**Set evaluation (owner request 2026-10-17):**

| Set | License | Style | Verdict |
|---|---|---|---|
| MDI (Pictogrammers) | Apache-2.0 | filled/solid | **chosen** — closest to Office solid style, non-Microsoft |
| Tabler | MIT | stroke/outline | solid alternative; more "modern minimal" than Office 2016 |
| Lucide | ISC | stroke/outline | same category as Tabler |
| Fluent UI (Microsoft) | MIT | filled+regular | closest to modern Office, but IS Microsoft artwork — usable under MIT, kept out as default to preserve the no-Microsoft-bytes posture |
| Visio 2016 DLL resources | proprietary | — | rejected: Microsoft copyrighted artwork |

**Cleanroom rule:** icon artwork comes from open-source sets or our own
epaint glyphs — **never** extracted from Microsoft DLLs/resources. The
Visio icon *style* is imitated; the *artwork* is licensed or ours.

Legend for the tables below:

- **Style**: hero = large icon above the label; small = 18 px icon left
  of the label, stacked vertically in the group.
- **State**: *wired* = functional; *planned* = disabled placeholder
  with a milestone tooltip; *toggle* = functional on/off (selected
  state underlined).

## Title bar — Quick Access Toolbar

| Button | Icon | Style | State |
|---|---|---|---|
| Save | `Icon::Save` | small | wired (Ctrl+S) |
| Undo | `Icon::Undo` | small | wired (Ctrl+Z) |
| Redo | `Icon::Redo` | small | wired (Ctrl+Y) |
| QAT chevron | (painted triangle) | — | decorative |

## File backstage (green rail — text items, no icons)

Back / Home / New / Open / Save / Save As / Print* / Share* / Export* /
Close. `*` = disabled (M6). The New page's **Blank drawing** tile uses
`Icon::New` (hero, 56 px).

## Ribbon tabs

### Home

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Clipboard | Paste | `Icon::Paste` | hero | planned |
| Clipboard | Cut | `Icon::Cut` | small | planned |
| Clipboard | Copy | `Icon::Copy` | small | planned |
| Clipboard | Format Painter | `Icon::Painter` | small | planned |
| Font | Font | `Icon::FontA` | small | planned |
| Font | Bold | `Icon::Bold` | small | planned |
| Shape Styles | Quick Styles | `Icon::Theme` | hero | planned |
| Shape Styles | Fill | `Icon::Theme` | small | planned |
| Shape Styles | Line | `Icon::Shapes` | small | planned |
| Arrange | Bring Forward | `Icon::Group` | hero | planned (z-order) |
| Arrange | Send Backward | `Icon::Group` | hero | planned (z-order) |
| Arrange | Align | `Icon::Align` | small | planned |
| Arrange | Rotate | `Icon::Rotate` | small | planned |
| Arrange | Delete | `Icon::Delete` | small | **wired** (Del; needs selection) |

### Insert

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Blocks | Container | `Icon::Container` | hero | planned |
| Blocks | Callout | `Icon::Callout` | hero | planned |
| Illustrations | Pictures | `Icon::Picture` | small | planned |
| Illustrations | Online Pictures | `Icon::OnlinePic` | small | planned |
| Parts | Text Box | `Icon::TextBox` | hero | planned |
| Parts | Field | `Icon::Field` | small | planned |
| Pages | New Page | `Icon::NewPage` | hero | **wired** (needs document) |
| Comments | New Comment | `Icon::Comment` | hero | planned |

### Design

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Themes | Themes | `Icon::Theme` | hero | planned |
| Themes | Variants | `Icon::Theme` | hero | planned |
| Page Setup | Orientation | `Icon::Orientation` | small | planned |
| Page Setup | Size | `Icon::NewPage` | small | planned |
| Backgrounds | Backgrounds | `Icon::Picture` | small | planned |
| Backgrounds | Borders & Titles | `Icon::Shapes` | small | planned |

### Data

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Display Data | Data Graphic | `Icon::DataGraphic` | hero | planned (M6) |
| Display Data | Legend | `Icon::Shapes` | hero | planned (M6) |
| External Data | Link Data to Shapes | `Icon::Link` | small | planned (M6) |
| External Data | Refresh Data | `Icon::Refresh` | small | planned (M6) |
| External Data | Quick Import | `Icon::Open` | small | planned (M6) |
| Show/Hide | Shape Data Window | `Icon::ShapeSheet` | small | planned (M6) |
| Show/Hide | External Data Window | `Icon::Units` | small | planned (M6) |

### Process

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Cross-Functional Flowchart | Swimlane | `Icon::Swimlane` | hero | planned |
| Diagram Layout | Re-layout Page | `Icon::Shapes` | small | planned |
| Diagram Layout | Align & Space | `Icon::Align` | small | planned |
| Validate | Check Diagram | `Icon::Check` | hero | planned |
| Validate | Import Flowchart Data | `Icon::Open` | small | planned |

### Review

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Proofing | Spelling | `Icon::Spell` | hero | planned |
| Proofing | Language | `Icon::FontA` | small | planned |
| Comments | New Comment | `Icon::Comment` | hero | planned |

### View

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Show | Rulers | `Icon::Rulers` | small | **toggle** |
| Show | Grid | `Icon::Grid` | small | **toggle** |
| Show | Connection Points | `Icon::Shapes` | small | planned |
| Show | Guides | `Icon::Shapes` | small | planned |
| Zoom | Fit Window | `Icon::Fit` | hero | **wired** |
| Zoom | 100% | `Icon::ZoomIn` | hero | **wired** |
| Zoom | Zoom In | `Icon::ZoomIn` | small | **wired** |
| Zoom | Zoom Out | `Icon::ZoomOut` | small | **wired** |
| Visual Aids | Visual Aids | `Icon::Check` | hero | planned |
| Macros | Macros | `Icon::Macro` | hero | **wired** (status note: M7) |

### Developer

| Group | Button | Icon | Style | State |
|---|---|---|---|---|
| Show/Hide | ShapeSheet | `Icon::ShapeSheet` | small | **toggle** |
| Show/Hide | mm/in | `Icon::Units` | small | **wired** (unit display toggle) |
| Shape Design | Operations | `Icon::Shapes` | small | planned |
| Shape Design | Behavior | `Icon::Group` | small | planned |
| Shape Design | Protection | `Icon::Check` | small | planned |
| Code | Macros | `Icon::Macro` | hero | planned (M7) |
| Code | Add-ins | `Icon::Link` | small | planned (M8) |

## Elsewhere in the shell

| Where | Element | Icon | State |
|---|---|---|---|
| Status bar (right) | Zoom − / slider / + / % | text + egui slider | **wired** |
| Page tabs | "+" append page | text button | **wired** |
| Stencil pane | master thumbnails | rasterized masters (not `Icon`) | **wired** |
| Canvas | stencil-drag ghost | master thumbnail + crosshair cursor | **wired** |

## Variants drawn but not yet referenced (post-layout-rework 2026-10-18)

The layout rework (`9a4195f`) wired Bucket/Pen/BringFront/SendBack/
Italic/Underline into their slots and added AlignCenter/AlignRight/
Bullets for the new Paragraph group. Remaining unreferenced:

These glyphs exist in `Icon::paint` and are ready to swap in; the
buttons above still reuse older icons where noted:

| Variant | Note | MDI asset |
|---|---|---|
| `Pointer` | was Home → Tools; group removed to match Visio | cursor-default-outline |

## Reuse watchlist

After the rework, remaining reuse: `Icon::Shapes` still stands in for
Auto Size, Borders & Titles, Legend, Connection Points, Guides,
Re-layout Page, Drawing Explorer, Operations (pick distinct MDI icons
at their milestones); `Icon::Theme` for Quick Styles/Themes/Variants;
`Icon::Check` for Check Diagram/Visual Aids/Protection; `Icon::Open`
for Quick Import/Import Flowchart Data.
