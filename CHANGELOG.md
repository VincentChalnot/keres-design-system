# Changelog

## 0.10.0 - 2027-01-02
**Breaking for the website's home page only** (the platform uses none of these classes): the landing-page blocks are new.
- **Removed**: `.hero__content`, `.hero__baseline`, `.hero__img` and `.section-flex`. `.section__img` stays (simple pages).
- **`.hero`** is now the key visual beside the pitch: `.hero__media` (a `<picture>`, faded into the canvas; set
  `--hero-focus` to the subject of the picture), `.hero__body`, `.hero__title`. Under 48rem the picture comes first.
- **Added**: `.band` (`--line`, `--tight`, `.band__head`, `.band__title`), `.kicker`, `.lead`, `.cta-row`, `.cta-hint`,
  `.facts`, `.combo`, `.cols` (`--numbered`), `.split` (`--reverse`, `--portrait`), `.plate` (`--frame`, `--fade`),
  `.banner` (`--banner-focus`), `.roster`, `.points`, `.closing`. Markup of each in the style guide, "Landing page".
- **Buttons**: the scratch texture is 512 × 384 instead of 800 × 600 (59 KB instead of 236 KB; it is drawn 256 px wide).
  Same file name: copy `styleguide/images/scratches-texture-seamless-2011.webp` again to `/images/`.

## 0.9.0 - 2026-12-31
**Breaking: Tailwind 4** (was 3.4). No class was renamed and nothing should look different. To upgrade:
- Install `tailwindcss` 4 and `@tailwindcss/typography`, with `@tailwindcss/vite`, `@tailwindcss/postcss` or
  `@tailwindcss/cli`, **in the same `npm install`** as this package (npm refuses it next to Tailwind 3); remove `autoprefixer` and
  `postcss-import`.
- **Removed**: `tailwind.preset.js` (and the package's `.` / `./tailwind.preset` JS exports). The theme is now CSS
  (`src/theme.css`), loaded by `keres.css`. Delete `tailwind.config.js`; declare your templates with `@source` next to the
  `@import` (automatic detection is off).
- `@apply` no longer accepts component classes (`btn`, `edged`, `eyebrow`…), and `@apply rounded-*` no longer brings the
  bevel: write `rounded-md bevel`.
- A `leading-*` utility now also wins over the line height of a later `text-*` one (`leading-snug lg:text-lg`), and
  `space-*` / `divide-*` no longer beat element rules such as `li { margin-bottom }`: prefer `gap-*`.
- Browsers: Safari 16.4, Chrome 111, Firefox 128 (the tokens already asked for as much).

Added
- The npm package now contains the compiled sheet, `dist/keres.css` and `dist/keres.min.css`, for sites that do not run
  Tailwind. Its utilities are a fixed list, see the README.
- The images the CSS refers to (`styleguide/images/pieces`, the button texture) are in the package, exported as `./images/*`.

Changed
- `tailwindcss` and `@tailwindcss/typography` are optional peer dependencies.
- Kept from Tailwind 3: fixed line heights of `text-xs` … `text-4xl`, `hover:` on touch screens, pointer cursor on buttons.
- Safari: the text of date fields is vertically centred (Tailwind 4 reset).
- Built and published with Node 26; a new version on `main` is published and tagged automatically.

## 0.8.2 - 2026-10-25
- **Modals**: `.modal__backdrop` no longer blurs what is behind it (`backdrop-filter` removed, the 75 % black scrim stays). The blur flashed for ~0.1 s when a modal opened and again when the pointer moved quickly between two buttons of the modal (Chromium drops a backdrop-filter when siblings are composited by their own animation/transition); it was never steady anyway.

## 0.8.1 - 2026-10-23
- **Surfaces**: `.bot-card__avatar` border 2px -> 4px.

## 0.8.0 - 2026-10-14
- **Buttons**: grunge texture overlay (`styleguide/images/scratches-texture-seamless-2011.webp`, served from `/images/`) on every `.btn` except `--text`/`--static`, drawn on `::after` with a blend mode per fill (screen on dark, soft-light on coloured, multiply on `--light`) and a per-variant flip so neighbours differ. Tune with `--btn-grunge-opacity` / `--btn-grunge-blend` / `--grunge-flip`, opt out with `.btn--no-grunge` (or `--btn-grunge-opacity: 0`). Skipped while `.is-loading`.
- **Surfaces**: `.bot-card` (`__avatar`, `__body`, `__head`, `__name`): a card's content as a big gold-ringed round portrait (a `<button>`/`<a>` wrapping an `<img>` or an icon, golden filter on hover/focus) beside the title, a name + action row and help text.

## 0.7.0 - 2026-10-12
- **Game**: `.move-eval.is-loss` / `.is-blunder` (what a move did to the evaluation, for the side that played it); `.eval-graph` and its parts
  (`__area`, `__mid`, `__cursor`), a full-width `graph` area under the board in the stacked, mid and wide arrangements (only while the graph is shown;
  the wide arrangement's fixed height grows by `--graph-extra`).
- **Game**: `.eval-bar` and `.material-piece` opt out of the browsers' forced dark modes (`color-scheme: only light`): Brave/Android inverted them.
- **Tutorial**: new `tutorial.css` (`.tutorial-slide`, `.tutorial-slide__figure`, `.tutorial-progress`, `.tutorial-board`, `.tutorial-caption`, `.tutorial-message`).

## 0.6.0 - 2026-10-12
- **Buttons**: icons always take the text colour; a thin bar separates icon and label (`--btn-gap` on each side of it, none on icon-only buttons);
  the label is nudged down (`--btn-nudge`, in `em`) so capitals look vertically centred.
- **Tokens**: only `--k-radius-md` is defined; `--k-radius-sm` (½×) and `--k-radius-lg` (2×) are derived from it.
- Dev: `npm run styleguide` rebuilds `styleguide/keres.css` on every change in `src/`. Sources reformatted (4-space indent); multi-value `transition-[…]` utilities replaced by plain `transition:` declarations.

## 0.5.0 - 2026-10-12
- **Tokens (breaking for direct CSS users)**: `--k-primary-hover|hi|lo`, `--k-secondary-hover|hi|lo`, `--k-line`, `--k-line-hi|lo`,
  `--k-surface`, `--k-surface-hover`, `--k-sunken`, `--k-inactive`, `--k-panel`, `--k-popover`, `--k-edge`, `--k-muted`,
  `--k-subtle`, `--k-brand`, `--k-danger-text|deep|ink`, `--k-turn-text` are no longer RGB triplets but full CSS colours
  derived from the base colours (`--k-primary`, `--k-canvas`, `--k-fg`…). Use `var(--k-x)` instead of `rgb(var(--k-x))`, and
  `rgb(from var(--k-x) r g b / .4)` for an alpha. `--edge-hi` / `--edge-lo` now take full colours.
  Tailwind class names are unchanged. Re-theme by overriding the base tokens only. See README "Token model".
- Requires relative colour syntax + `color-mix` (Chrome/Edge 119, Safari 16.4, Firefox 128).
- Styleguide: colour pickers only on base swatches, derived swatches follow.
- Dev dependency: `postcss-import` 17 (Node >= 22). Tailwind stays on 3.4 (4.x is a migration: CSS-first config, plugin/preset changes).

## 0.4.1
- Package renamed `@vchalnot/keres-design-system`, published from CI (npm Trusted Publishing).

## 0.4.0
- `.btn` wraps by default (`btn--nowrap` opts out), collapsible side menu, admin/lobby/settings styleguide samples.
