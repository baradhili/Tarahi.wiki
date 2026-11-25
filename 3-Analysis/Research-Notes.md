> **Adapted wiki copy.** Canonical source: `Analysis/README.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# DiagramCraft — Visio 2016 Reverse-Engineering Analysis

Analysis of the shipped Microsoft Visio 2016 (16.0.5569.1000) installation in
`Sample/Office16/`, performed with REA (Ghidra 12.1.4 provider) plus direct
shipped-artifact inspection, to inform a Linux reimplementation ("DiagramCraft")
in Rust.

> Interoperability note: this analysis is for interoperability/reimplementation
> purposes. Artifacts record factual observations (identifiers, structure,
> format layouts, hashes) and small excerpts needed to describe behavior. No
> Microsoft code, resources, or content files are copied into this repository,
> and the reimplementation is written from the recorded behavioral/format
> observations, not from decompiled source.

## Document index

| Doc | Contents |
|-----|----------|
| [01-target-identity.md](Research-Notes/Target-Identity.md) | What the sample is; hashes, versions, provenance |
| [02-architecture-and-modules.md](Visio-Architecture.md) | Process/module decomposition: VISIO.EXE stub, VISLIB.DLL engine, satellite DLLs |
| [03-visio-exe-binary-structure.md](Research-Notes/Binary-Evidence/Visio-EXE-Binary-Structure.md) | Ghidra-level evidence for the launcher PE |
| [04-object-model.md](Object-Model.md) | C++ class inventory (RTTI), COM automation surface |
| [05-file-formats.md](Research-Notes/Format-Interop-VSDX.md) | VSDX (OPC/XML) format layout from shipped artifacts; legacy VSD notes |
| [06-geometry-and-units.md](Geometry-and-Units.md) | ShapeSheet cells, geometry rows, units, formula language |
| [07-linux-reconstruction-plan.md](Feasibility/Technical-Feasibility.md) | Mapping of findings → Rust workspace design and milestones |
| [08-vislib-ghidra-deep-dive.md](Research-Notes/Binary-Evidence/Vislib-Ghidra-Deep-Dive.md) | Completed Ghidra pass on VISLIB.DLL: inventory, boot ordinal, COM factory (decompiled) |
| [evidence/rea-evidence-log.md](Research-Notes/Binary-Evidence/REA-Evidence-Log.md) | REA Evidence IDs, methods, and coverage limitations |
| `evidence/rea-json/` | Raw REA Evidence JSON for the VISLIB deep-dive operations |

## Headline findings

1. **VISIO.EXE is a 1.3 MB launcher, not the application.** Its `.text` is
   4.6 KB (125 procedures). It imports exactly one non-CRT function:
   `VISLIB.dll` **ordinal #1**. The entire application boots through that
   single ordinal export.
2. **VISLIB.DLL (27.2 MB, ~13.8 MB of code) is the application**: document
   model, file I/O, rendering, automation, layout. It is also a COM in-proc
   server (`DllGetClassObject`/`DllCanUnloadNow`).
3. **The document model is a spreadsheet**: every shape/page/style/master is a
   sheet of named cells (`N`/`V`/`U`/`F` attributes) with formula inheritance
   (`F='Inh'`, `Width*0.5`, `THEMEVAL(...)`). Reimplementing the cell/formula
   engine is the core of a Linux version.
4. **VSDX (2013+) is OPC + XML** — a ZIP of `visio/document.xml`,
   `pages/pageN.xml`, `masters/masterN.xml`, `windows.xml` — fully
   parseable/writeable without Windows. Legacy `.vsd` is an OLE compound file
   with a proprietary binary serialization (conversion classes `CDMConvert*`
   found in VISLIB).
5. **2,430 RTTI class names** recover the internal object model, including the
   `@Visgrf` connector auto-routing/layout subsystem and `CXMLReader` /
   `CXMLObjKey_*` persistence layer.

## Status / open items

- Ghidra deep pass over VISLIB.DLL **completed 2026-10-15** via the REA CLI
  (MCP's 60 s budget cannot finish a 27 MB module — see doc 08's
  operational note): 108,749 procedures / 16,602 strings inventoried, boot
  ordinal#1 and DllGetClassObject decompiled, `VisioDocument` stream-name
  anchor located. Further targeted dossiers are queued in doc 08.
- Legacy `.vsd` binary format (OLE `VisioDocument` stream) documented at
  survey level only; VSDX is the recommended interop target for v1.
