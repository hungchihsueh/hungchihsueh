# Chi-Hsueh (Chris) Hung

I'm a frontend-first full-stack engineer in Taiwan with 4+ years of experience building web products. I work with React, Next.js and TypeScript on multilingual interfaces, from account recovery across multiple brands to interactive maps for environmental assessments.

For one of those maps, I built the workflow from drawing a site boundary or uploading GeoJSON in React to checking for overlap with protected areas through a Hono API and PostgreSQL/PostGIS.

[Portfolio](https://hungchihsueh.com/en) · [中文履歷與經歷](https://hungchihsueh.com/zh-TW) · [LinkedIn](https://www.linkedin.com/in/hungchihsueh)

## Selected projects

- **[g3n-data](https://g3n-data.com/)** — Browser-based developer tools. Try the [locale number parser](https://g3n-data.com/tools/locale-number-parser/) with French or Indian grouping to see how it handles separators without losing decimal precision.
- **[Sites](https://sites.hch-log.com/en/)** — A bilingual directory built with Astro and MDX. I kept the directory usable without JavaScript and added interactive Three.js covers with static fallbacks for reduced motion.
- **[hch-log](https://hch-log.com/en/)** — My engineering notebook in English and Traditional Chinese. I write about debugging web applications, databases and deployments.

## Merged open-source contributions

- **[Wealthfolio #1566](https://github.com/wealthfolio/wealthfolio/pull/1566)** — Added Traditional Chinese (Taiwan) across 20 translation namespaces. Kept `zh-TW` distinct from `zh` in the app and add-on sandbox, with regression tests for locale loading and translation coverage.
- **[RSCode #435](https://github.com/rokartur/rscode/pull/435)** — Fixed English-only messages in the display language picker, installation progress and restart dialog. The flow now uses the active language pack with English fallbacks.

## Engineering focus

I work on server rendering, accessibility and frontend performance. On the backend, I use Node.js, Hono and PostgreSQL, with PostGIS for spatial queries. I've deployed applications on Azure, AWS Amplify, Vercel and Cloudflare.

## Selected writing

- [Why does the next page repeat a row? OFFSET and keyset pagination](https://hch-log.com/en/article/share/pagination-offset-keyset-boundaries/)
- [A green build is not a live release](https://hch-log.com/en/article/field-notes/static-astro-release-evidence/)
