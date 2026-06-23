# Badge — `dtech-badge`

A compact coloured chip used to label or categorise an item (status, count, tag). It can
show an optional text label positioned to the left or right of the badge.

- **Component**: `DtechBadgeComponent`
- **Style**: **Standalone** (signal-based `input()` API). Import the component directly.

## Import

```typescript
import { DtechBadgeComponent } from '@dtech/frontkit-ui';

@Component({
  // ...
  imports: [DtechBadgeComponent],
})
export class MyPageComponent {}
```

## Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string \| undefined` | `undefined` | Optional text shown next to the badge. |
| `labelPosition` | `'Left' \| 'Right'` | `'Left'` | Where the label sits relative to the badge. |
| `colour` | `string \| DtechBadgeColour` | `DtechBadgeColour.Gray` | Badge colour. |
| `shape` | `string \| DtechBadgeShape` | `DtechBadgeShape.Rounded` | Border-radius shape. |
| `showBorder` | `boolean` | `false` | Render a border around the badge. |
| `size` | `string \| Size` | `Size.md` | Badge size (`sm` \| `md` \| `lg`). |

No outputs.

## Enums / accepted values

```typescript
import { DtechBadgeColour, DtechBadgeShape } from '@dtech/frontkit-ui';
import { Size } from '@usitsdasdesign/dds-ng/shared';

// DtechBadgeColour: Red | Blue | Green | Orange | Purple | Gray | Black
// DtechBadgeShape:  Round | Rounded | Squared
// Size:             sm | md | lg
```

Inputs accept either the enum member (`DtechBadgeColour.Green`) or its string literal
(`"Green"`). Unknown values log an error and fall back to the default.

## Usage

```html
<!-- Label-only badge -->
<dtech-badge label="Estado" colour="Green" />

<!-- Square badge with border, label on the right -->
<dtech-badge
  label="Nuevo"
  labelPosition="Right"
  [colour]="DtechBadgeColour.Blue"
  shape="Squared"
  [showBorder]="true"
  size="sm" />
```
