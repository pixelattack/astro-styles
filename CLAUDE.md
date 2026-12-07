# astro-styles

The Sass framework published as `@pixelattack/astro-styles`. Projects install it, copy `example.main.scss` to `src/styles/main.scss`, and get fixes with `npm update`. A project never edits `node_modules`.

## What ships

Only what a project's build needs: `styles/`, `example.main.scss`, `README.md`, `LICENSE` and `package.json` (the `files` list; npm adds the last three). `docs/`, `CLAUDE.md` and `TODO` stay in the repo. Don't add a file to `files` unless a project's build needs it.

## Commands

```sh
npx prettier --check .   # formatting, with the smacss property order
npm pack --dry-run       # what would ship
```

## Structure

- `styles/` holds the ITCSS layers: `settings`, `tools`, `generic`, `elements`, `objects`, `components`, `utilities`.
- `docs/` has a numbered folder per layer. Update a doc with the code it describes.
- Every setting in `settings/_config.scss` is `!default`. A project changes one in the `with` in its `src/styles/_settings.scss`, which its `astro.config.mjs` loads in front of every Sass file. A new setting needs a default, so projects keep building with no change.
- `settings/_utopia-config.scss` holds the scales in the shape Utopia reads. They have no `!default`, so a `with` that sets one stops the build.
- A tool reads only its arguments and the settings, prints no selector of its own, and works from any file. Only tools go in `tools/`.
- Code that prints nothing goes in the narrowest place that holds its callers:
  - one file: that file, as a private `-name`;
  - several files of one layer: that layer's `_shared.scss`;
  - any file, and it passes the tool test: `tools/`;
  - several layers, and it's a value built from the settings: a file in `settings/` named for what it holds, such as `_utopia-config.scss`.
- `utilities/_shared.scss` is public: projects extend the utilities with it, so renaming a member breaks them.

## Conventions

- BEM with prefixes: `o-` objects, `c-` components, `u-` utilities.
- `/* */` comments, terse, no comments on self-evident rules.
- A tools file opens with a description: what it does, what stops the build, an example and what it returns. Each public member of a `_shared.scss` has one too.
- No `#{` in a `/* */` comment: Sass evaluates it, and the build stops.
- Space sizes go through `t.space()`, never `var(--space-…)`. In a custom property, wrap it in `#{}`: Sass prints `--x: t.space(s)` as written, with no error.
- Docs stay short: one-liners per item, no "why" sections.
- Paths in docs are the package's: `@pixelattack/astro-styles/styles/…`.

## Testing

Changes are tested in a separate Astro site linked with `npm link`. The test site follows the README's Install, PurgeCSS included. Use one path form in it: linked, `astro-styles/…` from `loadPaths` and `@pixelattack/astro-styles/…` load separate copies of the framework, and a style block misses `_settings.scss`. Run `npm pack --dry-run` before a release.

## Releases

Semver: patch for fixes, minor for additions, major for anything a project must adapt to (a renamed token, class or setting). Ask before pushing, tagging or `npm publish`.
