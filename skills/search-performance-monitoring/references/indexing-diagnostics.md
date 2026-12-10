# Indexing and coverage diagnostics

## Classify coverage state

| Class | Rule of thumb |
|---|---|
| Indexed | State indicates the URL is in the index |
| Excluded | Excluded, blocked, noindex, or redirect states; often intentional |
| Error | Error or not-found states; always investigate |

"Excluded" is not automatically a problem: canonicalized duplicates, parameter URLs and redirects are normal. Judge only against URLs that should be indexed.

## State to fix

| State | Check | Fix |
|---|---|---|
| Blocked by robots.txt | Does robots.txt disallow the URL or its directory | Allow it if it should rank. Note: blocking prevents crawling, not necessarily indexing; use noindex (on a crawlable page) to keep a URL out |
| Excluded by noindex | Meta robots or X-Robots-Tag header, also set by CMS/staging settings | Remove if the page should be indexed |
| Page with redirect | Redirect chain and final target | Confirm the target is indexable and canonical; update internal links to the final URL |
| Crawl anomaly / fetch error | Server response codes, timeouts, firewall/bot blocking | Fix server problems; 5xx indicates server fault |
| Duplicate without user-selected canonical | Which URL is chosen by the engine | Add a self-consistent canonical to the preferred URL; consolidate duplicates |
| Duplicate, search engine chose a different canonical | Signals conflict (internal links, sitemap, redirects, canonical) | Align all signals to the preferred URL |
| Not found (404) | Was the URL ever valid; any backlinks | Restore, or 301 to the closest equivalent; remove from sitemap |
| Discovered/crawled, currently not indexed | Quality, duplication, weak internal linking, crawl budget on large sites | Improve unique value, add internal links, prune thin pages |
| Soft 404 | Thin or empty content returning 200 | Return a real 404/410 or add real content |

Implementation detail for these fixes (robots.txt syntax, noindex vs robots blocking, canonicals, redirects, soft 404s): `technical-seo`.

## Choosing URLs to inspect

- Use sitemap URLs (the set you declare as indexable), the top pages by prior clicks that lost traffic, and user-supplied URLs.
- Do not choose "lowest impressions from the top-100-by-clicks": that sample is biased, and low impressions do not imply an indexing problem.
- Compare sitemap URL count with indexed count; a large gap is the headline finding.
- Inspection tools are rate-limited. Cap URLs per run and state in the report that the cap was reached.

## Checks that explain "impressions fell, position flat"

Index status of the URL, canonical chosen by the engine, rendered content parity (JS rendering), robots/noindex headers, server errors in logs, sitemap lastmod accuracy, internal links still pointing to the page.
