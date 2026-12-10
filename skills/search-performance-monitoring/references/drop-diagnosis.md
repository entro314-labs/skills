# Traffic and ranking drop diagnosis

Work top to bottom; stop when a cause is confirmed with two independent signals.

## 1. Validate the drop

| Check | Why |
|---|---|
| Window length/lag aligned | Partial days and lag create fake drops |
| YoY comparison | Seasonal decline vs real loss |
| Analytics/tracking change or tag removal | Search-console clicks flat while analytics sessions fall points to measurement |
| Deploys, migrations, redirects, robots/CMS settings changed near the date | Most sudden drops trace to site changes |
| Data source disagreement | Compare search-console clicks with rank tracker and analytics organic sessions; all three down = real |

## 2. Scope the drop

| Scope | Interpretation | Next step |
|---|---|---|
| All pages, abrupt | Site-wide technical fault (noindex, robots block, server errors, canonical/redirect error) or algorithm update | Technical health check first (`technical-seo`); then update timing |
| All pages, gradual | Quality/authority erosion, demand decline, competitors improving | Compare competitors; review content freshness and links |
| One directory or template | Release affecting that template (title, canonical, rendering, internal links) | Diff the template change; render and inspect |
| One URL, all its queries | Page-level fault: noindex, 404, canonical, slow, blocked resources, lost links | Inspect that URL (index status, rendered HTML, canonical) |
| One query, other queries stable | SERP-specific: new competitor, SERP feature, intent change | Inspect the live SERP for that query |
| Branded queries only | Demand/marketing shift or competitor on brand terms | Check brand SERP and non-SEO channels |
| One country/device | Hreflang, geo redirect, mobile rendering, or local competitor | Segment and test that locale/device |

## 3. Rank pattern to cause

| Pattern | Meaning | Action |
|---|---|---|
| Daily +/-1-2 positions | Noise | Ignore; read weekly trend |
| Sudden 5+ drop that recovers in 2-3 days | Data-center or test variation | Monitor only |
| Steady decline over 2+ weeks | Real loss | Root-cause investigation |
| Many keywords drop at once | Algorithm update or site-wide fault | Check search engine status/announcements and technical health |
| One keyword drops, others stable | Page- or SERP-specific | Analyze that SERP |
| All keywords for one URL drop | Page-level fault | Check that page |
| All tracked competitors drop together | Update affecting the niche | Wait for stabilization; focus on quality |
| Competitor surges while you are flat | They changed something | Review their content, links, technical changes |

## 4. Response by severity

| Drop | Response |
|---|---|
| 1-3 positions | Wait 1-2 weeks, monitor |
| 3-5 | Investigate within a week (technical, competitor changes) |
| 5-10 | Investigate immediately; full technical, content, link diagnostic |
| Off page 1 (any revenue keyword) | Emergency audit and recovery plan |
| Gain | Document what changed and whether it is repeatable |

## 5. Algorithm update vs site issue

- Update: drop starts within days of a confirmed rollout window, spans many unrelated queries, no technical change, competitors also move. Do not make reactive sweeping changes during rollout; wait until it completes, then assess which content lost and why (usefulness, originality, experience, trust signals).
- Site issue: drop starts on a deploy date, concentrated in one template/section, or accompanied by crawl, index or server errors.

## 6. Recovery log

Record per incident: date detected, scope, hypothesis, evidence, change made, date made, outcome after a full equal window. Log content, technical and link changes continuously so later drops can be correlated.
