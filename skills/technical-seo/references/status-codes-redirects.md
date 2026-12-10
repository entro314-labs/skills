# Status codes and redirects

## Decision flow

| Situation | Use |
|---|---|
| Content moved permanently | 301 (308 if the HTTP method must be preserved) |
| Moved temporarily (A/B test, maintenance, short campaign) | 302 or 307 |
| Deleted, no replacement, might return | 404 |
| Deleted, no replacement, gone for good | 410 |
| Equivalent page exists | 301 to the equivalent, not the homepage |
| Credentials required / permission denied | 401 / 403 |
| Planned maintenance | 503 + `Retry-After` |
| Rate limiting | 429 (never for verified search crawlers if avoidable) |

## Rules and reasoning

- Choose by intent. Google has stated it applies no PageRank loss to redirects, so do not pick a code to chase equity percentages. A 302 that stays for months/years on a permanent move is the error; convert to 301.
- Redirecting unrelated content (e.g. all removed pages to the homepage) is treated as a soft 404.
- 404 vs 410: both are "not found"; 410 may drop slightly faster. Use 410 only when there is truly no replacement.
- Soft 404: 200 status with not-found content. Return a real 404/410.
- Short 503 outages are harmless; a 503 lasting days can cause pages to be dropped.
- 5xx and 429 to crawlers reduce crawl rate. Check that verified Googlebot is not rate limited; allowlist only after reverse-DNS verification.

## Chains and loops

- Chain: the first URL must go straight to the final target. Example: `http://example.com/a` -> `https://example.com/a` -> `https://www.example.com/a` -> `https://www.example.com/new-a` collapses to one 301 to the final URL. Update internal links to the final URL as well.
- Loop: usually conflicting rules (e.g. www and non-www, trailing slash, http/https rules fighting in `.htaccess` or the server config). Find the conflicting rules, fix, re-test with curl, then request recrawl.

## Crawl efficiency by status

| Efficiency | Statuses |
|---|---|
| Efficient | 200, short 301, 410 |
| Moderate | 302, 404, redirect chains |
| Wasteful | 5xx, loops, soft 404, 429 |

## Snippets

```
# nginx
rewrite ^/old-page$ /new-page permanent;

# Apache
Redirect 301 /old-page /new-page
```

```
curl -I https://example.com/page                       # status and headers, no redirect following
curl -s -o /dev/null -L -w '%{num_redirects} %{http_code} %{url_effective}\n' https://example.com/page
```

Check `Location`, `X-Robots-Tag`, `Cache-Control` (long-cached 301s are hard to undo) in the headers.
