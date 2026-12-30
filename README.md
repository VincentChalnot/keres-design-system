# keres-design-system

Tailwind 4 design system shared by the Keres website (Hugo) and platform (Symfony + Vite): tokens (`src/tokens.css`),
a Tailwind theme (`src/theme.css`) and components (`src/components/*.css`), all in CSS. The style guide (`styleguide/`)
shows the markup of every component; `npm run styleguide` serves it on http://localhost:4173.

```bash
npm install @vchalnot/keres-design-system
```

There are two ways to use it. Both need the same static files: the CSS refers to `/fonts/*` and `/images/*`, so serve a
copy of the package's `styleguide/fonts` and `styleguide/images` at the root of the site.

## With Tailwind

For an app that writes utilities in its own templates. `tailwindcss` 4 and `@tailwindcss/typography` are **required** here
(npm marks them optional only for sites that take the compiled sheet): add them, plus `@tailwindcss/vite`, `@tailwindcss/postcss` or `@tailwindcss/cli`.

```css
/* your entry CSS */
@import "@vchalnot/keres-design-system/keres.css";

@source "../templates";            /* your templates, relative to this file */
```

- **List every source.** The design system turns Tailwind's automatic detection off (`source(none)`). Components are
  always in the output; utilities only when a listed file contains their name.
- There is no `tailwind.config.js` and no JS preset. Extend the theme with `@theme` in your entry CSS.
- `@apply` works with utilities only, not with components. `bevel`, `tabular` and `overflow-wrap-anywhere` are utilities.
  `rounded-*` used in a template is bevelled automatically; in `@apply`, write `rounded-md bevel`.
- **No cascade layers.** Tailwind is imported without `layer(…)`: components, utilities and your own CSS compete by
  specificity, then order. A component rule such as `.card p` therefore beats a plain utility; use `mb-0!` there.

## Without Tailwind

For a site that only needs the components. The npm package contains a compiled, self-sufficient sheet:

```html
<link rel="stylesheet" href="/keres.css">  <!-- copy of dist/keres.css, or dist/keres.min.css -->
```

It holds every component and a **fixed** set of utilities: those the style guide uses, and the ones listed in
`build/keres.css` (`flex-1`, `hidden`, `sr-only`, `uppercase`, `font-body|display|title`, `max-w-xl|2xl|3xl`,
`mt-*` / `mb-*` for 0 1 2 3 4 6 8, and the `focus:*` classes of a "skip to content" link). Any other Tailwind class
does nothing: add it to that list, or write a rule in the site's own CSS.

`dist/` is not committed: `npm run build` creates it, and `npm pack` / `npm publish` run that build first (`prepack`).

## Browsers

Tailwind 4 needs Safari 16.4, Chrome 111 and Firefox 128; the tokens need Chrome/Edge 119 (relative colours). Bevels need
Chrome 139; other browsers show small round corners.

## Token model (`src/tokens.css`)

**Base colours** are the only colour definitions: `--k-canvas`, `--k-fg`, `--k-soft`, `--k-ink`, `--k-primary`,
`--k-secondary`, `--k-success`, `--k-danger`, `--k-warning`, `--k-info`, `--k-turn` (plus the theme-independent board and
game colours: `--k-tile-*`, `--k-piece-*`, `--k-track`, `--k-eval-*`, `--k-danger-strong`). They are RGB **triplets**
(`--k-primary: 196 147 74`), so `rgb(var(--k-primary) / .2)` and Tailwind's `bg-primary/20` work.

**Derived colours** are full CSS colours computed from them in `tokens.css`; never write them by hand:

| Family | Rule |
|---|---|
| `primary-hover/hi/lo`, `secondary-hover/hi/lo`, `danger-text/deep/ink`, `turn-text`, `line-hi/lo` | `oklch(from <base> calc(l + ΔL) calc(c * k) calc(h + Δh))`: a lightness offset, a chroma factor and a small hue offset, fitted per hue (the old palette was hand-tuned per hue, hence different numbers for each) |
| `panel`, `sunken`, `inactive`, `surface`, `popover`, `surface-hover`, `edge` | `color-mix(in oklab, canvas, fg N%)`: the canvas lifted towards the text colour (2.7 → 18.8 %) |
| `muted`, `subtle` | `color-mix(in oklab, fg, canvas N%)`: the text colour faded into the canvas (31 %, 50 %) |
| `brand`, `line` | `color-mix(in oklab, primary, canvas N%)`: the gold sunk into the canvas (68 %, 40 %) |

Changing `--k-primary` (or `--k-canvas`, `--k-fg`…) on `:root` re-themes everything: try it in the style guide (colour
pickers on the base swatches). Deltas against the former static palette are ΔE(oklab)×100 ≤ 1.0 (≤ 0.25 for the shade
families; at most 5/255 on a single sRGB channel, for `edge` and `muted`).

How to use them:
- **CSS**: a base token as `rgb(var(--k-primary) / .4)`; a derived one as `var(--k-primary-hi)`, with alpha
  `rgb(from var(--k-primary-hi) r g b / .4)`. `--edge-hi` / `--edge-lo` (the lit edge of `.edged`) take full colours.
- **Tailwind**: the same names for both kinds (`bg-primary-hi/30`), declared in `src/theme.css`; Tailwind applies the
  alpha with `color-mix()`.
- **JS** that needs a concrete colour (Chart.js…): resolve the token through an element (`getComputedStyle(el).backgroundColor`,
  drawn on a canvas if the library cannot parse `color(srgb …)`); reading `--k-surface` directly gives the unresolved formula.

Trade-offs: needs relative colour syntax and `color-mix` (Chrome/Edge 119, Safari 16.4, Firefox 128; the DS already
needs Chrome 139 for the bevels, older browsers fall back to rounded corners but would lose derived colours). Derived
tokens are computed where they are declared (`:root`), so retheme on `:root`; a scoped override (`.x { --k-primary: … }`)
changes the base only for direct `rgb(var(--k-primary))` uses, not for the derived ones: redeclare them in that scope.

## License

Proprietary with a conditional AGPL-3.0 grant, identical to the Keres platform: see [`LICENSE`](LICENSE).

## Releasing

`.github/workflows/publish.yaml` publishes a pushed `vX.Y.Z` tag to npm: see [RELEASING.md](RELEASING.md). Check the
tarball locally with `npm pack --dry-run`.
