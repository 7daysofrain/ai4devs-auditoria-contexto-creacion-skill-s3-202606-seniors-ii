# Status indicator — `dtech-status-indicator`

A circular icon that conveys a semantic state (success / warning / error / information /
neutral). The icon is chosen automatically from `type`, but can be overridden.

- **Component**: `StatusIndicatorComponent`
- **Style**: **NgModule-based** (`standalone: false`). Import `DtechStatusIndicatorModule`.
- Renders a `dtech-icon` internally, so the host must also provide `DtechIconModule`.

## Import

```typescript
import { DtechStatusIndicatorModule, DtechIconModule } from '@dtech/frontkit-ui';

@Component({
  // ...
  imports: [DtechStatusIndicatorModule, DtechIconModule],
})
export class MyPageComponent {}
```

## Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `string \| DtechStatusIndicatorType` | `Success` | Semantic state; also sets the default icon. |
| `icon` | `string \| DtechIcon \| null` | derived from `type` | Override the auto-selected icon. |
| `size` | `string \| Size` | `Size.md` | Indicator size (`sm` \| `md` \| `lg`). |
| `isInverse` | `boolean` | `false` | Inverse styling for dark backgrounds. |

No outputs.

## Enums / accepted values

```typescript
import { DtechStatusIndicatorType, DtechIcon } from '@dtech/frontkit-ui';
import { Size } from '@usitsdasdesign/dds-ng/shared';

// DtechStatusIndicatorType: Error | Information | Neutral | Success | Warning
// Size:                     sm | md | lg
```

Default icon per type: `Success → Tick`, `Error → Close`, `Warning → ExclaimationMarkInRoundel`,
`Information → Information`, `Neutral → Attachment`. Set `icon` only to override this.
Unknown values log an error and keep the default.

## Usage

```html
<!-- Auto icon from type -->
<dtech-status-indicator type="Success" />
<dtech-status-indicator type="Warning" />
<dtech-status-indicator type="Error" />

<!-- On a dark background, larger, with an explicit icon -->
<dtech-status-indicator
  type="Information"
  size="lg"
  [isInverse]="true" />
```
