# Easydict Website

The bilingual product site for [Easydict](https://github.com/tisfeng/Easydict), a dictionary and translator for macOS. This is a separate repository from the macOS app.

## Local development

Use Node.js 24 LTS (or Node.js 22.23.4 and later on the 22.x LTS line). The documentation scripts use Python 3.9 or later.

```sh
npm ci
npm run dev
```

Open the local URL printed by Astro. English lives at `/`, Simplified Chinese at `/zh/`, and their download pages at `/download/` and `/zh/download/`. The full usage guides start at `/docs/` and `/zh/docs/`.

```sh
npm run check
npm run build
npm run check:links
npm run preview
```

Astro writes the static build to `dist/`. The preview runs locally and does not deploy. The download button uses the app’s stable GitHub Releases DMG link.

## Update the public docs

The macOS app repository owns the public user docs. From this checkout, import both languages from a reviewed app revision:

```sh
python3 scripts/sync-docs.py ../Easydict <app-commit-or-tag>
npm run build
npm run check:links
```

Commit the generated files under `src/docs-content/`, including the recorded source revision. The website builds from that snapshot; it does not fetch Markdown from GitHub. Update `docs-map.json` when an upstream page is added or moved. The app repository has a Chinese contribution guide; review the site’s English translation in `scripts/contributing.en.md` whenever that guide changes.

## Deploy to Cloudflare

The production site is served by Cloudflare Workers Static Assets. After authenticating with
Wrangler for the account that owns `easydict.app`, build, check links, and deploy:

```sh
npm run build
npm run check:links
npx wrangler@4.163.0 deploy
```

The separate `www` Worker sends a permanent redirect to the apex domain and preserves the
path and query string. Deploy its configuration only when that Worker changes:

```sh
npx wrangler@4.163.0 deploy --config wrangler.www.jsonc
```

## Product assets

The icon and the five usage videos come from the “Usage” section of the [Easydict README](https://github.com/tisfeng/Easydict/blob/dev/README_ZH.md) and its linked assets. The website keeps compressed, silent videos and WebP posters in `public/demos/`. Videos play on request.

The homepage close-up and app icon come from Easydict 2.27.0 on macOS. The close-up shows a sample translation and is cropped to the input and first results.
