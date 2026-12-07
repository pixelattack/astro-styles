# Components

A project's own pieces of UI, as `.c-<block>` classes. The framework ships none: the `_example.*` files show the cases a project's components run into. Each project writes its own, so the policies here are defaults, not axioms.

- [What goes here](#what-goes-here)
- [Breaking a policy](#breaking-a-policy)
- [Custom properties](#custom-properties)
- [Scheme](#scheme)
- [Astro files](#astro-files)

## What goes here

- **A component belongs to one project and is opinionated.** Elements, objects and utilities move from project to project. Components are written per site.
- **Classes are BEM with a `c-` prefix**: `.c-card`, `.c-card__header`, `.c-card--highlight`. One partial per component in `components/`, loaded by its own `@use` line in `main.scss`. Drop a line to leave an example out.
- **A partial's CSS sits in `@layer components`.** The layer beats elements and objects with any selector and loses to utilities.
- **A `<style lang="scss">` block in an `.astro` file gets your settings** from the `additionalData` line in `astro.config.mjs`, and loads the tools itself. See [Changing a setting](../01-settings/config.md#changing-a-setting).
- **A style block holds no `@layer`.** Astro puts it before `main.css`, so a layer in it would reorder the framework's layers. Its CSS is unlayered, so it beats every layer, utilities included.
- **A component may set an object's custom property**, such as `--flow-space` on `.c-card`, to space the objects inside it. It reaches every object inside, nested components too, the same as setting it on the node in markup. Cluster and pile properties don't inherit: set them on the object's own node.
- **Read space with [`t.space()`](../02-tools/tools.md#spacename)**, from `@use "@pixelattack/astro-styles/styles/tools" as t;` in the partial or style block. It stops the build on a size the scale doesn't print. In a custom property, wrap it in `#{}`: `--card-padding: #{t.space(s-m)};`.
- **Motion belongs here.** An animation, such as an accordion's slide, is a component's.

## Breaking a policy

- **Components may break any policy here.** The examples break some on purpose.
- **A break is a question, not an error.** An agent that finds one asks why before fixing or accepting it. An agreed break is written next to the policy it breaks, as `--flow-space` above. A mistake is fixed.

## Custom properties

A component declares its custom properties with their values on its base class, with no fallbacks. Modifiers re-declare them.

```scss
.c-card {
  --card-background-color: transparent;
  --card-foreground-color: var(--foreground-color-primary);
  border-width: var(--border-width-primary); /* nothing re-declares it */
  background-color: var(--card-background-color);
  color: var(--card-foreground-color);
}

/* the card's own look */
.c-card--highlight {
  --card-background-color: var(--color-accent-080);
  --card-foreground-color: var(--color-dominant-010);
}

/* a look every status component shares */
.c-badge--error {
  --badge-background-color: var(--background-color-error);
  --badge-foreground-color: var(--foreground-color-error);
}
```

- **The base class has the default colors, or a fallback when every look is a modifier**: it points them at semantic tokens. Where no semantic token fits, it points at an alias rather than add a token only it reads: `.c-button`'s text on the interactive fill is `--color-complementary-010`. Every other color look is a modifier, even when it's the only one, so adding a look never changes the base.
- **Declare one only when a modifier re-declares it, or when two rules must share it** (`--breadcrumbs-gap`). Otherwise the property reads the token directly, as `border-width` reads `--border-width-primary`.
- **Modifiers change the variables, not the properties.** The base writes each property once. A state rule needs it: `.c-button:hover` beats `.c-button--primary` on specificity, so a modifier that set `background-color` would hover to the base's engaged color.
- **A component's values stay out of the semantic layer.** A site may have no badge, so the badge's colors live in `.c-badge`, not in `_tokens.scss`.
- **Point it at a semantic token when the value is shared**, otherwise at an alias (color) or a primitive. Never at a color primitive: a re-theme wouldn't reach it.
- **Names are `--<block>-<property>`**, with `-engaged` for the hover, active and focus value: `--button-background-color-engaged`.
- **A modifier that changes the background checks the text on it.** The default text may no longer read on the new background, so re-declare the foreground where it doesn't.
- **A parent can't override it from above**, and a nested component declares its own, so it doesn't inherit its parent's. The component's file targets the context instead: `.sidebar & { … }` in `.c-card`.

## Scheme

- **A surface that looks the same in both modes pins `color-scheme`** on itself, inside `@media (forced-colors: none)` as `_page.scss` does. Everything inside resolves against it: aliases, links, fields, nested components. A single value that shouldn't mirror uses an alias pair instead (see [Re-theme and mode](../03-generic/tokens.md#re-theme-and-mode)).
- **What must differ inside a pinned surface, the component sets directly.** A link in `.c-card--highlight` would take the light link color on the dark fill, so the modifier sets `a { color }` itself.

## Astro files

- **A look that must be chosen is a required prop with no default.** The base class still renders on its own, readable, as the fallback for a missing modifier.
