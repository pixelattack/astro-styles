# Tools

Mixins and functions that read only their arguments and the settings, print no selector of their own, and work from any file.

- [Media queries](#media-queries)
  - [`mq`](#mqfrom-until-media-type)
- [Space](#space)
  - [`space`](#spacename)
  - [`space-values`](#space-valuescustom-true)
- [Fractions](#fractions)
  - [`fraction-values`](#fraction-valuesdenominators)
- [Units](#units)
  - [`rem`](#remvalue)
- [Accessibility](#accessibility)
  - [`hidden-visually`](#hidden-visually)

## Media queries

### `mq($from, $until, $media-type)`

[sass-mq](https://github.com/sass-mq/sass-mq), forwarded by `tools`. Breakpoints stay in Sass because media queries can't read custom properties.

```scss
.c-article__header {
  @include t.mq($from: tablet) {
    /* … */
  }
}
```

For a one-off breakpoint, pass a width: `mq($from: 840px)`. For print styles, pass the media type: `mq($from: tablet, $media-type: print)`.

The breakpoints are the [`$breakpoints`](../01-settings/config.md#breakpoints) setting, which `tools/_mq.scss` passes to sass-mq. A project file that configures sass-mq itself stops the build.

To read a raw width:

```scss
@use "sass:map";
@use "@pixelattack/astro-styles/styles/settings/config";

$tablet: map.get(config.$breakpoints, tablet); /* 600px */
```

- **`tools` doesn't forward `add-breakpoint()`.** Add a breakpoint in `$breakpoints`, which the responsive utilities read.

## Space

Reads the `--space-*` tokens, built from [`$space-scale`](../01-settings/config.md#space-scale), by name.

### `space($name)`

Returns `var(--space-<name>)`. Stops the build on a size the scale doesn't print, and lists the ones it does.

```scss
.c-card {
  --card-padding: #{t.space(s-m)};
  margin-block-end: t.space(xs);
}
```

- **Read space with `space()`, not `var(--space-…)`.** A size the scale doesn't print leaves `var()` empty, with no error.
- **Wrap it in `#{}` in a custom property.** Sass copies a `--` property's value as written, so `--card-padding: t.space(s-m)` prints `t.space(s-m)`, with no error.

### `space-values($custom: true)`

Returns every space token as values for [`generic-utility-classes`](../07-utilities/utilities.md#generic-utility-classesmap-selector-): `-s: var(--space-s)`. `$custom: false` drops the custom pairs, and anything but `true` or `false` stops the build.

## Fractions

### `fraction-values($denominators)`

Returns fractions as percentages: `fraction-values(2)` → `"1/2": 50%`, `"2/2": 100%`. Anything but whole numbers from 1 up stops the build.

## Units

### `rem($value)`

Converts pixels to rem: `rem(24px)` and `rem(24)` → `1.5rem`. Returns a number, so `rem(24px) * 2` → `3rem`. Relative units, such as `em` or `%`, stop the build.

## Accessibility

### `hidden-visually`

Hides an element but keeps it for screen readers. An element with no styles of its own uses the class instead: [`u-hidden-visually`](../07-utilities/utilities.md#hide).

```scss
.c-skip-link:not(:focus-within, :active) {
  @include t.hidden-visually; /* visible again on focus */
}
```

- **Write `&nbsp;` where hidden text touches visible text**, such as `Read more<span class="c-link__hidden">&nbsp;about cats</span>`. Without it, screen readers join the words.
