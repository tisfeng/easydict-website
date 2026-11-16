# Easydict Website

The bilingual product site for [Easydict](https://github.com/tisfeng/Easydict), a dictionary and translator for macOS. This is a separate repository from the macOS app.

## Local development

Use Node.js 24 LTS (or Node.js 22.23.4 and later on the 22.x LTS line).

```sh
npm ci
npm run dev
```

Open the local URL printed by Astro. English lives at `/`, Simplified Chinese at `/zh/`, and their download pages at `/download/` and `/zh/download/`.

```sh
npm run check
npm run build
npm run preview
```

Astro writes the static build to `dist/`. The preview runs locally; there is no hosting connection. The download button uses the app’s stable GitHub Releases DMG link.

## Product assets

The icon and screenshots come from the [Easydict README](https://github.com/tisfeng/Easydict/blob/dev/README_ZH.md) and its linked [ImageBed](https://github.com/tisfeng/ImageBed). The selection and screenshot images are stills taken from the README’s official demos. The query image is a close-up of the dictionary query in the selection demo.
