# Search-console analysis recipes

Inputs: rows with dimensions (query, page, date, country, device) and metrics (clicks, impressions, CTR, position). Recipes below are tool-agnostic.

## Data conventions

| Item | Rule |
|---|---|
| Lag | About 3 days; end windows at today minus 3 |
| Default window | 28 days current vs the 28 days immediately before |
| Decay window | 90 days vs preceding 90 days (end of previous = start of current minus 1 day) |
| YoY | Shift both windows back one year |
| CTR | Sum(clicks) / Sum(impressions); display x100 |
| Position | Impression-weighted mean; it is the site's topmost position per impression, so it is not the rank of one page |
| Totals | Take from a no-dimension (property-level) query; query/page rows omit anonymized queries and row-limit tails |
| Retention | Search-console history is limited (about 16 months); export regularly if long baselines matter |
| Row limits | Pull as many rows as the interface allows; paginate. Record the row count so truncation is visible |

Portable date math (windows ending today minus 3):

```sh
# GNU/Linux
end=$(date -d '3 days ago' +%F); start=$(date -d '30 days ago' +%F)   # 28-day window: end-27 .. end
# BSD/macOS
end=$(date -v-3d +%F); start=$(date -v-30d +%F)
```

A 28-day window ending on `end` starts at end minus 27 days; the previous window ends the day before that start. Compute both from one anchor so they cannot overlap or gap.

## Period comparison

1. Define current and previous windows (same length).
2. Aggregate each by page and by query; join on the key; missing side = 0.
3. Delta = current - previous; Change % = delta / previous x 100 (n/a if previous = 0, label "new").
4. Gainers: click delta descending, top 10. Losers: ascending, top 10.
5. Also report aggregate clicks, impressions, CTR, position with deltas. Direction markers: up, down, unchanged.
6. Sanity check: do the top losers sum to a meaningful share of the total loss?

## Drops

- Rows with negative click delta; sort by largest absolute loss; show top 25 pages and top 25 queries.
- CRITICAL: click loss greater than 50% (apply a minimum previous-click floor, for example 10+, so tiny pages do not flood the list).
- Cross-check each top page: impressions and position (see decision matrix in SKILL.md), then follow drop-diagnosis.md.
- A query-level drop with an unchanged page-level total means traffic shifted between queries, not lost.

## Content decay

1. Two 90-day windows by page.
2. Keep pages where clicks declined AND impressions declined. If impressions data is missing, say the test was weakened; do not substitute a different test silently.
3. Sort by click change % (most negative first).
4. Severity on absolute click loss %: above 50 CRITICAL; 30 to 50 inclusive HIGH; 10 up to 30 MEDIUM.
5. Action by position change: fell more than 5, review competitors; fell 1-5, refresh content; flat with impressions down, check indexing/technical and seasonality; improved with clicks down, re-check intent and SERP features.
6. Compare with the same period last year for seasonal topics before labelling decay.
7. Prioritize pages by prior clicks x loss %, since a high-traffic page with MEDIUM decay can outweigh a CRITICAL low-traffic one.

## Cannibalization

1. Pull query x page rows (up to the row limit; use 28 to 90 days).
2. Group by query; keep queries with 2+ distinct pages (apply an impression floor on each page).
3. Winner = most clicks (break ties by position); losers = the rest.
4. Sort by total impressions descending.
5. Estimated lost clicks = clicks on losing pages (upper bound).
6. Recommendation:
   - winner clearly better: 301 redirect or canonical losers to winner;
   - positions within about 3: merge content, add canonical signals and internal links to the winner;
   - distinct subtopics: sharpen titles/headings, link broad-to-specific.
7. Verify by viewing the live SERP before redirecting; confirm the losing page has no unique value (links, other ranking queries) first.

## Brand vs non-brand

1. Confirm brand terms with the owner. Starter suggestion: domain without scheme, www, subdomains, TLD (hyphens removed and kept as variants).
2. Add product names, misspellings, brand+product compounds.
3. Classify each query: branded if it contains any term (case-insensitive).
4. Branded share = branded clicks / total clicks. Reading thresholds: above 70% dependency risk; 40-70% balanced; 10-40% non-brand dominant; below 10% brand-awareness opportunity.
5. Report top 10 each by clicks. Track non-brand clicks and impressions trend separately; branded CTR should be high (and a low branded CTR suggests a competitor or sitelink/knowledge-panel problem).

## CTR opportunities

1. Filter: impressions at least 100 (scale with site size), position 20 or better, exclude branded.
2. Compute CTR baseline per position bucket from your own data (median by bucket); flag CTR well under the bucket baseline.
3. Sort by impressions (or by expected gain = impressions x (baseline - actual CTR)).
4. Actions by position bucket: see SKILL.md. Position 1-3 with low CTR: look for SERP features (snippet, answer boxes, ads) and snippet mismatch. Position 4-10: rewrite title/description, then test variants. Position 11-20: expand content and internal links.
5. Measure after changes with a same-length window and the same filters, allowing for recrawl delay (weeks).

## New keywords

- New clicks: previous clicks = 0 and current clicks > 0. Sort by current clicks.
- New ranking: previous impressions = 0 and current impressions > 0 and current clicks = 0. Report separately.
- Emerging topic: 3+ new queries sharing a root word or topic; propose a dedicated page or cluster.
- Before acting, re-query a few "new" queries over a longer previous window to rule out top-N truncation.

## Overview

Headline numbers: clicks, impressions, CTR (clicks/impressions), impression-weighted position, from property-level totals; trend vs previous equal window. Then top pages and queries as supporting tables, labelled as partial views.
