# Developer guide

The Astro site owns conversion UI, browser-local Word rendering, search/navigation, Studio and PWA policy. It imports the reusable engine pinned to an exact tested Git SHA. Word renders to PDF locally and reuses PDF.js preview/page export. No conversion upload API exists.

`src/features/studio/` holds the versioned model, renderer, editor, IndexedDB storage, backup and design catalog. [Design format](https://github.com/gulshanhex/pmdconverter-site/blob/main/docs/design-format.md) explains the 50 editable starter designs. Keep schema-1 drafts importable and renderer/export behavior aligned.

```sh
npm ci
npm run check
python test/browser/seo-smoke.py
python test/browser/studio-smoke.py
python test/browser/pwa-smoke.py
```

See [verification](https://github.com/gulshanhex/pmdconverter-site/blob/main/docs/verification.md) for prerequisites, actual results and platform limits. Synthetic fixtures avoid private user files.

## Discovery and canonical URLs

`src/config/site.ts` centralizes canonical URLs. Sitemap, metadata, social cards and `llms.txt`/`llms.md` share that origin. The supplied Ahrefs snapshots inform concise PDF/PMD, JPG/PNG, DOC/DOCX and Word/PageMaker wording; they do not guarantee rankings.

## PWA and deployment

`src/pwa/build.mjs` fingerprints fixed offline assets, never user documents. Hosted verification and installed runtime policy are distinct. Build `dist/`, bundle it into the engine, test the installed app, publish the engine, pin the site and verify automatic Cloudflare deployment. [Deployment](https://github.com/gulshanhex/pmdconverter-site/blob/main/docs/deployment.md) · [Engine architecture](https://github.com/gulshanhex/pmdconverter/wiki/Developer-guide)

## Public crawler policy and AI documentation

[robots.txt](https://pmdconverter-site.joanyadams3.workers.dev/robots.txt) explicitly allows documented Google/OpenAI/Claude/Mistral/Meta crawlers and allows other agents through the wildcard group. Private draft/verification query exclusions remain. Crawl permission does not prove indexing or citation. [llms.txt](https://pmdconverter-site.joanyadams3.workers.dev/llms.txt) links to the full [llms.md guide](https://pmdconverter-site.joanyadams3.workers.dev/llms.md): tool selection, workflows, Studio authoring, APIs, CLI/native Python, FAQs and template dimensions. The engine 1.3.1 source bundles these guides and refreshed screenshots; see Releases for downloadable builds. Native Python remains independent version 1.3.0.
