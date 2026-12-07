# Forced colors

How elements look when the browser repaints every page in a few colors the user picked, as Windows contrast themes and Firefox's color override do.

- [Rules](#rules)
- [In the framework](#in-the-framework)
- [Browser bugs](#browser-bugs)
- [Check](#check)

## Rules

- **Let the browser repaint first.** Add forced-colors CSS only where the repaint loses something.
- **The repaint loses** shapes drawn with a background color (ticks, dots, mask icons), shadows, gradients, and states shown only by color. It keeps `opacity`, which then blends the user's colors.
- **Fix with system colors only.** The browser never replaces them, so nothing needs `forced-color-adjust: none`. Keep that for content whose colors are the information, such as a color swatch.
- **Draw controls in `Canvas` and `CanvasText`.** A control with `appearance: none` gets `Canvas` behind and `CanvasText` for its border, mark and text. Every forced-colors mode takes these two from the user.
- **Show disabled with `GrayText`, never a fade**: the border, the mark, the text and the control's label.
- **Give every state a cue that isn't color**: a tick or dot for checked, the outline for focus, a wider border for invalid. An edge that's invisible normally gets a transparent border or outline, which the browser makes visible.
- **Skip `SelectedItem`, `SelectedItemText`, `AccentColor`, `AccentColorText`, `Mark` and `MarkText`.** At least one browser doesn't take them from the user's palette. Skip `Highlight` fills for now too: Brave 158 draws `Highlight` at 80% and in the site's scheme.
- **Don't pin light or dark.** The user's palette decides.

## In the framework

- **Page:** the `<meta name="color-scheme">` pins apply only outside forced colors (`elements/_page.scss`).
- **`--opacity-disabled`** is `var(--opacity-full)` in forced colors (`generic/_tokens.scss`).
- **Checkbox and radio:** a `CanvasText` border on `Canvas`, and a `CanvasText` tick, dash or dot. Disabled: a `GrayText` border, mark and label.
- **Text fields and textareas:** `CanvasText` on `Canvas`. Disabled: a `GrayText` border and text. Invalid: a 2px border.
- **Details:** the summary's chevron is drawn in `CanvasText` (`elements/_details.scss`).
- **Dialog:** a transparent border, which the browser makes visible in place of the shadow (`elements/_dialog.scss`).
- **`mark`:** `Highlight` behind `HighlightText` (`generic/_reset.scss`). The two are a matched pair, so the `Highlight` rule above doesn't apply.

## Browser bugs

A confirmed browser bug is recorded here, with its id when there is one, and not worked around.

- **Firefox ignores CSS `color-scheme` under its color override** and takes light or dark from `<meta name="color-scheme">` ([bug 1738387](https://bugzilla.mozilla.org/show_bug.cgi?id=1738387)). With the meta pinned to the scheme the palette isn't, disabled controls disappear.
- **Firefox draws a `fieldset` border in its own near-white**, `rgb(240, 240, 240)`, under its color override. Chromium uses `CanvasText`.

## Check

In Brave, open DevTools → Rendering and set "Emulate CSS media feature forced-colors" to `active`. Try "prefers-color-scheme" `light` and `dark` (Brave's white and black palettes), and with each, the scheme toggle on light and on dark. The controls should look the same whichever way the toggle is set.
