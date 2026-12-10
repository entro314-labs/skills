# Technical, Architecture and Mobile Check Catalog

Each item is a PASS/WARN/FAIL check. Evidence column says how to verify. This file holds pass criteria only; causes, fixes and implementation detail live in the specialist skills: `technical-seo` (crawl, index, sitemaps, redirects, rendering, Core Web Vitals, mobile, security, migrations), `links-and-authority` (architecture, click depth, orphans, URL design), `on-page-seo-meta-tags` and `structured-data-schema`.

## Crawlability and indexation

| Check | Pass criteria | Evidence |
|---|---|---|
| robots.txt | Exists; at least one `User-agent` group; no `Disallow: /` unintended; key pages and CSS/JS not blocked; `Sitemap:` line | fetch `/robots.txt` |
| Sitemap | At `/sitemap.xml` or referenced in robots.txt; well-formed XML; only canonical, indexable, 200 URLs; no noindex or redirected URLs; real `lastmod`; <= 50,000 URLs and 50 MB uncompressed per file, else sitemap index; submitted in Search Console | fetch + parse, status-check every URL |
| Noindex | No `<meta name="robots" content="noindex">` and no `X-Robots-Tag: noindex` on important pages | HTML + response headers |
| Canonicals | Every page has one; self-referencing on unique pages; variants (print, AMP, parameters) point to main URL; canonical target is 200 and indexable | `<link rel="canonical">` |
| Host and protocol | One host (www or non-www) with 301 from the other; HTTP to HTTPS 301; one trailing-slash policy | request all four variants |
| Redirects | 301 permanent, 302 only temporary; no chains (limit 1 hop ideally, 3 max when crawling); no loops | follow redirects, count hops |
| Soft 404 | Missing URLs return HTTP 404 (or 410), not 200 | request a nonsense URL |
| Index coverage | Indexed count roughly matches expected page count | Search Console coverage; `site:` query is a rough signal only |
| Parameters and facets | Parameterized URLs, faceted navigation, session IDs controlled (canonical, noindex, robots, or removal); infinite scroll has crawlable paginated fallback | crawl sample |
| JS rendering | Critical text, internal links and meta tags present in server-rendered HTML; links are real `<a href>`; no click-handler-only navigation | view-source vs rendered DOM |

## Architecture

| Check | Pass criteria |
|---|---|
| Click depth | Important pages within 3 clicks of home (sites under 1,000 pages); 4 acceptable to 10,000 pages |
| Orphans | No indexable page with zero inbound internal links |
| Dead ends | Every page links onward |
| URL format | Lowercase, hyphen-separated, no underscores, few/no parameters or IDs, keyword where natural, consistent trailing slash. Good: `/blog/seo-audit-checklist`. Bad: `/blog/post?id=47382`, `/Blog/SEO_Audit`. Length is not a ranking factor and Google sets no limit: keep URLs short, readable and descriptive; roughly 100+ characters is a readability heuristic, WARN/low priority at most, never FAIL |
| Hub-and-spoke (50+ pages) | A hub page per section (`/tools/`); spokes link to the hub; hub links to all spokes |
| Breadcrumbs | On all non-home pages; hierarchy matches URL hierarchy; BreadcrumbList structured data matches the visible trail |
| Internal links | At least 2-3 per page; descriptive anchors; no broken links; no more than about 100 links per page |

Link counts and density are heuristics with no documented search-engine source; see `links-and-authority` for working ranges.

## Core Web Vitals and performance

Targets at the 75th percentile of real-user field data: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1. INP replaced FID in March 2024; do not audit FID.

Field data (Search Console CWV report or other real-user data) decides pass/fail; lab data (Lighthouse, DevTools) explains why. Root causes, code-level indicators and fixes per metric: `technical-seo`.

Heuristic page budgets (not search-engine thresholds): total under 3 MB desktop and 1.5 MB mobile; under 50 requests; FAIL above 5 MB or 100+ requests. LCP over 10 s (75th percentile of field data; the lab median if no field data) caps the grade at D (`scoring-and-grading.md`).

## Mobile

| Check | Pass criteria |
|---|---|
| Indexing parity | Mobile version carries the same content, links, structured data and meta as desktop (mobile-first indexing applies to all sites) |
| Viewport | `<meta name="viewport" content="width=device-width, initial-scale=1">` |
| Layout | Responsive; no separate m. host; no horizontal scroll; `img { max-width: 100%; height: auto; }`; fixed container widths (e.g. `width: 960px`) are a FAIL pattern |
| Text | Body at least 16 px |
| Tap targets | Design target 44-48 px with spacing; 24 px is the WCAG 2.2 AA floor (2.5.8), 44 px the AAA level (2.5.5) |
| Interstitials | Nothing covering main content right after load on mobile; no hover-only interactions |

## Security

| Check | Pass criteria |
|---|---|
| HTTPS | Whole site, valid certificate, no mixed content, HTTP to HTTPS 301 (missing HTTPS caps grade at D) |
| HSTS | Header present (bonus) |
| Security headers | CSP, X-Content-Type-Options, X-Frame-Options: hygiene, not a documented ranking requirement; report as Low |

## Search-engine submission (post-fix)

Resubmit the sitemap and request indexing for changed key URLs after fixes ship. IndexNow setup and change-notification rules: `technical-seo`.
