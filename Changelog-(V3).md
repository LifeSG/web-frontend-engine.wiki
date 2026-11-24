# v3.0.0-alpha.2

## 🎉 New features
- **[BREAKING]** Change the `radio-button` layout column sizing from mobile, tablet, desktop to `xxs` - `xxl`
- Support validation modes on radio deselection
- Dependency updates, including
  - Fixed fields with when-based validation dependencies not revalidating with yup when a dependent field's value changes

## 🐞 Bug fixes
- Fixed `image-upload`'s matches validation rule incorrectly blocking valid file submissions
- Fixed conditional revalidation to run only for dependent fields
- Prevented conditional revalidation from incorrectly clearing top-level errors
- Re-registered `location-field`'s `set-current-location` handler when `isRecaptchaReady` changes
- Prevent scroll wheel from changing numeric field value
- Radio button (toggle)
  - Reverts to undefined on deselection
  - Fill available width when in stretch mode

## 🛡️ Security hardening
- `button`: restrict href to http, https, mailto, and tel schemes only
- `iframe`: validate postMessage origin against the iframe's src by default
- `location-field`: escape search queries before use in regular expressions to prevent excessive processing time (ReDoS)
- `sanitize-html`: restrict allowed attributes to safe defaults (no wildcard)
- Schema-authored CSS (`cssText`) now strips `@import` and `url()` to prevent loading of arbitrary external resources; allowlist layout declarations and resolve CSS escapes before filtering
- Schema regex inputs now capped at 1000 characters by default
- `file-upload`, `e-signature-field`: only fetch prefilled `fileUrl` when it is an `http(s)` URL
- `FileHelper`: restrict file names to safe characters and strip path traversal sequences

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
