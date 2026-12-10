# Quality control and indexation

## Thin-content audit

Run on a sample, then on the full set before each expansion.

1. Standalone test: would the page be worth publishing if no similar pages existed?
2. Uniqueness: unique % = (words unique to this page / total words) x 100, against all other pages in the set; exclude header/footer/navigation, include template boilerplate. Review below ~40%; treat over ~60% shared boilerplate as high risk.
3. Pairwise near-duplicate check: compare pages two at a time (shingles or token overlap); cluster pages above your chosen similarity bar and merge, differentiate or noindex them. Choose the bar from review of real samples; the numbers here are heuristics, not search-engine rules.
4. Data-level check: records with too few unique attributes, duplicate or near-duplicate records (over ~80% field overlap), stale records.
5. Value check against the playbook's minimum (see `playbooks.md`).
6. Intent check: does the page answer the query and offer a next step?

Heuristic gates: 100+ unreviewed pages require a content audit; 500+ pages without written justification are a hard stop pending approval plus a thin-content audit; word count under ~300 prompts review (never pad to reach a count).

## What to do with failing pages

| Situation | Action |
|---|---|
| Fixable with more data | Hold back (do not publish) until data is added |
| Too little data per record | Consolidate into an aggregated page (e.g. region instead of small towns) |
| Duplicates a hand-written page | Hand-written page stays canonical |
| Useful for users but not for search | Publish with noindex, exclude from sitemap |
| No demand and no value | Do not generate |

## Canonicals

- Self-referencing canonical on every programmatic page.
- Sort/filter/parameter variants canonical to the base URL.
- Overlap with a manual page: manual page is canonical.
- No cross-domain canonical unless intentionally syndicating.
- Canonical, sitemap entry and internal links must all agree on the same URL form (protocol, host, trailing slash).

## Sitemaps

- One sitemap per page type, listed in a sitemap index, so indexation can be compared with intended count per type.
- `lastmod` reflects when the page data actually changed, not when the page was regenerated; inflating it trains crawlers to ignore it.
- Leave noindexed, thin and held-back pages out; regenerate when records are added or removed.
- Generic sitemap rules (file limits, 200/canonical-only URLs, robots.txt reference, validation): `technical-seo`.

## Pagination and facets

- Paginated lists: each page self-canonical, crawlable `<a href>` links between pages. Canonicalising everything to page 1 drops deep items from indexing. rel=next/prev is no longer used as an indexing signal.
- Faceted/filtered views: noindex or canonical to the base category unless a facet has real search demand and unique content, in which case give it a clean URL and treat it as its own page.
- Block infinite combinations (calendar, sort, session parameters) from being crawlable; robots.txt is for crawl control only, noindex (on crawlable pages) for index control (details: `technical-seo`).

## Crawl budget and index bloat

- Prioritise high-volume patterns for early indexing (link them from prominent hubs, list them first in sitemaps).
- Above ~10,000 programmatic pages, review crawl stats in Search Console regularly.
- Monthly: indexed count vs intended count per page type. Large gaps ("discovered/crawled, not indexed") are a quality signal for that pattern, not a technical problem to force through.

## Rollout

1. Publish a pilot of ~50-100 pages for the highest-demand combinations.
2. Human-review a 5-10% sample before publishing.
3. Monitor indexation, impressions, rankings for 2-4 weeks.
4. Expand only if the pilot indexes and ranks; otherwise fix the template or data first.
5. Re-audit after each batch. Avoid publishing 500+ pages at once without review.

## Risk reference

Safer at scale: integration pages with real setup detail; tool pages with usable output; glossary entries of 200+ words with examples; product pages with unique specs/data; data pages with unique statistics or analysis per record.

Penalty risk: city-name swaps; "best [tool] for [industry]" without industry-specific value; "[competitor] alternative" without real comparison data; unreviewed AI-generated pages; heavy shared boilerplate; doorway pages that only funnel to the main site. Relevant policies: scaled content abuse (March 2024) and site reputation abuse (2024).

## Monitoring (post-launch)

Group all metrics by page pattern: indexation rate, impressions, rankings, traffic, engagement, conversions. Alert on: thin-content or quality warnings, pattern-level ranking drops, manual actions, crawl errors, sudden indexed-count drops. Refresh data on its stated cadence; stale pages (prices, regulations, product features) are removed or updated.
