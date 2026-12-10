# URL structure and navigation design

Planning rules for a new site or a restructure. Link-graph audits and architecture models are in `link-audit-method.md` and `architecture-models.md`. Depth and count figures are heuristics.

## URL depth

| Depth | Example | Use when |
|---|---|---|
| 1 level | `/blog/cold-email-tips` | Posts, articles, standalone pages |
| 2 levels | `/blog/email-marketing/cold-email-tips` | The category URL is itself a page worth ranking |
| 3 levels | `/solutions/marketing/email-automation` | Product families, nested services |
| 4+ levels | `/a/b/c/d/page` | Avoid: dilutes crawl priority, confuses users |

If the category URL would not be a real, rankable page, do not create the directory. Flat is the default. Blogs under ~500 posts can use `/slug`; above that, category buckets help organisation.

## URL construction

- Lowercase only (`/Blog/Tips` and `/blog/tips` are different URLs).
- Hyphens as word separators, not underscores.
- No special characters (`%`, `&`, `#`, `?`) in the path; no IDs or parameters for primary content (`/blog/article?id=4827`).
- One trailing-slash convention, enforced with redirects.
- No dates in URLs unless the content is inherently dated (`/blog/2024/03/tips` ages badly; changing it later costs redirects).
- No redundant suffixes (`/pricing`, not `/pricing-page`); stop words are fine unless the URL gets long.
- Primary keyword once, readable. The keyword in the URL is a minor signal; never trade readability for it.
- Length: URL length is not a ranking factor and Google sets no limit. Keep URLs short, readable and descriptive; treat roughly 100+ characters as a readability heuristic to flag as WARN/low priority, never as a failure.
- A URL should tell the user where they are before they click. Decide it once: later changes need redirects and lose signals.

## Structure by site type

| Site type | Pattern | Notes |
|---|---|---|
| SaaS / B2B | `/features/[feature]`, `/solutions/[use-case or industry]`, `/integrations/[tool]`, `/pricing`, `/customers/[name]`, `/blog/[slug]`, `/docs/[topic]` | Feature, solution and integration pages must be real landing pages with unique content, not nav labels; use-case pages capture bottom-funnel queries; pick one home for blog content (`/blog`, not a mix of `/resources`, `/learn`) |
| Blog / content | `/[category]/[slug]`, optional `/guides/[slug]`, `/author/[slug]` | Author pages as real pages support experience and authorship signals; tag archives create thin duplicates at scale: noindex them or give them real content |
| E-commerce | `/collections/[category]/[subcategory]`, `/products/[slug]`, `/brands/[brand]` | Keep category nesting to 2 levels; size/colour variants canonical to the base product URL; filter and sort parameters canonicalised or blocked; category pages need editorial content, not only a product grid; discontinued products: 301 to the closest alternative, or 410 with a helpful page when there is none |
| Local single location | `/services/[service]`, `/areas-served/[city]` | Area pages need genuinely local content, not a city-name swap |
| Local multi-location | `/locations/[city]`, `/locations/[city]/[service]` | Subdirectories over per-city subdomains unless locations are independently operated |

## Navigation zones

| Zone | Purpose | Link-equity role |
|---|---|---|
| Primary nav | Core sections, 5-8 items | Passes importance to top-level pages |
| Secondary nav | Sub-sections within a section | Passes importance within a silo |
| Breadcrumbs | Current location | Upward links from deep pages to categories and hubs |
| Footer | Utility and key service pages | Sitewide; low specificity, keep to high-value pages (about 10-15) |
| Contextual (in-content, related, next step) | Reader's next question | Strongest topical signal |
| Sidebar | Related content, category list | Medium, only if in the main flow |

Primary nav rules:
- Each item links to a page meant to rank; a label like "Resources" needs a real landing page behind it.
- Dropdown children may be crawled less reliably: the parent item must be a clickable link.
- Do not spend nav slots on utility pages (contact, privacy); they belong in the footer.
- Validate groupings with a card sort or tree test when user mental models are unknown.
- Breadcrumbs on every non-home page, every segment a real link, format `Home > Category > Subcategory > Page`, matching the URL hierarchy.
- Homepage links to the key hubs and priority pages, not to every post; each hub distributes downward.

## Additional linking patterns

| Pattern | Use when | Rules |
|---|---|---|
| Linear | Courses, multi-part guides, docs | Each page links next and previous; an index page links all parts; the summary links back to key sections |
| Conversion funnel | SaaS, lead generation | Every post links to at least one relevant feature or solution page; case studies link to the relevant feature and pricing; pricing links to FAQ and demo or trial. Money pages usually have few inbound links beyond the nav; content pages are where link volume sits, so route it |
| Star | Homepage and top hubs with many external links | Link only to 5-8 priority pages or category hubs, so importance concentrates and funnels down |

## Redirect map for a URL restructure

Redirect rules, migration checks and per-URL validation live in `technical-seo` (1:1 mapping, one-hop server-side 301, internal links updated to final URLs, post-launch 404 monitoring). Restructure-specific points:

1. List every indexed URL (search-console export, crawl, sitemap) and every URL with external links or organic traffic.
2. Map old to new for every URL with links or traffic; prioritise by external links, then traffic, then the rest (still redirect, lower urgency).
3. No JS or meta-refresh redirects for a permanent move.

## Common structural mistakes

| Mistake | Fix |
|---|---|
| Duplicate paths for one topic (`/blog/seo` and `/resources/seo`) | Merge or canonicalise |
| Deep nesting | Flatten; remove directories that are not real pages |
| Footer linking to hundreds of posts | Footer links only to high-value pages |
| Hub or category pages with thin or no content | Write a real pillar page |
| Sitemap contains noindex pages | Sitemap lists only pages meant to be indexed |
| Parameter URLs (`?sort=&filter=`) creating duplicates | Canonicalise or block |
