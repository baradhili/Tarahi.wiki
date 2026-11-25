> **Adapted wiki copy.** Canonical source: `Analysis/ribbon-reference/README.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> The screenshots below are owner-captured Visio 2016 UI reference captures, carried here as observed-behavior reference for the cleanroom ribbon reimplementation.

# Ribbon UI reference — Visio structure, per-tab dispositions, screenshots

Consolidated UI reference for the dc-ui ribbon, archived from GitHub issue
[#252](https://github.com/baradhili/DiagramCraft/issues/252) (*feat: per-tab
ribbon fidelity sweep against the #50 reference screenshots*, child of
[#50](https://github.com/baradhili/DiagramCraft/issues/50)) per owner
instruction 2026-11-10. Everything below previously lived only in issue
comments and GitHub user-attachment URLs; this document plus `images/` makes
the reference durable and offline.

**Status:** the fidelity sweep **landed on 0.2.11** (PR #218, nine commits
`1b7a6ee..f6fb19f`, pushed 2026-11-09) — see [What landed](#what-landed-0211).
The per-tab layout code lives in `crates/dc-ui/src/ribbon/`; `app.rs` keeps a
`TabCtx` snapshot + dispatch.

## Cleanroom / policy note

The screenshots in `images/` are **owner-posted observed-output evidence**
(captures of real Visio ribbon tabs, dropdowns, and dialogs). Under the
project cleanroom policy, studying observed output is fair game; these rasters
are archived here as *reference only*. No Microsoft assets are re-used in the
application: dc-ui icons stay the vendored MDI set (Apache-2.0, see the
[Icon Inventory](4-Design-UX-Icon-Inventory)), and the chrome is our own paint. The two
reference generations:

- `images/visio2016-50/` — the original #50 set: real **Visio 2016** ribbon
  strips (1954×220, Microsoft Learn / bVisual captures) plus the then-current
  app Home strip for calibration.
- `images/<tab>/` — the **#252 per-tab set** (2026-11-09): wider ribbon strips
  plus the dropdowns and dialogs each tab's fidelity plan references. The
  structure table it was posted against was captioned *"visio 2022 on"*, so
  this generation reflects the 2022-era ribbon inventory.

## Reference structure (Visio inventory)

Owner-posted on #252 (comment
[2026-11-09](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733193326),
captioned *"visio 2022 on"*). This is the target inventory the app ribbon is
diffed against.

| Ribbon Tab | Command Group | Commands |
| :--- | :--- | :--- |
| **Home** | Clipboard | Paste, Cut, Copy, Format Painter |
| | Font | Font (drop-down), Font Size, Increase Font Size, Decrease Font Size, Bold, Italic, Underline, Strikethrough, Font Color, Character dialog launcher |
| | Paragraph | Bullets, Numbering, Decrease Indent, Increase Indent, Align Left, Center, Align Right, Justify, Paragraph dialog launcher |
| | Tools | Pointer Tool, Connector, Text, Rectangle, Ellipse, Line, Freeform, Stamp, Connection Point |
| | Shape Styles | Shape Styles gallery, Fill, Line, Effects, Shape Styles dialog launcher |
| | Arrange | Bring to Front, Send to Back, Selection Pane, Align, Group, Ungroup, Rotate |
| | Editing | Find, Replace, Select All, Select by Type, Clear |
| **Insert** | Pages | New Page, New Background Page, Page Setup dialog launcher |
| | Illustrations | Picture, Online Pictures, Chart, CAD Drawing, Clip Art |
| | Diagram Parts | Container, Callout, Connector, Legend, Title, Border & Title |
| | Links | Hyperlink |
| | Text | Text Box, Text Field, Date & Time, Page Number, Symbol |
| **Design** | Themes | Themes gallery, Browse for Themes, Theme Colors, Theme Effects, Theme Connectors |
| | Variants | Variants gallery, Colors, Effects, Connectors |
| | Page Setup | Orientation (Portrait/Landscape), Size, Scale, Print Setup dialog launcher |
| | Layout | Re-Layout, Layout Options, Spacing, Size |
| **Data** | External Data | Quick Import, Custom Import, Link Data to Shapes, Automatically Link, Refresh All, External Data Window |
| | Shape Data | Shape Data Window, Shape Data dialog launcher, Define Shape Data |
| | Data Graphics | Data Graphics gallery, Create New Data Graphic, Edit Data Graphic, Data Graphics legend |
| | Display Options | Show/Hide Shape Data Window, Show/Hide External Data Window, Display Data Graphics |
| **Shape** (contextual) | Shape Styles | Shape Styles gallery, Fill, Line, Effects, Shape Styles dialog launcher |
| | Fill | Fill Color, Fill Patterns, Fill Options, Transparency |
| | Line | Line Color, Line Weight, Dashes, Arrows, Line Options |
| | Effects | Shadow, Glow, Soft Edges, 3-D Rotation, Effects Options |
| | Arrange | Bring to Front, Send to Back, Selection Pane, Align, Group, Ungroup, Rotate |
| **View** | Show | Rulers, Grid, Guides, Page Breaks, Task Panes (Shapes, Pan & Zoom, etc.) |
| | Visual Aids | Dynamic Grid, Snap & Glue, Connection Points, AutoConnect |
| | Zoom | Zoom (dialog), Zoom In, Zoom Out, Page Width, Whole Page, 100% |
| | Window | New Window, Arrange All, Split, Switch Windows |
| | Macros | Macros, Record Macro, Add-ons |
| **Review** | Proofing | Spelling, Thesaurus, Word Count, AutoCorrect Options |
| | Language | Translate, Language Preferences, Set Proofing Language |
| | Comments | New Comment, Delete Comment, Previous Comment, Next Comment, Show/Hide Comments |
| | Markup | Track Markup, Show Markup, Reviewing Pane, Markup Overlays |
| | Reports | Shape Report, Report Definition, Manage Reports |
| **Developer** (hidden by default) | Code | Visual Basic, Macros, Macro Security, ShapeSheet |
| | Add-ins | COM Add-Ins, Visio Add-ins, Add-in Manager |
| | Controls | Insert Control, Design Mode, Properties |
| | Shape Design | Shape Design, Operation, Behavior, Protection, ShapeSheet |
| | Stencil | Edit Stencil, New Stencil, Save Stencil, Stencil Settings |
| | Show/Hide | Show ShapeSheet, Show Document Stencil, Show Panes |

> The **Shape** tab is contextual (appears when a shape is selected). The
> **Developer** tab must be enabled via *File > Options > Customize Ribbon*.
> Command availability varies by Visio edition (Standard vs Professional) and
> active template; plugins may add their own ribbons.

## App state before the sweep (2026-11-09 snapshot)

Corrected current-state table posted on #252
([comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733277660))
— the app's ribbon **as built pre-0.2.11** (`app.rs` `ribbon_content` +
`ribbon.rs` `TABS`), kept here as the "before" record. ✓ = live and wired,
(planned) = painted but disabled with a placeholder tooltip.

| Ribbon Tab | Command Group | Commands |
|---|---|---|
| File | — | backstage view; no content row |
| Home | Tools | Pointer Tool ✓, Connector ✓, Conn Point ✓, Freeform ✓ |
| | Clipboard | Paste (split) (planned), Cut (planned), Copy (planned), Format Painter ✓ · Select All ✓, Select by Type… ✓, Lasso Select ✓ |
| | Font *(launcher)* | Font face combo (planned), Size combo (planned), Grow ✓, Shrink ✓, Clear Formatting (planned) · Bold (planned), Italic (planned), Underline (planned), Strikethrough (planned), Subscript (planned), Superscript (planned), Text Color (planned) |
| | Paragraph *(launcher)* | Align L/C/R (planned), Line Spacing (planned), Bullets (planned), Numbering (planned), Indent −/+ (planned) |
| | Shape Styles | Quick Styles (planned) · Fill ✓ (sel), Line ✓ (sel), Effects (planned) |
| | Arrange | Bring Forward (planned), Send Backward (planned), To Page ✓ toggle · Align Left/Center/Right/Top/Middle/Bottom ✓ (2+ sel), Dist H ✓, Dist V ✓ (3+ sel) |
| Insert | Blocks | Container (planned), Callout (planned) |
| | Illustrations | Pictures ✓, Online Pictures (planned) |
| | Parts | Text Box (planned), Field (planned) |
| | Pages | New Page ✓ |
| | Comments | New Comment (planned) |
| Design | Themes | Themes (planned), Variants (planned) |
| | Page Setup | Orientation ✓, Size… ✓, Auto Size (planned) |
| | Backgrounds | Backgrounds… ✓, Borders & Titles (planned) |
| | Containers | Containers… ✓ (SDCONT gallery, #156) |
| Data | Display Data | Data Graphic (planned, M6), Legend (planned, M6) |
| | External Data | Link Data to Shapes (planned, M6), Refresh Data (planned, M6), Quick Import (planned, M6) |
| | Show/Hide | Shape Data Window (planned, M6), External Data Window (planned, M6) |
| Process | Cross-Functional Flowchart | Swimlane (planned) |
| | Diagram Layout | Re-layout Page (planned), Align & Space (planned) |
| | Validate | Check Diagram (planned), Import Flowchart Data (planned) |
| Review | Proofing | Spelling (planned), Language (planned) |
| | Comments | New Comment (planned) |
| View | Show | Rulers ✓ toggle, Grid ✓ toggle, Comments ✓ toggle, Connection Points (planned), Guides (planned) |
| | Zoom | Zoom In ✓, Zoom Out ✓, Fit Window ✓, Selection ✓ (Shift+Z), 100% ✓ |
| | Visual Aids | Dynamic Grid ✓ toggle, Snap & Glue ✓ (dialog) |
| | Macros | Macros ✓ (status note, M7) |
| Developer | Show/Hide | ShapeSheet ✓ toggle, mm/in ✓ (units), Drawing Explorer (planned) |
| | Shape Design | Operations (planned), Behavior (planned), Protection (planned) |
| | Code | Macros (planned, M7), Add-ins (planned, M8) |
| Container Tools *(contextual)* | Container Styles | 14 SDCONT style buttons ✓ (Plain, Notch, Waves, Wire, … — 7+7 grid) |
| | Members | Highlight Members ✓ toggle |

Outside the content row (always visible): QAT in the title band — Save ✓,
Undo ✓, Redo ✓, Help/About ✓ (#67/#242); Tell-Me box — painted placeholder,
non-functional (#204).

## Disposition legend

From the #252 legend
([comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733657435)):

- **leave in place** — already on this tab in Visio's group (may be
  `(planned)`/disabled)
- **move on ribbon** — right tab, wrong group/order
- **move from ribbon X** — the command exists in the app on tab X; relocate here
- **add — new command** — a Visio command not painted anywhere in the app yet
- **user input required** — an app-only command (no Visio counterpart in the
  reference table) or a scope call

Status marks: ✓ = live and wired, (planned) = painted but disabled.

---

## Home

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733657629).

Pre-sweep group order **Tools · Clipboard · Font · Paragraph · Shape Styles ·
Arrange** → Visio: **Clipboard · Font · Paragraph · Tools · Shape Styles ·
Arrange · Editing**. Structural deltas: reorder groups to Visio's order, split
Select out of Clipboard into a new **Editing** group (last).

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| Home | Clipboard | Paste (planned, split) | leave in place (group moves 2nd → 1st) |
| Home | Clipboard | Cut (planned) | leave in place |
| Home | Clipboard | Copy (planned) | leave in place |
| Home | Clipboard | Format Painter ✓ | leave in place |
| Home | Clipboard | Select All ✓ | dropdown in Clipboard group - new |
| Home | Clipboard | Select by Type… ✓ | add to select dropdown |
| Home | Clipboard | Lasso Select ✓ | add to select dropdown |
| Home | Font | Font face combo (planned), Size combo (planned) | leave in place |
| Home | Font | Increase/Decrease Font Size (Grow ✓ / Shrink ✓) | leave in place |
| Home | Font | Bold, Italic, Underline, Strikethrough (all planned) | leave in place |
| Home | Font | Text Color (planned) | leave in place |
| Home | Font | Character dialog launcher | leave in place (launcher already painted) |
| Home | Font | Subscript (planned), Superscript (planned), Clear Formatting (planned) | remove from ribbon — new or update issue for text dialog and move to there |
| Home | Paragraph | Align L/C/R (planned) | leave in place |
| Home | Paragraph | Bullets, Numbering, Indent −/+ (planned) | leave in place |
| Home | Paragraph | Justify | add — new command (missing from the painted row) |
| Home | Paragraph | Line Spacing (planned) | remove from ribbon — new or update issue for paragraph tab in text dialog and move to there |
| Home | Tools | Pointer Tool ✓, Connector ✓, Conn Point ✓, Freeform ✓ | leave in place as commands — **move on ribbon as a group**: Tools is painted 1st, Visio has it 4th (after Paragraph) |
| Home | Tools | Text, Rectangle, Ellipse, Line, Stamp | add — new commands (planned) |
| Home | Shape Styles | Quick Styles gallery (planned) | leave in place |
| Home | Shape Styles | Fill ✓ (sel), Line ✓ (sel) | leave in place |
| Home | Shape Styles | Effects (planned) | leave in place |
| Home | Shape Styles | Shape Styles dialog launcher | opens format shape dialog |
| Home | Arrange | Bring Forward (planned), Send Backward (planned) | leave in place (label tier note: reference says Bring to Front / Send to Back — settle at paint time) |
| Home | Arrange | Align Left/Center/Right/Top/Middle/Bottom ✓ (2+ sel) | leave in place |
| Home | Arrange | Dist H ✓, Dist V ✓ (3+ sel) | leave in place (reference folds distribution under Align; Visio keeps spacing in the Position/Align dialogs) |
| Home | Arrange | To Page ✓ toggle | user input required — app-only affordance, Visio has no such ribbon toggle (align-to-page lives inside Visio's Align dialog); keep as toggle or fold into a Position dropdown |
| Home | Arrange | Selection Pane, Group, Ungroup, Rotate | add — new commands (Group exists in group-edit mode; Rotate/Flip actions already exist for the ctx menu — lift onto the ribbon) |
| Home | Editing *(new group)* | Find, Replace, Clear | add — new commands (no Find action exists anywhere yet) |

Images:

| File | Caption (as posted) |
|---|---|
| [images/home/ribbon.png](images/home/ribbon.png) | Ribbon screenshot |
| [images/home/font-dialog-font.png](images/home/font-dialog-font.png) | font dialog - font |
| [images/home/font-dialog-character.png](images/home/font-dialog-character.png) | font dialog - Character |
| [images/home/font-dialog-paragraph.png](images/home/font-dialog-paragraph.png) | font dialog - paragraph |
| [images/home/font-dialog-text-block.png](images/home/font-dialog-text-block.png) | font dialog - text block |
| [images/home/font-dialog-tabs.png](images/home/font-dialog-tabs.png) | font dialog - tabs |
| [images/home/font-dialog-bullets.png](images/home/font-dialog-bullets.png) | font dialog - bullets |

## Insert

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733657816).

Pre-sweep group order **Blocks · Illustrations · Parts · Pages · Comments** →
Visio: **Pages · Illustrations · Diagram Parts · Links · Text**. Structural
deltas: rename Blocks → Diagram Parts, rename/reshape Parts → Text, add Links,
drop the Comments group (Review owns comments), reorder groups.

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| Insert | Pages | New Page ✓ | leave in place (group moves 4th → 1st) — is a dropdown, see screenshot |
| Insert | Pages | New Background Page | add under new page dropdown — new command (Design▸Backgrounds… assigns; this creates a new background page) |
| Insert | Pages | Page Setup dialog launcher | move to Design tab |
| Insert | Illustrations | Picture (app "Pictures" ✓) | leave in place |
| Insert | Illustrations | Online Pictures (planned) | leave in place |
| Insert | Illustrations | Chart, CAD Drawing | add — new commands; placeholder — create enhancement issues |
| Insert | Diagram Parts *(rename: Blocks)* | Container (planned) | leave in place (rename group) |
| Insert | Diagram Parts | Containers… ✓ style gallery (currently Design▸Containers, #156) | move from ribbon Design → here as the Container gallery (Visio keeps container styling on Insert▸Diagram Parts) |
| Insert | Diagram Parts | Callout (planned) | leave in place |
| Insert | Diagram Parts | Connector | add — same as Home▸Tools Connector tool (Visio paints both) |
| Insert | Diagram Parts | Legend | move from ribbon Data → here (Visio paints Legend on Insert▸Diagram Parts) |
| Insert | Diagram Parts | Title | add — new command (sibling of Border & Title) |
| Insert | Diagram Parts | Border & Title (planned, currently Design▸Backgrounds) | move from ribbon Design → here |
| Insert | Links | Hyperlink | move from context menu → ribbon (the Hyperlinks dialog exists, #28/#71 — Browse, Apply, relative paths — but no ribbon button is painted anywhere) |
| Insert | Text *(rename/reshape: Parts)* | Text Box (planned) | move on ribbon (Parts → Text) |
| Insert | Text | Text Field (planned, app "Field") | move on ribbon (Parts → Text; rename) |
| Insert | Text | Date & Time, Page Number, Symbol | add — new commands (field-based, planned) |
| Insert | Comments | New Comment (planned) | remove from Insert — duplicate (Visio keeps comments on Review only; Review already paints New Comment) |

Images:

| File | Caption (as posted) |
|---|---|
| [images/insert/ribbon.png](images/insert/ribbon.png) | Ribbon screenshot |
| [images/insert/new-page-dropdown.png](images/insert/new-page-dropdown.png) | newpage dropdown |
| [images/insert/container-dropdown.png](images/insert/container-dropdown.png) | container dropdown |
| [images/insert/callout-dropdown.png](images/insert/callout-dropdown.png) | Callout dropdown |
| [images/insert/hyperlink-dialog.png](images/insert/hyperlink-dialog.png) | Hyperlink dialog |
| [images/insert/text-box-dropdown.png](images/insert/text-box-dropdown.png) | Text box dropdown |
| [images/insert/field-dialog.png](images/insert/field-dialog.png) | Field dialog |

## Design

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733658026).

Pre-sweep group order **Themes · Page Setup · Backgrounds · Containers** →
Visio: **Themes · Variants · Page Setup · Layout**. Structural deltas: split
Variants out of Themes, add Layout (fed from Process), remove
Backgrounds/Containers groups.

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| Design | Themes | Themes gallery (planned) | leave in place |
| Design | Themes | Browse for Themes, Theme Colors, Theme Effects, Theme Connectors | add — new commands (fold into the gallery dropdown per Visio) |
| Design | Variants *(new group)* | Variants (planned, painted inside Themes) | move on ribbon — split into its own group |
| Design | Variants | Colors, Effects, Connectors | add — new commands |
| Design | Page Setup | Orientation ✓, Size… ✓ | leave in place — move page setup to first group on ribbon |
| Design | Page Setup | Auto Size (planned) | leave in place (real Visio 2016 carries Auto Size here; the reference table omits it — keep) |
| Design | Page Setup | Scale | add — new command |
| Design | Page Setup | Print Setup dialog launcher | add — dialog launcher (backstage print already owns print settings — target the same dialog) |
| Design | Layout *(new group)* | Re-layout Page (planned, currently Process▸Diagram Layout) | move from ribbon Process → Design▸Layout |
| Design | Layout | Layout Options, Spacing, Size | add — new commands |
| Design | Backgrounds | Backgrounds… ✓ dialog (#113) | placeholder (real Visio 2016 Design carries a Backgrounds gallery; ours is a dialog). Keep the dialog as-is or reshape into a gallery |
| Design | Backgrounds | Borders & Titles (planned) | move from ribbon Design → Insert▸Diagram Parts (as Border & Title) |
| Design | Containers | Containers… ✓ gallery dialog (#156) | move from ribbon Design → Insert▸Diagram Parts (as the Container gallery; echo of the Insert-row disposition — Design drops the group) |

Images:

| File | Caption (as posted) |
|---|---|
| [images/design/ribbon.png](images/design/ribbon.png) | ribbon screenshot |
| [images/design/orientation-dropdown.png](images/design/orientation-dropdown.png) | orientation dropdown |
| [images/design/size-dropdown.png](images/design/size-dropdown.png) | size dropdown |
| [images/design/page-setup-print-setup.png](images/design/page-setup-print-setup.png) | page setup dialog - print setup |
| [images/design/page-setup-page-size.png](images/design/page-setup-page-size.png) | page setup dialog - Page Size |
| [images/design/page-setup-drawing-scale.png](images/design/page-setup-drawing-scale.png) | page setup dialog - Drawing Scale |
| [images/design/page-setup-page-properties.png](images/design/page-setup-page-properties.png) | page setup dialog - Page Properties |
| [images/design/page-setup-layout-and-routing.png](images/design/page-setup-layout-and-routing.png) | page setup dialog - Layout and Routing |
| [images/design/themes-dropdown.png](images/design/themes-dropdown.png) | themes dropdown |
| [images/design/variants-colours.png](images/design/variants-colours.png) | Variant - colours |
| [images/design/variants-effects.png](images/design/variants-effects.png) | Variants - Effects |
| [images/design/variants-connectors.png](images/design/variants-connectors.png) | Variants - connectors |
| [images/design/variants-embellishment.png](images/design/variants-embellishment.png) | Variants - Embellishment |
| [images/design/backgrounds-dropdown.png](images/design/backgrounds-dropdown.png) | Backgrounds dropdown |
| [images/design/borders-and-titles-dropdown.png](images/design/borders-and-titles-dropdown.png) | Borders and titles dropdown |
| [images/design/relayout-page-dropdown.png](images/design/relayout-page-dropdown.png) | Relayout page dropdown |
| [images/design/connectors-dropdown.png](images/design/connectors-dropdown.png) | connectors dropdown |

## Data

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733658270) (everything here is M6-planned).

Pre-sweep group order **Display Data · External Data · Show/Hide** → Visio:
**External Data · Shape Data · Data Graphics · Display Options**. Structural
delta: Display Data and Show/Hide dissolve into the Visio groups.

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| Data | External Data | Quick Import (planned) | leave in place |
| Data | External Data | Custom Import | add — new command |
| Data | External Data | Link Data to Shapes (planned) | leave in place |
| Data | External Data | Automatically Link | add — new command |
| Data | External Data | Refresh All (planned as "Refresh Data") | leave in place (rename to Refresh All) |
| Data | External Data | External Data Window (planned, app Show/Hide) | move on ribbon → External Data group |
| Data | Shape Data *(new group)* | Shape Data Window (planned, app Show/Hide) | move on ribbon → Shape Data |
| Data | Shape Data | Define Shape Data + dialog launcher | add — new commands |
| Data | Data Graphics *(new group)* | Data Graphics gallery (planned as "Data Graphic", app Display Data) | move on ribbon → Data Graphics |
| Data | Data Graphics | Create New Data Graphic, Edit Data Graphic | add — new commands |
| Data | Data Graphics | Legend (planned, app Display Data) | move from ribbon Data → Insert▸Diagram Parts (Visio paints Legend on Insert, not Data) |
| Data | Display Options | Show/Hide Shape Data Window, Show/Hide External Data Window | add — new commands (the app Show/Hide group renames to Display Options; the two window buttons it paints today move into the owning groups above) |
| Data | Display Options | Display Data Graphics | add — new command |
| Data | Display Data *(app group, dissolves)* | — | group removed: Data Graphic → Data Graphics, Legend → Insert▸Diagram Parts |

Images:

| File | Caption (as posted) |
|---|---|
| [images/data/ribbon.png](images/data/ribbon.png) | Ribbon screenshot |
| [images/data/insert-legend-dropdown.png](images/data/insert-legend-dropdown.png) | insert legend dropdown |

## Review

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733658498).

Pre-sweep group order **Proofing · Comments** → Visio: **Proofing · Language ·
Comments · Markup · Reports**. Structural deltas: pull Language out of Proofing
into its own group, add Markup and Reports.

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| Review | Proofing | Spelling (planned) | leave in place |
| Review | Proofing | Thesaurus, Word Count, AutoCorrect Options | add — new commands (scope flag — likely deferred) |
| Review | Language *(new group)* | Language (planned, painted inside Proofing) | move on ribbon → own Language group |
| Review | Language | Translate, Set Proofing Language | add — new commands (scope flag) |
| Review | Comments | New Comment (planned) | leave in place (and becomes the only New Comment — the Insert duplicate is removed per the Insert comment) |
| Review | Comments | Delete Comment, Previous Comment, Next Comment, Show/Hide Comments | add — new commands |
| Review | Markup *(new group)* | Track Markup, Show Markup, Reviewing Pane, Markup Overlays | add — new group (no markup model planned; scope call) |
| Review | Reports *(new group)* | Shape Report, Report Definition, Manage Reports | add — new group (scope call) |

Images:

| File | Caption (as posted) |
|---|---|
| [images/review/ribbon.png](images/review/ribbon.png) | ribbon screenshot |
| [images/review/shape-reports-dialog.png](images/review/shape-reports-dialog.png) | Shape reports dialog |

## View

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733658733).

Pre-sweep group order **Show · Zoom · Visual Aids · Macros** → Visio: **Show ·
Visual Aids · Zoom · Window · Macros**. Structural deltas: move Visual Aids
ahead of Zoom, add Window.

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| View | Views | Presentation Mode | Placeholder |
| View | Show | Rulers ✓, Grid ✓ | leave in place |
| View | Show | Guides (planned) | leave in place (reference lists it in Show ✓) |
| View | Show | Comments ✓ pane toggle | user input required — not in the reference table (Visio keeps the comments pane on Review); where should the pane toggle live? |
| View | Show | Connection Points (planned) | move on ribbon → Visual Aids (Visio lists it there) |
| View | Show | Page Breaks | add — new command |
| View | Show | Task Panes (Shapes, Pan & Zoom…) | add — new command (the stencil pane is docked today; a Task Panes dropdown would own pane visibility) |
| View | Visual Aids | Dynamic Grid ✓ toggle, Snap & Glue ✓ dialog | leave in place |
| View | Visual Aids | Connection Points (from Show) | move on ribbon (see Show row) |
| View | Visual Aids | AutoConnect | add — new command (toggle; the AutoConnect arrow feature itself is the #108 remainder) |
| View | Zoom | Zoom In ✓, Zoom Out ✓, 100% ✓ | leave in place |
| View | Zoom | Zoom… dialog | add — new command (no zoom dialog exists) |
| View | Zoom | Page Width | add — new command |
| View | Zoom | Whole Page | leave in place — app "Fit Window" ✓ is this command (rename at paint time) |
| View | Zoom | Selection ✓ (Shift+Z) | user input required — app extra, not in the reference table; keep (Shift+Z exists) or drop |
| View | Window *(new group)* | New Window, Arrange All, Split, Switch Windows | add — new group; user input required — the app is single-window/single-document, so New Window/Split have no obvious mapping (only Switch Windows over recent documents plausibly maps). Scope call |
| View | Macros | Macros ✓ (status note, M7) | leave in place |

Images:

| File | Caption (as posted) |
|---|---|
| [images/view/ribbon.png](images/view/ribbon.png) | Ribbon screenshot |
| [images/view/task-panes-dropdown.png](images/view/task-panes-dropdown.png) | task panes dropdown |
| [images/view/show-dialog.png](images/view/show-dialog.png) | Show dialog |
| [images/view/visual-aids-dialog.png](images/view/visual-aids-dialog.png) | Visual Aids Dialog |

## Developer

Source: [fidelity-plan comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6733658969).

Pre-sweep group order **Show/Hide · Shape Design · Code** → Visio: **Code ·
Add-ins · Controls · Shape Design · Stencil · Show/Hide**. Structural deltas:
add Add-ins/Controls/Stencil, reorder to Visio.

| Visio Tab | Command Group | Command | Comment |
|---|---|---|---|
| Developer | Code | ShapeSheet ✓ | leave in place |
| Developer | Code | Visual Basic, Macro Security | add — new commands (M7 .vsdm era; likely cut — scope call) |
| Developer | Code | Macros (planned M7) | user input required — duplicate: the reference lists Macros on View *and* Developer▸Code, and the live button is View▸Macros; keep one (recommend View) |
| Developer | Add-ins *(new group)* | COM Add-Ins, Visio Add-ins, Add-in Manager (M8) | add — new group (M8; scope call) |
| Developer | Controls *(new group)* | Insert Control, Design Mode, Properties | add — new group (ActiveX-era; likely cut — scope call) |
| Developer | Shape Design | Operations, Behavior, Protection (planned) | leave in place |
| Developer | Shape Design | Shape Design (operation entry), ShapeSheet (second listing) | add — the reference double-lists ShapeSheet (Code + Shape Design); paint once |
| Developer | Stencil *(new group)* | Edit Stencil, New Stencil, Save Stencil, Stencil Settings | add — new group; user input required — scope (the stencil pane opens/manages masters; editing them isn't planned) |
| Developer | Show/Hide | Show ShapeSheet ✓ | leave in place (ShapeSheet legitimately appears in Code *and* Show/Hide, exactly as Visio does) |
| Developer | Show/Hide | mm/in ✓ unit toggle | user input required — app-only (Visio sets units via File▸Options / dialogs, no ribbon toggle); keep or move |
| Developer | Show/Hide | Drawing Explorer (planned) | leave in place (real Visio 2016 carries it in Show/Hide; the reference table compresses it into "Show Panes") |
| Developer | Show/Hide | Show Document Stencil, Show Panes | add — new commands |

Images:

| File | Caption (as posted) |
|---|---|
| [images/developer/ribbon.png](images/developer/ribbon.png) | Developer ribbon screenshot |

## Container Tools (contextual)

Source: [container-tab comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6735364848)
(ribbon shot only — no structure table posted; the tab had no reference beyond
this shot).

Images:

| File | Caption (as posted) |
|---|---|
| [images/container-tools/ribbon.png](images/container-tools/ribbon.png) | Contextual Container tab — screenshot of ribbon |

## Original #50 reference set (real Visio 2016 strips)

Source: [issue #50 body](https://github.com/baradhili/DiagramCraft/issues/50)
(the calibration pair that opened the fidelity work). Note from #50: the
reference shots use a different Office theme variant — structural facts carry
over while the app keeps the Office-2016 "Colorful" green scheme.

| File | Caption (as posted) |
|---|---|
| [images/visio2016-50/app-home-2026-10.png](images/visio2016-50/app-home-2026-10.png) | current Home ribbon in App (as of #50, 2026-10) |
| [images/visio2016-50/visio2016-home.png](images/visio2016-50/visio2016-home.png) | Real Visio 2016 home ribbon |
| [images/visio2016-50/visio2016-insert.png](images/visio2016-50/visio2016-insert.png) | Real Visio 2016 Insert Ribbon |
| [images/visio2016-50/visio2016-design.png](images/visio2016-50/visio2016-design.png) | Real Visio 2016 Design Ribbon |
| [images/visio2016-50/visio2016-data.png](images/visio2016-50/visio2016-data.png) | Real Data ribbon |
| [images/visio2016-50/visio2016-review.png](images/visio2016-50/visio2016-review.png) | Real Review ribbon |
| [images/visio2016-50/visio2016-view.png](images/visio2016-50/visio2016-view.png) | Real View ribbon |
| [images/visio2016-50/visio2016-developer.png](images/visio2016-50/visio2016-developer.png) | Real Developer ribbon |

## What landed (0.2.11)

From the completion
[comment](https://github.com/baradhili/DiagramCraft/issues/252#issuecomment-6741180415)
(PR #218, nine commits `1b7a6ee..f6fb19f`, pushed 2026-11-09). Every painted
tab follows its disposition table's Visio group order and content:

- **Home** — Clipboard · Font · Paragraph · Tools · Shape Styles · Arrange ·
  **Editing** (new). Wired additions: **Group/Ungroup** (selection-based, one
  Macro, #95 nesting kept), **Rotate L/R** lifted from the ctx menu. Tools
  gained the Text/Rectangle/Ellipse/Line/Stamp placeholder tier; Font dropped
  Sub/Superscript/Clear Formatting and Paragraph dropped Line Spacing (both →
  the text dialog's tabs per the disposition); Paragraph gained Justify.
- **Insert** — Pages · Illustrations · Diagram Parts · Links · Text. The #156
  Containers… gallery moved in from Design, Connector painted here as Visio
  does, Legend placeholder (from Data), Title/Border & Title/Chart/CAD
  placeholders, **Hyperlink wired** to the #28/#71 dialog, New Page grew the
  Background Page split entry. Comments group dropped (Review owns it).
- **Design** — **Page Setup · Themes · Variants · Layout** (+ Backgrounds
  dialog placeholder): Page Setup leads with Scale; Variants split out; Layout
  fed from the removed Process tab (owner ruling 2026-11-09: no Process tab;
  Swimlane/Check Diagram/Import Flowchart Data were all placeholders and are
  dropped with it).
- **Data** — External Data · Shape Data · Data Graphics · Display Options (M6
  placeholders); Refresh → Refresh All.
- **Review** — Proofing · Language · Comments · Markup · Reports.
- **View** — Views (Presentation Mode placeholder) · Show · Visual Aids (now
  ahead of Zoom; absorbed Connection Points, gained AutoConnect) · Zoom ("Fit
  Window" → **Whole Page**; Page Width/Zoom… placeholders; Selection kept —
  Q5 default) · Window (placeholder) · Macros.
- **Developer** — Code · Add-ins · Controls · Shape Design · Stencil ·
  Show/Hide; ShapeSheet painted once, Macros lives on View only.
- **Container Tools** — reshaped against the reference shot: Size · Container
  Styles · Heading Style · **Membership**; **Disband Container is wired**
  (member release + removal in one undo step).

Cross-cutting: per-tab layouts live in `crates/dc-ui/src/ribbon/` (app.rs keeps
a `TabCtx` snapshot + dispatch); **Open Sans** (OFL) is the chrome font (the
ONLYOFFICE suite verdict — font yes, icons no: DocSpace kit has app icons
only, web-apps ships raster PNG sprites, so MDI stays); a compact icon-only
tier with accessible alt names (`RibbonButton::alt`) keeps each tab's full
group set inside 1280 px; goldens regenerated fresh (the fuzzy comparator had
let stale references pass).

**Deferred on purpose (parked on #252, not new issues):** Visio's Select
split-button dropdown (the Select All / Select by Type / Lasso cluster stays
beside Clipboard, wired); every `(planned)` button above carries its milestone
in its tooltip. Open scope calls from the tables remain as flagged
placeholders (Markup/Reports model, Stencil editing, Controls, Window group).
