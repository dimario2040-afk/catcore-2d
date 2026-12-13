# CatCore 2D

Static build of the CatCore 2D game, published with GitHub Pages.

## Local preview

```bash
npx serve .
```

## Deploy

Push to `main`. GitHub Pages publishes the repository root to:

- https://dimario2040-afk.github.io/catcore-2d/

`catcore.admatic.pro` is still served by Netlify while GitHub Pages
provisions a custom-domain certificate. The custom domain can be attached in
the repository's Pages settings once HTTPS is ready.

## Structure

- `index.html` — game shell
- `char-preview.html` — character preview
- `js/` — game code
- `art/`, `audio/`, `catframes_*`, `charframes*` — assets
