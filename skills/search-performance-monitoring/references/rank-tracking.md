# Rank tracking: setup, alerts, reporting

## Setup order

1. Add target domain (and subdomains).
2. Set location, device, search engine, language, update frequency.
3. Add 3-5 competitor domains.
4. Import keyword list.
5. Verify the first pull against manual incognito spot checks.

| Dimension | Guidance |
|---|---|
| Location | National = country; regional = state; local = city; multi-location or international = one project per location/country. Common error: tracking from one place when the audience is dispersed |
| Device | Track mobile and desktop separately; rankings differ |
| Frequency | Revenue and brand keywords daily; positions 21-50 two to three times weekly; 51-100 and long tail weekly; new experimental keywords daily for 30 days, then adjust |

## Keyword set size and mix

| Site size | Keywords |
|---|---|
| under 50 pages | 50-100 |
| 50-500 pages | 100-500 |
| 500+ pages | 500-2000+, weighted to revenue pages |

Suggested mix: brand 5-10%, primary commercial 15-25%, secondary commercial 15-25%, informational 20-30%, long-tail 15-25%, local 5-10% (if applicable). Scale to site; these are starting points.

Do not track: zero-volume keywords (unless strategic), keywords without a targeting page, very broad single words, misspellings (unless meaningful volume).

## Grouping

Dimensions: topic cluster, intent, funnel stage, product/service, content type, priority tier, page URL, competitor overlap. Hierarchy: business unit > topic cluster > intent > priority tier. Naming: `[Category] - [Intent]`, `[Product] / [Feature]`, `T1: [Topic]`.

## Alerts

Run 2-4 weeks with no alerts to learn normal variation. Typical normal ranges: single keyword +/-2-3 positions; average position +/-1-2; top-10 share +/-5%; top-3 share +/-3%. Alert on thresholds beyond the normal band:

| Tier | Alert when |
|---|---|
| Tier 1 revenue | Drop of 3+ positions, gain of 3+, competitor enters top 5 |
| Tier 2 growth | Drop of 5+, enters top 10, competitor overtakes you |
| Tier 3 monitor | Drop of 10+, enters top 20 |
| Brand | Any drop from #1; a competitor ranking for brand terms |
| Aggregate | Top-10 share down more than 10%; top-3 share down more than 5% |

Delivery: Tier 1 critical immediately; significant changes in a daily digest; weekly summary on a fixed day; monthly report on the 1st. Use the threshold to trigger and the normal band only to describe noise.

## Reporting cadence

| Cadence | Contents |
|---|---|
| Daily (1-2 min) | Biggest movers, alerts fired, competitor moves |
| Weekly (5-10 min) | Distribution change, top 5 gains/losses, SERP-feature wins/losses, AI-answer citation changes, WoW trend |
| Monthly (15-30 min) | Full distribution, MoM trend, share of voice, SERP-feature ownership, performance by keyword group, next-month recommendations |
| Quarterly (30-60 min) | QoQ trend, progress vs goals, competitive shifts, strategic opportunities, resourcing |

AI-answer citation sampling method: `generative-engine-optimization`.

Report structure: executive summary (trend, metrics vs last period), wins, concerns, opportunities, detail, recommendations (immediate / this month / later), next report date. Count keywords within +/-3 positions as stable. Change table: keyword, old rank, new rank, change, estimated traffic impact, possible cause (hypothesis). Share-of-voice table: domain, keywords ranked, average position, visibility %; add per-keyword head-to-head with winner.

## Visibility score reading

Visibility combines position and volume; read with average position.

| Visibility | Positions | Meaning |
|---|---|---|
| up | stable | Seasonal demand up |
| down | stable | Seasonal demand down |
| up | improving | Strategy working |
| down | declining | Real ranking loss |
| stable | mixed | Gains offset losses |

## Competitor signals

- Competitors rising while you are flat: they are gaining; analyze content, links, technical changes.
- All competitors dropping: niche-wide update; wait and focus on quality.
- One competitor surging: find what they changed.

## Position value

Click share falls steeply from #1 to #3 and again at the page-1 boundary (#10 to #11). Prioritize holding page-1 positions; treat any published loss percentages as rough ranges and derive your own curve from impressions and clicks by position.

## Data quality

- Weekly: incognito spot-check 5-10 keywords; look for "not found" or position 0 errors.
- Monthly: compare tracker positions with search-console average position (directionally; they measure different things); spot-check competitors.
- Quarterly: verify location accuracy by searching from the target location.
- Tools differ by 1-2 positions from sampling and timing; that is normal.
- Position alone misses SERP features: a #1 without a feature can lose to a #4 with one. Track feature ownership.

## Migrating trackers

Export history; run old and new in parallel 2-4 weeks; document systematic offsets; import history; rebuild alerts and reports; then decommission the old one.

## Pitfalls

Too many keywords dilute focus; daily checking invites noise (use weekly/monthly trends); averages hide patterns (segment by intent, topic, priority); always track 3-5 competitors; log content, technical and link changes so movements can be correlated.
