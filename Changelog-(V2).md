# v2.2.12

## 🐞 Bug fixes
- Fixed `image-upload` tracking images by index instead of id, and ensured image ids are unique
- Removed `aria-readonly` from `location-field` button

## 🛡️ Security hardening
- `file-upload`, `e-signature-field`: only fetch prefilled `fileUrl` when it is an `http(s)` URL
- `FileHelper`: restrict `sanitizeFileName` to safe characters and strip path traversal sequences
- Schema-authored CSS (`cssText`): allowlist layout declarations and resolve CSS escapes before filtering

# v2.2.11

## 🐞 Bug fixes
- Fixed conditional revalidation to run only for dependent fields
- Prevented conditional revalidation from incorrectly clearing top-level errors
- Re-registered `location-field`'s `set-current-location` handler when `isRecaptchaReady` changes

# v2.2.10

## 🐞 Bug fixes
- Fixed fields with when-based validation dependencies to skip evaluating non-when validation rules during conditional validation
- Fixed `image-upload`'s `matches` validation rule incorrectly blocking valid file
submissions
- Removed error state styling for toggle variant of `checkbox-group`
- Updated `location-field` `set-current-location` when reCAPTCHA becomes ready so current-location handling initialises at the right time

## 🛡️ Security hardening
  - `button`: restrict `href` to `http`, `https`, `mailto`, and `tel` schemes only
  - `iframe`: validate `postMessage` origin against the iframe's `src` by default
  - `location-field`: escape search queries before use in regular expressions to prevent excessive processing time (ReDoS)
  - `sanitize-html`: restrict allowed attributes to safe defaults (no wildcard)
  - Schema-authored CSS (`cssText`) now strips `@import` and `url()` to prevent loading of arbitrary external resources

# v2.2.9

## 🐞 Bug fixes
- Fixed `e-signature-field` failing to load images when the request required cookies — loadImage now passes credentials with the request
- Fixed fields with when-based validation dependencies not revalidating with yup when a dependent field's value changes
- Fixed `radio` field not preserving blur state and not respecting validation modes on deselection

# v2.2.8

## 🎉 New features
- `restrictNonSGLocation` prop to `location-field` that prevents confirming or submitting locations outside Singapore

# v2.2.7

## 🐞 Bug fixes
- Fixed broken image upload event stories
- Fixed error state styling for radio and checkbox of toggle variant
- Fixed extra spacing for Form title when it is an empty string
- Prevent scroll wheel from changing numeric field
- Radio button (toggle) 
  - Reverts to undefined on deselection
  - Fill available width when in `stretch` mode

# v2.2.6

## 🎉 New features
- New `allowDeselection`, `layoutColumns`, `minItemWidth` and `stretch` for radio button toggle field

# v2.2.5

## 🐞 Bug fixes
- Fixed brief 0 KB flicker on `image-upload` while images are still processing
- Fixed field remaining invalid briefly after successful upload in `file-upload`

# v2.2.4

## 🎉 New features
- New `decimals` validation for `numeric-field`
- New `rowGap` for `review` component (box variant)

# v2.2.3

## 🎉 New features
- New `defaultAddress` property for `location-field`. On refresh, the map centers on this coordinate instead of using geolocation
- Added exclamation icon to error message of `e-signature-field`

## 🐞 Bug fixes
- `location-field` to wait for reCAPTCHA availability before making protected API calls

# v2.2.2

## 🎉 New features
- Bumped peer dependency of design system to `3.4.0-canary.1`

# v2.2.1

## 🎉 New features
- New `htmlSafe` validation rule
- `location-field`
  - New `show-location-modal-ready` event
  - Ability to show legend in the map through `legendItems`
- New `tooltip` option in `image-upload`

# v2.2.0

## 🎉 New features
-  New `otp-verification-field`

## 🐞 Bug fixes
- Move `file-upload` error message to next row on non-desktop screens

# v2.1.3

## 🐞 Bug fixes
- Fix to skipped validation on blur in `array-field`

# v2.1.2

## 🎉 New features
- `unique` validation to prevent duplicate values in child fields of `array-field`
- `change` event on switching tabs in `tab` element

# v2.1.1

## 🐞 Bug fixes
- Fixed excessive memory usage in `date-range-field`

# v2.1.0

## 🎉 New features
- New Frontend Engine `recaptchaSiteKey` prop to serve reCAPTCHA in the form
- `location-field`
  - Added aria label to location refresh to support accessibility
  - **Breaking change** Migration of `reverseGeoCodeEndpoint` and `convertLatLngToXYEndpoint` into `mapApi` object, endpoints are using `POST` instead of `GET`
  - **Breaking change** New `mapApi.search` endpoint to make location search
  - Optional integration with reCAPTCHA to make API calls
- Conditional validation support for `date-range-field`

# v2.0.0

## 🎉 New features
- New `bulletType` for `unordered-list`
- New `fileExtension` validation rule for `file-upload`
- `matches` validation validates file names in `image-upload`
- New optional `initialEntries` property for `array-field` to control the number of pre-populated entries on initial load

## 🐞 Bug fixes
- Fix to validation of inner fields of `array-field` for newly-added entries

# v2.0.0-alpha.21

## 🐞 Bug fixes
- `e-signature-field`: Update `handleChange` to handle clearing and saving of signature without drawing a new one

# v2.0.0-alpha.20

## 🎉 New features
- `array-field`
  - Customisability for `add` and `remove` buttons
  - Ability to skip remove confirmation modal
  - Min / max validation error message for pre-filled values
  - Basic support of custom components

# v2.0.0-alpha.19

## 🎉 New features
- Support both flat and nested upload response structures in `file-upload` for improved API flexibility when file content is not available
- New `whitespace` validation rule to replace `noWhitespaceOnly` rule and comes with `noLeadingOrTrailingWhitespace` option 
- Note: `noWhitespaceOnly` rule is deprecated

## 🐞 Bug fixes
- Prevent `file-upload` premature form submission while files are processing

# v2.0.0-alpha.18

## 🎉 New features
- Add `crop` option to `image-upload`

## 🐞 Bug fixes
- Add `noWhitespaceOnly` validation rule to enforce that string inputs contain at least one character other than whitespace
- Disable pasting of 'e' or 'E' notation in `numeric-field`
- Update validation rules `min`, `max`, `lessThan`, and `moreThan` to support zero or negative numbers
- Fix missing styling for certain text elements in `checkbox`, `image-upload`, `radio` and `chips`

# v2.0.0-alpha.17

## 🐞 Bug fixes
- Gracefully handle conditional validation targeting conditionally rendered field
- Prevent entry of 'e' or 'E' notation in `numeric-field`

# v2.0.0-alpha.16

## 🎉 New features
- Support default value from multipart e-signature-field
- Support custom headers and session id in e-signature-field upload

## 🐞 Bug fixes
- Ensure submit button disabled state is applied on schema change
- Gracefully handle non-numeric file size when using `file-upload`'s uploadResponse
- Fixed occasional invalid location data in `location-field` during rapid mobile selection
- `image-upload`
  - Show image review modal only when all the images have been uploaded
  - "Add photos" button no longer trigger a form submission

# v2.0.0-alpha.15

## 🎉 New features
- Add React 19 support
- `file-upload`
  - Gracefully handle if uploaded file's `fileUrl` is not available
  - New `hideThumbnail` option to hide thumbnail preview images for image files

## 🐞 Bug fixes
- Update `accordion` to align default horizontal spacing of content with title

# v2.0.0-alpha.14

## 🎉 New features
- Nested option in `filter-checkbox`
- Serve `button` as link via new `href` and `target` properties

## 🐞 Bug fixes
- Refined `TFrontendEngineValues` typing to not unionise all `T` value typings
- Fixed `unsafe-eval` Content Security Policy error due to HEIC image processing

# v2.0.0-alpha.13

## 🐞 Bug fixes
- Prevent `location-field` from extending beyond its parent's width

# v2.0.0-alpha.12

## 🎉 New features
- New `loading` and `loaded` events for `iframe`

## 🐞 Bug fixes
- Fixed horizontal alignment of header and content in `review` component 

# v2.0.0-alpha.11

## 🐞 Bug fixes
- Update `@floating-ui/react` peer dependency range to allow `>=0.26` minor versions and remove `@floating-ui/dom`

# v2.0.0-alpha.10

## 🐞 Bug fixes
- Fixed crashes due to empty options in multi-select and nested-multi-select fields

# v2.0.0-alpha.9

## 🎉 New features
- Upgraded to use styled-components v6

## 🐞 Bug fixes
- Fixed an issue on iOS26 where opening the keyboard caused the location modal to resize incorrectly

# v2.0.0-alpha.8

## 🎉 New features
- Add optional duration to `location-field` mapPanZoom props

# v2.0.0-alpha.7

## 🐞 Bug fixes
- Updated to Axios 1.11.0 to resolve vulnerabilities
- `image-upload`
  - Fixed intermittent upload failures on Android devices
  - Fixed incorrect cropping for smaller images

# v2.0.0-alpha.6

## 🎉 New features
- reset button now resets objects to empty objects if `ignoreDefaultValues=true`

## 🐞 Bug fixes
- `contact-field`'s defaultValue now accepts phone numbers without spacing

# v2.0.0-alpha.5

## 🐞 Bug fixes
- `image-upload` / `file-upload` now strip invalid characters in uploaded file name
- `section` and `grid` on v2 now follows v3 horizontal spacing
- Removed `unsafe-eval` usage in `image-upload`

# v2.0.0-alpha.4

## 🎉 New features
- Support schema and custom z-sorting in label hint of `filter-item` and `filter-checkbox`
- Accept `sessionId` in `image-upload` and `file-upload` request payload

# v2.0.0-alpha.3

## 🎉 New features
- New `uen` validation
- New `bufferRadius` in `location-field` to limit distance in reverse geocoding

## 🐞 Bug fixes
- Fix validation failure when rule is not available on Yup schema

# v2.0.0-alpha.2

- Switched to design system v3 tokens

# v2.0.0-alpha.1

- Migrated to `@lifesg/react-design-system` v3
