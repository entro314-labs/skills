---
name: technical-seo
description: Audit and fix technical SEO - crawlability, indexability, robots.txt, XML sitemaps, canonicals, status codes and redirects, site migrations, Core Web Vitals (LCP/INP/CLS), JavaScript rendering, mobile, HTTPS/security headers, and server-log crawl-budget analysis. Use when diagnosing indexing or crawl problems, planning or validating a migration, writing robots.txt or sitemaps, or running a technical site audit.
---

# Technical SEO

Goal: make sure search engines can discover, fetch, render, index and rank the right URLs, and that pages are fast and secure. Work in this order; earlier layers invalidate later ones (a blocked or noindexed page makes its Core Web Vitals irrelevant).

1. Crawl: can bots reach the URL (robots.txt, status code, server errors, rate limiting)?
2. Render: is critical content and every SEO tag present in the initial HTML?
3. Index: is the URL indexable and the canonical consistent (noindex, canonical, duplicates)?
4. Discover: sitemaps, internal links, depth, pagination, redirects.
5. Experience: Core Web Vitals, mobile, HTTPS.

## Routing

| Task | Read |
|---|---|
| Write or debug robots.txt (AI crawler tokens: `generative-engine-optimization`) | references/robots-txt.md |
| Sitemap build and validation | references/sitemaps.md |
| Status codes, redirect decision flow, redirect snippets | references/status-codes-redirects.md |
| Site move / URL change validation | references/migration-validation.md |
| LCP / INP / CLS diagnosis and fixes | references/core-web-vitals.md |
| Full audit checklist, report format, prioritization | references/audit-checklist.md |
| Server-log analysis and crawl-budget flags | references/log-analysis.md |

## Non-negotiable rules

### Crawl and index control

- robots.txt controls crawling, not indexing. A disallowed URL can still be indexed if linked. To keep a page out of the index use `noindex` (meta tag or `X-Robots-Tag` header) and leave the URL crawlable, otherwise the crawler never sees the noindex.
- Never combine `Disallow` with `noindex` on the same URL and expect the noindex to work.
- Non-production environments: require authentication where possible; otherwise `Disallow: /` plus `noindex`. A robots block alone does not stop indexing of linked staging URLs.
- Never block CSS, JS or image paths that rendering depends on (`Disallow: /css/`, `/js/` breaks rendering).
- Verify one URL at a time with real fetches (`curl -I`, rendered DOM) before declaring a diagnosis. Check status, `Location`, `X-Robots-Tag`, robots.txt rule, meta robots, canonical, and rendered HTML.

### Canonicals

- Every indexable page has one self-referencing canonical, absolute, with consistent scheme (https) and host (www or non-www).
- Canonical must not point to a noindexed, redirected, or non-200 URL, and must not conflict with noindex.
- Canonical, meta robots, title, meta description and structured data must be identical in raw HTML and rendered output; if they differ Google may use either. Serve them in the initial HTML response.
- Do not rely on JavaScript to remove or flip a `noindex`: noindex in raw HTML can be honored even if JS later removes it. Non-200 responses are not rendered, so JS-injected tags on error pages are never seen.
- Hreflang: reciprocal return tags, self-reference, valid language/region codes, `x-default` where needed; each language URL self-canonical. Full rules and generation: `local-international-seo`.

### Status codes and redirects (summary)

| Situation | Response |
|---|---|
| Moved permanently | 301 (308 if method must be preserved) |
| Moved temporarily | 302 / 307 |
| Gone, no replacement, might return | 404 |
| Gone for good, no replacement | 410 |
| Equivalent page exists | 301 to that page, never to the homepage (irrelevant redirects become soft 404s) |
| Restricted | 401 (credentials) / 403 (permission) |
| Planned downtime | 503 with `Retry-After`; multi-day 503 can drop pages |

- Soft 404 (200 with "not found" content) is a defect: return a real 404/410.
- Collapse chains: first URL redirects straight to the final target in one hop (http -> https -> www -> new path becomes one 301).
- Choose the code by intent (permanent vs temporary), not by equity percentages. Google has stated redirects do not lose PageRank; a 302 left in place for a permanent move is the mistake to fix.
- Details and snippets: references/status-codes-redirects.md.

### Sitemaps (summary)

- Limits: 50,000 URLs and 50 MB uncompressed per file; split at either; use a sitemap index above that.
- Include only canonical, indexable, 200, https URLs. Reference the sitemap from robots.txt with an absolute URL.
- `priority` and `changefreq` are ignored by Google: remove, not an error. `lastmod` must be the real per-URL modification date; identical `lastmod` everywhere is a defect.
- Split by content type to monitor each separately. Details: references/sitemaps.md.
- IndexNow (push notification of changed URLs) is supported by Bing, Yandex and others, not Google; optional. Sitemap "ping" endpoints are deprecated. Submission details: references/sitemaps.md.

### JavaScript rendering

- Check whether critical content, links and SEO tags exist in the initial HTML. Prefer SSR/SSG for indexable routes; CSR-only needs a verified rendering path.
- Internal links must be real `<a href>` elements. Pagination must use crawlable links to pages 2..n, not infinite scroll alone.
- JS-injected structured data is processed later than HTML; for time-sensitive types (Product, Event) put JSON-LD in the server HTML.
- Rendering test: fetch raw HTML, then compare with the rendered DOM (headless browser). Diff title, canonical, robots, h1, main content, links, JSON-LD.

### Core Web Vitals (summary)

- Current set: LCP, INP, CLS. FID is retired (replaced by INP in March 2024); do not report it.
- Thresholds at the 75th percentile of field data: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1. TTFB: aim well under 800 ms.
- Field (real-user) data is what is evaluated; lab data (Lighthouse) is diagnostic. Report both and label which is which.
- Never lazy-load the LCP image; give it `fetchpriority="high"`. Details: references/core-web-vitals.md.

### Mobile

- Mobile-first indexing is complete for all sites: the mobile render is what is indexed. Content, structured data, meta tags and links on mobile must match desktop.
- Checks: viewport meta; base text >= 16 px; no horizontal scroll; tap targets about 48 CSS px with spacing (Lighthouse/Material convention; WCAG 2.2 AA minimum is 24 px); images keep alt text on mobile.

### HTTPS and security

- Valid, non-expiring certificate; HTTP -> HTTPS in a single 301; no mixed content; HSTS set.
- Submit to an HSTS preload list only when every subdomain serves HTTPS; removal is slow.
- Headers: `Content-Security-Policy` (start in report-only), `X-Frame-Options` DENY/SAMEORIGIN (or CSP `frame-ancestors`), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`. `X-XSS-Protection`: set `0` or omit; the legacy `1; mode=block` is obsolete and can introduce issues.

### URL structure

- https only, lowercase, hyphenated descriptive slugs, no session IDs, no parameters for indexable content, no special characters. URL length is not a ranking factor and Google sets no limit: keep URLs short, readable and descriptive; treat roughly 100+ characters as a readability heuristic to flag as WARN/low priority, never as a failure.
- One trailing-slash convention, enforced by a 301 from the other form.
- Duplicate sources to find: exact, near-duplicate, parameter, www vs non-www, http vs https, trailing slash, case.

### Crawl budget

- Matters for very large sites: Google documents roughly 1M+ pages, or about 10k+ pages with content that changes daily. Below that, fix errors and quality instead of "optimizing budget".
- Waste sources: faceted navigation and sort/filter parameters, internal search, session and tracking parameters, redirect chains and loops, soft 404s, 5xx, 429s, infinite calendars.
- Keep important pages within about 3 clicks of the homepage (heuristic, not a Google rule).
- Confirm with server logs, not guesses: references/log-analysis.md.
- Status impact on crawl: efficient = 200, short 301, 410; moderate = 302, 404, chains; wasteful = 5xx, loops, soft 404, 429.
- If crawlers get 429, check Googlebot is not being rate limited; allowlist crawlers only after verifying them by reverse DNS (do not trust the user-agent string).

### Migrations (summary)

- 1:1 URL mapping, direct redirects, old URL to its equivalent (never the homepage), test every redirect before launch, keep redirects at least 1 year, monitor 404 volume and index coverage after launch.
- Validate per URL pair: redirect hops and final URL, canonical on new URL, status of new URL, title/meta continuity, content volume, schema parity. Procedure and thresholds: references/migration-validation.md.
- Canonical on the new URL pointing at the old URL is a critical failure.

### AI crawlers

AI user-agent tokens and the AI robots policy (training versus live citation, per-token decisions) live in `generative-engine-optimization`. Decide the AI-visibility strategy there before adding AI groups to robots.txt: blocking removes the site from AI answers that would cite it.

## Reporting

- Deliver findings as: issue, evidence (URL, header, snippet), impact, fix, priority (high/medium/low).
- Prioritize by pages affected, business value of the affected pages, fix effort, and crawl waste. Any weighting is only an ordering aid, not a measurement.
- Index coverage ratio (indexed / sitemap URLs) is a useful trend; "> 90%" is a rule of thumb, not a standard.
- State when a threshold is a heuristic. Do not cite unsourced statistics (e.g. share of sites with AI-specific robots rules, redirect "equity percentages", recovery times after accidental blocks).
