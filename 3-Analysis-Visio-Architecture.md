> **Adapted wiki copy.** Canonical source: `Analysis/02-architecture-and-modules.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# 02 — Architecture and module decomposition

## Boot architecture

Observed chain (VISIO.EXE Ghidra evidence + import-table parse):

```
VISIO.EXE entry (CRT init, ~125 tiny procedures, .text = 4.6 KB)
  └─ WinMain calls the single application import:
     VISLIB.dll  ordinal #1        ← the whole application
```

- VISIO.EXE imports (PE import-directory parse, 2026-10-14):
  `VISLIB.dll` → **ordinal#1** only; plus `VCRUNTIME140.dll`,
  `api-ms-win-crt-*` (CRT), `KERNEL32.dll` (SEH/telemetry/process plumbing).
  No GDI/User32/COM imports at all in the EXE.
- VISLIB.DLL export directory: 3 functions, ordinal base 1:
  `DllCanUnloadNow`, `DllGetClassObject` (named) + ordinal#1 (unnamed).
  I.e. VISLIB is simultaneously (a) the application body and (b) a COM
  in-proc server class factory ("A running instance of Visio. ProgId:
  \"Visio.Application\"" — wide-string in VISLIB bytes).

This is the standard modern-Office "stub EXE + engine DLL" pattern. A Linux
reimplementation can collapse it into one binary plus a library crate; the
interesting boundary is *inside* VISLIB.

## Visio-specific module inventory (local reference install)

| Module | Size | Role (observed/inferred) |
|--------|------|--------------------------|
| `VISIO.EXE` | 1.3 MB | Launcher + icon/version resources (184 icon resource entries) |
| `VISLIB.DLL` | 27.2 MB | **Core engine**: object model, ShapeSheet evaluation, VSD/VSDX I/O, rendering, automation, layout |
| `VISBRGR.DLL` | 15.5 MB | Large satellite (name suggests "Visio bridge/graphics"); not yet deep-analyzed |
| `VISSHE.DLL` | 0.9 MB | Shell/UI helper (name suggests "Visio shell") |
| `VISOCX.DLL` | 0.3 MB | ActiveX drawing control (embedding host) |
| `VISUTILS.DLL` | 0.8 MB | Utilities |
| `VISWEB.DLL` | 1.2 MB | Web publishing / Save-as-HTML |
| `VISCOLOR.DLL`, `VISDLGU.DLL` | 0.1–0.2 MB | Color / dialog resources |
| `DWGDP.DLL` | 9.0 MB | AutoCAD DWG import datapath |
| `DWGCNV.DLL` | 0.2 MB | DWG conversion helper |
| `ORGCHART.EXE` | — | Organization chart wizard |
| `VPREVIEW.EXE` | — | Shell preview handler |
| `VISICON.EXE` | 2.4 MB | Icon/resource tool |
| `*.VSL` (e.g. `ELECTRICAL.VSL`) | — | Visio add-on libraries (COM add-ins) |
| `Microsoft.Office.Interop.Visio*.dll` | — | Managed interop assemblies |
| `Visio Content/1033/*` | — | VSTX/VSSX templates & stencils (format specimens) |

Shared Office infrastructure also present and load-bearing for a real port
surface: `mso.dll`-family (not in tree excerpt but referenced), MSORES,
`cpprest140_2_6.dll` (HTTP client — co-authoring/upload-download paths:
strings `base.vsdx`, `upload.vsdx`, `download.vsdx`, `coauthWorking.vsdx`
in VISLIB indicate OPC-file coauthoring flows).

## Internal subsystems of VISLIB.DLL (from RTTI/string inventory)

- **Document/object model** — `CCell`, `CCellPro`, `CConnect`, `CConnects`,
  `CConnectPro`, `CDataConnection`, `CDataRecordset*`, `CPageSheet`,
  comments, hyperlinks, layers, containers, callouts.
- **ShapeSheet/compat conversion** — large `CDMConvert*` family
  (`CDMConvertDocument`, `CDMConvertMaster`, `CDMConvertPageSheet`,
  `CDMConvertCharPropSection`, …) — converts older documents/masters to the
  current model (version-migration machinery).
- **XML persistence (VSDX)** — `CXMLReader`, `CXMLWriter`-family,
  `CXMLInfoSetParserImpl`, `CXMLParserInterface`, and keyed object mapping
  `CXMLObjKey`, `CXMLObjKey_Cell`, `CXMLObjKey_ColorEntry`, `CXMLObjKey_Sheet`.
- **Auto-layout / routing** — the `@Visgrf` namespace (50 classes):
  `ArcLayoutConnector`, `ArcLayoutNode`, `ArcLayoutLink`, `ArcLayoutRegion`,
  `ArcConnectionPoint`, `ArcLineSegment`, … (connector routing + container
  layout engine).
- **Office XML packaging** — `@MOX` namespace (`CBaseApplicationDocumentsUser@MOX`)
  tying into the shared Office OPC stack.
- **Automation (COM)** — dual interfaces and events (see
  [04-object-model.md](3-Analysis-Object-Model)).

## Linux mapping implications

1. One Rust workspace; `vsdx` parsing/model crate replaces the CXML*/OPC layer.
2. The launcher/engine split disappears (single `dc` binary).
3. COM automation → replace with a native scripting surface (e.g. JSON-RPC or
   an embedded script runtime) — the interface inventory in doc 04 becomes the
   API checklist.
4. GDI/Direct2D rendering → an abstract `Canvas` trait with an SVG writer as
   the first backend (also the test oracle).
5. `@Visgrf` routing/layout → later-phase cleanroom module.
