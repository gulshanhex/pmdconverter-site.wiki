# Setup

For the public site, open [PMD Converter](https://pmdconverter-site.joanyadams3.workers.dev/) in a modern browser. A PWA installation caches fixed app assets; hosted conversion/export still requires online verification.

For the offline workspace, install the [engine toolbox](https://github.com/gulshanhex/pmdconverter/wiki/Setup), then run `pmdconverter web`. Node serves bundled static files on loopback; no documents are uploaded and no Astro build is required on the installed machine.

For site development:

```sh
git clone https://github.com/gulshanhex/pmdconverter-site.git
cd pmdconverter-site
npm ci
npm run check
npm run dev
```

Use the Node version in `.nvmrc`. `prebuild` syncs assets from the exact pinned engine dependency. `site.config.json` controls the canonical origin; use `SITE_ORIGIN` when changing domains. Back up Studio drafts before moving browser origins.

[[Usage]] · [[Developer-guide]]
