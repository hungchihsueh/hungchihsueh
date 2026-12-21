# Chi-Hsueh (Chris) Hung

I'm a frontend-first full-stack engineer in Taiwan with 4+ years of experience building web products. I work with React, Next.js and TypeScript on multilingual interfaces, from account recovery across multiple brands to interactive maps for environmental assessments.

At CoCoTree, I split the React frontend into shared modules for authentication, queries and risk analysis. I built the workflow from drawing a site boundary or uploading GeoJSON in React to checking for overlap with protected areas through a Hono API and PostgreSQL/PostGIS. In a Three.js terrain viewer, I reused three geometries and disposed of them on unmount.

[Portfolio](https://hungchihsueh.com/en) · [中文履歷與經歷](https://hungchihsueh.com/zh-TW) · [LinkedIn](https://www.linkedin.com/in/hungchihsueh)

## [Run four engineering examples](https://github.com/hungchihsueh/engineering-examples)

Try the [TypeScript number parser](https://github.com/hungchihsueh/engineering-examples/tree/main/numbers) and [Node.js release verifier](https://github.com/hungchihsueh/engineering-examples/tree/main/release) offline with `npm test`. The same repo includes a [Playwright font check](https://github.com/hungchihsueh/engineering-examples/tree/main/fonts) for my portfolio and a [PostGIS example](https://github.com/hungchihsueh/engineering-examples/tree/main/spatial) showing why overlapping bounding boxes can give a false positive.

[GitHub Actions](https://github.com/hungchihsueh/engineering-examples/actions/workflows/verify.yml) runs the offline tests, PostGIS checks and live Chromium checks in separate jobs.

## Selected projects

- **[g3n-data](https://g3n-data.com/)** — I built [Unicode separator diagnostics](https://hungchihsueh.com/en/projects/locale-numbers) for a locale-aware number parser. Across 900 synthetic inputs in 12 locales, it pinpointed all 300 correctable spacing errors without suggesting a replacement for malformed groups.
- **[Sites](https://sites.hch-log.com/en/)** — I rebuilt the category pages with native disclosure controls and static pagination. At 390 px wide, the collapsed page was 84.4% shorter in Chinese and 83.2% shorter in English. After 416 pages returned HTTP 503, I reduced the asset pack limit from 2 MiB to 384 KiB. All 416 recovered. I [verified 20,554 live pages](https://hungchihsueh.com/en/projects/sites) against the build using Node.js and SHA-256.
- **[Portfolio](https://hungchihsueh.com/en/projects/portfolio)** — One missing glyph triggered a 390 KiB font request in 6 of 40 Playwright scenarios. I rebuilt the font subsets and added a build check. None of the 40 scenarios requested the full font on retest.
- **[hch-log](https://hch-log.com/en/)** — My engineering notebook in English and Traditional Chinese. I write about debugging web applications, databases and deployments.

## Merged open-source contributions

- **[Wealthfolio #1566](https://github.com/wealthfolio/wealthfolio/pull/1566)** — Added Traditional Chinese (Taiwan) across 20 translation namespaces. Kept `zh-TW` distinct from `zh` in the app and add-on sandbox, with regression tests for locale loading and translation coverage.
- **[RSCode #435](https://github.com/rokartur/rscode/pull/435)** — Fixed English-only messages in the display language picker, installation progress and restart dialog. The flow now uses the active language pack with English fallbacks.

## Engineering focus

I’ve built admin tools with Vue 3 and Vuex. I use Chrome DevTools to inspect API requests and debug CSS. For accessibility, I added arrow key controls and ARIA values to the border radius sliders in g3n-data. On the backend, I use Node.js, Hono and PostgreSQL, with PostGIS for spatial queries. I've deployed applications on Azure, AWS Amplify, Vercel and Cloudflare.

## Selected writing

- [Why does the next page repeat a row? OFFSET and keyset pagination](https://hch-log.com/en/article/share/pagination-offset-keyset-boundaries/)
- [A green build is not a live release](https://hch-log.com/en/article/field-notes/static-astro-release-evidence/)
