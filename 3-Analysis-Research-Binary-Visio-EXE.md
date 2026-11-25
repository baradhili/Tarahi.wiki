> **Adapted wiki copy.** Canonical source: `Analysis/03-visio-exe-binary-structure.md` in the project's internal documentation repo. Synced 2026-11-25; the repo copy remains the source of truth.
>
> Path references to `Sample/…` point at the owner's local reference material (a Visio 2016 install and authored fixtures), which is not committed to any public repository.

# 03 — VISIO.EXE binary structure (Ghidra evidence)

All observations from REA MCP (Ghidra 12.1.4 provider) on
`Sample/Office16/VISIO.EXE`, SHA-256 `e4e33042…bb18f`. Evidence IDs in
[evidence/rea-evidence-log.md](3-Analysis-Research-Binary-REA-Evidence-Log).

## PE layout (binary_overview, `ev_cd8cd78f…`)

| Segment | Range | Length |
|---------|-------|--------|
| Headers | 0x140000000–0x140000400 | 1,024 |
| `.text` | 0x140001000–0x140002200 | **4,608** |
| `.rdata` | 0x140003000–0x140003e00 | 3,584 |
| `.data` | 0x140004000–0x140004624 | 1,572 |
| `.pdata` | 0x140005000–0x140005200 | 512 |
| `.rsrc` | 0x140006000–0x14014ba00 | **1,333,760** |
| `.reloc` | 0x14014c000–0x14014c200 | 512 |

125 procedures, 88 defined strings. Image base 0x140000000, ASLR-relocated
(`.reloc` present), x86-64.

The code is a stock MSVC CRT bootstrap: `entry` decompiles as
`FUN_140001030(); FUN_140001200(argc/argv…)` (CRT init → `__scrt_common_main`
→ `wWinMain`) with `__telemetry_main_invoke_trigger`,
`WerRegisterMemoryBlock`, `IsDebuggerPresent`, `QueryPerformanceCounter`
telemetry idioms (`ev_159343d2…`).

## Import table (local PE directory parse, 2026-10-14)

- `VISLIB.dll` → **ordinal#1** (only entry)
- `VCRUNTIME140.dll` → `__C_specific_handler`, `__telemetry_main_*`, `memset`
- `api-ms-win-crt-runtime/heap/stdio/math/locale` → CRT startup
- `KERNEL32.dll` → heap, SEH (`RtlVirtualUnwind`, `RtlLookupFunctionEntry`,
  `RtlCaptureContext`), WER, `VirtualProtect`, `GetStartupInfoW`, …
- No USER32/GDI/OLE imports — the EXE draws nothing and registers no classes.

## Resources (inspect_pe_resources, `ev_ce89f42f…`)

- Resource directory at RVA 0x6000 (file offset 0x2800), 1.33 MB.
- RT_ICON (type 3): **184 id-named icon entries** across many sizes/lang
  1033 — the Visio icon set in multiple DPI variants.
- RT_VERSION with the StringFileInfo block quoted in
  [01-target-identity.md](3-Analysis-Research-Target-Identity).
- RT_MANIFEST (string at 0x14014b600): assembly `Microsoft.Visio.Visio.Exe`,
  optional dependency on `Microsoft.Windows.Common-Controls` 6.0.1.0
  (comctl32 v6 themes).

## Shipped side manifests

- `visio.exe.manifest` (external file): `asInvoker`, supportedOS Win7 → Win10,
  `dpiAware=true`.
- `VISIO.VisualElementsManifest.xml`: Start-screen tile colors/logos
  (Windows 8+ visual elements; cosmetic, no Linux equivalent needed).

## Conclusion

VISIO.EXE contains no Visio logic. Everything the Linux version must
reproduce lives in VISLIB.DLL and its satellites. The launcher's only
responsibilities worth porting are: process entry, COM registration
outsourced to the engine, and shell integration (icons/manifests → desktop
entry / file associations on Linux).
