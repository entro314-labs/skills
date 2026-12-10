# Audit Modes, Crawl Settings and Platform Notes

## Modes (choose one per request)

| Mode | Includes | Skips |
|---|---|---|
| Single page | Indexability first (status, `noindex`, canonical, robots), then the per-page audit rubric in `on-page-seo-meta-tags` (page audit scoring), with that skill's grade scale | Site-wide checks (sitemap, click depth, orphans), the site-level weights and grade caps |
| Content-only | Heading structure, keyword placement, length, readability, freshness, intent match | HTML/technical checks |
| Competitive comparison | Full audit per site, side-by-side table, "what each should copy", gap actions | - |
| Codebase audit | Templates, meta configuration, SSR vs CSR, image component, 404 page, sitemap generator, redirect config, `<html lang>` | Live-site metrics unless provided |
| Full site | Crawl plus sampled templates; all categories | - |

## Crawl configuration (full-site mode)

| Setting | Value |
|---|---|
| Max pages | 500 (sample by template beyond that) |
| robots.txt | Respect it |
| Redirects | Follow, max 3 hops, record chains |
| Timeout | 30 s per page |
| Concurrency | 5 requests, 1 s delay between requests |

Passes (run as separate specialist passes if parallel workers exist; otherwise sequentially): technical (robots, sitemap, canonicals, CWV, security headers); content (E-E-A-T, readability, thin pages, answer-engine readiness); schema; sitemap quality gates; performance measurement; visual (mobile and desktop screenshots, above-the-fold).

## Platform pitfalls

- Static hosts without server configuration: no server-side redirects, no `.htaccess`, no custom response headers. Workarounds: meta refresh redirects, canonical tags, build-time sitemap generation; a `404.html` must exist. Flag that `X-Robots-Tag` and HSTS cannot be set there.
- Next.js: metadata API or an SEO helper, SSR or SSG for indexable routes (not client-only rendering), sitemap generator, optimized image component, static params for dynamic routes, `<html lang>` set.
- Plugin-based CMS sites: SEO plugin configured, readable permalinks, caching in place, tag/category archives not duplicating content (noindex or consolidate).
- Client-rendered SPAs: verify rendered vs source HTML, real `<a href>` links, meta tags present without JS, status codes (a 404 view must send a 404 status, not 200).
- Staging leftovers after launch: global noindex, `Disallow: /`, canonicals pointing to the staging host.

## Migration audits

Run the pre-launch and post-launch checks and the per-URL-pair validation in `technical-seo` (migration validation). For the audit itself: crawl and export all URLs with titles, canonicals and status codes before launch, baseline Search Console metrics, and afterwards compare traffic by template, not only in aggregate.
