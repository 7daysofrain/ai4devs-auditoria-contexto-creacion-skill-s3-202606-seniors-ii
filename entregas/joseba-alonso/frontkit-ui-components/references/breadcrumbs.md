# Breadcrumbs — `dtech-breadcrumbs`

Shows the navigation trail to the current page. Items collapse into a "…" menu when there
are 4 or more. By default each item navigates via its `path`; set `raiseEventOnItemClick`
to handle clicks yourself instead.

- **Component**: `BreadcrumbsComponent`
- **Style**: **NgModule-based** (`standalone: false`). Import `DtechBreadcrumbsModule`.

## Import

```typescript
import { DtechBreadcrumbsModule } from '@dtech/frontkit-ui';
import { LinkOptions } from '@usitsdasdesign/dds-ng/shared';

@Component({
  // ...
  imports: [DtechBreadcrumbsModule],
})
export class MyPageComponent {
  protected readonly trail: LinkOptions[] = [
    { title: 'Components', path: '/components' },
    { title: 'Breadcrumbs', path: '/components/breadcrumbs' },
  ];
}
```

## Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `LinkOptions[]` | `[]` | The trail. Each item has `title` and `path`. |
| `size` | `string \| Size` | from DDS config (`md`) | Breadcrumb size. |
| `theme` | `string \| Themes` | `Themes.green` | Visual theme (e.g. `green`, `dark`, `white`). |
| `isInverse` | `boolean` | `false` | Inverse colours for dark backgrounds. |
| `maxWidth` | `string` | `'none'` | Max width of the breadcrumbs container. |
| `maxLinkWidth` | `string` | `'none'` | Max width of each link (truncation). |
| `customClass` | `string` | `''` | Extra CSS class on the wrapper. |
| `raiseEventOnItemClick` | `boolean` | `false` | Emit `itemClick` instead of navigating. |

## Outputs

| Output | Type | Description |
| --- | --- | --- |
| `itemClick` | `EventEmitter<LinkOptions>` | Emitted when a link is clicked **and** `raiseEventOnItemClick` is `true`. |

## Types

```typescript
import { LinkOptions, Size, Themes } from '@usitsdasdesign/dds-ng/shared';
// LinkOptions: { title: string; path: string; ... }
// Size:        sm | md | lg
```

## Usage

```html
<!-- Default: links navigate via their path -->
<dtech-breadcrumbs [items]="trail" />

<!-- Handle clicks yourself instead of navigating -->
<dtech-breadcrumbs
  [items]="trail"
  [raiseEventOnItemClick]="true"
  (itemClick)="onCrumbClick($event)" />
```

```typescript
protected onCrumbClick(link: LinkOptions): void {
  // custom navigation / analytics
}
```
