# Utilities

Single-purpose `.u-` classes, one file per utility in `utilities/`; a utility with several values keeps them in one map. Each class has a copy per breakpoint, such as `.u-padding-s@tablet`, unless [`$responsive-classes`](../01-settings/config.md#responsive-classes) is `false`. `u-measure` and the hide helpers have none.

- [Shared mixins](#shared-mixins)
  - [`generic-utility-classes`](#generic-utility-classesmap-selector-)
  - [`responsive`](#responsive)
  - [`escape`](#escapename)
- [Add a utility](#add-a-utility)
- [Add values to a utility](#add-values-to-a-utility)
- [Rules](#rules)
- [Measure](#measure)
- [Hide](#hide)

## Shared mixins

`utilities/_shared.scss` prints the classes, the framework's and a project's.

### `generic-utility-classes($map, $selector: …)`

Prints `.u<property><direction><value>` for every entry in the map's `properties`, `directions` (optional) and `values`, with any `/` escaped. `$selector` follows each class: `$selector: "> * + *"` gives `.u-space-block-s > * + *`.

### `responsive`

Prints its content, then a copy per breakpoint inside `mq()`. The content gets the class suffix in `using ($breakpoint)`: `null` first, then `\@tablet` and so on, escaped for a selector. For a class a map can't describe.

### `escape($name)`

Escapes each `/` in a class name: `escape("16/9")` → `16\/9`. Anything but a string stops the build.

## Add a utility

A project file, such as `src/styles/utilities/_gap.scss`:

```scss
@use "@pixelattack/astro-styles/styles/tools" as t;
@use "@pixelattack/astro-styles/styles/utilities/shared";

$gap: (
  "properties": (
    "-gap": gap,
  ),
  "values": t.space-values(false),
);

@layer utilities {
  /* .u-gap-s, .u-gap-s@tablet, … */
  @include shared.generic-utility-classes($gap);

  /* .u-aspect-16/9, .u-aspect-16/9@tablet, … */
  @include shared.responsive using ($breakpoint) {
    .u-aspect-#{shared.escape("16/9")}#{$breakpoint} {
      aspect-ratio: 16 / 9;
    }
  }
}
```

Load it in `main.scss` after the framework's utilities:

```scss
@use "@pixelattack/astro-styles/styles/utilities" as *;
@use "./utilities/gap";
```

## Add values to a utility

Pass the utility's map in the `with` on `utilities` in `main.scss`. It replaces the default map, so copy the defaults from the utility's file and add yours, such as `-100`:

```scss
@use "@pixelattack/astro-styles/styles/utilities" as * with (
  $z-index: (
    "properties": (
      "-z-index": z-index,
    ),
    "values": (
      "-0": 0,
      "-10": 10,
      "-20": 20,
      "-30": 30,
      "-40": 40,
      "-50": 50,
      "-100": 100,
      "-auto": auto,
    ),
  )
);
```

## Rules

- **Keep a utility's values in one map.** Two maps for one property break the breakpoint order.
- **A new property gets its own file and map.**

## Measure

- **`u-measure` caps the line length** at `--measure-primary`, 65ch by default. It sets `max-inline-size` only: centre it with `u-margin-inline-auto`.
- **Change the width with the token**, on the element, a parent or `:root`: `--measure-primary: var(--measure-small)`.

## Hide

- **`u-hidden-visually` hides an element but keeps it for screen readers**, with the [`hidden-visually`](../02-tools/tools.md#hidden-visually) tool. It stays hidden on focus: for a skip link, use the tool behind `:not(:focus-within, :active)`. An element with its own styles uses the tool instead.
- **`u-hidden` hides an element from everyone**, with `display: none !important`, so it beats unlayered styles.
