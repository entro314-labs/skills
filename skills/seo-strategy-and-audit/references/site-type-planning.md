# Planning by Site Type

## Planning process
1. Discovery: business type, audience, competitors, goals, budget, constraints, KPIs.
2. Competitive analysis of the top 5 competitors: content, schema, technical setup, E-E-A-T signals, keyword gaps.
3. Architecture: URL hierarchy, content pillars, internal linking, sitemap, user journeys.
4. Content strategy: gaps, page types and counts, cadence, E-E-A-T plan, calendar.
5. Technical foundation: hosting, schema per page type, CWV baseline, AI readiness, mobile.
6. Roadmap in priority order.

## Roadmap phases (ordered by dependency, not by dates)
1. Foundation: technical setup, core pages, essential schema, analytics and Search Console.
2. Expansion: primary content, blog launch, internal linking, local setup.
3. Scale: advanced content, link outreach, AI-search work, performance.
4. Authority: thought leadership, PR, advanced schema, ongoing optimization.

## Detecting site type
| Type | Signals |
|---|---|
| SaaS | pricing page, /features, /integrations, /docs, "free trial" |
| Local service | phone, address, service area, map embed |
| E-commerce | /products, /collections, cart, Product schema |
| Publisher | /blog, Article schema, author pages, dates |
| Agency | case studies, portfolio, client logos |

## Generic architecture
```
/                     home
/products | /services (with children)
/solutions
/about                team, history, values
/resources            blog, guides, FAQ, glossary
/contact
/support
/legal                privacy, terms
```
Page-type schema: home Organization + WebSite; about AboutPage; contact ContactPage; blog Article/BlogPosting; product Product; service Service. Fields, templates and validation: `structured-data-schema`. URL patterns, depth and navigation zones per site type: `links-and-authority`.

## SaaS
```
/product       features, integrations, security
/solutions     by industry, by use case
/pricing
/customers     case studies, testimonials
/resources     blog, guides, webinars, templates, glossary
/docs
/company
/compare       vs and alternatives
```
Priority order: homepage, features overview, pricing, key integrations, top 3-5 use-case pages; then feature pages, industry pages, case studies, comparison pages. Content funnel: `content-planning.md`; comparison pages: `seo-content-writing`.

## Local service
Business profile and NAP first, service pages per service, location pages with real local content, reviews, LocalBusiness schema. See `local-international-seo`.

## E-commerce
Category pages are the main ranking assets: unique intro copy, links to all children, filters and facets controlled via canonical/robots; unique product descriptions and specs; Product schema with real offers; manage out-of-stock and discontinued products (keep, redirect to successor, or 410). Parameter and faceted URLs need explicit crawl control.

## Publisher
Author pages with credentials, Article schema, visible dates and update history, topic hubs, archive/pagination crawlability, review cadence by content type.

## KPIs
Set the KPI table during discovery and fill the baseline before work starts; table shape and cadence: `measurement.md`.
