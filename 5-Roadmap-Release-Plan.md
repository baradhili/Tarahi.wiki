> Distilled from the code repo README (installers, compatibility floor) and `Design/build-plan.md` (release history). Synced 2026-11-25.

# Release Plan

## How releases are cut

- **Tag-driven**: pushing a `v*` tag triggers GitHub Actions, which builds the installers — Windows NSIS installer (+ portable zip), universal macOS dmg, and Linux deb / rpm / AppImage for x86_64 and aarch64.
- **Iteration releases** use prerelease tags (`v0.1.0.a`, …); the numbered series (`v0.1.0`, `v0.2.x`) stays clean.
- Packaging metadata lives in the `dc-ui` manifest (`[package.metadata.deb]`, `[package.metadata.generate-rpm]`), `packaging/installer.nsi`, and `packaging/` (desktop entry, icons, Info.plist).

## Compatibility floor (by design)

Linux artifacts build inside an `ubuntu:22.04` container: **glibc 2.35+ — Ubuntu 22.04+, Debian 12+, Fedora 36+**. The floor is enforced at build time (`GLIBC_FLOOR` symbol check fails the build on drift). The AppImage bundles the dlopen'd X11/dbus client libs but deliberately **not** Wayland client libs (they must match the host's Mesa EGL driver); it ships AppImageUpdate metadata and a `.zsync` sidecar for delta updates.

## Release history

| Version | Content |
|---|---|
| v0.1.0 | first public release — read/render/round-trip/edit + the GUI shell (2026-10-20) |
| v0.1.1 (wave) | render-fidelity set (text-block placement, HorzAlign mapping, ArcTo direction, LinePattern 0) |
| 0.2.1 | ShapeSheet inspector for every shape |
| 0.2.2 | render-path performance (render-on-miss cache, tree reuse, off-thread raster, per-shape layers, live drag previews) |
| 0.2.3 | Shapes pane wave (multi-stencil, search, built-in catalog, Quick Shapes) |
| 0.2.4 | test-architecture wave |
| 0.2.5+ | text editing/metrics, snap & glue, connectors, containers, keytips, i18n, line-jump parity — the continuing depth waves (see the [roadmap](5-Roadmap-Product-Roadmap)) |
