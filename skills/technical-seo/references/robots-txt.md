# robots.txt

## Syntax rules

- One directive per line; no space before the colon; paths start with `/`.
- Directive names are case-insensitive; paths are case-sensitive.
- `Sitemap:` must be an absolute URL; multiple lines allowed; position is irrelevant.
- `*` wildcard and `$` end anchor are supported by major engines.
- Google reads at most about 500 KiB of the file; keep it small. Content beyond is ignored.
- Several `User-agent` lines stacked together with no blank line between them share one rule block.
- Prefix matching: `Disallow: /admin` also blocks `/admin-panel` and `/administrator`. Use `/admin/` to block only the directory.
- `Allow` is not in the original spec but Google and Bing honor it. Google applies longest-match precedence between `Allow` and `Disallow`: `Disallow: /*?` plus `Allow: /?` keeps the homepage with query strings crawlable.
- `Crawl-delay` is ignored by Googlebot; Bing and Yandex honor it.
- The file is per host and protocol: `https://example.com/robots.txt` does not cover `sub.example.com`. A 5xx on robots.txt makes crawlers back off; a 404 means "no restrictions".

## Mistakes to check for

| Mistake | Consequence |
|---|---|
| `Disallow: /` left from staging | Whole site uncrawlable |
| Blocking `/css/`, `/js/`, image paths | Rendering and mobile checks break |
| Using robots.txt to deindex | URL stays indexed (linked), snippet-less; crawler cannot see noindex |
| `Disallow: /admin` meant for a directory | Blocks every path starting with `/admin` |
| Relative `Sitemap:` URL | Ignored |
| Blank line splitting a stacked `User-agent` group | Rules apply to the wrong agent |

## Environments

Staging and preview: serve `User-agent: * / Disallow: /` and `noindex` (or require auth). Verify production serves the production file after every deploy (grep the deployed file in CI).

## Accidental site-wide block: recovery

1. Replace with an allow-all file immediately.
2. Verify with the engine's robots tester or a fetch.
3. Request recrawl of key URLs; resubmit sitemaps.
4. Watch the coverage report. Recovery is not instant; do not promise a timeframe.

## Faceted navigation / e-commerce pattern

```
User-agent: *
Disallow: /cart
Disallow: /checkout
Disallow: /account
Disallow: /*?sort=
Disallow: /*?filter=
Disallow: /search
Sitemap: https://example.com/sitemap.xml
```

Use the pattern, not a platform's default file (CMS and e-commerce platforms each ship defaults; confirm the current default before editing). If filtered pages must be consolidated rather than hidden, prefer canonical to the unfiltered URL for parameter pages that must stay crawlable, and robots blocking only for pure crawl-waste parameters.

## AI crawler tokens

AI user-agent tokens (training versus search versus user-fetch), per-bot status logic and ready-made allow/block policies live in the `generative-engine-optimization` skill; decide the AI policy there before adding AI groups to this file. robots.txt is advisory: compliant bots honor it, others do not. Verify actual behavior in server logs (`references/log-analysis.md`) and enforce at the server or firewall if required.
