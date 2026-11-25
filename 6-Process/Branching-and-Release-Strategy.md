# Branching & Release Strategy

> Describes the actual practice; the repo-level mechanics (hooks, CI) live in the [code repo](https://github.com/baradhili/Tarahi).

## Branching

- **`main`** is the integration branch; the CI badge on the README tracks it.
- **Wave/milestone branches** accumulate several landed waves of GUI depth (e.g. `feat/v0.4-milestone`, the 0.2.x wave branches); `main` advances when the owner merges the branch.
- **Feature branches** stay narrow (one feature per branch/PR) per the review policy.
- Work items are tracked issue-first on the tracker; branches reference their issue.

## Releases

1. Land and merge the wave/milestone.
2. Push a `v*` tag — CI builds installers (Windows NSIS + zip, macOS dmg, Linux deb/rpm/AppImage on x64 + arm64).
3. Prerelease tags (`v0.1.0.a`, …) iterate; the numbered series stays clean.
4. Linux compatibility floor is enforced at build time (glibc 2.35; the AppImage's Wayland libs deliberately come from the host).

See the [Release Plan](../5-Roadmap/Release-Plan) for the full pipeline and history.
