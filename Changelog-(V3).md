# v3.0.0-alpha.2 (draft)

## 🎉 New features
- **[BREAKING]** Change the `radio-button` layout column sizing from mobile, tablet, desktop to `xxs` - `xxl`
- Support validation modes on radio deselection

# v3.0.0-alpha.1

## 🎉 New features
- Support button size for `reset` and `submit`
- **[BREAKING]** Remove deprecated V2-based apis
  - Remove `text-*`, use `heading-*` and `body-*`
  - Remove `mobile`, `tablet` and `desktop` columns, use the `xxs` - `xxl` columns
  - Remove V2 grid layout for `grid` and `section`
- [a11y] The confirmation prompts in `location-field` and `image-upload` have improved scroll behaviour and focus trapping
- **[WARNING]** Apply cascade layer to component styles with `@layer fee`
- Migrated all components to Linaria
- **[BREAKING]** Remove Styled Components from peer dependencies

## 🐞 Bug fixes
- Fix error when accessing `image-upload` events documentation in Storybook
- Remove extra top spacing from field when label is empty
