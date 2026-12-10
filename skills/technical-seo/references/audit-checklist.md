# Technical SEO audit checklist and report

Run in this order. Each item: check, then record URL + evidence.

## 1. Crawlability
- [ ] robots.txt reachable (200), valid syntax, not blocking important paths or rendering resources, Sitemap line present.
- [ ] Key templates return 200 to a normal bot user-agent and are not rate limited (429) or blocked by WAF.
- [ ] No 5xx on important URLs; robots.txt not returning 5xx.
- [ ] Faceted/parameter/search URLs controlled (robots, canonical, or no links).
- [ ] Crawl depth: important pages within about 3 clicks; no orphan pages (in sitemap but not linked).
- [ ] Pagination uses plain crawlable links.

## 2. Indexability
- [ ] Meta robots / `X-Robots-Tag` on every template reviewed; no accidental noindex; no noindex+robots-block combination.
- [ ] Canonicals: present, self-referencing, absolute, consistent scheme and host, not pointing to noindexed/redirected URLs.
- [ ] Duplicates: exact, near, parameter, www/non-www, http/https, trailing slash.
- [ ] Hreflang (if international): return tags, self-reference, valid codes, x-default, aligned with canonicals (validation rules: `local-international-seo`).
- [ ] Index coverage ratio (indexed / sitemap URLs) tracked; non-indexed reasons classified.

## 3. Sitemaps
See sitemaps.md checklist.

## 4. Status codes and redirects
- [ ] No chains > 1 hop, no loops, no soft 404s; 301 for permanent moves; 404/410 for gone pages.
- [ ] Internal links point to final URLs (no redirecting internal links).
- [ ] Custom 404 page returns a 404 status.

## 5. URL structure
- [ ] https, lowercase, hyphenated, descriptive, no session IDs, no parameters for indexable content, one trailing-slash policy enforced by 301.
- [ ] Length: no Google limit and not a ranking factor; flag roughly 100+ characters as a WARN/low-priority readability issue, never a failure.

## 6. Rendering and structured data
- [ ] Critical content, internal links, title, meta description, canonical, robots and JSON-LD present in raw HTML.
- [ ] Rendered DOM matches raw HTML on SEO tags.
- [ ] Structured data detected as JSON-LD first (preferred), then Microdata/RDFa; validate against types supported for rich results. A valid type does not guarantee a rich result. Types, fields and validation workflow: `structured-data-schema`.
- [ ] Time-sensitive schema (Product, Event) in server HTML.

## 7. Performance
See core-web-vitals.md. Capture field and lab, mobile and desktop.

## 8. Mobile
- [ ] Viewport meta, text >= 16 px, no horizontal scroll, tap targets about 48 px, same content/structured data/meta as desktop, alt text present.

## 9. Security
- [ ] Valid certificate with comfortable expiry; HTTP -> HTTPS single 301; no mixed content; HSTS.
- [ ] CSP (report-only first), X-Frame-Options or frame-ancestors, X-Content-Type-Options nosniff, Referrer-Policy, X-XSS-Protection `0` or absent.
- [ ] HSTS preload only if all subdomains are https.

## 10. Logs (if available)
See log-analysis.md.

## Report template

```
# Technical SEO audit: <site>  (<date>)

## Summary
Overall health, top 3 issues, data sources (field/lab/logs/crawl).

## Findings
| # | Issue | Evidence (URL/header) | Pages affected | Impact | Fix | Priority |
|---|-------|-----------------------|----------------|--------|-----|----------|

## Core Web Vitals
| Metric | Mobile | Desktop | Target | Status | Source |
|--------|--------|---------|--------|--------|--------|
| LCP | | | <= 2.5 s | | |
| INP | | | <= 200 ms | | |
| CLS | | | <= 0.1 | | |

## Resources
| Type | Count | Size | Issues |
|------|-------|------|--------|
| Images / JS / CSS / Fonts | | | |

## Action plan
High priority (blocks crawling/indexing, site-wide), medium, low.
```

## Prioritization

Order by: blocks crawl or index > affects many pages > affects high-value pages > low fix effort > reduces crawl waste. If a numeric weighting is used (pages affected, revenue relevance, fix difficulty, competitive gap, crawl waste), present it as an ordering aid, not a measurement.
