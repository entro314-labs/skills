# Server log analysis for crawl budget

Server logs are the only first-party record of what bots actually fetch. Run analysis locally on the files; do not upload logs to third parties.

## 1. Detect the format

Inspect the first 10 lines.

| Format | Signature |
|---|---|
| Apache Combined / Nginx default | Referer and user-agent in trailing quoted fields |
| Apache Common | 7 fields, no referer or user-agent |
| Compressed `.gz` | Decompress first (`gzip -dc file.gz > scratch`) |

Space-delimited positions (Combined/Common): IP `$1`, timestamp `$4` (in brackets, usable for hour-of-day buckets), method `$6`, URL `$7`, protocol `$8`, status `$9`, bytes `$10`. Format customizations shift positions: confirm against a line before scripting.

## 2. Extract the user-agent portably

`match($0, /re/, arr)` with three arguments is gawk-only; the default macOS awk fails. Split on the double quote instead:

```
awk -F'"' '{ print $6 }' access.log          # user-agent in Combined format
awk '{ print $9 }' access.log | sort | uniq -c | sort -rn     # status distribution
awk '{ print $7 }' access.log | sort | uniq -c | sort -rn | head -20   # top URLs
```

## 3. Classify user-agents

| Bucket | Tokens |
|---|---|
| Googlebot | Googlebot, Googlebot-Image, Googlebot-News, AdsBot-Google |
| Bing | bingbot, BingPreview |
| Other search | Slurp, DuckDuckBot, Baiduspider, YandexBot, Sogou |
| AI crawlers | Tokens listed in the `generative-engine-optimization` skill |
| Monitoring | Uptime-checker and synthetic-monitoring agents (match their documented tokens) |
| Real users | Browser tokens (Mozilla, Chrome, Safari, Firefox, Edge) after excluding bot tokens |

Check bot tokens first: most bots also contain "Mozilla".

User-agent strings are trivially spoofed. Verify a claimed Googlebot by reverse DNS of the IP (must resolve to `googlebot.com` or `google.com`) followed by a forward lookup that returns the same IP. Bing: `search.msn.com`. Exclude unverified hits from bot counts or report them separately.

## 4. Metrics

- Total requests; requests and share per bot bucket; date range.
- Status distribution overall and per bot.
- Top 20 URLs; top 10 path prefixes (first two segments).
- Hour-of-day histogram (spikes, outage correlation).
- Top URL per bot bucket.

## 5. Crawl-budget flags (heuristics; scale to site size)

| Flag | Meaning |
|---|---|
| 4xx > 5% of bot hits | Broken links, deleted pages still linked or in sitemaps |
| 5xx > 1% of bot hits | Server instability throttles crawl rate |
| Same URL crawled > 10x in the period with no change | Wasted recrawl; check caching headers/`lastmod` |
| Bots on admin paths, internal search, sort/page parameters, session URLs | Crawl traps; block or canonicalize and remove links |
| High 302 volume | Temporary redirects that should be 301 or removed |
| `utm_*` or tracking parameters in crawled URLs | Leaking parameterized internal links or external links; canonicalize, strip |
| Important URLs rarely or never crawled | Weak internal linking, depth, or sitemap omission |
| AI bots heavy on low-value paths | Decide per token (see `generative-engine-optimization`) |

## 6. Output

1. Summary: total requests, bot share, human share, error rate, date range.
2. Bot breakdown with top URL per category.
3. Top URLs and path-prefix frequency.
4. Status distribution.
5. Prioritized recommendations tied to the flags above, each with evidence (counts, example URLs).
