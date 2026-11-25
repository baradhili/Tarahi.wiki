> **Adapted wiki copy.** Canonical source: `Analysis/01-target-identity.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# 01 — Target identity

## Sample provenance

The sample is a Microsoft Office/Visio 2016 ("Office16") Click-to-Run
installation tree at `Sample/Office16/` (~1.1 GB, 203 top-level entries,
mixed file dates 2015-07-30 … 2025). The user-identified target for review is
its main executable.

## Version identity (observed)

From the `VISIO.EXE` version resource (REA string inventory, Evidence
`ev_91571a67…`):

- `FileDescription`: "Microsoft Visio"
- `FileVersion` / `ProductVersion`: **16.0.5569.1000**
- `ProductName`: "Microsoft Office 2016"
- `InternalName` / `OriginalFilename`: `VISIO.EXE`
- `MOSEVersion`: `BETA` (pre-release channel marker on this build)
- CompanyName: Microsoft Corporation; trademark block mentions
  ShapeSheet/SmartShapes/Visio marks.

`VISLIB.DLL` carries the same `FileVersion` `16.0.5569.1000`
(wide-string scan of shipped bytes), i.e. EXE and engine DLL are the same
build.

Build 16.0.5569.1000 corresponds to the Visio 2016 RTM-era line
(2015 time-base dates on most files, e.g. VISIO.EXE resources timestamped
Jul 30–31 2015).

## Core binaries

| File | Size (bytes) | SHA-256 |
|------|--------------|---------|
| `VISIO.EXE` | 1,365,200 | `e4e330426a349a7f8b7ca0d856d317b026a292c47664552d7049f1349cfbb18f` |
| `VISLIB.DLL` | 27,221,728 | `07ae9e600efc2e93ff83f8fa76b8ea6014057eb624673705cd5ae5ccbec5a848` |

VISIO.EXE MD5 (for cross-referencing): `b901626445c27608436551bf1ec52123`.

Both are **PE32+ x86-64** images. VISIO.EXE: 6 sections, GUI subsystem.
VISLIB.DLL: 8 sections (`.text` ≈ 13.8 MB).

## Shipped content (format specimens)

`Sample/Office16/Visio Content/1033/` contains hundreds of
`*.VSTX` (templates), `*.VSSX` (stencils) and a few `*.XML` data files —
real-world specimens of the VSDX-family OPC/XML format used for format
characterization in [05-file-formats.md](3-Analysis-Research-Format-Interop-VSDX).
`visio.exe.manifest` and `VISIO.VisualElementsManifest.xml` sit beside the
EXE (analyzed in [03](3-Analysis-Research-Binary-Visio-EXE)).
