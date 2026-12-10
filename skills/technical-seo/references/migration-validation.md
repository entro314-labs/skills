# Migration validation (URL changes, domain moves, replatforming)

## Inputs

A single old/new URL pair, or a mapping list of `old_url,new_url` rows (skip blank lines and lines starting with `#`). Cap batch size per run and state when the list was truncated.

## Fetching correctly

Auto-following fetchers hide hop detail. Use curl without following, then with following:

```
curl -sI https://old.example.com/page            # first hop: status + Location
curl -s -o /dev/null -L \
  -w '%{num_redirects} %{http_code} %{url_effective}\n' \
  https://old.example.com/page                   # total hops, final status, final URL
```

## Six checks per URL pair

| Check | PASS | WARN | FAIL |
|---|---|---|---|
| Redirect type | 301 (or 308) | 302 / 307 on a permanent move | Old URL still returns 200 |
| Redirect hops | 1 | 2 | more than 2 |
| Final URL | equals mapped new URL | | differs from mapped new URL |
| New URL status | 200 | 301 / 302 | 404 or 5xx |
| Canonical on new URL | equals new URL | missing, or points to a third URL | points to the OLD URL (critical) |
| Title / meta | title word overlap > 70% and meta description present on both | overlap 40-70%; or < 40% (confirm the change is intentional) | |
| Content volume | new word count >= 80% of old | 50-80% | < 50% |
| Schema | JSON-LD `@type` set on old is present on new | missing key type (Product, Article, LocalBusiness, ...) | |

Overall result per pair: any FAIL = FAIL; else any WARN = WARN; else PASS. Overlap and ratio bands are review triggers (heuristics), not law. Skip title comparison if the old URL cannot be fetched without redirect.

## Pre-launch

- Keep URL parity (unchanged paths) where possible; 1:1 mapping wherever an equivalent page exists; direct redirects (no chains); old URL to equivalent new URL, never the homepage.
- Test every redirect on staging/production before and right after cutover.
- Update internal links, canonicals, hreflang, sitemaps and structured data `url` fields to new URLs.
- robots.txt on the new site allows crawling; no leftover staging `noindex`.
- Keep the old sitemap reachable briefly so crawlers rediscover the redirects.
- HTTPS and HSTS in place on the new host before the move.

## Post-launch

- Keep redirects at least 1 year (longer for URLs with external links).
- Monitor 404 volume, 5xx, crawl stats, index coverage, and organic traffic by section against a pre-migration baseline.
- Re-crawl the old URL list periodically and re-run the checks; fix any FAIL first, then WARN.
- Use server logs to confirm bots follow redirects and that old URLs shrink in crawl share (references/log-analysis.md).
