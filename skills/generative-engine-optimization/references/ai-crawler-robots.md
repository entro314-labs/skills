# AI crawler access and robots.txt policy

## 1. Check access before anything else

A page that cannot be fetched or indexed cannot be cited. Audit in this order:

1. `robots.txt` at the host root (or `public/robots.txt`, `app/robots.ts|js` in a codebase): look for `User-agent: *` + `Disallow: /`, legacy "block all bots" blocks, and per-bot rules.
2. HTTP layer: WAF, CDN bot rules, rate limiting or bot-challenge pages returning 403/429/CAPTCHA or empty bodies to non-browser clients; geo-blocks; login or consent walls hiding body text. A 403 at the edge ignores robots.txt.
3. Rendering: fetch the URL with a plain HTTP client (no JavaScript). If the main content is missing from the raw HTML, many AI crawlers will not see it. Server-render or pre-render the primary content.
4. Indexation: canonical tags, `noindex` (meta or `X-Robots-Tag`), `nosnippet`, `max-snippet:0`, sitemap inclusion, redirects/chains, soft-404s. Page-level snippet controls limit AI Overviews and snippet use even when bots are allowed.
5. Page weight/structure: main content near the top of the DOM, not buried after huge inline scripts; avoid content inside iframes or only in images/PDF scans.

## 2. Bot registry (verify tokens against each operator's current docs; they change)

Operators typically run separate agents for training, search indexing and user-initiated fetches. Blocking one does not block the others.

| Operator | Token | Role |
|---|---|---|
| OpenAI | `OAI-SearchBot` | Indexes for ChatGPT search; allow to be citable |
| OpenAI | `ChatGPT-User` | Fetch on user request (browsing) |
| OpenAI | `GPTBot` | Model training only |
| Anthropic | `ClaudeBot` | Training crawler. `anthropic-ai`, `Claude-Web` appear as older names; check current docs before relying on them |
| Anthropic | `Claude-SearchBot` | Search/retrieval index |
| Anthropic | `Claude-User` | Fetch on user request |
| Perplexity | `PerplexityBot` | Answer retrieval/indexing |
| Perplexity | `Perplexity-User` | Fetch on user request |
| Google | `Googlebot` | Search and AI Overviews. Never block if you want either |
| Google | `Google-Extended` | Control token, not a separate crawler: Gemini / AI training and grounding use; not a Search or AI Overviews switch |
| Apple | `Applebot`, `Applebot-Extended` | `Applebot` search; `-Extended` is a control token for training use |
| Microsoft | `Bingbot` | Bing index, which Copilot draws on |
| Common Crawl | `CCBot` | Open corpus used for training; commonly blocked |
| ByteDance | `Bytespider` | Training; commonly blocked |
| Others | `cohere-ai`, `Meta-ExternalAgent`, `FacebookBot`, `Amazonbot`, `Diffbot`, `ImagesiftBot`, `Omgili` | Mixed training/data collection |

Effect of blocking, by role:

| Role | Effect of blocking |
|---|---|
| Model training | Opts content out of training |
| Search / retrieval index | Removes the site from that engine's AI search results |
| User-initiated fetch | The assistant cannot open the page when a user asks about it |

- Google AI Overviews eligibility follows normal Google Search indexing (`Googlebot`) and snippet controls (`nosnippet`, `max-snippet`, `data-nosnippet`); `Google-Extended` does not control it.
- Copilot-style answers draw on the Bing index; `Bingbot` access matters.
- Robots rules are advisory; compliant bots honor them, others do not. Verify in server logs that the agents actually fetch pages and get 200s (log method: `technical-seo`).

## 3. Status logic per bot

- **Allowed**: no matching block, or explicit `Allow: /` in its group.
- **Blocked**: `Disallow: /` in its group.
- **Partial**: some paths disallowed.
- **Inherited**: no own group; falls under `User-agent: *`.
- If `*` has `Disallow: /`, every bot without its own group is blocked.
- Matching is by most specific group token. A named group replaces `*` for that bot; rules are not merged. Within a group, the longest matching path rule wins and `Allow` beats `Disallow` on ties (RFC 9309).

## 4. Policies

These are policy choices, not recommendations: if the goal is maximum visibility and training use is acceptable, allow all. Do not block all AI crawlers by default if citation is the goal, and do not allow training crawlers by default if licensing/IP matters.

### Policy A: allow all AI crawlers (visibility-first)

```
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Google-Extended
Allow: /
```
Unlisted bots are already allowed unless `*` blocks them; explicit groups matter mainly when a blanket disallow or sensitive-path rules exist under `*`.

### Policy B: allow search/retrieval, block training

```
User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Bytespider
Disallow: /

User-agent: *
Allow: /
```
Caveats:
- `Googlebot` is untouched, so AI Overviews still draw on the site.
- User-fetch and other search tokens not listed (`ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `Perplexity-User`) fall under `*`; give them their own `Allow` groups if `*` is restrictive.
- Where an operator does not separate training and search tokens (check its current docs; if `ClaudeBot` were Anthropic's only crawler, blocking it would also cut Claude citations), blocking training also blocks citation from that operator. Decide per business goal.

### Typical operator choices (directional)

Publishers and news: block training-only bots, allow search bots. SaaS, e-commerce and anyone who wants citations: usually allow all.

## 5. Checklist

1. Fetch `/robots.txt` (or read the codebase file) and build a per-bot table: allowed / blocked / partial / inherited.
2. Check the wildcard group and any `Disallow: /` first.
3. Check page-level `noindex`, `nosnippet`, `max-snippet:0` and `X-Robots-Tag` on key pages.
4. Check WAF/CDN bot rules and rate limits against AI user agents.
5. Confirm key content is in raw HTML (section 1, step 3).
6. Apply the veto: a platform whose search/retrieval and user-fetch tokens are blocked (or whose only token is blocked) has AI visibility 0 regardless of content.
7. After changes, expect weeks, not hours, for visibility to recover.

Openness score (reporting heuristic): 10 all AI crawlers allowed and llms.txt present; 7-9 most allowed, minor gaps; 4-6 mixed; 1-3 most blocked; 0 blanket `Disallow: /`.

`ai.txt` is an emerging policy-file idea with no confirmed adoption; low priority. Machine-readable licensing proposals exist but are not yet a reliable control; robots.txt remains the operative mechanism.
