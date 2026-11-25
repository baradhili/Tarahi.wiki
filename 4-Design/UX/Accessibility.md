# Accessibility

> **Status: skeleton.** Delivered accessibility work is specified in the FS accessibility domain (see the [FS export](../../2-V-Model/Requirements/FS), "Accessibility and OS integration" item) and its as-built design in the [DS export](../../2-V-Model/Design/DS).

Known accessibility-relevant mechanics in the shell:

- Ribbon controls carry accessibility labels; keyboard accelerators (including the Alt-keytip two-level keyboard mode) resolve through those labels.
- Dialog keyboard layering (Esc closes the frontmost dialog; Enter confirms) is pinned by headless interaction tests.
- The icon-only compact tier keys off the same labels, so keyboard paths survive icon-only rendering.

This page will collect the full accessibility statement (screen-reader support, high-contrast, input methods) as that work formalizes.
