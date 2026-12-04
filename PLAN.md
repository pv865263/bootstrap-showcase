# Showcase Plan

Closed inventory. Anything not listed here is out of scope (see `CLAUDE.md`).
"Docs" means the 5.3.8 documentation page inside `ref/src/`. "Example" means `ref/examples/`.

## Phase 0 — Setup (Pedro)

- [ ] Project folder with `CLAUDE.md`, `PLAN.md`, `.claude/settings.json`
- [ ] `ref/examples/` and `ref/src/` extracted
- [ ] `git init`, `.gitignore` with `ref/`
- [ ] Media files in `assets/` (see "Assets")
- [ ] `assets/EMBEDS.md` filled in
- [ ] (Before the Theme page) bootstrap.build export in `theme/`

## Phase 1 — Skeleton

- [ ] `index.html` shell: Bootstrap tags, slots, `<main>` with intro
- [ ] `js/site.js`: partial loader + site switcher
- [ ] `js/docs-snippets.js`: empty file with header comment
- [ ] `partials/top/hdr-01.html` and `partials/footer/ftr-01.html` as defaults
- [ ] `BLOCKS.md` with the catalog table header:
      `| ID | Name | Page | Source | UX ref | Overlay CSS | Known issues |`
- [ ] `assets/CREDITS.md` and `assets/EMBEDS.md` templates

## Phase 2 — Pages (one per session, in this order)

### headers.html — Headers
- [x] Every variant from Example `headers` → `partials/top/hdr-XX.html`, each previewed with `data-partial` and a "Usar no site" button.
- UX: Bootstrap example; NN/g (navigation, utility navigation).

### footers.html — Rodapés
- [x] Every variant from Example `footers` → `partials/footer/ftr-XX.html`, each previewed with a "Usar no site" button.
- UX: Bootstrap example; NN/g (footers).

### navigation.html — Navegação
- [x] Navbars: every static/sticky variant from Example `navbars` and `navbars-offcanvas` → `partials/top/nav-XX.html`, with "Usar no site".
- [x] Links to fixed navbar layouts (`layouts/navbar-fixed.html`, `layouts/navbar-bottom.html`, `layouts/navbar-static.html`).
- [x] Link to full-page layout `layouts/sidebars.html`.
- [x] Navs & tabs (Docs): base nav, horizontal alignment, vertical, tabs, pills, underline, fill and justify, with dropdowns, tab panes (JS).
- NAVX-01..63 are inline in navigation.html, wrapper without card-footer and without the "Usar no site" button, because they are not header/footer slot candidates.
- NAVX-29..31 and NAVX-36..39 are standalone .dropdown-menu blocks: their root gets d-block position-static (as in ref/examples/dropdowns) so they render outside the docs-only .bd-example wrapper.
- [x] Dropdowns (Docs): single, split, sizing, directions (centered, dropup, dropend, dropstart), active/disabled items, alignment, responsive alignment, headers/dividers/text/forms, offset, auto close. Exclude "dark dropdowns".
- [x] Offcanvas (Docs): placements, body scrolling, backdrop options, responsive.
- [x] Breadcrumbs (Docs dividers + Example `breadcrumbs`).
- [x] Pagination (Docs): working with icons, disabled/active, sizing, alignment.
- UX: NN/g (navigation, tabs, breadcrumbs, pagination, mega/drop-down menus).

### index.html — Início
- [x] Page index block (`HOME-00`): list group linking to all pages.
- [x] Heroes: every variant from Example `heroes`.
- [x] Features: every variant from Example `features`.
- [x] Jumbotrons: every variant from Example `jumbotrons`.
- UX: NN/g (hero images, F/Z scanning patterns).

### article.html — Artigo
- [x] Link to full-page layout `layouts/blog.html` (Example `blog`: header, featured post, main + sidebar). The blog layout is built only in the layouts.html session, because `blog.css` sets the font of every heading on the page.
- [x] Scrollspy (Docs: list group variant).
- [x] Typography (Docs): headings, display, lead, inline text elements, abbreviations, blockquotes (source, alignment), lists (unstyled, inline, description list).
- [x] Images and figures (Docs): responsive, thumbnail, alignment, figure with caption.
- [x] Tables (Docs): striped rows/columns, hover, active, bordered, borderless, small, group dividers, vertical alignment, caption, responsive. Exclude the `table-dark` variants (dark variants, as "dark dropdowns").
- [x] Breadcrumb at top, pagination at bottom.
- UX: Bringhurst (measure 45–75 characters), NN/g (scanning, legibility).

### layouts.html — Layouts
- [x] Gallery of full-page templates. Each template is a standalone file in `layouts/` (no slots), copied from its example: `album`, `pricing`, `product`, `cover`, `blog` (also linked from article.html), `dashboard`, `sign-in`, `checkout`, `sticky-footer`, `sticky-footer-navbar`, `carousel`, `navbar-static`, `navbar-fixed`, `navbar-bottom`. Each template is previewed on layouts.html in an `<iframe>` (`.ratio-16x9`, `loading="lazy"`) with a link "Abrir em página inteira". `dashboard` keeps its `<canvas>` without Chart.js (Known issue). `checkout` and `sidebars` load the validation and tooltip doc snippets from `js/docs-snippets.js`.
- [x] `layouts/sidebars.html`: sidebars example as a full page, `sidebars.css` byte-for-byte. The `[data-bs-theme="dark"]` selector goes to Known issues.
- [x] Grid compositions from Example `grid`: three columns (equal `col-md-4` and `row-cols-md-3`), 2/3 + 1/3, nesting. Removed: "sidebar" and "magazine grid" (no source in Example `grid`) and "single column" (the source section has no grid markup, only a note that none is needed).
- UX: Müller-Brockmann (grid systems), NN/g (layout, visual hierarchy).

### cards.html — Cards
- [x] Anatomy (Docs): body; titles, text, links; images; list groups; kitchen sink; header and footer; sizing; text alignment; navigation in header; image caps; image overlay; horizontal; background and color; border.
- [x] Composed patterns, one official source each (decisions 2026-12-01):
  - Article/news card: Example `blog` featured card (`ref/examples/blog/index.html:300-340`), SVG thumbnail kept, `blog-inline.css`, no `blog.css` (it sets the font of every heading), so no `.h-md-250` (Known issue).
  - Product card: one card from Example `album` (`ref/examples/album/index.html:272-316`), SVG placeholder kept, `album-inline.css`.
  - Pricing card: Example `pricing` card row (`ref/examples/pricing/index.html:258-325`), without `pricing.css`.
  - Fully clickable card: Docs `stretched-link` card example (`helpers/stretched-link.mdx:12-19`).
  - Stretched link conflict with inner links: Docs `stretched-link` containing-block example (`helpers/stretched-link.mdx:52-64`).
  - Skeleton card: Docs placeholders code block (`components/placeholders.mdx:45-72`); stacked without the docs-only wrapper (Known issue).
  - Not built, already in the catalog: Feature card = HOME-09 (index.html); Testimonial card = CARD-10 (card header with quote).
  - Removed (no single official source): profile/team card, event card with highlighted date, CTA card, card with footer actions.
- [x] Grid compositions (Docs `card.mdx`): equal height (`h-100`), responsive `row-cols`, `card-group`. Removed (no single official source): featured + secondary cards, horizontal scroll.
- UX: NN/g (cards), Material Design 3 (card anatomy), Refactoring UI (hierarchy).

### carousel.html — Carrossel
- [x] Every Docs variant, stacked: with controls, with indicators, with captions, crossfade, autoplaying, autoplay after interaction, individual interval, autoplay without controls, disable touch swiping, dark variant.
- [x] Known issue on every autoplay block: no pause control (WCAG 2.2.2), not fixable without custom JS.
- UX: W3C WAI carousel tutorial, NN/g (carousels).

### media.html — Mídia
Media: local video (`assets/video/clip-01.mp4`, `hero-loop.mp4`), local audio (`assets/audio/track-01.mp3`, `track-02.mp3`), YouTube and SoundCloud embeds (`assets/EMBEDS.md`). Composition rules: `CLAUDE.md` "Media blocks". 18 blocks in this order, two stages (MEDIA-01..10, MEDIA-11..18).
- [x] Ratio: MEDIA-01..04 YouTube at 16x9, 4x3, 1x1, 21x9; MEDIA-05 video at 16x9.
- [x] Standalone audio: MEDIA-06 audio; MEDIA-07 SoundCloud.
- [x] Content, with video: MEDIA-08 figure with caption; MEDIA-09 card with media on top; MEDIA-10 horizontal card.
- [ ] Interactive: MEDIA-11 modal (YouTube); MEDIA-12 offcanvas (SoundCloud); MEDIA-13 accordion (audio); MEDIA-14 tabs (YouTube and video); MEDIA-15 carousel (video).
- [ ] Compositions: MEDIA-16 playlist, list group with one audio per item; MEDIA-17 hero with background video; MEDIA-18 mini player card with audio, without `fixed-bottom`.
- [ ] Known issues as listed in `CLAUDE.md` "Media blocks".
- UX: WCAG 2.2 (1.4.2 Audio Control, captions), NN/g (video and audio UX).

### maps.html — Mapas
- [ ] Providers: Google Maps simple embed and OpenStreetMap embed, single location (Av. Paulista), URLs from `assets/EMBEDS.md`.
- [ ] Containers: ratio, card with map cap, modal ("Ver no mapa"), offcanvas, tabs, full-bleed section, card overlaid on map (position utilities), accordion.
- [ ] Every iframe has `loading="lazy"` and a `title`.
- [ ] Known issues: mobile scroll trap, third-party cookies (Google).
- UX: NN/g (maps), WCAG 2.2.

### components.html — Componentes
- [ ] Every Docs variant of: Accordion (default, flush, always open), Alerts (all, link color, additional content, icons, dismissing, live), Badges, Buttons (variants, outline, sizes, disabled, block, toggle states), Button group (basic, mixed, outlined, checkbox/radio toggles, toolbar, sizing, nesting, vertical), Close button, Collapse (default, horizontal, multiple targets), List group (all Docs sections), Modal (all Docs sections), Placeholders, Popovers, Progress, Spinners, Toasts (all Docs sections), Tooltips.
- UX: NN/g (feedback, modal dialogs, tooltips), GOV.UK (notification banners).

### contact.html — Contato
- [ ] Form controls (Docs): sizing, disabled, readonly, plaintext, file input (single, multiple, disabled, sizes), color, datalist.
- [ ] Select (Docs): default, sizing, multiple, size attribute, disabled.
- [ ] Checks and radios (Docs): checks, indeterminate, disabled, radios, switches, default stacked, inline, reverse, without labels, toggle buttons (checkbox, radio, outlined).
- [ ] Range (Docs): default, disabled, min/max, steps.
- [ ] Input group (Docs): every section.
- [ ] Floating labels (Docs): every section.
- [ ] Layout (Docs): utilities, form grid, gutters, horizontal form, column sizing, auto-sizing, inline forms.
- [ ] Validation (Docs): custom styles, browser defaults, server-side, supported elements, tooltips.
- [ ] Buttons: submit, reset, disabled, loading with spinner.
- [ ] On valid submit: no request, show a toast "Mensagem enviada (simulação)".
- UX: GOV.UK Design System (forms, question pages, error messages), NN/g (form design).

### theme.html — Tema
- [ ] Specimen of global tokens with HEX values read from the active CSS: theme colors, body colors, emphasis/subtle/border variants, grays.
- [ ] Typography: families, base size, headings scale, display, lead, weights, line height.
- [ ] Borders: widths, radius scale (`sm`, default, `lg`, `xl`, `xxl`, `pill`). Shadows: `sm`, default, `lg`. Spacers 0–5.
- [ ] Global options preview: `$enable-shadows`, `$enable-gradients`, `$enable-rounded` (explained, with the classes that show them).
- [ ] Component impact strip: buttons, alerts, form, card, nav.
- [ ] Default CSS / custom theme toggle (hidden when `theme/bootstrap.min.css` is missing).
- [ ] Short how-to: customize on bootstrap.build, export `_variables.scss` + `bootstrap.min.css` into `theme/`.

## Phase 3 — Catalog review

- [ ] `BLOCKS.md` complete: every ID, source, UX ref, overlay CSS, known issues.
- [ ] Full-site audit (same checklist as per page).

## Assets (Pedro downloads from Pexels and Pixabay)

Images (JPG or WebP, ~1600 px wide, under 400 KB):
- `assets/img/landscape-01..06` (16:9)
- `assets/img/portrait-01..03` (3:4)
- `assets/img/square-01..03` (1:1)
- `assets/img/logo-01.svg` (copy of ref/examples/assets/brand/bootstrap-logo.svg, HOME-01)
- `assets/img/edge-light-01..02` (very bright: sky, white walls)
- `assets/img/edge-dark-01..02` (very dark)
- `assets/img/edge-busy-01..02` (busy texture: foliage, crowds)

Video (MP4 H.264, 16:9, 540p to 1080p, under 10 MB):
- `assets/video/clip-01.mp4` (general)
- `assets/video/hero-loop.mp4` (calm, loopable, for background)

Audio (MP3, under 5 MB):
- `assets/audio/track-01.mp3`, `assets/audio/track-02.mp3`

`assets/EMBEDS.md` (Pedro fills in):
- YouTube video URL
- SoundCloud embed URL
- Google Maps embed code (Share → Embed a map, Av. Paulista)
- OpenStreetMap embed code (Share → HTML, Av. Paulista)

`assets/CREDITS.md`: one line per file — file, author, source URL, license.
