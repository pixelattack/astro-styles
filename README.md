# Astro Styles

A Sass framework for Astro: settings, tools, tokens, elements, objects, example components and utilities, in cascade layers.

## Install

```sh
npm create astro@latest
npm install @pixelattack/astro-styles
mkdir -p src/styles
cp node_modules/@pixelattack/astro-styles/example.main.scss src/styles/main.scss
```

Import it in your layout, such as `src/layouts/Layout.astro`:

```astro
---
import "../styles/main.scss";
---
```

`main.scss` is yours: load your own components there.

To change a setting, create `src/styles/_settings.scss`:

```scss
@use "@pixelattack/astro-styles/styles/settings" with (
  $theme: blue
);
```

Then load it in `astro.config.mjs`. See [Changing a setting](https://github.com/pixelattack/astro-styles/blob/main/docs/01-settings/config.md#changing-a-setting).

### PurgeCSS

Optional, but recommended. The responsive utilities produce a class for each breakpoint, and PurgeCSS removes those your pages don't use on `astro build`.

```sh
npm install purgecss@^8 astro-purgecss
```

> [!NOTE]
> `astro-purgecss` doesn't support PurgeCSS 9 yet.

In `astro.config.mjs`:

```js
import purgecss from "astro-purgecss";

export default defineConfig({
  integrations: [
    purgecss({
      defaultExtractor: (content) => content.match(/[\w@/-]+/g) ?? [],
      safelist: { standard: [/^:/] },
    }),
  ],
});
```

Keep both options:

- `defaultExtractor`: PurgeCSS's own extractor doesn't read `@` or `/` in class names, so it removes every responsive class such as `u-padding-s@tablet` and every fraction class such as `u-width-1/2`.
- `safelist`: without it, PurgeCSS removes pseudo-classes inside `:where()` and `:is()`, such as `:has(…)` and `:user-invalid`, even when the element is on the page. Add to it any class the build can't see, such as one added in browser JS.

### Sourcemaps

Lets browser devtools map styles back to the `.scss` files in dev. In `astro.config.mjs`:

```js
export default defineConfig({
  vite: {
    dev: {
      sourcemap: {
        css: true,
      },
    },
  },
});
```

> [!NOTE]
> Needs Vite 8.4 or later.

## Project tokens

Change tokens in a plain `:root` at the end of `main.scss`. CSS outside a layer beats every framework layer.

- Add primitives, alias roles and semantic tokens, or point a framework semantic token at another alias.
- Add your own ladder for the accent color. See [`$theme`](https://github.com/pixelattack/astro-styles/blob/main/docs/01-settings/config.md#theme).
- If you change `--opacity-disabled`, repeat its `@media (forced-colors: active)` block.

> [!CAUTION]
> Never change the value of a primitive the framework ships.

```scss
:root {
  /* New primitives */
  --rose-020: oklch(92% 0.04 10);
  --rose-100: oklch(30% 0.09 10);

  /* New alias role: light-dark() of the step and its mirror */
  --color-brand-020: light-dark(var(--rose-020), var(--rose-100));

  /* New semantic token */
  --background-color-brand: var(--color-brand-020);

  /* A framework semantic token, re-pointed */
  --border-color-primary: var(--color-complementary-080);
}
```

## Optional setup

### Short paths

Shortens the `@use` paths in `main.scss`. In `astro.config.mjs`:

```js
export default defineConfig({
  vite: {
    css: {
      preprocessorOptions: {
        scss: {
          loadPaths: ["node_modules/@pixelattack"],
        },
      },
    },
  },
});
```

```scss
@use "astro-styles/styles/tools" as *;
```

> [!WARNING]
> A deeper load path gives shorter paths, but a folder in `src/styles/` with the same name replaces the framework's.

### Icons

```sh
npm install astro-icon
```

> [!IMPORTANT]
> `astro-icon` reads `src/icons/` and warns on every build if the folder is missing. It has no icons of its own.

```sh
mkdir -p src/icons
touch src/icons/.gitkeep
```

```js
import icon from "astro-icon";

export default defineConfig({
  integrations: [icon()],
});
```

#### Own icons

Put SVGs in `src/icons/` and use them by file name, e.g. `<Icon name="arrow-right" />` for `arrow-right.svg`.

#### Third-party icons

Install an Iconify set, e.g. Material Design Icons:

```sh
npm install @iconify-json/mdi
```

Use them with the set's prefix, e.g. `<Icon name="mdi:arrow-right" />`:

```astro
---
import { Icon } from "astro-icon/components";
---

<div class="o-cluster">
  <a href="#" class="c-button c-button--primary c-button--small">
    <span class="o-cluster">
      Next
      <Icon name="mdi:arrow-right" aria-hidden="true" />
    </span>
  </a>
  <a href="#" class="c-button c-button--ghost c-button--small c-button--icon" aria-label="Next">
    <Icon name="mdi:arrow-right" aria-hidden="true" />
  </a>
</div>
```

### Fonts

1. Add it to `fonts` in `astro.config.mjs`.
2. Assign it to a font token in the `:root` at the end of `main.scss`.
3. Load it in the layout's `<head>`.

#### Google fonts

```js
import { fontProviders } from "astro/config";

export default defineConfig({
  fonts: [
    {
      name: "Noto Sans",
      cssVariable: "--noto-sans-font",
      provider: fontProviders.google(),
      weights: ["100 900"],
      styles: ["normal"],
      subsets: ["latin", "greek"],
      fallbacks: ["sans-serif"],
    },
  ],
});
```

```scss
:root {
  --font-family-primary: var(--noto-sans-font);
  --font-family-complementary: var(--noto-sans-font);
}
```

```astro
---
import { Font } from "astro:assets";
---

<Font cssVariable="--noto-sans-font" preload />
```

#### Local fonts

Files go in `src/assets/fonts/`.

```js
import { fontProviders } from "astro/config";

export default defineConfig({
  fonts: [
    {
      name: "General Sans",
      cssVariable: "--general-sans-font",
      provider: fontProviders.local(),
      options: {
        variants: [
          {
            src: ["./src/assets/fonts/GeneralSans-Variable.woff2"],
            weight: "200 700",
            style: "normal",
          },
          {
            src: ["./src/assets/fonts/GeneralSans-VariableItalic.woff2"],
            weight: "200 700",
            style: "italic",
          },
        ],
      },
      fallbacks: ["sans-serif"],
    },
  ],
});
```

```scss
:root {
  --font-family-primary: var(--general-sans-font);
  --font-family-complementary: var(--general-sans-font);
}
```

```astro
---
import { Font } from "astro:assets";
---

<Font cssVariable="--general-sans-font" preload />
```

### Full config

An `astro.config.mjs` with project settings, PurgeCSS, sourcemaps, short paths, icons and a Google font:

```js
// @ts-check
import icon from "astro-icon";
import purgecss from "astro-purgecss";
import { defineConfig, fontProviders } from "astro/config";

// https://astro.build/config
export default defineConfig({
  integrations: [
    icon(),
    purgecss({
      defaultExtractor: (content) => content.match(/[\w@/-]+/g) ?? [],
      safelist: { standard: [/^:/] },
    }),
  ],
  fonts: [
    {
      name: "Noto Sans",
      cssVariable: "--noto-sans-font",
      provider: fontProviders.google(),
      weights: ["100 900"],
      styles: ["normal"],
      subsets: ["latin", "greek"],
      fallbacks: ["sans-serif"],
    },
  ],
  vite: {
    resolve: {
      alias: {
        "project-settings": "/src/styles/_settings.scss",
      },
    },
    dev: {
      sourcemap: {
        css: true,
      },
    },
    css: {
      preprocessorOptions: {
        scss: {
          loadPaths: ["node_modules/@pixelattack"],
          additionalData: `@use "project-settings";\n`,
        },
      },
    },
  },
});
```

## Agent

Add this line to your project's `CLAUDE.md`:

```md
Styles come from `@pixelattack/astro-styles`. Read its docs at https://github.com/pixelattack/astro-styles/tree/main/docs before changing styles.
```
