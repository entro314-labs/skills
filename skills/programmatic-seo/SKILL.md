---
name: programmatic-seo
description: Plan, build and quality-control template-driven SEO pages at scale (locations, comparisons, integrations, glossary, directories, conversions, personas). Covers opportunity assessment, data defensibility, playbook choice, page templates, URL patterns, internal linking, canonicals, sitemaps, thin-content gates and index-bloat control. Use for "programmatic SEO", "pages at scale", "template pages", or auditing generated pages.
---

# Programmatic SEO

Programmatic SEO generates many pages from a template plus a structured dataset, each targeting a repeating search pattern ("[service] in [city]", "[A] vs [B]"). It works only when every page carries information the visitor cannot get from the sibling pages. The template is cheap; the data is the asset. Default stance: fewer, better pages, rolled out in batches.

## 1. Assess before building

Establish, in this order, and output an opportunity analysis (estimated page count, aggregate volume, data-source feasibility, difficulty) before designing anything:

1. Product/service, audience and the conversion goal of the pages.
2. The repeating search pattern and its variables; the count of possible combinations.
3. Aggregate search volume and head vs long-tail distribution; seasonality; trend direction.
4. Competitive check: who ranks, what their pages contain, their authority, whether you can realistically beat them.
5. Data source: what populates every field, where it comes from, how often it updates.

Drop combinations with no demand. Over-generation (pages with no search demand) dilutes crawl budget and site quality signals.

## 2. Data defensibility decides viability

Strongest to weakest: proprietary (you created it) > product-derived (from your users) > user-generated > licensed (exclusive) > public.

- Public or scraped data has the highest thin-content risk: competitors can publish the same pages. Say so explicitly in any plan, and plan an original layer (analysis, aggregation, computed stats, UGC) on top.
- Per page type, write a field map: field, source (first-party / scraped / licensed / public), refresh cadence.
- Data quality gates before generation: enough unique attributes per record to yield distinct content; flag duplicate or near-duplicate records (over ~80% field overlap) and merge them; check freshness (stale data becomes stale pages); handle missing fields by omitting the section, never by rendering blanks.

## 3. Choose the playbook

| If you have | Consider |
|---|---|
| Proprietary data | Stats, Directory, Profiles |
| Product with integrations | Integrations |
| Design/creative product | Templates, Examples |
| Multi-segment audience | Personas |
| Local presence | Locations |
| Tool or utility | Conversions |
| Content/expertise | Glossary, Curation |
| International potential | Translations |
| Competitor landscape | Comparisons |

Layering (Locations + Personas, Curation + Locations, Integrations + Personas, Glossary + Translations) multiplies pages fast; layer only when each combination has distinct data. Query patterns, URL patterns and minimum value per page for all 12 playbooks: `references/playbooks.md`.

## 4. Template design

- Each page must read as a standalone resource. Test: would this page be worth publishing if no similar pages existed?
- Skeleton: H1 with the keyword; data-driven intro (not a swapped sentence); sections built from data; FAQ with page-specific answers; related-pages block.
- Conditional blocks: render a section only if its data exists.
- No mad-libs text. Dynamic sections must add information, not keyword variants. A city-name swap in otherwise identical text is the canonical failure.
- Add per-page original analysis or user-generated content where possible.
- Title, meta description, H1 and schema are templated per page type, with the unique variable first; each combination yields a unique title and description.
- Pages need a conversion path and must serve users, not only crawlers. A page that only funnels to the main site with no unique content is a doorway page.

Detail and full page template: `references/templates-and-linking.md`.

## 5. URL structure

- Subfolders by default (`/templates/[type]/`), subdomains only for a reason. Google accepts both; subfolders simply consolidate signals and are simpler to operate.
- One consistent pattern per page type; lowercase, hyphenated slugs derived from data; slug uniqueness enforced at generation; short and readable (URL length is not a ranking factor and Google sets no limit; roughly 100+ characters is a WARN/low-priority readability flag, never a failure); no query parameters for primary content; follow the site's trailing-slash convention.
- Decide canonical ordering for symmetric patterns (`a-vs-b` only, never both `a-vs-b` and `b-vs-a`).

## 6. Internal linking (automate by data attributes)

- Hub and spoke: category hub links to its pages; spokes link to related spokes sharing an attribute (same category, city, feature). 3-5 related links per page.
- Every page reachable from the main site; no orphans; breadcrumbs with BreadcrumbList markup generated from the URL hierarchy.
- Varied, descriptive anchor text; do not repeat exact-match keywords.
- Prioritise linking to pages with the highest demand and conversion value.

## 7. Indexation controls

| Concern | Rule |
|---|---|
| Canonical | Self-referencing canonical on every page. Sort/filter/parameter variants canonical to base URL. If a programmatic page overlaps a hand-written page, the hand-written page is canonical. No cross-domain canonical unless deliberate. |
| Sitemap | Every indexable programmatic page, one sitemap per page type; `lastmod` = real data update time, not generation time; exclude noindexed and thin pages; regenerate as records are added or removed. File limits, index files and validation: `technical-seo`. |
| Thin pages | Noindex pages failing quality gates, or consolidate low-data records into aggregated pages. |
| Facets/filters | Noindex or canonical to base category; avoid infinite crawl traps. |
| Pagination | Self-referencing canonical per page with crawlable links; noindex deep pages only if they add no value. Do not canonicalise page 2+ to page 1 (it drops their items from indexing); rel=next/prev is no longer an indexing signal. |
| robots.txt | Crawl control only, never a substitute for noindex (see `technical-seo`). |
| Scale | Above ~10,000 pages, watch crawl stats in Search Console. Monthly: compare indexed count with intended count. |

## 8. Quality gates and rollout

Treat these as process heuristics, not search-engine rules:

| Metric | Threshold | Action |
|---|---|---|
| Pages published without content review | 100+ | Require content audit |
| Pages without written justification | 500+ | Hard stop: explicit approval plus thin-content audit |
| Unique content per page | under ~40% | Flag as thin |
| Word count | under ~300 | Review for sufficient value (words are a prompt, not a target) |
| Shared boilerplate | over ~60% of text | Treat as penalty risk |

Uniqueness % = words unique to the page / total words on the page x 100, measured against the other pages in the set, excluding shared header/footer/navigation, including template boilerplate. Use a pairwise check for near-duplicate detection and the 40% figure only as a review trigger.

Rollout: publish in batches of ~50-100; human-review a 5-10% sample first; monitor indexing and rankings for 2-4 weeks before expanding; avoid dumping 500+ pages at once without review.

Low risk at scale: integration pages with real setup detail; tool pages with usable output; glossary entries of 200+ words with examples; product pages with unique specs; data pages with unique statistics or analysis per record.

High risk: city-name swaps; "best [tool] for [industry]" with no industry-specific value; "[competitor] alternative" with no real comparison data; unreviewed AI-generated pages. Search engines enforce against scaled content abuse (policy since March 2024) and site reputation abuse (2024); mass-generated low-value pages are the target.

## 9. Common mistakes

- Variable substitution passed off as content.
- Keyword cannibalisation: several pages for one query; define one canonical target and a hierarchy.
- Generating pages with no demand.
- Stale or wrong data rendered as fact (comparisons, prices, regulations).
- No post-launch metrics.

## 10. Measure

Define metrics before launch. Track by page pattern (not only sitewide): indexation rate, impressions/rankings, traffic, engagement, conversions. Watch for thin-content warnings, pattern-level ranking drops, manual actions, crawl errors. Prune or merge underperforming patterns rather than adding more.

## References

| File | Use for |
|---|---|
| `references/playbooks.md` | 12 playbooks: query/URL patterns, minimum value per page, data needs, layering |
| `references/templates-and-linking.md` | Page template, location data schema, title/meta/schema templating, linking automation, URL rules |
| `references/quality-and-indexation.md` | Thin-content audit method, duplicate detection, canonical/sitemap/pagination detail, rollout and monitoring |
| `references/checklists.md` | Pre-launch and post-launch checklists, opportunity-analysis output format |
| `references/url-pattern-generation.md` | Generating and sanity-checking URL combinations from variable lists |
