---
name: search-performance-monitoring
description: Interpret search-console-style and rank-tracking data to diagnose organic performance. Use when comparing periods, investigating ranking or click drops, finding content decay, keyword cannibalization, brand vs non-brand mix, low-CTR opportunities, new queries, indexing/coverage problems, or setting up rank tracking, alerts and reports.
---

# Search Performance Monitoring and Diagnostics

Method for turning search-console exports and rank-tracker data into decisions. Vendor-neutral: the same logic applies to any export with query, page, clicks, impressions, CTR, position and date.

## Core rules (apply before any analysis)

1. **Same-length, aligned windows.** Compare equal-length periods. Default: last 28 days vs the prior 28 days (MoM-style). YoY: shift both windows back one year. 28 days = four full weekly cycles, so weekday mix is identical. Make the window length explicit (a "90-day" window is 90 days, not 93).
2. **Respect data lag.** Search-console data lags about 3 days. End windows at today minus 3 days; never compare a partial recent day against a full day.
3. **Aggregate correctly.** CTR = total clicks / total impressions, never the mean of row CTRs. Average position must be impression-weighted. Stored CTR is often a decimal (0.0523); display as 5.23%.
4. **Use property-level totals for headline numbers.** Summing the top-N rows understates totals (row limits, and anonymized queries appear in totals but not in query rows). Query-level sums are always a partial view.
5. **Top-N rows are a biased sample.** If you pull only the top N rows per window, a query that fell out of the top N in the earlier window looks "new", and one that fell out now looks "lost". Treat zero-previous and zero-current results in the tail as unverified until you re-query that specific query or page with a filter.
6. **Establish the baseline first.** Rank and traffic fluctuate. Know normal variation (and seasonality, via YoY) before declaring a drop. Single-day moves of 1-2 positions are noise.
7. **Hypotheses, not facts.** Label causes as hypotheses until confirmed with a second signal (technical check, SERP inspection, competitor change log, update announcements).
8. **Separate segments before concluding.** Split by brand vs non-brand, device, country, page group, and search appearance. Averages hide the pattern; a site-wide "drop" is often one segment.
9. **Clicks, impressions, CTR and position move for different reasons.** Diagnose using the pair, not clicks alone (see matrix below).

## Diagnostic matrix: which metric moved?

| Clicks | Impressions | Position | CTR | Likely cause | First action |
|---|---|---|---|---|---|
| down | down | down | flat | Lost rankings (competitor, update, content staleness) | Inspect SERP for top queries; compare competitor content |
| down | down | flat | flat | Demand drop (seasonality), or indexing/technical loss | Check YoY seasonality; check indexing and crawl status |
| down | flat | flat | down | Snippet/SERP-layout problem (new SERP feature, AI answer, weaker title) | Inspect SERP; rewrite title/description; check feature loss |
| down | flat/up | improved | down | Intent shift or new SERP features above you | Re-check query-to-page intent match |
| up | up | flat | flat | Demand growth or broader query coverage | Confirm via YoY; double down on topic |
| flat | up | down | down | Ranking for more, lower-value queries (dilution) | Segment by query; not a loss |

## Workflow by question

| Question | Method | Detail |
|---|---|---|
| What changed vs last period? | Page x query comparison, top 10 gainers and losers by click delta | references/search-console-analysis.md |
| Why did traffic drop? | Triage tree: tech/indexing, site-wide vs page vs query, update timing, SERP | references/drop-diagnosis.md |
| Which pages are decaying? | Both clicks and impressions down over two 90-day windows, severity bands | references/search-console-analysis.md |
| Do pages compete for a query? | Query x page rows, 2+ pages per query, winner/loser logic | references/search-console-analysis.md |
| How dependent are we on brand? | Confirmed brand terms, branded click share, thresholds | references/search-console-analysis.md |
| Where are cheap CTR wins? | High impressions, CTR below position-expected baseline | references/search-console-analysis.md |
| What queries are new? | New-clicks vs new-ranking, emerging topic clusters | references/search-console-analysis.md |
| Is it an indexing problem? | Coverage state to fix mapping, URL-level inspection | references/indexing-diagnostics.md |
| How to set up tracking, alerts, reports? | Keyword set, tiers, cadence, thresholds, data quality | references/rank-tracking.md |

## Period comparison essentials

- Delta = current - previous. Change % = (current - previous) / previous x 100. Undefined when previous = 0; report as "new".
- Run by page and by query, plus the aggregate. Sort gainers by click delta descending, losers ascending; show top 10 each (top 25 for a drop investigation).
- Check that the aggregate move is explained: sum of top-loser deltas vs total delta. If top losers explain little, the loss is a diffuse long tail or a demand/tracking issue, not a few broken pages.
- Always anchor with a YoY view for seasonal sites; MoM alone mistakes seasonality for decay.

## Drops (fast version)

1. Confirm it is real: window aligned, lag handled, compare YoY, check tracking/analytics changes and site deploys/migrations on the drop date.
2. Keep rows with negative click change; sort by absolute loss. Flag CRITICAL when clicks fell more than 50%.
3. Scope it: all pages (site-wide: technical fault or algorithm update), one directory/template (template or release change), one URL (page-level fault: noindex, 404, canonical, slow), one query (SERP-specific).
4. Check the date against known search-engine update windows and the site's own change log.
5. Full triage in references/drop-diagnosis.md.

## Content decay

A page is decaying only when **clicks declined AND impressions declined** between two equal 90-day windows. Lost clicks with steady impressions is a CTR, SERP-layout or seasonal issue, not decay.

Severity by click loss % (absolute): above 50 CRITICAL; 30 to 50 inclusive HIGH; 10 to under 30 MEDIUM (boundaries exclusive on the lower tier so bands do not overlap).

| Position change | Interpretation | Action |
|---|---|---|
| fell by more than 5 | Rankings lost | Review competing content; rewrite or expand |
| fell 1-5 | Gradual slippage | Refresh content, update facts, add internal links |
| flat, impressions fell | Demand drop or indexing/technical | Check seasonality, index status, technical health |
| improved, clicks fell | Intent shift or SERP features | Re-check query-to-page match and SERP |

## Cannibalization

Detect from query x page rows: a query is cannibalized when 2+ distinct pages receive impressions/clicks for it. Winner = most clicks for that query; losers = others. Sort cannibalized queries by total impressions. Estimated recoverable clicks = clicks on losing pages (an upper bound, not a forecast).

| Situation | Action |
|---|---|
| Winner clearly ranks better | Consolidate losers into winner (301 redirect, or canonical if the page must remain) |
| Positions within about 3 of each other | Merge content into one stronger page; add canonical signals and internal links to the winner |
| Pages serve distinct subtopics/intents | Differentiate titles and content; link hierarchically (broad page to specific pages) |

Caveats: a handful of impressions across two pages is noise; require meaningful impressions on each page. Two pages ranking for one query (for example a homepage and a topic page) is not harmful when both rank well (e.g. positions 1 and 2). Flip-flopping (the ranking URL alternating over time) is the strongest signal.

## Brand vs non-brand

Brand terms must be confirmed by a human; never guess. Suggest a starter list from the domain (strip scheme, www, subdomain, TLD; handle hyphens), then add product names, misspellings and brand+product compounds. Match with contains/regex, case-insensitive.

Branded share = branded clicks / total clicks.

| Branded share | Reading |
|---|---|
| above 70% | Dependency risk: organic reach rests on brand demand; invest in non-brand content |
| 40-70% | Balanced |
| 10-40% | Non-brand dominant, good reach beyond brand |
| below 10% | Low brand awareness; consider brand-building content and PR |

Analyze growth from non-brand clicks only when judging SEO effort; branded traffic tracks demand created elsewhere. Report top 10 branded and top 10 non-brand queries by clicks. Sudden branded decline usually signals offline/marketing/demand change or a competitor bidding or ranking on your brand, not an SEO fault.

## CTR opportunities

Candidate filter: at least 100 impressions (raise for large sites), average position 20 or better, CTR below the expected CTR for that position. Prefer a **position-relative baseline** over a flat cutoff: compute your own median CTR per position bucket (1, 2, 3, 4-5, 6-10, 11-20) from non-brand queries, then flag queries well below it (for example under half of the bucket median). A flat 5% cutoff misflags position 2 (underperforming at 5%) and position 15 (5% is high).

| Position | Condition | Action |
|---|---|---|
| 1-3 | CTR clearly below bucket baseline | Check for SERP features pushing you down (snippet, AI answer, ads, video); review snippet and intent match |
| 4-10 | CTR low | Rewrite title and meta description around the query; add specificity and a reason to click |
| 4-10 | CTR moderate | A/B test title variants (change one element at a time; allow weeks) |
| 11-20 | Any | Expand/deepen content, strengthen internal links, to reach the top 10 |

Sort by impressions descending: expected click gain = impressions x (baseline CTR - actual CTR). Exclude branded queries (branded CTR is naturally high and distorts the baseline).

## New keywords

Compare query rows across the two windows and keep the two groups **separate**:
- **New clicks**: previous clicks = 0, current clicks > 0 (real traffic source). Sort by current clicks.
- **New ranking**: previous impressions = 0, current impressions > 0 and no clicks yet (visibility only, not traffic).

If 3+ new queries share a root term or topic, report an emerging topic: a content opportunity (dedicated page or cluster). Verify "new" against row-limit bias (core rule 5) before acting.

## Rank tracking, condensed

- Baseline 2-4 weeks with no alerts before setting thresholds.
- Track mobile and desktop separately; set location to where the audience is.
- Tier keywords (revenue, growth, monitor); alert tighter on higher tiers.
- Read weekly trends, not daily noise; segment averages by intent, topic, priority.
- Position alone misses SERP features: a #1 with no feature can lose clicks to a #4 holding the snippet.
- Validate tracker data against search-console average position monthly; small gaps of 1-2 positions are normal.
- Full setup, tiers, thresholds, cadence and reporting: references/rank-tracking.md.

## Position and click value

Click loss rises steeply near the page-1 boundary: losing a position at #1-#3 costs a large share of clicks, and the #10 to #11 move (page 1 to page 2) costs more than #20 to #30. Treat any quoted loss percentages as rough planning ranges, not constants; derive your own curve from your impressions/clicks by position.

## Indexing (condensed)

Map coverage state to fix: robots-blocked (check robots.txt), noindex (remove if page should be indexed), redirect (confirm target indexes), server error/fetch failure (check status codes; 5xx is a server problem), duplicate without user-selected canonical (declare a canonical), 404 (fix or redirect). Inspect URLs from the sitemap or user-supplied lists, not "lowest-impression pages". Details: references/indexing-diagnostics.md.

## Reporting rules

- Every number carries its source and collection date; mark automated vs user-provided.
- Show executive summary (trend: improving/stable/declining), wins, concerns, opportunities, then detail and recommendations (immediate / this month / later).
- Change table columns: item, previous, current, change, estimated impact, possible cause (as hypothesis).
- Truncate long URLs in tables (about 60 characters) but keep a full-URL appendix for action items.
- State caps and limits hit (row limits, inspection quotas) so readers know what was not covered.

## Pitfalls

- Declaring decay from clicks alone; declaring a drop without YoY.
- Mean-of-CTRs and unweighted position averages.
- Treating a position change on a query with tiny impressions as meaningful.
- Reading top-N truncation artifacts as new/lost queries.
- Acting on average position without segmenting by query (one high-volume query moving dominates).
- Comparing windows with different weekday mix, holidays, or tracking changes.
- Over-tracking: too many keywords dilutes focus; too-frequent checks create noise.

## Related skills

Technical causes and fixes (robots, noindex, canonicals, redirects, rendering): `technical-seo`. Scored site audit: `seo-strategy-and-audit`. AI-answer citation monitoring: `generative-engine-optimization`. Keyword discovery and SERP analysis: `keyword-research-serp-analysis`.

## References

| File | Use when |
|---|---|
| references/search-console-analysis.md | Exact recipes: comparison math, drops, decay, cannibalization, brand split, opportunities, new queries, date math |
| references/drop-diagnosis.md | A traffic or ranking drop needs root-cause triage |
| references/indexing-diagnostics.md | Coverage/indexing status needs interpretation and fixes |
| references/rank-tracking.md | Setting up or auditing rank tracking, alerts, cadence, reports, tool migration |
