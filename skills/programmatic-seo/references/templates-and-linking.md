# Templates, URLs and internal linking

## Page template (example: locations playbook)

```
Title:   [Service] in [City] (year) | [Brand]
H1:      [Service] in [City]: [data-driven hook, e.g. price range]
Intro:   data-driven paragraph (population, demand, typical price) - not a swapped sentence
Section: Why [City] matters for [service]     (city stats)
Section: Top providers / options              (local_providers; omit if none)
Section: Pricing and cost data                (service.typical_pricing, local_data.average_prices)
Section: Regulations / local considerations   (omit if no data)
Section: FAQ with local answers
Block:   Related pages (same service nearby cities; same city other services)
Schema:  BreadcrumbList; FAQPage only if visible FAQ; other types matching the real content
```

Add the year only for content you actually refresh each year.

## Location data schema

```
city:            name, population, relevant_stats
service:         name, description, typical_pricing
local_providers: name, rating, reviews_count, specialty
local_data:      regulations, average_prices, market_size
```

## Template rules

- Every dynamic section must add information. A section that only restates the keyword with a different variable fails.
- Conditional rendering: if a field is empty, omit the section; never render blank or placeholder text.
- Vary structure when data varies (e.g. order sections by which data is richest) so pages are not identical beyond swapped values.
- Include per-page original analysis or user-generated content (reviews, usage stats, computed rankings) where possible.
- Unique title and meta description per page; unique variable first in the title; one H1; correct heading order.
- Schema templated per page type and valid; only mark up content visible on the page.
- Fast, indexable server-rendered HTML; no content hidden behind JavaScript-only rendering that crawlers may not execute.

## URL rules

- Subfolders by default; one pattern per page type.
- Lowercase, hyphenated slugs generated from data; slug collisions fail the build.
- Short and readable (no Google limit, not a ranking factor; flag roughly 100+ characters as WARN/low priority, never a failure); no query parameters for primary content; consistent trailing slash.
- Symmetric patterns have one canonical ordering (alphabetical or by popularity).
- URL hierarchy mirrors the breadcrumb and the hub structure (`/best/[category]/`, `/compare/...`).

## Internal linking automation

- Hub pages per page type (and per category/city) link to all their children with descriptive anchors; paginate large hubs with crawlable links.
- Related-pages block: select 3-5 pages by shared data attributes (same category, same city, same feature), not random. Rank by demand or conversion value when ties.
- Cross-playbook links where a real relationship exists (a location page to its glossary term; an integration page to the comparison).
- Breadcrumbs generated from the URL hierarchy with BreadcrumbList markup.
- Every page reachable within a few clicks from the main site; run an orphan check (sitemap URLs minus crawled-link URLs).
- Anchor text: varied, descriptive, derived from page title or entity name; avoid identical exact-match anchors on all links.
- Link from existing high-authority pages (home, product, blog) into the hubs so authority flows down.
