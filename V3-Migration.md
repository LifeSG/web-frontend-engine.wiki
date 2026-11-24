# Migrating to V3

The major changes in this version are the migration of `@lifesg/react-design-system` to V4 and the switch from Styled Components (CSS-in-JS) to Linaria (build-time CSS extraction).

Refer to the [Design System V4 migration guide](https://github.com/LifeSG/react-design-system/wiki/Migrating-to-V4) for the full installation instructions and list of breaking changes.

# Changes

## Peer dependencies

Styled Components has been removed as a peer dependency.

## CSS imports

Similar to the FDS, FEE now bundles and imports the CSS styles automatically. 

## Cascade layers

Component styles created by FEE are wrapped in `@layer fee`.

## Columns

The deprecated V1 columns `desktop`, `tablet` and `mobile` have been removed.

### V1/V2 usage

```json
{
  "myField": {
    "uiType": "text-field",
    "label": "My field",
    "columns": { "desktop": 6, "mobile": 4 }
  }
}
```

### V3 usage

```json
{
  "myField": {
    "uiType": "text-field",
    "label": "My field",
    "columns": { "xl": 6, "sm": 4 }
  }
}
```

In general, you can map the columns based on this:

| V1 columns | V2 columns  |
| ---------- | ----------- |
| desktop    | xl, xxl     |
| tablet     | lg          |
| mobile     | xxs, xs, sm |

> For more information, refer to the exact breakpoint values at: [Design system breakpoint documentation](https://designsystem.life.gov.sg/react/index.html?path=/docs/foundations-breakpoint-default--docs)

## Grids

The grid system introduced in FDS V3 is now the default. `customOptions` has been removed from `section` and `grid` elements.

### V1/V2 usage

```json
{
  "myGridSection": {
    "uiType": "section",
    "layoutType": "grid",
    "customOptions": { "gridType": "v3" },
    "children": {
      "myField": {
        "uiType": "text-field",
        "label": "My field",
        "columns": { "xl": 6, "sm": 4 }
      }
    }
  }
}
```

### V3 usage

```json
{
  "myGridSection": {
    "uiType": "section",
    "layoutType": "grid",
    "children": {
      "myField": {
        "uiType": "text-field",
        "label": "My field",
        "columns": { "xl": 6, "sm": 4 }
      }
    }
  }
}
```

## Text

All deprecated `text-*` elements have been removed. Switch to the corresponding `heading-*` and `body-*` elements.

> Note: All font weights are regular by default, set the weight accordingly.

| v1 text        | V2 text     | weight  |
| -------------- | ----------- | ------- |
| text-d1        | heading-xxl | bold    |
| text-d2        | heading-xl  | bold    |
| text-d3        | heading-md  | bold    |
| text-d4        | heading-sm  | bold    |
| text-dbody     | heading-sm  | light   |
| text-h1        | heading-lg  | bold    |
| text-h2        | heading-md  | bold    |
| text-h3        | heading-sm  | bold    |
| text-h4        | heading-xs  | bold    |
| text-h5        | body-md     | bold    |
| text-h6        | body-sm     | bold    |
| text-body      | body-bl     | regular |
| text-bodysmall | body-md     | regular |
| text-xsmall    | body-xs     | regular |

> For more information, refer to: [Design system typography documentation](https://designsystem.life.gov.sg/react/index.html?path=/docs/core-typography--docs)

`ITextSchema` has been removed, use `ITypographySchema` instead.

## Divider

The `desktopCols`, `tabletCols` and `mobileCols` props have been removed. Switch to the new `xxsCols` - `xlCols` grid system.

## Radio button

The `customOptions.layoutType` prop for the toggle variant is now aligned to the FDS breakpoints.

### V2 usage

```
{
  uiType: 'radio',
  customOptions: {
    layoutColumns: {
      mobile: 8,
      tablet: 4,
      desktop: 3,
    },
    styleType: 'toggle'
  }
}
```

### V3 usage

```
{
  uiType: 'radio',
  customOptions: {
    layoutColumns: {
      xxs: 8,
      xs: 8,
      sm: 8,
      md: 4,
      lg: 3,
      xl: 3,
      xxl: 3
    },
    styleType: 'toggle'
  }
}
```

# Troubleshooting

## Specificity

Depending on your project setup, you may encounter specificity issues where styles from `main.css` and FDS component styles take precedence over FEE and your custom styles.

In your CSS entrypoint, include the following cascade layer declaration at the top. This line must be loaded before any other CSS declarations:

```css
@layer main, fds, fee;
```