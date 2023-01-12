# Render Logic

In a nutshell, the Frontend Engine renders the form according to the JSON schema passed through the `data` prop. It will iterate through the `fields` key to render each field / element in the form.

The bulk of the rendering logic is in the [Wrapper](https://designsystem.life.gov.sg/web-frontend-engine/index.html?path=/story/element-wrapper--default) component. The child is wrapped within a `ConditionalRender` which handles the conditional rendering logic.

Next the wrapper identifies if the child is a field or an element:

-   Fields are components that add values to the form
    -   i.e. they accept values that will get submitted.
    -   e.g. `textarea`, `select` and `radio-button`.
    -   These fields are wrapped within react-hook-form's `Controller` field to integrate the field lifecycle events into the form.
-   Elements, on the other hand, do not have values and are typically used for layouts and messages.
    -   e.g. `div`, `h1` and `alert`.
    -   Hence they are rendered as it is.
    -   Note: `Wrapper` is also considered an `element`

If the child is a `Wrapper`, it will go through the rendering flow again by iterating through its children.