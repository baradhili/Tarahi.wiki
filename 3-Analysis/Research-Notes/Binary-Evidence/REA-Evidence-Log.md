> **Adapted wiki copy.** Canonical source: `Analysis/evidence/rea-evidence-log.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# REA evidence log

Sessions of 2026-10-14/15, REA 6.4.0 (`rea` MCP server + `rea-agents@6.4.0`
CLI), Ghidra 12.1.4 provider. Target paths under `Sample/Office16/`.

## VISIO.EXE (SHA-256 e4e330426a349a7f8b7ca0d856d317b026a292c47664552d7049f1349cfbb18f)

| Evidence ID | Operation | What it established |
|-------------|-----------|---------------------|
| `ev_cd8cd78facb33b01eb945e67f4c8ed6bb25877fa1875f0be1749f8ceb47e71db` | binary_overview | PE32+ x86-64, 8 segments, .text 4,608 B, .rsrc 1,333,760 B, 125 procedures, 88 strings |
| `ev_91571a673212b5349ebd01ceaed80238107f30bb03ad554c5f739b8c0d19ba6e` | list_strings | version resource (16.0.5569.1000, Microsoft Visio / Office 2016, MOSEVersion BETA), embedded RT_MANIFEST, imports incl. `VISLIB.dll` |
| `ev_ce89f42f80df4143ef9457fc4816bb28d4b1e9bcb8b70a1d5e8ebd25357cc298` | inspect_pe_resources | resource directory at RVA 0x6000; 184 icon entries; version + manifest parts |
| `ev_159343d26b64efd0b834a75d859cb64b0afc58a28563840c70b9e002e2cb6c77` | procedure_pseudo_code(entry) | stock CRT entry → `FUN_140001200` (scrt common main) |
| `ev_ea74b9b15506cea166b417a762debe701aff8f444373717dfa91b2282a41d7b6` | search_procedures("Visio") | empty — no named Visio functions (ordinal import confirmed) |
| `ev_bde9c610b002099f6175bc8afc5adadaf591cd19ad8ab0e9c9d144ed16d7a491` | find_xrefs_to_name("VISLIB.dll") | unresolved in procedure inventory; import is by ordinal |

Session closed cleanly (`close_binary`).

Complementary deterministic parses (documented in the analysis docs, performed
with local scripts — same shipped bytes):
- PE import directory walk: `VISLIB.dll` → ordinal#1 only (plus CRT/KERNEL32
  lists quoted in doc 03).
- VISLIB.DLL export directory walk: 3 exports, base 1, names
  `DllCanUnloadNow`, `DllGetClassObject`; wide FileVersion 16.0.5569.1000.

## VISLIB.DLL (SHA-256 07ae9e600efc2e93ff83f8fa76b8ea6014057eb624673705cd5ae5ccbec5a848)

**2026-10-14 (MCP):** `open_binary` bound the target; three
`binary_overview` calls timed out at the client's 60 s budget. Root cause
(diagnosed 2026-10-15): the Ghidra provider discards its ephemeral database
when a request is cancelled, so each timeout restarted the 27 MB import —
the analysis can never complete through MCP on this target size. The
session was left open when the run was stopped at the user's request;
nothing persisted.

**2026-10-15 (CLI completion):** analysis finished via
`npx -y rea-agents@6.4.0 analyze Sample/Office16/VISLIB.DLL --provider
ghidra --snapshot /tmp/vislib-ghidra.snapshot --format json` with
`REA_GHIDRA_STARTUP_TIMEOUT_MS=3600000` (package default: 330,000 ms).
Wall time ≈ 10 min per CLI invocation (the snapshot binds identity/profile
only; every invocation re-imports). Raw Evidence JSON archived in
`rea-json/`:

| Evidence ID | Operation | What it established |
|-------------|-----------|---------------------|
| `ev_8fcd6842b86aa51722d825413836176079b5d7b846688e0759762e77bfa8f864` | binary_overview (CLI) | 108,749 procedures, 16,602 strings, segment table incl. 13.8 MB `.text`; image base 0x180000000 |
| `ev_74782a75efa16fc4d78393021658f01da69b6911d8331e54bd0c7140480ef608` | search_strings("VisioDocument") | `VisioDocument` at 0x180d64950 (legacy `.vsd` OLE stream name), RTTI `.?AVVisioDocumentContext@@`, `TempVisioDocument` |
| `ev_61ebfe1be8f1caf7c59b5b31ecf895db8abbbc9ced1bb3086861a0f679e85221` | analyze_function(0x180013250) | ordinal#1 boot trampoline: MFC module-state + OOM policy → engine init/run; E_FAIL on init failure |
| `ev_1dfb68af74c8824f670de7d1dbd0bc734efdd42b869ecce363b99d7a8e73e167` | analyze_function(0x180b80d84) | `DllGetClassObject`: recovered `HRESULT __stdcall (IID*, IID*, LPVOID*)`; calls ordinal#1 in mode 2 (COM in-proc boot), then three sequential factory resolvers (0x180c10a7c, 0x180b81384, 0x180b84080) |

Supporting deterministic parses of shipped bytes (2026-10-14, local
scripts): export-directory walk (3 exports, ordinal base 1, VAs above);
2,430 unique RTTI type names; 58 `IV*` interfaces; ProgIDs and
`.vsd/.vsdm/.vsdx` extensions; coauthoring temp-file names;
`Connect.FromPart` glue-semantics strings.

## Shipped-content format evidence (direct OPC inspection, not REA)

- `BASICCIRCUIT_DIAGRAM_M.VSTX`: part listing (26 entries), `document.xml`,
  `pages/page1.xml` shape encoding, `masters/master8.xml` geometry section.
- `ADO_M.VSSX`: `[Content_Types].xml` override table, `pages.xml` page-sheet
  cells.
- `visio.exe.manifest`, `VISIO.VisualElementsManifest.xml`: full text read.

## Limitations / unknowns carried forward

1. Ghidra function-level coverage of VISLIB.DLL is now started but narrow
   (boot ordinal + DllGetClassObject + one string search); the remaining
   follow-ups are listed in doc 08 (factory resolvers, `VisioDocument`
   xrefs, persistence anchors). VISBRGR/VISSHE/DWGDP satellites remain
   header/RTTI-level only.
2. Legacy `.vsd` OLE binary stream format — not reversed (M6 in doc 07);
   the stream name anchor (`VisioDocument`) is now confirmed.
3. `@Visgrf` layout algorithms — names enumerated only, no algorithmic
   detail; must be cleanroom-designed.
4. `strings(1)` sweeps (2026-10-14) and Ghidra's 16,602 defined-string
   inventory (2026-10-15) use different admission rules; both are recorded
   with their method.
5. Operational: for targets whose Ghidra analysis exceeds ~60 s, use the
   CLI with `REA_GHIDRA_STARTUP_TIMEOUT_MS=3600000`; MCP cancels and
   discards the ephemeral database at its per-call budget (doc 08
   preamble).

## Session 2026-10-25 — Visio 2016 internal stencil census (for GitHub #63)

REA MCP (`rea-agents@6.4.0`), archive route. Targets under
`Sample/Office16/Visio Content/1033/`.

### BASIC_U.VSSX (SHA-256 dbe46dcecbcb9034417944ee8e4983d22e85b400bd27d09085964216677abd51)

| Evidence ID | Operation | What it established |
|-------------|-----------|---------------------|
| `ev_9c122852372b8bf77b64e3c2e5ab0880e785b85ed590f69af0bb805063a142df` | inspect_artifact | 60-part graph: `masters.xml` (103 KB) + `master1..48.xml` + `pages.xml` + `windows.xml` + docProps |
| `ev_70ad430436cc73b2c4e0d3f1e95e623b8122e73da0ce4aaa88cf4f5d782ae2ce` | extract_artifact | containment-verified extraction to REA temp dir (outside the repo) |

Session closed cleanly (`close_binary`).

### Findings (census scripted over the shipped bytes; names/counts only — no Microsoft content copied)

- 431 stencils ship in a **flat** folder (no category subfolders — the More
  Shapes taxonomy is a static in-product menu, observed in #63's screenshot).
- Unit pairing: `_U` (US) / `_M` (metric) file pairs, 214/217; pairing is
  catalog-level — `docProps/custom.xml` `_VPID_ALTERNATENAMES` cross-links
  `_U`/`_M`/legacy `.vss` names.
- Masters per stencil 2–79 (median 21); 10,254 masters total; display title =
  `docProps/core.xml` `dc:title` ("Basic Shapes", "Active Directory Objects", …).
- Master element attributes (BASIC_U census): AlignName, BaseID, Hidden, ID,
  IconSize, IconUpdate, IsCustomName, IsCustomNameU, MasterType, MatchByName,
  Name, NameU, PatternFlags, Prompt, UniqueID — **no quick-shapes flag**:
  Quick Shapes membership is app-level state, not file content. (Distinct from
  `QuickStyle*` theme cells in document.xml — name collision, unrelated.)
- Shipped stencils persist an **empty** `visio/windows.xml` — pane/window
  state is session/app state, never stencil content.
- No icon/image parts in stencils: master previews are rendered from geometry
  (same approach as our `render_master` contact sheets).
- VISLIB.DLL UTF-16 string table: "Quick Shapes", "Shapes Window: Quick
  Shapes View", "Open My Shapes Popup", "Add To My Shapes Popup"; references
  9 auto-opened companion stencils by filename — Basic, bckgrn (backgrounds),
  bordrs (borders/titles), dvcall, legend, orgico, sdcall (callouts),
  sdcont (containers), theme — containers/callouts/legend are first-class
  built-ins.
