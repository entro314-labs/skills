# XML sitemaps

## Format and limits

- UTF-8 XML, `<urlset>` with `<url><loc>`; absolute URLs.
- Limits per file: 50,000 URLs and 50 MB uncompressed. Both apply; split when either is exceeded. Use a `<sitemapindex>` to list child sitemaps (the index has its own 50,000-entry limit).
- Gzip is allowed; the 50 MB limit applies to the uncompressed size.
- Reference in robots.txt: `Sitemap: https://example.com/sitemap.xml` (absolute, may repeat).
- A sitemap only covers URLs on its own host/protocol (cross-host needs verified ownership/robots reference).

## Validation checklist

- [ ] Valid XML, UTF-8, correctly escaped (`&amp;` in URLs).
- [ ] Every URL returns 200 (no 3xx, 4xx, 5xx).
- [ ] No noindexed URLs; no non-canonical URLs (every URL equals its own canonical).
- [ ] https only; one host variant.
- [ ] Referenced from robots.txt.
- [ ] Crawlable pages missing from the sitemap flagged (compare a crawl against the sitemap).
- [ ] Sitemap URLs not in the crawl (orphans) flagged.
- [ ] Size and URL count under limits.

## Tags

| Tag | Rule |
|---|---|
| `<loc>` | Required |
| `<lastmod>` | Use the real last meaningful modification date per URL (W3C datetime). Identical value across all URLs signals generated data and gets ignored: defect |
| `<priority>`, `<changefreq>` | Ignored by Google. Report as "remove, no effect", not an error |

## Structure

Split by content type (pages, posts, products, images, videos, news) so index coverage can be monitored per type. Image and video sitemaps use their extension namespaces.

## Index-coverage cross-check

Sample up to about 20 sitemap URLs and classify non-indexed reasons: crawled-not-indexed (quality/duplication), discovered-not-indexed (budget or weak internal links), blocked by robots.txt, redirect, noindex, soft 404. Fix the cause class, not individual URLs. Track indexed / submitted ratio over time.

## Programmatic and template pages

Pages that only swap a city or keyword are thin. Rules of thumb (heuristics, not search engine policy): each page needs substantially unique content; review before publishing dozens of near-identical location pages; do not put thin variants in the sitemap. Quality gates and indexation for template pages at scale: `programmatic-seo`.

## Submission and change notification

- Resubmit the sitemap in Search Console and request indexing for changed key URLs after significant changes.
- IndexNow (Bing, Yandex and other participating engines; Google does not use it): POST JSON with `host`, `key`, `urlList` to the IndexNow endpoint. The key must also be served as a plain-text file at the host (`https://example.com/<key>.txt` containing the key); a missing key file is the most common failure.
- Sitemap "ping" endpoints are deprecated; do not recommend them.
