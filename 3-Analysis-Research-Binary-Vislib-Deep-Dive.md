> **Adapted wiki copy.** Canonical source: `Analysis/08-vislib-ghidra-deep-dive.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.

# 08 — VISLIB.DLL Ghidra deep dive (function-level evidence)

Follow-up pass completed 2026-10-15. The original MCP attempts could not
finish: the 60 s per-call client budget cancels the server-side request, and
per the Ghidra provider's own limitations *a cancelled request discards the
ephemeral database*, so every retry restarted the 27 MB import from zero.
The analysis was completed through the REA CLI
(`npx -y rea-agents@6.4.0 analyze … --provider ghidra`) with
`REA_GHIDRA_STARTUP_TIMEOUT_MS=3600000` (default 330,000 ms is documented in
the package as the absolute deadline for "Ghidra import, analysis, bridge,
and readiness" — a 27 MB module needs ~10 min of uninterrupted analysis on
this workstation). Raw Evidence JSON is archived under
`evidence/rea-json/`.

## Module inventory (binary_overview, `ev_8fcd6842…`)

Image base `0x180000000` (PE32+ DLL):

| Segment | Range | Length |
|---------|-------|--------|
| `.text` | 0x180001000–0x180d2ac00 | **13,802,496** |
| `.rdata` | 0x180d2b000–0x18131de00 | 6,237,696 |
| `.data` | 0x18131e000–0x181620834 | 3,156,020 |
| `.pdata` | 0x181621000–0x1816dd200 | 770,560 |
| `.tls` | 0x1816de000–0x1816e5200 | 29,184 |
| `_RDATA` | 0x1816e6000–0x1816e6200 | 512 |
| `.rsrc` | 0x1816e7000–0x1819c4e00 | 3,005,952 |
| `.reloc` | 0x1819c5000–0x181a14c00 | 326,656 |

**108,749 procedures · 16,602 Ghidra-defined strings.** Dynamic-link
dependencies seen in resolved imports: `MFC140U.DLL` (MFC 140 Unicode),
`MSVCP140.DLL`, API-MS-WIN-CRT — i.e. **Visio 2016 is a dynamic-MFC
application**; its UI stack is MFC `CWinApp`/command-routing, not Win32
raw or Qt-like. For the Linux port this confirms the GUI must be a from
scratch reimplementation (MFC has no port target), which the reconstruction
plan already assumed.

## Exports → engine entry points

Export directory (3 functions, ordinal base 1):

| Export | VA | Role |
|--------|----|------|
| **ordinal #1** (unnamed) | `0x180013250` | engine boot — the single function VISIO.EXE imports |
| `DllCanUnloadNow` | `0x180011f50` | COM server lifetime |
| `DllGetClassObject` | `0x180b80d84` | COM class factory |

## Boot function (ordinal #1) — `ev_61ebfe1b…`

Ghidra decompilation (verbatim, `FUN_180013250`):

```c
undefined4 FUN_180013250(int param_1, undefined8 param_2, undefined4 param_3)
{
  QueryPerformanceCounter((LARGE_INTEGER *)&DAT_1813ad4a8);
  pAVar2 = FUN_1800132f0();                       // AfxGetModuleState
  AFX_MAINTAIN_STATE2::AFX_MAINTAIN_STATE2(local_20, pAVar2);
  _set_new_mode(1);
  std::set_new_handler(FUN_18081ad3c);
  lVar3 = FUN_180013308(param_1 != 0);            // engine init
  if (lVar3 == 0) {
    uVar1 = 0x80004005;                           // E_FAIL
  } else {
    uVar4 = FUN_1800136a4();
    uVar1 = FUN_1800137dc(uVar4, param_1, param_2, param_3);  // engine run
  }
  AFX_MAINTAIN_STATE2::~AFX_MAINTAIN_STATE2(local_20);
  return uVar1;
}
```

Findings:

- The export is a thin HRESULT-returning trampoline into the real engine:
  init (`FUN_180013308`), then run (`FUN_1800137dc`). Failure of init
  returns `E_FAIL`.
- The shared entry prologue (module state + OOM policy + QPC timestamp)
  is used by every engine entry point (see DllGetClassObject below) —
  a single "engine brought-up-once" latch pattern.
- Body is split (hot block at 0x180013250, cold block at 0x18026bd49 —
  exception/unwind path), a hallmark of MSVC /OPT:ICF+cold-splitting; the
  decompiler still reconstructs one function.
- `AFX_MAINTAIN_STATE2` resolves through a local thunk to
  `MFC140U.DLL::AFX_MAINTAIN_STATE2` — MFC module-state switching is
  mandatory around every public entry.

## COM class factory — `DllGetClassObject`, `ev_1dfb68af…`

Recovered signature (verbatim):
`HRESULT __stdcall DllGetClassObject(IID *rclsid, IID *riid, LPVOID *ppv)`.

Control flow (from the decompilation, archived in
`evidence/rea-json/vislib-fn-dllgetclassobject.json`):

1. Same engine-entry prologue as ordinal#1.
2. `FUN_18004d28c(1)` — module lock/begin-scope.
3. **`FUN_180013250(2, 0, 0)` — calls the boot ordinal with mode `2`**
   (the EXE passes its real instance handle; `2` here is the
   in-proc-server init mode). So the COM path and the EXE path converge on
   the same engine boot.
4. Init guard `FUN_1800146dc()`; on failure returns `0x80040111`.
5. Class object resolved by trying **three factory resolvers in order**:
   `FUN_180c10a7c`, then `FUN_180b81384`, then `FUN_180b84080`
   (each takes `(rclsid, riid, ppv)`).
6. `FUN_18004d28c(-1)` releases the lock on the way out.

Interpretation (inferred): VISLIB serves several COM identities
(Application/Document OLE embedding, the drawing control, preview/property
handlers) with factory lookup split across resolver tables. The exact
CLSID→resolver mapping is not yet traced — each resolver reads CLSID-guid
tables in `.rdata`; a targeted `xrefs` pass over their comparison constants
would enumerate served coclasses (next-step item below).

## String search with addresses — `ev_74782a75…`

`"VisioDocument"` (case-insensitive, Ghidra defined-string inventory):

| Address | Value |
|---------|-------|
| `0x180d64950` | `VisioDocument` — the legacy `.vsd` OLE stream name (used by the persistence layer) |
| `0x181394b70` | `.?AVVisioDocumentContext@@` — RTTI type descriptor |
| `0x18154aab8` | `TempVisioDocument` |

The `VisioDocument` literal sitting in `.rdata` near the persistence code
corroborates doc 05: the legacy binary format's OLE compound stream is named
`VisioDocument` — the anchor any future `.vsd` reader must key on.

## How this changes the analysis corpus

- Doc 02's module-role table upgrade: VISLIB confirmed (not inferred) as the
  engine; boot convergence EXE↔COM established by call evidence.
- Doc 04's automation surface gains the factory structure (3 resolvers).
- Doc 05 gains the `VisioDocument` stream-name anchor for the `.vsd` reader.
- The Linux port mapping gains: MFC dependency ⇒ GUI rewrite confirmed;
  engine boot is a single latch ⇒ the Rust `dc` process model can be one
  library with multiple front-ends (CLI today, GUI/automation later) —
  mirroring the observed ordinal#1/mode design.

## Remaining Ghidra follow-ups (each ≈10 min CLI run)

1. Decompile the three factory resolvers (`0x180c10a7c`, `0x180b81384`,
   `0x180b84080`) to enumerate served CLSIDs.
2. `xrefs` on `0x180d64950` (`VisioDocument` string) to map the legacy
   persistence entry points for the `.vsd` reader milestone.
3. Procedure search for `CXMLReader`-adjacent code once anchors (vftable
   addresses from RTTI) are known.
4. `DllMain` and `DllCanUnloadNow` dossiers for the lifetime model.

Operational note for future sessions (also recorded in the evidence log):
use the CLI with `REA_GHIDRA_STARTUP_TIMEOUT_MS=3600000` for any module
larger than a few MB; MCP is fine for VISIO.EXE-sized targets where
analysis fits inside 60 s.
