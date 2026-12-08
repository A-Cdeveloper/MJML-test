# MJML basics

Learning sandbox for MJML email templates. Source `.mjml` in `src/` compiles to HTML in `dist/`. Layout follows a typical **company boilerplate**: `mj-include` partials + shared `styles/`.

## Requirements

- [Node.js](https://nodejs.org/) (LTS)

## Setup

```bash
npm install
mkdir dist
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Compiles `src/**/*.mjml` → `dist/` (includes enabled) |
| `npm run watch` | Rebuild on save (nodemon; MJML `-w` is unreliable on Windows) |

```bash
npm run build
# mjml -r "src/*.mjml" -o dist/ --config.allowIncludes true
```

## Project layout

```text
src/
  index.mjml              # main template: <mj-head> includes + <mj-body>
  partials/
    header.mjml
    footer.mjml
  styles/
    lib/                  # system defaults — avoid editing
    mj-class-user.mjml    # your mj-class tokens
    css-class-user.css    # your css-class rules
    media-queries.css     # mobile (e.g. .mq-hide-mobile)
    components/           # mso-sup.mjml, mj-list.css, …
dist/
  index.html              # generated — do not edit
```

## How `index.mjml` is structured

**`<mj-head>`** (load once per campaign):

1. `mj-title`
2. MJML includes: `lib` reset → padding → text-styles → `mj-class-user.mjml`
3. `mj-breakpoint width="599px"`
4. CSS includes: `media-queries.css`, `lib` helpers (`type="css"`, many with `css-inline="inline"`), `css-class-user.css`, component CSS

**`<mj-body>`**:

1. `mso-sup.mjml` (Outlook helpers)
2. `partials/header.mjml`
3. Campaign sections (your work)
4. `partials/footer.mjml`

## Two styling systems

| System | Defined in | On the tag |
|--------|------------|------------|
| **MJML** | `*.mjml` in `styles/` (`mj-class` in `mj-attributes`) | `mj-class="fs-16 p-16"` |
| **CSS** | `*.css` in `styles/` | `css-class="text-center mb-16"` |

- Use **`lib/`** utilities + **`user`** files for brand-specific classes.
- You can mix `mj-class` and `css-class` on one element; avoid duplicating the same property in both.
- **Spacing between blocks:** prefer `mj-spacer` or padding classes (`pt-16`, `p-16`). Margin classes often fail in email clients.

## Includes (MJML 5)

`mj-include` is **off by default**. This repo enables it in `package.json`:

`--config.allowIncludes true`

CSS files in head:

```xml
<mj-include path="./styles/foo.css" type="css" css-inline="inline" />
```

## Variables

MJML does **not** replace merge tags. Placeholders (e.g. `{{firstName}}`) pass through to HTML and are filled later by the ESP or build pipeline. Syntax depends on the team’s tooling.

## Editor

**MJML Official** (`mjmlio.vscode-mjml`) — set language mode to **MJML**. Preview is optional; `dist/*.html` in a browser is enough.

## Production notes

- Images: public **HTTPS** URLs (CDN / ESP), not local paths.
- Content width ~**600px**; hero images often `width="600px"`.
- Prefer **JPG/PNG** over AVIF in Outlook.

## Links

- [MJML documentation](https://documentation.mjml.io/)