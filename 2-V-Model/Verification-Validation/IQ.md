# Installation Qualification (IQ)

**System GAMP category:** Category 5

## Contents

- [Domain SHELL](#domain-shell)
  - [IQ-006 — IQ: Visio-2016 shell, canvas chrome and packaging build and suite presence](#iq-006--iq-visio-2016-shell-canvas-chrome-and-packaging-build-and-suite-presence)
  - [IQ-012 — IQ: Accessibility and OS integration (delivered slice) build and suite presence](#iq-012--iq-accessibility-and-os-integration-delivered-slice-build-and-suite-presence)
- [Domain EDITING](#domain-editing)
  - [IQ-007 — IQ: Selection and direct manipulation build and suite presence](#iq-007--iq-selection-and-direct-manipulation-build-and-suite-presence)
  - [IQ-008 — IQ: Context menu, dialogs and containers build and suite presence](#iq-008--iq-context-menu-dialogs-and-containers-build-and-suite-presence)
- [Domain CORE](#domain-core)
  - [IQ-005 — IQ: Editing core with multi-level undo/redo build and suite presence](#iq-005--iq-editing-core-with-multi-level-undoredo-build-and-suite-presence)
  - [IQ-004 — IQ: Page management build and suite presence](#iq-004--iq-page-management-build-and-suite-presence)
  - [IQ-013 — IQ: ShapeSheet inspection and Actions build and suite presence](#iq-013--iq-shapesheet-inspection-and-actions-build-and-suite-presence)
- [Domain TEXT](#domain-text)
  - [IQ-009 — IQ: Text editing and character formatting build and suite presence](#iq-009--iq-text-editing-and-character-formatting-build-and-suite-presence)
- [Domain FORMAT](#domain-format)
  - [IQ-002 — IQ: SVG rendering of Visio geometry, text and theme colors build and suite presence](#iq-002--iq-svg-rendering-of-visio-geometry-text-and-theme-colors-build-and-suite-presence)
  - [IQ-011 — IQ: Theme system (delivered slice) build and suite presence](#iq-011--iq-theme-system-delivered-slice-build-and-suite-presence)
- [Domain DOCUMENTS](#domain-documents)
  - [IQ-001 — IQ: VSDX package open, save and lossless round-trip build and suite presence](#iq-001--iq-vsdx-package-open-save-and-lossless-round-trip-build-and-suite-presence)
  - [IQ-010 — IQ: Document/session management and stencil sources build and suite presence](#iq-010--iq-documentsession-management-and-stencil-sources-build-and-suite-presence)
- [Domain CONTENT](#domain-content)
  - [IQ-003 — IQ: Masters, stencils and shape placement build and suite presence](#iq-003--iq-masters-stencils-and-shape-placement-build-and-suite-presence)

## Domain SHELL

### IQ-006 — IQ: Visio-2016 shell, canvas chrome and packaging build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Application Shell | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Visio-2016 shell, canvas chrome and packaging suites (verifies DS-006 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-006

**Trace:** verified-by DS-006

### IQ-012 — IQ: Accessibility and OS integration (delivered slice) build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | SHELL | Accessibility | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Accessibility and OS integration (delivered slice) suites (verifies DS-012 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-012

**Trace:** verified-by DS-012

## Domain EDITING

### IQ-007 — IQ: Selection and direct manipulation build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EDITING | Shape Manipulation | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Selection and direct manipulation suites (verifies DS-007 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-007

**Trace:** verified-by DS-007

### IQ-008 — IQ: Context menu, dialogs and containers build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | EDITING | Shape Manipulation | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Context menu, dialogs and containers suites (verifies DS-008 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-008

**Trace:** verified-by DS-008

## Domain CORE

### IQ-005 — IQ: Editing core with multi-level undo/redo build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Application Shell | TAG-DI | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Editing core with multi-level undo/redo suites (verifies DS-005 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-005

**Trace:** verified-by DS-005

### IQ-004 — IQ: Page management build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Canvas and Layout | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Page management suites (verifies DS-004 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-004

**Trace:** verified-by DS-004

### IQ-013 — IQ: ShapeSheet inspection and Actions build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CORE | Extensibility and Automation | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the ShapeSheet inspection and Actions suites (verifies DS-013 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-013

**Trace:** verified-by DS-013

## Domain TEXT

### IQ-009 — IQ: Text editing and character formatting build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | TEXT | Text | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Text editing and character formatting suites (verifies DS-009 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-009

**Trace:** verified-by DS-009

## Domain FORMAT

### IQ-002 — IQ: SVG rendering of Visio geometry, text and theme colors build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | FORMAT | Visual Formatting | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the SVG rendering of Visio geometry, text and theme colors suites (verifies DS-002 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-002

**Trace:** verified-by DS-002

### IQ-011 — IQ: Theme system (delivered slice) build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | FORMAT | Visual Formatting | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Theme system (delivered slice) suites (verifies DS-011 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-011

**Trace:** verified-by DS-011

## Domain DOCUMENTS

### IQ-001 — IQ: VSDX package open, save and lossless round-trip build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DOCUMENTS | Documents and File Formats | TAG-DI | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the VSDX package open, save and lossless round-trip suites (verifies DS-001 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-001

**Trace:** verified-by DS-001

### IQ-010 — IQ: Document/session management and stencil sources build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | DOCUMENTS | Documents and File Formats | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Document/session management and stencil sources suites (verifies DS-010 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-010

**Trace:** verified-by DS-010

## Domain CONTENT

### IQ-003 — IQ: Masters, stencils and shape placement build and suite presence

| Status | Risk | Domain | Category | Tags | Owner |
| --- | --- | --- | --- | --- | --- |
| pending | — | CONTENT | Shape Manipulation | TAG-IFACE | bret |

### AcceptanceCriteria

```text
Background:
  Given the workspace at the delivered revision
Scenario: build and run the Masters, stencils and shape placement suites (verifies DS-003 installation)
  When cargo build --workspace and the linked OQ suites run
  Then everything builds clean and the suites are green
  # Evidence: CI run URL retained
```

### SourceRef

DS-003

**Trace:** verified-by DS-003

