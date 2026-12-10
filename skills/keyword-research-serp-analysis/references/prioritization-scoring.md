# Prioritization and Difficulty Scoring

## Priority score (triage)

Score each factor 1-5, higher is better for you. Weighted sum; weights total 100%, so the result is already on a 1-5 scale. Do not divide again (a division by 5 would put every score below the 1.0 tier floor).

| Factor | Weight | Scoring note |
|---|---|---|
| Business relevance | 30% | 5 = directly tied to the offer |
| Keyword difficulty | 25% | 5 = easy for your site (invert raw difficulty) |
| Search volume | 20% | scale relative to your niche |
| Intent match | 15% | 5 = intent maps to a page you can build and a conversion you want |
| Trend direction | 10% | 5 = growing, 3 = flat, 1 = declining |

| Weighted sum | Tier | Action |
|---|---|---|
| 4.0-5.0 | P0 | create now |
| 3.0-3.9 | P1 | next production cycle |
| 2.0-2.9 | P2 | add to calendar |
| 1.0-1.9 | P3 | monitor |

## Difficulty bands (rough internal 1-100 scale)

| Band | Meaning | Content response |
|---|---|---|
| 70-100 high | major brands, high-authority competitors, ads dominate | go long-tail |
| 40-69 medium | mix of authority and niche sites | needs original data or a unique angle |
| 1-39 low | few authoritative competitors, thin or outdated results, long-tail, emerging topics | win with comprehensive content |

These bands are not tied to any vendor's score. Do not compare numbers across tools. For a site-specific verdict use the SERP-based method in `serp-analysis-procedure.md`.

## Opportunity heuristic (ranking within one list only)

Opportunity = (Volume x Intent value) / Difficulty

Intent value: informational 1, navigational 1, commercial 2, transactional 3. These weights are an unsourced heuristic. Use the priority score for triage and this for ordering inside a tier; do not report it as a standard metric.

## Matrix shorthand

| Type | Profile |
|---|---|
| Quick win | low-medium volume, low difficulty, high intent |
| Growth | high volume, medium difficulty, high intent |
| Long-term | high volume, high difficulty |
| Research | low on all |

For a new site favor quick wins to build topical authority and links, then growth keywords.

## Seasonality

Publish 6-8 weeks before a calendar peak so the page is indexed and has aged before demand arrives. Plan budget-cycle keywords 2-3 months ahead. Check the trend curve for the previous 2-3 years before committing.

## Sanity checks

- A high-score keyword whose SERP shows the wrong format (shopping results for a blog post) is a false positive; lower it.
- A low-volume keyword with strong commercial intent and a weak SERP often beats a high-volume vague one.
- Re-score after the SERP check; initial scores are provisional.
