# Cristofer Díaz Álvarez · Developer portfolio

[![Verify](https://github.com/cristoferdiazalvarez/developer-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/cristoferdiazalvarez/developer-portfolio/actions/workflows/ci.yml)

A bilingual personal portfolio for a Full Stack Developer based in Tenerife, Spain, seeking junior opportunities in Tenerife and remote work from Spain. Built around seven published applications, their source code, architectural decisions and honest demo boundaries.

![Spanish home, captured from the production build](docs/screenshots/home-preview.png)

## Experience

- An original graphite, ivory and citrus editorial interface with self-hosted typography.
- Complete Spanish and English homes and case studies; switching languages preserves the selected project.
- Featured projects: NEXORA, DevDesk, RETAIL AI and FlowTeam. Additional projects: BusinessOS, Atelier Commerce and ORBIT AI. The latter has a public demo only.
- Case studies explain problems, architecture, decisions, verifiable outcomes and limitations. Demo figures are fictional; no employment history or business metrics are invented.
- Keyboard skip link, native mobile dialog with focus handling, reduced motion support, semantic landmarks and responsive images.
- Localized metadata, generated Open Graph image, Person/CreativeWork structured data, robots and domain-aware sitemap/canonical URLs.
- No database, authentication, contact-form service or external runtime API.

Contact via email, GitHub or LinkedIn. Both languages offer a downloadable CV.

## Stack and architecture

Next.js App Router, React, strict TypeScript, Tailwind CSS 4, Motion and Lucide. Fonts are served locally through Fontsource. Vitest covers content/configuration contracts; Playwright and axe exercise the production build.

Two localized root layouts set the actual document language. Shared components render data from `lib/copy.ts` and `lib/projects.ts`. Next.js prerenders 16 localized content pages (two homes and 14 case-study routes); unmatched routes render localized 404s. [Architecture](docs/ARCHITECTURE.md) · [Asset provenance](docs/SOURCES.md).

## Run locally

Use Node.js 22.19 or newer within the Node 22 release line, and npm:

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3200`. No secrets or external service are required. `NEXT_PUBLIC_SITE_URL` can remain empty locally. On deployment, set it to the verified HTTPS origin and rebuild; this enables canonical/hreflang URLs, sitemap entries and absolute social URLs. No invented domain is embedded in production configuration.

```sh
npm run lint
npm run typecheck
npm test
NEXT_PUBLIC_SITE_URL=https://developer-portfolio-plum-mu.vercel.app npm run build
npx playwright install chrome
npm run test:e2e
npm run format:check
npm audit --audit-level=high
npm run security:scan
```

The publication scanner checks tracked files, so run it after `git add` when adding content. E2E starts the production server automatically and uses Chrome for desktop, tablet and emulated iPhone viewports. After starting `npm run start`, `npm run screenshots` captures real portfolio images into `docs/screenshots`.

## Validation

## Deployment status

Live on Vercel Hobby: [Spanish portfolio](https://developer-portfolio-plum-mu.vercel.app) · [English portfolio](https://developer-portfolio-plum-mu.vercel.app/en).

Playwright covers all 16 routes on mobile, tablet and desktop. Historical reports under docs describe earlier releases.

The initial production release was deployed from tracked source through Vercel's REST API. The account has no GitHub integration, so repository pushes currently run CI without automatically redeploying production. See deployment documentation before releasing application changes.

## Project scope and rights

BusinessOS, Atelier Commerce and FlowTeam are independent projects and were not modified. FlowTeam screenshot derivatives come from its pinned public production captures, with source/output hashes in docs/flowteam-assets.json. Their infrastructure is separate. Third-party photographs visible inside Atelier screenshots retain their original rights; see [sources](docs/SOURCES.md). This repository does not grant a new license to those photographs or to personal identity assets.
