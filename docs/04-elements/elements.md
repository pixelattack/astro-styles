# Elements

Default styles for bare HTML elements, one file per element in `elements/`. Forced-colors mode has its own rules in [Forced colors](forced-colors.md).

- [What goes here](#what-goes-here)
- [Page](#page)
- [Colors](#colors)
- [States](#states)
- [Form controls](#form-controls)
- [Dialog](#dialog)

## What goes here

- **Elements style bare HTML.** Type selectors only, no classes. They're the defaults for content nobody has classed. A component changes them on its own classed elements, and wins with any selector, because `components` is a later layer.
- **Reset or elements.** A rule that makes browsers agree goes in `generic/_reset.scss`, even when the value is ours (`margin: 0`). A rule that adds what no browser does goes here: table borders, the single `hr` line, the summary's chevron. A rule that spans many element groups stays in the reset: the focus outline, the disabled cursor, the dialog and popover fade.
- **One file per element, named for it**: `_headings`, `_tables`, `_dialog`, never a concept such as `_spacing`. `_page.scss` holds `:root` and `body`, `_input.scss` the text fields and textareas. Checkbox and radio have a file each.
- **Labels go by structure.** A label before its control is in `_label.scss`. A label around its input (checkbox, radio) is in that input's file, because its rules depend on the input inside it.
- **No space between blocks.** The reset removes margins, and objects (`o-flow`) and utilities (`u-space-block-*`) space blocks apart. Elements only space a thing's own parts: the padding in `fieldset`, `details`, `dialog` and table cells, and the gap from a label to the field after it. They read the sizes with [`space()`](../02-tools/tools.md#spacename).
- **Never set an object's custom property**, such as `--flow-space`. It inherits into every flow inside the element.
- **No motion.** An animation, such as an accordion's slide, belongs in a component. The reset's dialog and popover fade is the only motion below components.

## Page

- **`<meta name="color-scheme">` is the scheme switch.** `:root` is `light dark`, so the page follows the system without JavaScript. When the meta's content is `light` or `dark`, `_page.scss` pins `color-scheme` to it with `:has()`. The CSS has to read the meta, because any `color-scheme` in CSS beats it.
- **A scheme toggle changes the meta's content, nothing else.** It runs before paint, in the project's layout. The framework ships no toggle.

## Colors

- **Elements the browser colors itself set both `background-color` and `color`**: text fields, textareas and `dialog`. They don't inherit the page's colors. An element added later that the browser colors does the same.
- **What responds to a click reads the `interactive` tokens**: links, the summary, the checkbox tick and the radio dot. Links and the summary switch to `-engaged` on `:hover` and `:focus-visible` together.
- **Headings keep their own `color`**, even while it's the same token as `body`'s. It's the hook for giving content headings another color. A component's heading follows the component with `color: inherit` (`.c-card__header`), not with a chain of custom properties.

## States

- **Focus is the reset's `:focus-visible` outline.** Elements never set `outline`. A bordered control sets `outline-offset: 0` and a transparent border on `:focus-visible`, so the outline stands alone where the border was. That includes an invalid field.
- **Disabled is a fade**, `opacity: var(--opacity-disabled)`, on the outermost part: the field, or the label around a checkbox or radio. The input inside that label goes back to `opacity: 1`, or it fades twice. Disabled controls have no contrast minimum in WCAG.
- **What toggles on click shows `pointer`**: checkbox, radio, their labels and `summary`. On a control, set it on `:enabled`: the reset's `:disabled { cursor: not-allowed }` is in a lower layer, so any cursor set here beats it. The reset's rule doesn't reach labels either, so a label around a disabled control sets `not-allowed` itself.
- **Invalid is `:is([aria-invalid="true"], :user-invalid)`.** Inside `:is()`, a browser without `:user-invalid` still matches `aria-invalid`. In a plain selector list, it drops the whole rule.
- **The red field isn't the error message.** Its only cue is color, and CSS can't write text. The project adds the error as text, linked to the field with `aria-describedby` (WCAG 1.4.1, 3.3.1). The framework ships no styles or script for it.

## Form controls

- **A checkbox or radio goes inside its label**: `<label><input type="checkbox" /> Remember me</label>`. The gap between them is then clickable too. One labelled with `for` from elsewhere gets no label styles.
- **Every other control's label goes right before it**: `<label for="email">Email</label><input id="email" />`. The label is then small, bold, uppercase muted text on its own line, with `--space-2xs` below it. That covers range, file and color inputs too, which don't get the text-field look. A label around the control, or anything between the two, loses it.
- **A `legend` looks like a field label.** `_fieldset.scss` writes out the same four text declarations as `_label.scss`. Change them together.
- **A mark's color is its `background-color`.** The tick and dash are an SVG `mask` over it, the dot a round `::after`. Change the color token, not the SVG's stroke.
- **Text fields are every `input` but a deny list**: checkbox, radio, range, file, color, the button types and hidden. Date, time, search and types added later get the field look. A type that gets its own file goes on the list.
- **Text in a field is never under 16px**: `max(1rem, var(--font-size-content-small))`. iOS zooms into a smaller field when it takes focus. A field added later keeps the `max()`.

## Dialog

- **The transparent border is for forced colors only.** Don't give it a color in either mode: in light mode the shadow is the dialog's edge, in dark mode its fill.
- **The fade is in the reset**, with the popover's. `_dialog.scss` holds only the look.
