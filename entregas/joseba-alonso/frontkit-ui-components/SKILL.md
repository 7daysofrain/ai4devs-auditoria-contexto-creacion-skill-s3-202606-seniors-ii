---
name: frontkit-ui-components
description: |-
  Use when working on Angular UI in this workspace and the user wants a small visual
  element — a badge, pill, status tag/chip, colored status label, "Nuevo/Pendiente/Pagada"-style
  tag, status indicator dot, or breadcrumb trail — rather than hand-writing the markup. This is
  the `@dtech/frontkit-ui` library of `dtech-*` components (built on DDS-NG).

  Reach for it whenever someone:
  - asks "is there a component for this / does our library have one / should I build my own?"
  - says "add" or "use" such an element, or builds a feature page "with our own components" instead of raw HTML,
  - adds a colored status column to a table,
  - or needs a `dtech-*` component's selector, inputs/outputs, or import statement (e.g. into a standalone component).

  Consult this before inventing markup or guessing a component's API from its name.
---

# FrontKit UI Components

`@dtech/frontkit-ui` is the workspace's component library: stateless Angular components
that extend the Deloitte Digital Design System (`@usitsdasdesign/dds-ng`). Every component
uses the `dtech-` selector prefix.

This skill helps you **find the right component for a task** and **use its API correctly**
without reading the whole library. It works in two steps:

1. Scan the **component catalogue** below to find the component that fits the need.
2. Read **only that component's reference file** in `references/` for its full API and a
   copy-paste usage example. Don't read every reference file — load just the one(s) you need.

## Component catalogue

Match the user's need (left) to a component, then open its reference file for the API.

| Need it for… | Component | Selector | Reference |
| --- | --- | --- | --- |
| Show the navigation trail / path to the current page | Breadcrumbs | `dtech-breadcrumbs` | [references/breadcrumbs.md](references/breadcrumbs.md) |
| A small coloured status/category tag with a dot (e.g. "Completado", "Pendiente") | Pill | `dtech-pill` | [references/pills.md](references/pills.md) |
| A circular semantic status icon (success / warning / error / info) | Status indicator | `dtech-status-indicator` | [references/status-indicator.md](references/status-indicator.md) |
| A compact coloured label/count chip, optionally with a text label | Badge | `dtech-badge` | [references/badge.md](references/badge.md) |

If none of the above fits, say so plainly and check whether the library has an
undocumented component for it before hand-rolling markup — see "Extending this skill".

## Conventions shared across the library

These hold for every `frontkit-ui` component, so the reference files don't repeat them:

- **Package**: everything is imported from `@dtech/frontkit-ui`.
- **Selector prefix**: `dtech-` (e.g. `dtech-badge`).
- **Two component styles coexist** — each reference file states which one it is:
  - **Standalone** components (newer, signal-based `input()` APIs) are imported directly
    into a host component's `imports: [...]`.
  - **NgModule-based** components (`standalone: false`, classic `@Input()`/`@Output()`)
    are consumed by importing their `Dtech…Module`. Use the module, not the raw component.
- **`Size`** (`sm` | `md` | `lg`) and shared models like **`LinkOptions`** come from
  `@usitsdasdesign/dds-ng/shared`, not from frontkit-ui. Inputs typed `EnumType | string`
  accept either the enum member or its matching string literal (e.g. `"Success"`).
- Invalid enum/string values are ignored at runtime and logged to the console; they fall
  back to the documented default rather than throwing.

## Extending this skill

The catalogue currently covers a starter set. To document another component:

1. Add a row to the catalogue table above (need → selector → reference link).
2. Create `references/<component>.md` following the structure of the existing files
   (Overview · Import · Selector · Inputs · Outputs · Enums/values · Usage · Notes).
3. Source the API from, in order of preference:
   - `libs/ui/docs/<component>/api.json` (pre-extracted Selector/Properties/Events/Methods), if present;
   - the component source under `libs/ui/src/lib/<component>/*.component.ts` (read the
     `@Input()`/`input()` declarations, `@Output()`, the `selector`, and whether it's
     `standalone` or has a `*.module.ts`);
   - the `*.stories.ts` file for a realistic usage template.

Keep each reference file focused on what a developer needs to *use* the component in code.
Design/Figma narrative lives in `libs/ui/docs/<component>/index.md` and is intentionally
out of scope here.
