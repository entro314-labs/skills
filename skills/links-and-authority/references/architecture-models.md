# Internal link architecture models

All numbers are heuristic targets for planning and auditing. None are search-engine rules.

## Model comparison and targets

| Model | Max click depth | Avg internal links per page | Orphans | Best for |
|---|---|---|---|---|
| Flat | 2 | 8-15 | 0 | Small sites under ~100 pages |
| Hub-and-spoke | 3 | 5-10 | 0 | Blogs, content sites, 50-500 pages |
| Mesh | 3 | 8-15 | 0 | Docs, wikis, knowledge bases |
| Silo | 4 | 3-7 | 0 | Large catalogues, distinct taxonomies |
| Pyramid | 4 | 3-5 | 0 | News, corporate, government |

Cluster articles: at least 3-5 internal links each.

## Hub-and-spoke rules

- Pillar to every cluster page; every cluster page back to its pillar.
- Cluster page to 2-3 related siblings within the same hub.
- Hub to hub only for real topical overlap (bridge links).
- A pillar must be genuinely broad; a pillar that is just a link list does not build topical relevance.

## Silo rules

- URL path and breadcrumb mirror the category tree.
- Cross-silo links are allowed sparingly where a page genuinely serves both topics; a hard "no cross-links" rule strands pages that fit two topics.
- Large catalogues: link category > subcategory > product, plus related-product and parent-category links back up.

## Flat and pyramid

- Flat: keep all key pages within 2-3 clicks; when the page count passes a few hundred, add hubs or categories.
- Pyramid: homepage > category > subcategory > page; counter top-heaviness by linking deep pages from the category and from related pages at the same level.

## Mesh governance

- Link only where topically relevant.
- Budget about 3-10 contextual links per 1,000 words, 15 as a ceiling.
- Prune quarterly; descriptive anchors only.

## Recommended hybrid (medium and large sites)

Silos for navigation and URL structure; hubs inside each silo for topical authority; bridge links across silos where search intent overlaps.

## Facets, pagination, and filters (ecommerce / large catalogues)

- Faceted URLs multiply links and pages. Keep crawlable internal links to indexable facets only (those with search demand); the rest should be non-crawlable or canonicalised.
- Paginated series: link each page to the next/previous and to page 1 or the category; make sure items deep in the series are also reachable via category hubs, related links, or "popular" modules (not only via page 8).
- Internal search result pages and session/tracking URLs should not be linked in crawlable navigation.

## Authority distribution levers

| Lever | Effect |
|---|---|
| Link from high-authority pages (home, strong articles with backlinks) to priority pages | Passes more importance to pages that need to rank |
| Fewer, more deliberate links on pages that carry a lot of authority | Each link carries a larger share |
| Shorter paths to priority pages (nav, hub, related modules) | Faster crawl and discovery |
| Remove or consolidate thin, duplicate pages | Stops equity spreading across pages that cannot rank |
| Fix redirect chains and non-canonical targets | Preserves signals that otherwise leak |

## Migration procedure

1. Crawl and save the current link graph (inbound, outbound, depth, anchors per URL).
2. Design the target model and map each existing page to its new hub/silo.
3. Write the link change plan: every link to add, remove, or re-anchor, with source, target, anchor.
4. Implement one section at a time.
5. Re-crawl after each phase; confirm no new orphans, no broken or redirected links, expected depth.
6. Monitor indexing and rankings for 4-8 weeks per phase before continuing.

Rules: do not remove links that carry significant value without replacement; change anchors gradually; keep redirects for any changed URL and update internal links to point directly at final URLs.
