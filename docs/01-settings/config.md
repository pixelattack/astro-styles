# Config

Holds every setting the framework has, as Sass variables with `!default` values. The other layers read their values from it.

**To change a setting, pass it in the `with` on `settings` in your `src/styles/_settings.scss`.** Never edit `_config.scss`.

- [Changing a setting](#changing-a-setting)
- [Options](#options)
  - [`$env`](#env)
  - [`$responsive-classes`](#responsive-classes)
  - [`$viewport`](#viewport)
  - [`$breakpoints`](#breakpoints)
  - [`$show-breakpoints`](#show-breakpoints)
  - [`$grid`](#grid)
  - [`$tiles`](#tiles)
  - [`$type-scale`](#type-scale)
  - [`$space-scale`](#space-scale)
  - [`$theme`](#theme)
  - [Settings you can't change](#settings-you-cant-change)
- [Setting custom values](#setting-custom-values)
  - [Change the type scale](#change-the-type-scale)
  - [Add a space size](#add-a-space-size)
  - [Add a breakpoint](#add-a-breakpoint)
  - [Turn off responsive utilities](#turn-off-responsive-utilities)
- [Using settings in a component](#using-settings-in-a-component)
- [Rules](#rules)

## Changing a setting

Your own values go in `src/styles/_settings.scss`, in a `with` on the framework's settings. A setting you leave out keeps its default from `_config.scss`.

```scss
/* src/styles/_settings.scss */
@use "@pixelattack/astro-styles/styles/settings" with (
  $theme: blue
);
```

Load it in `astro.config.mjs`. Vite then puts it in front of every Sass file it compiles: `main.scss` and each `<style lang="scss">` block. The alias's leading `/` is the project root.

```js
import { defineConfig } from "astro/config";

export default defineConfig({
  vite: {
    resolve: {
      alias: {
        "project-settings": "/src/styles/_settings.scss",
      },
    },
    css: {
      preprocessorOptions: {
        scss: {
          additionalData: `@use "project-settings";\n`,
        },
      },
    },
  },
});
```

No file loads `_settings.scss` itself. A style block loads the tools and gets your values:

```astro
<style lang="scss">
  @use "@pixelattack/astro-styles/styles/tools" as t;
</style>
```

To go back to the defaults, delete `_settings.scss`, and the alias and the `additionalData` line in `astro.config.mjs`. A space size only your settings had then stops the build where it's used.

A setting a later version adds takes its default.

A map you pass replaces the default map, so keep every key in it.

## Options

### `$env`

`"dev"` or `"prod"`. In `"dev"`, `generic` prints sass-mq's label in the top-right corner of the page, with the active name from [`$show-breakpoints`](#show-breakpoints). Any other value hides it.

It's a manual switch. Pass `$env: "prod"` in the `with` before a production build.

### `$responsive-classes`

When `true`, the [utilities](../07-utilities/utilities.md) print a copy of each class for every breakpoint, with the breakpoint's name as a suffix:

```html
<div class="u-width-1/2 u-width-1/3@desktop"></div>
```

When `false`, only the base classes are printed. That makes `main.css` smaller if you don't use the responsive versions. Any other value stops the build.

### `$viewport`

Unitless pixel numbers, `min` and `max`. Between these two widths, fluid type and space grow from their smallest to their largest size. Below `min` they stay at the smallest, and above `max` at the largest.

The default [`$grid`](#grid) reads `max` as the widest the extra-wide zone gets, and the default [`$breakpoints`](#breakpoints) read `mobile` from `min` and `wide` from `max`. A map you pass doesn't, so write the same numbers in it.

### `$breakpoints`

Names and widths in `px`, smallest to largest, which sass-mq outputs in `em`. Each name works in [`mq()`](../02-tools/tools.md#mqfrom-until-media-type), such as `mq($from: tablet)`, and is the suffix of every responsive utility, such as `@tablet`.

| Name      | Default                     |
| --------- | --------------------------- |
| `mobile`  | `$viewport`'s `min`, 320px  |
| `tablet`  | 600px                       |
| `laptop`  | 960px                       |
| `desktop` | 1280px                      |
| `wide`    | `$viewport`'s `max`, 1480px |

- **List them from smallest to largest.** The [utilities](../07-utilities/utilities.md) print them in map order, and a larger breakpoint only wins over a smaller one if it comes later in the CSS.
- **Add or change a width freely, don't rename or remove.** Sass stops on `mq()` calls with an old name, but `@<name>` classes in markup silently stop matching.

### `$show-breakpoints`

The names from [`$breakpoints`](#breakpoints) that the `$env: "dev"` label shows, in any order, such as `(tablet, desktop)`. By default, all of them. A name `$breakpoints` doesn't have stops the build.

### `$grid`

The widest each of the grid's zones gets, in unitless pixels. `objects/_grid.scss` converts them to `rem`. Each zone sits inside the next one out, so keep them in order.

`gutter` names a size from [`$space-scale`](#space-scale), such as `"xs-l"`, and sets the page gutters. The grid reads it with [`space()`](../02-tools/tools.md#spacename), so a size the scale doesn't print stops the build.

`narrow`, `content`, `wide` and `gutter` are defaults. A page can override them with `--grid-narrow-max`, `--grid-content-max`, `--grid-wide-max` and `--grid-gutter`, on the grid or anything above it.

```html
<main class="o-grid" style="--grid-content-max: 56rem;"></main>
```

### `$tiles`

The widths of an [`o-tiles`](../05-objects/objects.md#tiles) list from which it uses 2, 3 and 4 columns: `two`, `three` and `four`, in unitless pixels. `objects/_tiles.scss` converts them to `rem`. The defaults are 480, 720 and 960.

- **Fit them to what the items hold.** Wider items, such as cards with an image, want each column to start later.
- **They're the list's own width, not the viewport's**, and apply to every `o-tiles` in the project. A container query can't read a custom property, so there's no per-use override.
- **A map that isn't exactly `two`, `three` and `four`, or whose widths don't grow from `two` to `four`, stops the build.**

```scss
/* src/styles/_settings.scss */
@use "@pixelattack/astro-styles/styles/settings" with (
  $tiles: (
    two: 560,
    three: 840,
    four: 1120,
  )
);
```

### `$type-scale`

Utopia's type scale settings. See the [Utopia type calculator](https://utopia.fyi/type/calculator).

| Key            | Meaning                                                  |
| -------------- | -------------------------------------------------------- |
| `minFontSize`  | Base font size (`--step-0`) at `viewport.min`, in pixels |
| `maxFontSize`  | Base font size at `viewport.max`, in pixels              |
| `minTypeScale` | Ratio between steps at `viewport.min`                    |
| `maxTypeScale` | Ratio between steps at `viewport.max`                    |

These produce the `--step--2` to `--step-5` custom properties in `generic/_tokens.scss`, which the `--font-size-*` tokens read.

### `$space-scale`

Utopia's space scale settings. See the [Utopia space calculator](https://utopia.fyi/space/calculator).

| Key             | Meaning                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| `minSize`       | Base space (`--space-s`) at `viewport.min`, in pixels                       |
| `maxSize`       | Base space at `viewport.max`, in pixels                                     |
| `positiveSteps` | Multipliers of the base for the larger sizes: `m`, `l`, `xl`, `2xl`, `3xl`… |
| `negativeSteps` | Multipliers of the base for the smaller sizes: `xs`, `2xs`, `3xs`…          |
| `customSizes`   | Extra pairs that grow from one size to another, such as `"xs-l"`            |

Three places read the space scale, so a change reaches all of them:

- `generic/_tokens.scss` prints the `--space-*` custom properties: each size, each pair from one size to the next (`--space-s-m`), and each custom pair (`--space-xs-l`).
- The spacing utilities (`u-space-*`, `u-padding-*`, `u-margin-*`) get a class for each of those, such as `.u-padding-block-s-m`.
- Elements, objects and components read single sizes with [`space()`](../02-tools/tools.md#spacename), which stops the build on a size the scale doesn't print.

### `$theme`

The ladder the accent aliases read: `red`, `bronze`, `green`, `teal`, `sky`, `blue`, `indigo`, `purple`, `magenta`, or a project ladder. `generic/_colors.scss` points `--color-accent-010` to `-110` at it, and everything that reads the accent follows.

A project ladder is all 11 steps, `--<name>-010` to `--<name>-110`, in the [project tokens](../../README.md#project-tokens), each at the shipped ladders' contrast for that step. Dark mode follows.

```scss
/* src/styles/_settings.scss */
@use "@pixelattack/astro-styles/styles/settings" with (
  $theme: rust
);
```

```scss
/* src/styles/main.scss, at the end */
:root {
  --rust-010: oklch(96.47% 0.0121 45);
  --rust-020: oklch(90.59% 0.0428 45);
  --rust-030: oklch(84.02% 0.0831 45);
  --rust-040: oklch(76.32% 0.1339 45);
  --rust-050: oklch(66.69% 0.1711 45);
  --rust-060: oklch(57.2% 0.1464 45);
  --rust-070: oklch(49.09% 0.1267 45);
  --rust-080: oklch(41.32% 0.106 45);
  --rust-090: oklch(34% 0.0815 45);
  --rust-100: oklch(27.41% 0.0535 45);
  --rust-110: oklch(20.32% 0.0397 45);
}
```

A misspelt name doesn't stop the build. The accent aliases then point at custom properties that don't exist, so accent backgrounds turn transparent and accent text takes its parent's color.

### Settings you can't change

`settings/_utopia-config.scss` merges some of Utopia's keys into the scales, as `$space-scale-config` and `$type-scale-config`. A `with` can't override those keys, and a `with` that sets either config stops the build:

| Fixed key                                      | Why                                                                                 |
| ---------------------------------------------- | ----------------------------------------------------------------------------------- |
| `minWidth`, `maxWidth`                         | Come from `$viewport`, so both scales and the grid share it.                        |
| `prefix` (`step-`, `space-`)                   | The `--font-size-*` tokens and project CSS read `--step-*` and `--space-*` by name. |
| Type `positiveSteps`/`negativeSteps` (5 and 2) | The `--font-size-*` tokens alias the steps by name.                                 |
| `relativeTo: "viewport-width"`                 | The viewport numbers are viewport widths.                                           |

The framework only locks what it depends on. Everything else in the scales is yours.

To read a config, such as for Utopia's own functions:

```scss
@use "utopia-core-scss/src/utopia";
@use "@pixelattack/astro-styles/styles/settings";

$scale: utopia.calculateSpaceScale(settings.$space-scale-config);
```

## Setting custom values

Each example goes in the `with` in `_settings.scss`.

### Change the type scale

<!-- prettier-ignore -->
```scss
$type-scale: (
  "minFontSize": 16,
  "maxFontSize": 22,
  "minTypeScale": 1.2,
  "maxTypeScale": 1.333,
),
```

Every `--step-*` token, and every `--font-size-*` token that reads one, follows.

### Add a space size

<!-- prettier-ignore -->
```scss
$space-scale: (
  "minSize": 16,
  "maxSize": 20,
  "positiveSteps": (1.5, 2, 3, 4, 6, 8),
  "negativeSteps": (0.5, 0.25, 0.125),
  "customSizes": ("3xs-s", "2xs-m", "xs-l", "s-xl", "m-2xl", "l-3xl", "xl-3xl", "s-4xl"),
),
```

The new step adds `--space-4xl`, the new pair `--space-s-4xl`, and both get spacing utilities.

Adding is safe. Removing a size the framework reads stops the build with an error that names it. The scale needs at least:

- 4 `positiveSteps`, up to `2xl`
- 2 `negativeSteps`, down to `2xs`
- the custom pair `gutter` names in [`$grid`](#grid), `"xs-l"` by default

[Objects](../05-objects/objects.md#space) lists the sizes each object reads.

### Add a breakpoint

Pass every breakpoint, the new one in its place from smallest to largest:

<!-- prettier-ignore -->
```scss
$breakpoints: (
  mobile: 320px,
  tablet: 600px,
  laptop: 960px,
  desktop: 1280px,
  wide: 1480px,
  xwide: 1920px,
),
```

- `xwide` works in `t.mq($from: xwide)`, adds an `@xwide` copy of every responsive utility, such as `u-width-1/2@xwide`, and shows in the dev label, or, if you set [`$show-breakpoints`](#show-breakpoints), once you add it there.
- `mobile` and `wide` are written as numbers here, so they no longer follow `$viewport`.
- To remove one later, search for its name. `t.mq()` with a removed name stops the build with `$number: null is not a number`, but `@xwide` classes in markup just stop matching.

### Turn off responsive utilities

<!-- prettier-ignore -->
```scss
$responsive-classes: false,
```

## Using settings in a component

A partial that `main.scss` loads and a `<style lang="scss">` block both get your values from the config. For breakpoints, use [`mq()`](../02-tools/tools.md#mqfrom-until-media-type).

`config.$viewport` is what fluid values with Utopia's `calculateClamp()` need:

```scss
@use "sass:map";
@use "utopia-core-scss/src/utopia";
@use "@pixelattack/astro-styles/styles/settings/config";

.c-logo svg {
  width: #{utopia.calculateClamp(
      (
        "minSize": 190,
        "maxSize": 220,
        "minWidth": map.get(config.$viewport, min),
        "maxWidth": map.get(config.$viewport, max),
      )
    )};
}
```

## Rules

- **Change values in the `with` in `_settings.scss`, never in `_config.scss`.**
- **`_settings.scss` holds only the `with`.** Every compile loads it, so CSS in it prints once per style block.
- **Pass a map whole.** Keys you leave out are gone, not defaulted.
- **Put `/* prettier-ignore */` above the `@use … with` when it holds `$space-scale`.** Prettier can turn a one-item Sass list, such as `"customSizes": ("s-l",)`, into a plain string by dropping the comma, which Utopia can't read.
