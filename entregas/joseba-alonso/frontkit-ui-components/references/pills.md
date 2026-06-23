# Pill — `dtech-pill`

A small status/category tag with a coloured dot and projected text content. Use it for
inline state labels such as "Completado", "Pendiente", "Revisión".

- **Component**: `PillComponent`
- **Style**: **NgModule-based** (`standalone: false`). Import `DtechPillModule`.
- The pill text is **projected content** (placed between the tags), not an input.

## Import

```typescript
import { DtechPillModule } from '@dtech/frontkit-ui';

@Component({
  // ...
  imports: [DtechPillModule],
})
export class MyPageComponent {}
```

## Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `string \| DtechPillType` | `DtechPillType.Success` | Semantic type; controls colour and dot. |
| `size` | `string \| Size` | `Size.sm` | Pill size (`sm` \| `md` \| `lg`). |
| `hideDot` | `boolean` | `false` | Hide the leading coloured dot. |

No outputs.

## Enums / accepted values

```typescript
import { DtechPillType } from '@dtech/frontkit-ui';
import { Size } from '@usitsdasdesign/dds-ng/shared';

// DtechPillType: Error | Information | Neutral | Success | Warning
// Size:          sm | md | lg
```

Inputs accept the enum member or its string literal (`"Warning"`). Unknown values log an
error and keep the current/default value.

## Usage

```html
<!-- Basic -->
<dtech-pill type="Neutral">Pendiente</dtech-pill>

<!-- Variants -->
<dtech-pill type="Success">Completado</dtech-pill>
<dtech-pill type="Warning">Revisión</dtech-pill>
<dtech-pill type="Error">Fallido</dtech-pill>

<!-- Larger, without the dot -->
<dtech-pill type="Information" size="md" [hideDot]="true">Informativo</dtech-pill>
```
