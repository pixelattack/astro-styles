# Tokens

The design values as custom properties: primitives and semantic tokens in `generic/_tokens.scss`, the color primitives and the aliases in `generic/_colors.scss`, and each component's own values in its file.

- [Layers](#layers)
- [Order](#order)
- [Primitives](#primitives)
- [Aliases](#aliases)
- [Semantic tokens](#semantic-tokens)
- [Re-theme and mode](#re-theme-and-mode)

## Layers

| Layer     | Holds                                                    | Example                    |
| --------- | -------------------------------------------------------- | -------------------------- |
| Primitive | The allowed values, grouped by property                  | `--border-width-small`     |
| Alias     | A property-neutral color slot: a palette role and a rank | `--color-accent-030`       |
| Semantic  | A value shared across elements and components            | `--foreground-color-muted` |
| Component | A component's own custom properties, in its file         | `--card-background-color`  |

The policies for a component's own custom properties are in [Components](../06-components/components.md#custom-properties).

## Order

Each layer follows the smacss order that Prettier applies to declarations (`.prettierrc.json`): box, border, background, text, other. A new token goes where the property that reads it sorts. `--letter-spacing-*` comes after `--font-family-*` because `letter-spacing` sorts after `font-family`.

- **Primitive colors are in `generic/_colors.scss`**, with the aliases: base, grey, then the ladders around the hue circle from red (red, bronze, green, teal, sky, blue, indigo, purple, magenta).
- **Aliases go by palette role**: dominant, complementary, accent, then the statuses: warning, error, success, info.
- **Steps go from the smallest value to the largest.** Color ladders go from `010` up.

## Primitives

- **Unused primitives are pre-approved choices**, not dead code. A value outside them is a deliberate widening.
- **A ladder is edited as a whole.** A step name promises its place in the ladder. Change one value on its own and `--font-weight-bold` can end up lighter than `--font-weight-regular`.
- **Ladders are grouped by property and edited by hand**, even where values repeat (`--border-width-*`, `--outline-offset-*`).
- **Type and space come from Utopia.** `--font-size-*` are the type ladder. Utopia's `--step-*` gives them their values and rebuilds them all together. See [`$type-scale`](../01-settings/config.md#type-scale).
- **Measures are line lengths in `ch`**, worked out on the element that reads them, so a measure follows that element's font size. `1ch` is the width of `0`, wider than most letters: 65ch holds about 80 characters of Noto Sans.
- **Durations and easings are `--motion-*`**, because transitions and animations both read them.
- **Colors come from [Mineral UI](https://uxplanet.org/designing-systematic-colors-b5d2605b15c).** Every ladder shares one lightness per step, so a step gives about the same contrast in every color and in both modes. Grey is built on the same pattern. Each ladder's `110` is computed: it sits as far from `--black` as `010` sits from `--white`.
- **Shadows are Mineral UI's five**, in `rem` and on `--black` at 0.2. They stay the same in dark mode, where a raised surface stands out by its fill.

## Aliases

Color only. A value gets an alias when it's both:

- **Nominal:** its primitive name promises one thing (`--sky-060` promises sky), so swapping the value makes the name lie.
- **Shared across properties:** background, foreground and border tokens have to move together when it's swapped.

The alias turns a hue name into a role name. `--color-accent-030` promises "accent, step 030", so a re-theme points the whole accent ladder at another one, and every name stays true. The roles are dominant (`--white`, `--black`), complementary (grey), accent (the theme) and the statuses: warning (bronze), error (red), success (green), info (blue). Each role covers its whole ladder: dominant `010`–`020`, every other role `010`–`110`. A project adds a role as a whole ladder.

Nothing else needs one. Lengths, durations and weights already have rank names. Fonts are read by one property only, so the semantic token re-points on a swap.

## Semantic tokens

- **A value shared across elements and components.** Its name is a rank (`-primary`, `-complementary`) or a quality (`-highlight`, `-muted`, `-error`) that anything can read, never the element or component that reads it. `--foreground-color-link` would fit links only.
- **The name includes the property**, so tokens can start on the same value and move apart: `--border-width-primary` and `--outline-width-primary`, or `--background-color-*` and `--foreground-color-*` on the same alias.
- **As few as possible ship.** A token ships if the framework's own layers read it, or if it names a quality nearly every project needs (`muted`, `highlight`). A token that belongs to one component doesn't ship. A project adds the ones it needs.
- **A color step is picked by its job.** In every ladder and both modes, text reads `070` and up, an edge that is the only sign of a control reads `060` and up (an input's border), and fills and dividers read `050` and down. `060` is never text: it's the same color in both modes, so it can't reach 4.5:1 in both.
- **Each status has a background, a foreground and a border token**: `--background-color-error`, `--foreground-color-error`, `--border-color-error`. They're shared, so they live here: an error badge reads all three, and an invalid input reads `--border-color-error`.
- **`--measure-primary` is for body text, `--measure-complementary` for ledes and display text.** `u-measure` reads the first, `o-lede` the second.
- **An inherited property gets no token unless it has a second value.** `font-size` is set once on `body` and every element inherits it, so `body` reads the primitive. `font-family` has a second value for headings, so each value gets a token: `--font-family-primary` for `body`, `--font-family-complementary` for headings. Headings use six font sizes, not one, so they read the primitives directly.
- **A property that doesn't inherit always gets a token**, such as `border-width`, because every rule that draws it reads it.
- **A CSS keyword or a one-off value goes straight in**, with no primitive behind it: `--border-style-primary: solid`.

## Re-theme and mode

- **A re-theme** passes [`$theme`](../01-settings/config.md#theme) in the `with` in `_settings.scss`, the ladder the accent aliases read.
- **A project ladder** is 11 primitives in the project tokens, each at the shipped ladders' contrast for that step, or the step-by-job rules break. See [`$theme`](../01-settings/config.md#theme).
- **A project's own tokens** go in a plain `:root` at the end of `main.scss`, outside any layer, so they beat the framework's. See the [README](../../README.md#project-tokens).
- **A mode** (light, dark) flips the aliases. Each one is `light-dark()` of its step and the mirror step: `010` ↔ `110`, `020` ↔ `100`, `060` stays, dominant `010` ↔ `020`. Semantic tokens and components use no `light-dark()`: write them for light and dark follows.
- **A value that shouldn't mirror** names the alias whose flip lands on it: `light-dark(var(--color-accent-020), var(--color-accent-090))` stays light: step `020` in light, `030` in dark.
- **Forced colors** set `--opacity-disabled` to `var(--opacity-full)`: disabled shows as `GrayText` there, not as a fade. See [Forced colors](../04-elements/forced-colors.md).
