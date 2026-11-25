# FAQ

**Is Tarahi affiliated with Microsoft?**
No. It is an independent clean-room reimplementation: built from recorded file-format and application-behavior observations, with public protocol documentation as a secondary reference. No Microsoft code, content, or assets ship with it.

**Why the name "Tarahi"?**
**Tarahi** (طراحی) is the Persian word for *design*.

**Which file formats does it open?**
The VSDX family: `.vsdx` (drawings), `.vstx` (templates), `.vssx` (stencils) — read, write and round-trip losslessly. The legacy binary `.vsd` reader is a planned M6 milestone; `.vsdm` macro files arrive with M7.

**Which platforms are supported?**
Linux, Windows and macOS. Installers build on `v*` release tags (deb/rpm/AppImage, NSIS installer + zip, universal dmg); Linux artifacts target glibc 2.35+.

**Can it really round-trip Visio files without damage?**
That is the release gate: `dc roundtrip --verify` proves canonical-XML, byte-level, model and render equality across the 679-file shipped corpus, and edited packages re-verify after every command-layer edit.

**Where do the requirements live?**
In a VeeTrace requirements pack (GAMP-style URS/FS/DS/IQ/OQ/PQ set), exported to this wiki under [2 — V-Model](../2-V-Model/Overview). The pack is the source of truth; wiki exports are snapshots.

**How can I help?**
File issues, pick up issues, or send narrow, machine-reviewed PRs — see the code repo's "Helping" section for the owner's actual wish list.

**Is it usable today?**
"It's sort of usable!" (the README's own words). The format core is losslessly solid; the GUI is deepening wave by wave — check the [roadmap](../5-Roadmap/Product-Roadmap) for what's in.
