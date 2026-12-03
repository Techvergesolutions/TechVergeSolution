# Technical SEO audit — TechVerge Solution

Audit date: 3 December 2026.  
Production checked: https://www.techvergesolution.com/  
Preferred host, already configured: `https://www.techvergesolution.com`  
This audit did not deploy, change the design, or change the preferred domain.

No ranking or traffic outcome is guaranteed.

## Executive summary

The live site already has one visible H1 on the homepage, service pages, blog posts, and the other public routes that were fetched. AI Automation and AI Voice Agents are not missing an H1 in the current HTML. Bing’s “missing H1” note does not match the pages served on 3 December 2026.

`/sitemap.xml` returns 200, `application/xml`, 26 absolute WWW URLs, and no `<script>` elements. `/robots.txt` returns 200 and allows Googlebot and Bingbot. HTTP, non-WWW, and trailing-slash variants 308 to the preferred URL. IndexNow is already implemented and its key file is public. It was left unchanged.

Two verified content defects were fixed in the Markdown sources and confirmed in the rebuilt HTML:

- Empty `<h2>` tags at the end of the phone-agent and mobile-app articles.
- Unresolved `[link: …]` placeholders in the mobile-app article, replaced with `/contact` and `/services/custom-website-development`.

The work-completed counter now skips its scroll observer when `IntersectionObserver` is unavailable, so that section cannot throw in test and non-browser environments. Visual behavior in normal browsers is unchanged.

## Audit table

| SEO Component | Previous Status | Evidence | Action Taken | Final Status | Manual Action Required |
| --- | --- | --- | --- | --- | --- |
| Homepage H1 | One visible H1 in initial HTML | Live `/` title and H1 “AI Automation & Voice Agents for Small Businesses”; canonical `https://www.techvergesolution.com/` | None | ALREADY IMPLEMENTED — NO CHANGE REQUIRED | Re-fetch the URL in Bing after the next deploy |
| About, services index, portfolio, locations, contact, AI Facts, legal pages | One H1 each in prerendered `dist/*/index.html` | Local prerender before this audit, and service pages rechecked after the rebuild | None | VERIFIED AND WORKING | None |
| AI Automation service H1 | Live HTML already has one H1 | `GET /services/ai-automation` 200. H1: “AI Automation for Lead Follow-Up and Back-Office Work”. Title, description, canonical, `index, follow`, Open Graph, and Twitter tags are present. Suggested replacement was not used because a valid H1 already exists | None | VERIFIED AND WORKING | In Bing Webmaster Tools, use URL Inspection on this URL. The earlier “missing H1” result is stale relative to the current response |
| AI Voice Agents service H1 | Live HTML already has one H1 | `GET /services/ai-voice-agents` 200. H1: “AI Voice Agents That Answer Calls and Book Jobs 24/7”. Same metadata pattern as AI Automation | None | VERIFIED AND WORKING | Same Bing URL Inspection as above |
| Other service H1s | One H1 per prerendered service page | `dist/services/*/index.html` each had one H1 before and after the rebuild. `ServiceHero` renders a single `<h1>` from the existing headline | None | ALREADY IMPLEMENTED — NO CHANGE REQUIRED | None |
| Empty H2s | Empty headings in two articles | Live `/blog/signs-small-business-needs-ai-phone-agent` had 1 empty `<h2>`. Live `/blog/mobile-app-development-cost-process` had 2. Source was a trailing `##` in the Markdown | Removed only those empty heading lines | FIXED | Deploy, then confirm the live HTML no longer contains `<h2></h2>` |
| Heading hierarchy elsewhere | Page H1 plus article H2/H3 | Service and blog templates keep one H1. Body headings stay H2/H3. Existing heading text was kept | None, except the empty H2 removal | VERIFIED AND WORKING | None |
| XML sitemap | Dynamic sitemap is the live response | `GET /sitemap.xml` 200, `Content-Type: application/xml`, 26 `<loc>` values, 0 `<script>`. All 6 service URLs and 10 blog URLs. URLs are unique, HTTPS, and WWW. `vercel.json` sends `/sitemap.xml` to `api/sitemap.ts`, which reads published Sanity documents and excludes `noIndex`, drafts, and versions. `lastmod` is present only for blog documents that have a real date (10 of 26). Static pages omit `lastmod` rather than inventing one. Cache is `s-maxage=3600` | None. Browser-injected `<script>` tags were not in the server body | VERIFIED AND WORKING | After a new post, wait for the deploy and up to about one hour of edge cache, then resubmit the sitemap in Bing and Google if the new URL is missing |
| Unpublished / missing market URLs | Not in the sitemap | `/markets/united-states` returns 404 and `noindex, follow`. No `/markets/` URL is in the 26-URL sitemap | None | VERIFIED AND WORKING | None |
| robots.txt | Allows public crawl and lists the sitemap | Live file is HTTP 200, `text/plain`. `Allow: /` for Googlebot, Bingbot, and `*`. `Disallow: /studio` and `Disallow: /api` only. Sitemap is `https://www.techvergesolution.com/sitemap.xml`. CSS and JS under `/assets/` are not disallowed | None | ALREADY IMPLEMENTED — NO CHANGE REQUIRED | None |
| IndexNow | Already implemented in three places | `scripts/ping-indexnow.mjs`, `api/indexnow.ts` (secret required), `api/sanity-rebuild.ts` (secret required, non-fatal on IndexNow failure). Endpoint is `https://api.indexnow.org/indexnow`. Key file `https://www.techvergesolution.com/d52e645fe0119e9f67683e0c748a48c2.txt` returns 200 and the key. Production builds ping the homepage, `/blog`, `/sitemap.xml`, and every blog URL when `VERCEL=1`. That explains a count such as 137 without a second integration | None. The full-catalog production ping was left in place because it runs after the deploy, when the HTML is actually live. Removing it needs approval | ALREADY IMPLEMENTED — NO CHANGE REQUIRED | Optional approval: stop resubmitting every blog URL on every production build, and ping only the slug that changed. Do not create a second IndexNow client |
| Google discovery | Sitemap, links, canonicals, and a verification file exist | `public/google3188ff8f38081935.html` is present. `vite.config.ts` can emit `google-site-verification` from env. No Indexing API was added | None | VERIFIED AND WORKING | In Google Search Console, confirm the property is the WWW host, submit `https://www.techvergesolution.com/sitemap.xml`, and inspect the two service URLs |
| Canonical and host redirects | WWW is already preferred | `http://www.techvergesolution.com/services/ai-automation` 308 to HTTPS WWW. `https://techvergesolution.com/services/ai-automation` 308 to HTTPS WWW. `https://www.techvergesolution.com/about/` 308 to `/about`. Service canonicals and `og:url` match the WWW path. Sitemap uses WWW. Non-WWW URLs in an older Bing export are the source that now redirects | None. Domain was not migrated | VERIFIED AND WORKING | In Bing and Google, set the preferred property to `https://www.techvergesolution.com` and treat non-WWW URLs as redirected duplicates |
| Metadata | Unique titles, descriptions, robots, and social tags on checked pages | Live service and blog heads include title, description, canonical, robots, Open Graph, Twitter card, `lang="en"`, and viewport. Blog and service copy comes from page data / Sanity | None. Existing titles were not rewritten | VERIFIED AND WORKING | None for the URLs fetched in this audit |
| Structured data | Organization, WebSite, Service, FAQPage, and BreadcrumbList are in the service response | Live AI Automation `<head>` contains those JSON-LD blocks. Blog posts use the existing article schema. FAQ schema is tied to visible FAQs | None. No ratings or reviews were added | ALREADY IMPLEMENTED — NO CHANGE REQUIRED | Validate one service URL and one blog URL in Google’s Rich Results Test after deploy |
| Image alt text | Current templates set alt text | Navbar, footer, team, blog figure, author, and testimonial images have `alt`. Live UI/UX article: 2 images, 0 missing alt. Live homepage and the two service pages had no `<img>` without `alt` in the initial HTML. The older Bing warning (1 missing alt on a 13-page scan) was not reproduced | None | VERIFIED AND WORKING | If Bing still flags one image, open that exact URL in the page source and send the image URL. Do not change alt text without that page |
| Rendering | Vite static prerender plus serverless HTML for blog and market routes | Important H1s are in the initial HTML of the fetched pages. Unknown paths fall through to `404.html` with status 404. Missing market pages are 404 and `noindex` | None to the rendering architecture | VERIFIED AND WORKING | None |
| Crawler crash risk on the counter | `IntersectionObserver` threw in jsdom when service and market tests rendered `WorkCompletedSection` | `src/test/services.test.tsx` and `src/test/market-page.test.tsx` failed with `IntersectionObserver is not defined` | Guard the observer when the API is missing. The counter still animates in normal browsers | FIXED | None |
| Internal links | Nav, footer, breadcrumbs, and related guides already link the main pages | The mobile-app article showed the literal text `[link: contact page]` and `[link: custom website development post]` | Those two placeholders now point at `/contact` and `/services/custom-website-development` | FIXED | Deploy, then view the mobile-app article and click both links |
| Blog publishing | Sanity webhook rebuilds the site and pings IndexNow when a slug is present | Documented in `docs/SEO-SANITY-WEBHOOK.md`. Sitemap inclusion is dynamic. H1 comes from the post title. This audit’s `npm run build` also exported two posts that were already on production but missing locally: `ui-ux-mistakes-killing-app-conversions` and `ai-voice-agent-vs-human-receptionist-answering-service` | No CMS UI change | VERIFIED AND WORKING | Confirm the Sanity webhook uses `sanity-webhook-secret` or `Authorization: Bearer`, filter `_type == "post"`, and a projection that includes `slug` |
| Voice-agent article overlap | Two local articles cover related queries with different intents | `ai-voice-agents-for-small-business-2026` is use cases and limits. `ai-voice-agents-for-small-businesses-how-they-work-cost` is pricing. They already link to each other. Production also has the phone-agent, receptionist, and human-receptionist articles | No merge, delete, redirect, or rewrite | REQUIRES APPROVAL | Decide later whether the cluster should stay split. Do not merge without a content review |
| Performance | No field Core Web Vitals were available in this environment | Live service HTML responds 200. Fonts are preloaded. Hashed `/assets/` use a long cache. No layout or image-optimization change was made from an unmeasured guess | None | UNABLE TO VERIFY | Check CrUX or PageSpeed for `/`, `/services/ai-automation`, and one blog URL. Do not treat a lab score as field INP |
| November impressions drop | Not explained by a missing H1 or a penalty | Repo commits touching this window: 18 Nov social profiles (`2a19c39`) and 20 Nov trusted-brands / work-counter deploy (`9225a9d`). No commit is dated 21–23 Nov. Sitemap `lastmod` shows the UI/UX article at 2026-11-23 and the cost article at 2026-11-20. Bingbot logs, Cloudflare events, and Vercel runtime logs were not available | None | UNABLE TO VERIFY | In Bing and the host, compare crawl stats and 5xx/firewall events for 20–23 Nov 2026. Do not block or allowlist a user-agent from this report |
| Backlinks | One referring domain is an off-site fact | Bing reported `cbinsights.com` only. No link-building code was added | None | NEEDS MANUAL VERIFICATION | See the backlink section below. Do not buy links or generate directories |
| llms.txt | Present, not treated as a ranking requirement | `robots.txt` mentions `/llms.txt`. It was not changed | None | ALREADY IMPLEMENTED — NO CHANGE REQUIRED | None |

## Confirmed technical SEO issues

1. Empty H2 elements on:
   - `/blog/signs-small-business-needs-ai-phone-agent`
   - `/blog/mobile-app-development-cost-process`
2. Placeholder links in the mobile-app article that were visible text, not links.
3. `WorkCompletedSection` threw where `IntersectionObserver` does not exist. That broke the service-page H1 test and could break rendering in a client without that API.

## Potential issues requiring further investigation

- Bing “missing H1” on the two service URLs. Current HTML has one H1 each. Recheck in Bing after the next crawl.
- Non-WWW URLs in the Site Explorer export. They 308 to WWW. Confirm both search engines are using the WWW property.
- IndexNow resubmits the whole blog list on every production deploy. That matches a submission count of 137. It is intentional so Bing fetches URLs after they are live. Narrowing it needs approval.
- The authenticated IndexNow route will forward an absolute URL on another host if a caller who already has the webhook secret sends one. Normal publish and build paths only send `www.techvergesolution.com` URLs.
- The phone-agent article’s “book a free consultation” link points at the homepage, not `/contact`. It is a real link, so it was left as written.
- `ai-custom-software-development-costs-2026.md` was reformatted by the existing Sanity FAQ sync during `npm run build`. The FAQ answers are the same text. This was not a hand edit.
- Two blog server tests still expect short descriptions. The app pads short descriptions. Those failures were not introduced by this audit and the padding behavior was not changed.
- `npm run lint` reports 8 existing errors in unrelated UI files (`textarea.tsx`, `tailwind.config.ts`, and others). The files edited here are not in that error list.

## Modified files

Intentional source edits:

- `content/blog/signs-small-business-needs-ai-phone-agent.md` — removed the empty trailing heading.
- `content/blog/mobile-app-development-cost-process.md` — removed two empty headings and replaced the two placeholder links.
- `src/components/landing/WorkCompletedSection.tsx` — skip the counter observer when `IntersectionObserver` is missing.

Produced by the required `npm run build` (compiled posts, prerendered HTML, hashed assets, sitemap, and llms files):

- `src/generated/blog-posts.json`
- `public/sitemap.xml`, `public/llms.txt`
- `dist/**` HTML, assets, sitemap, and llms files
- `content/blog/ui-ux-mistakes-killing-app-conversions.md` (new local export of a post already in the live sitemap)
- `content/blog/ai-voice-agent-vs-human-receptionist-answering-service.md` (same)
- `content/blog/ai-custom-software-development-costs-2026.md` (YAML/FAQ reserialize only)

`SEO_AUDIT_REPORT.md` is this report.

## What each modification does

- Empty `##` lines were compiling to `<h2></h2>`. Removing them removes empty headings and does not change the article copy.
- `[link: contact page]` is now `[get in touch](/contact)`.
- `[link: custom website development post]` is now `[custom website development](/services/custom-website-development)`. There is no separate website-development blog post in the repo, so the existing service page is the target.
- The counter still runs its animation in browsers that have `IntersectionObserver`. Other environments render the number at 0 until ignored, instead of throwing.

## Features left unchanged

Sitemap generator, robots.txt, IndexNow clients and key file, canonical host redirects, service H1 copy, metadata, JSON-LD, image components, navigation, CMS screens, and visual design.

## Build, lint, and test results

Executed on 3 December 2026.

- `npm run build`: exit 0. `[validate-seo-dist] OK — 26 routes, 10 posts, sitemap + assets clean`. One known non-fatal prerender timeout remained on `/blog/ai-voice-agents-for-small-businesses-how-they-work-cost`; the build kept the injected HTML. Rebuilt HTML for the two edited articles: 1 H1, 0 empty H2, 0 `[link:` placeholders. The mobile article contains `/contact` and `/services/custom-website-development`.
- `npm test` (full run, before the observer guard): 69 passed, 4 failed. Two failures were `IntersectionObserver is not defined` on the market and service page tests. Two were existing blog description assertions (`SEO description` vs the padded description).
- `npx vitest run src/test/market-page.test.tsx src/test/services.test.tsx` after the guard: 3 passed, including “renders one H1”.
- `npm run lint`: exit 1, 8 errors and 19 warnings, all in existing UI/config files, not in the files changed for this audit.
- `npx eslint` on `WorkCompletedSection.tsx`: no issues. The Markdown files are ignored by ESLint.

Live checks, before the rebuild (production is unchanged until deploy):

- Service pages, homepage, UI/UX article, robots, sitemap, IndexNow key, HTTP to HTTPS, apex to WWW, trailing slash, and a missing market URL.

## Remaining technical risks

- This workspace is not what Bing is crawling until these files are deployed.
- Production builds still notify IndexNow for every current blog URL.
- Sitemap edge cache can serve the previous XML for up to about an hour after a deploy.
- The cost-guide title still says costs are cut by 40%. That claim was already in Sanity. It was not added or removed here.

## Google Search Console manual tasks

1. Use the WWW property.
2. Submit `https://www.techvergesolution.com/sitemap.xml`.
3. Inspect `/services/ai-automation` and `/services/ai-voice-agents` after deploy.
4. Leave the existing verification file and tag in place.
5. Do not use the Indexing API for these ordinary pages. IndexNow does not submit pages to Google.

## Bing Webmaster Tools manual tasks

1. Use the WWW site.
2. Resubmit the sitemap after deploy.
3. URL-inspect the two service pages and the two edited articles.
4. Compare crawl errors and 5xx around 20–23 November 2026.
5. Do not treat the impressions chart, the old missing-H1 note, or the single referring domain as proof of a penalty.

## IndexNow status

Working, and not duplicated.

- Key: `public/d52e645fe0119e9f67683e0c748a48c2.txt`, live and matching.
- Publish/update/delete: `POST /api/sanity-rebuild` with `SANITY_WEBHOOK_SECRET` triggers a deploy and, when the body includes a slug, posts that blog URL, `/blog`, and `/sitemap.xml` to IndexNow. Failure does not fail the rebuild.
- Direct ping: `POST /api/indexnow` with the same secret. It is not a public open submitter.
- After a Vercel production build, `scripts/seo-build.mjs` pings the blog catalog. Local builds do not, unless `INDEXNOW_PING_ON_BUILD=1`.
- Manual: `npm run indexnow:ping -- --slug your-slug`.

No live IndexNow call was made during this audit.

## Backlink recommendations

These are manual tasks. Do not automate them.

- Earn mentions from customers, integration partners, and relevant US, UK, and UAE industry publications.
- Publish original data or implementation write-ups that other sites can cite.
- Keep the existing `cbinsights.com` mention accurate.
- Do not buy links, use link farms, or generate reviews.

## Deployment and post-deploy checklist

Not deployed in this audit.

1. Review the diff, then deploy `main` when you approve it.
2. Fetch the two edited articles and confirm there is no empty H2 and the new links resolve.
3. Fetch `/services/ai-automation` and `/services/ai-voice-agents` and confirm one H1 each.
4. Fetch `/sitemap.xml` and `/robots.txt` and confirm 200, WWW URLs, and no `<script>` in the sitemap body.
5. Fetch `https://techvergesolution.com/` and confirm one 308 to `https://www.techvergesolution.com/`.
6. In Bing and Google, inspect the two service URLs and resubmit the sitemap.
7. Do not run `indexnow:ping:all` unless you intend to resubmit every post.

## November impressions drop

Closest repo change: 20 November 2026, commit `9225a9d` (trusted-brands scroller, work-completed counter, and the cost-guide sync). 18 November added social profiles. Nothing in git is dated 21–23 November.

The UI/UX article’s sitemap `lastmod` is 23 November 2026, so a new URL entered the sitemap around the drop. That is a content addition, not evidence of a crawl block.

Missing H1s are not a supported explanation: those service URLs currently return an H1. One referring domain is not a supported explanation for a two-day impressions drop. No algorithmic penalty was identified.

What still needs hosting access: Vercel deployment logs, Cloudflare security events, and Bing crawl stats for 20–23 November 2026.

## Items that need hosting, CDN, CMS, or production access

- Vercel env: `SANITY_WEBHOOK_SECRET`, `VERCEL_DEPLOY_HOOK_URL`, optional `INDEXNOW_KEY`, `SITE_URL`, `INDEXNOW_HOST`.
- Sanity webhook filter, secret header, and slug projection.
- Bing and Google property selection (WWW).
- Crawl and firewall logs for the impressions drop.
- Approval before narrowing IndexNow’s full-catalog production ping, merging the voice-agent articles, or deploying this diff.
