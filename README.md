# MJML basics

Personal sandbox for learning MJML email templates: `.mjml` in `src/` compiles to HTML in `dist/`.

## Requirements

- [Node.js](https://nodejs.org/) (LTS)

## Setup

```bash
npm install
```

Create an empty `dist/` folder before the first build (or run `mkdir dist`).

## Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Compiles all `src/**/*.mjml` files into `dist/` |
| `npm run watch` | Re-runs build on every `.mjml` save (via nodemon) |

### MJML 5 (CLI)

Build uses the `-r` (read) flag, for example:

```bash
mjml -r "src/*.mjml" -o dist/
```

On Windows, the built-in `mjml -w` watch mode often does not detect saves. This repo uses **nodemon** instead.

## Project layout

```text
src/
  index.mjml       # campaign template (head includes + body)
  partials/        # header, footer (mj-include)
  styles/
    lib/           # default mj-class + css-class helpers (do not edit)
    components/    # e.g. mso-sup.mjml, mj-list.css
    mj-class-user.mjml
    css-class-user.css
    media-queries.css
dist/
  index.html       # generated output (do not edit by hand)
```

Build requires `--config.allowIncludes true` (see `package.json`).

## Editor (Cursor / VS Code)

Extension: **MJML Official** (`mjmlio.vscode-mjml`).

- Set the file language to **MJML** (status bar).
- In-editor preview is optional; `npm run watch` plus opening `dist/*.html` in a browser is enough.

## Production notes

- `mj-image` `src` must be a public **HTTPS** URL (CDN / ESP), not a local file path.
- Typical email content width is ~**600px**; hero images often use `width="600px"`.
- Prefer **JPG/PNG** for images; do not rely on AVIF in Outlook.

## Learning roadmap

1. `mj-include` — partials
2. `mj-divider` / `mj-spacer`
3. `mj-preview` / `mj-title`
4. Align with company boilerplate (paths, naming, `{{variables}}` if used)

## Links

- [MJML documentation](https://documentation.mjml.io/)