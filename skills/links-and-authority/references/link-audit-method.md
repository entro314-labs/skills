# Crawl-based internal link audit

## 1. Inputs and crawl

- Crawl from the homepage in breadth-first order, same hostname only. Cap the page count for ad-hoc audits (a few hundred); a cap is a practical limit, not a technical one. Sample by template for very large sites.
- Fetch `robots.txt` first and skip disallowed paths (note blocked sections in the report).
- Fetch the sitemap(s) before crawling to enumerate known URLs; this is what makes orphan detection possible. Add other known-URL sources when available: server logs, analytics landing pages, search-console page lists, backlink targets.
- Render JavaScript only if the site injects links client-side; compare raw-HTML links with rendered links, since links missing from raw HTML depend on rendering.

## 2. URL normalisation

| Step | Rule |
|---|---|
| Trailing slash | Treat `/about` and `/about/` as one URL (use the site's canonical form) |
| Fragments | Strip `#...` |
| Tracking parameters | Strip `utm_*`, `ref`, `source`, click ids; keep other parameters only if they change content |
| Case/scheme/host | Lowercase host, enforce one scheme and one host (www vs apex) |
| Canonical | Record `rel=canonical`; links to non-canonical variants are an issue |

## 3. Metrics per URL

- Inbound internal links (count of distinct source pages, not repeated links from one page) and outbound internal links.
- Depth = BFS level at first discovery (homepage = 0).
- Edges stored with anchor text: `outbound[url] = [(target, anchor)]`, `inbound[url] = [(source, anchor)]`.
- Also record: status code, indexability (noindex, canonical, robots), link position (nav / footer / body), nofollow attribute.

```python
from collections import deque

def depth_and_inbound(edges, start):
    """edges: dict[url] -> list of (target, anchor). Returns (depth, inbound counts)."""
    depth, inbound = {start: 0}, {}
    q = deque([start])
    while q:
        u = q.popleft()
        for v, _anchor in edges.get(u, []):
            inbound.setdefault(v, set()).add(u)
            if v not in depth:
                depth[v] = depth[u] + 1
                q.append(v)
    return depth, {u: len(s) for u, s in inbound.items()}

# orphans = sitemap_urls - {u for u, n in inbound.items() if n > 0}
```

## 4. Issue definitions

| Issue | Definition | Note |
|---|---|---|
| Orphan | Known URL (sitemap, logs, analytics) with 0 inbound internal links from crawled pages | Sitemap-only URLs count; a sitemap listing is not a link |
| Under-linked | Fewer than 3 inbound links (scale with site size) | Triage queue, not a verdict |
| Deep page | Depth above 3 (4 for large sites) | Prioritise deep pages with traffic or commercial value |
| Excessive outbound | More than ~100 internal links on a page | Review flag only; no hard search-engine limit |
| Broken link | Internal link target returns 4xx/5xx | Check every target if feasible; at minimum the most-linked targets |
| Redirected link | Target returns 3xx | Update the link to the final URL; fix chains |
| Non-indexable target | Link points to noindex, blocked, or non-canonical URL | Re-point or remove |
| Generic/duplicate anchors | "click here"/"read more"; one anchor used for several targets | See anchor reference |
| Dead-end page | Indexable page with no outbound internal links | Add next-step and related links |

## 5. Suggesting links for under-linked pages

For each priority under-linked page:
1. Take the H1, `<title>`, and URL slug; derive 3 anchor candidates from H1 noun phrases, title keywords, and slug terms.
2. Find crawled pages that already mention those terms or the same topic and are themselves well linked and indexable.
3. Propose 2-5 source pages with the exact sentence or section for the link.
4. Prefer sources that already earn traffic or backlinks (they pass more value) and that sit in the same topic cluster.

## 6. Prioritisation

Rank pages by value (organic traffic, conversions, backlinks, revenue relevance) x gap (missing inbound links, excess depth). Fix high-value orphans and broken links to important pages first; leave low-value pages for consolidation or redirects.

## 7. Report skeleton

1. Summary: pages crawled, total internal links, average inbound per page, orphan count, under-linked count, pages with broken links, depth distribution (depth 1, 2, 3+ as percentages).
2. Orphan table: URL, value signals, found via (sitemap/logs/analytics), recommended action.
3. Top under-linked pages with suggested anchors and source pages.
4. Broken and redirected link table: source page, link, status, replacement.
5. Pages with excessive outbound links or dead ends.
6. Anchor findings: generic anchors, over-repeated exact match on key targets.
7. Navigation findings.
8. Prioritised fix list and the re-crawl plan.

Every link suggestion must list: source URL, target URL, anchor text, location in source (paragraph or section).
