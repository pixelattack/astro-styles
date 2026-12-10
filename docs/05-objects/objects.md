# Objects

Layout patterns as `.o-<block>` classes, one file per object in `objects/`. Each object's markup and modifiers are in its file's comments.

- [What goes here](#what-goes-here)
- [Custom properties](#custom-properties)
- [Space](#space)
- [Combining objects](#combining-objects)
- [Layout](#layout)
- [Lists](#lists)
- [Grid](#grid)
- [Lede](#lede)

## What goes here

- **An object is a pattern any project can use as is.** It places, spaces or sizes its children and brings no project's look: no colors, borders, shadows or typeface. That's the line between an object and a component.
- **Defaults read framework tokens only**, so an object renders in any project with no setup. A project's look reaches it through its custom properties.
- **A project may add its own objects.** Same rules: an `o-` partial in `@layer objects`, loaded in `main.scss` after the framework's.
- **Everything sits in `@layer objects`.** It beats elements with any selector and loses to components and utilities, so a component or a utility on the same node always wins.
- **Selectors are the object's class and its direct children** (`> *`, `> * + *`). Never a descendant or a type selector.
- **No media queries.** An object adapts with fluid space and intrinsic sizing (`wrap`, `min()`, `minmax()`). What changes at a breakpoint is a responsive utility on the children, such as `u-width-1/2@tablet`. No responsive modifiers.

## Custom properties

- **Steps on a scale are modifiers**: `o-box--small`, `o-layout--xlarge`. The base declares a private `--_<object>-<property>`, and modifiers re-declare it. Never set a `--_` property from outside.
- **The default step has no modifier**: there's no `--medium`. `--flush` sets the step to zero.
- **Free values are public custom properties**, `--<object>-<property>`: alignment, direction, a length, a typeface. The object reads them with a fallback and never declares them, so a value set in a `style` attribute, by a component, or above the object reaches it.
- **Alignment is named after the axis, as in CSS.** `--cluster-justify` runs along `--cluster-direction` and `--cluster-align` across it. Never `vertical` or `horizontal`: they turn false in a column or a vertical writing mode.
- **Whether one inherits depends on where it's read.** Cluster and pile read theirs on themselves and register them with `@property` and `inherits: false`, so a nested cluster keeps its own defaults. `syntax: "*"` with no `initial-value` leaves an unset one invalid, so the fallback applies. `--flow-space` is read on the flow's children, and `--grid-*` and `--lede-*` can be set above the object, so those stay unregistered and inherit.
- **Set a non-inheriting one on the object's own node.** `--cluster-gap` on `.c-toolbar` doesn't reach the `o-cluster` inside it.
- **Elements never set them** (see [Elements](../04-elements/elements.md#what-goes-here)). Markup and components do.

## Space

- **Objects read the space scale by name**, with [`space()`](../02-tools/tools.md#spacename). Defaults are fluid tokens, never fixed lengths. The exceptions are relative to text: flow's `1em`, lede's `--measure-complementary`.
- **Box and layout share one ladder.** `--xsmall` to `--2xlarge` read the one-step pairs `2xs-xs` to `xl-2xl` on both, so `o-box--large` padding and an `o-layout--large` gutter are always equal. Both default to `medium`. A new object with sizes uses the same ladder.
- **A pair exists as long as both its steps do.** With fewer than four `positiveSteps` there's no `2xl`, so `--2xlarge` has no `xl-2xl` and the build stops. See the [minimum scale](../01-settings/config.md#add-a-space-size). Cluster reads `--space-s`. The grid's gutter is set in [`$grid`](../01-settings/config.md#grid).

## Combining objects

- **Within the layer, file order breaks ties.** Most object selectors weigh one class, so the later rule wins: the grid's zone classes come after `.o-grid > *`, and the order in `_index.scss` matters between objects.
- **Never make a flow a direct child of another flow.** See `objects/_flow.scss`.

## Layout

- **Gutters are padding and a negative margin, not `gap`.** Fraction widths then add up to 100%: two `u-width-1/2` items fit in a row. With `gap`, they'd wrap. Rows use `row-gap`.
- **Widths and offsets are utilities**, `u-width-*`, `u-push-*` and `u-pull-*`, not layout modifiers. They beat the item's `width: 100%` because `utilities` is a later layer.

## Lists

- **`o-layout` works on a `ul`.** It removes the list's padding and markers itself, so it needs no `o-list-bare`.
- **A `ul` without markers gets `role="list"`**, on `o-layout` and `o-list-bare` alike. Safari drops the list semantics of a list with `list-style: none` outside a `nav`.

## Grid

The zone widths, the gutter and the custom properties that override them are in [`$grid`](../01-settings/config.md#grid).

- **`extra-wide` has no custom property.** It comes from the config only, `$viewport.max` by default, so type, space, the `wide` breakpoint and this zone follow one number.
- **Only direct children and the children of `o-grid__full` pick a zone.** The band is a `subgrid`. Any other wrapper puts its children back in its own zone.

## Lede

- **It's the introductory paragraph or summary**, usually right under a heading.
- **Its width is for reading, not the container's.** `--measure-complementary`, 55ch by default, is in the lede's own font size, so the line keeps the same length at any size.
- **Family and style default to the body's**, `--font-family-primary` and `normal`, so it brings no typeface. A design that sets ledes in italic or a serif sets `--lede-font-style` and `--lede-font-family`: for every lede on `:root` at the end of `main.scss`, or for one in a component.
