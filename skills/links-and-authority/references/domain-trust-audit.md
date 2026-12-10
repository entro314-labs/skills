# Domain trust and authority audit

A structured judgment of how credible a domain is as a ranking candidate and as a source that others (including AI answer systems) cite. It is a heuristic scorecard, not a replica of any search-engine formula. Third-party "authority" numbers are inputs to compare, not goals.

## Inputs

1. Domain and domain type: content publisher, product/service, ecommerce, community/UGC, tool/utility, institutional/authority.
2. Backlink data: referring-domain count, quality distribution, top linking domains, anchors, growth over time, lost links.
3. Traffic evidence: organic visits, branded vs non-branded split, trend.
4. Competitor domains for comparison (2-3).
5. Penalty/manual-action history, ownership/domain-age history if available.

Mark each data point as measured, user-provided, or estimated. Items with no data are "not assessed" and are excluded from dimension averages (state which and why).

## Step 1: veto checks (run first)

| Veto | Check | If failed |
|---|---|---|
| Link-traffic coherence | Link profile size and strength are plausible for actual organic and branded demand; link growth is not spiky without a cause | Audit the backlink profile; remove, disavow, or stop sources of manufactured links |
| Backlink profile uniqueness | Referring domains are independent; not dominated by interlinked networks, shared-IP clusters, templated or expired-domain sites, link farms | Treat as manipulation exposure; investigate sources; stop acquisition from them |
| Penalty and deindex history | No manual actions, no past deindexing, no unexplained visibility cliffs | Resolve the penalty first; other optimisation is secondary |

Any failed veto: verdict is Untrusted and the overall score is capped low (for example, at 39/100) regardless of other results. Put the veto status at the top of the report.

## Step 2: score the four dimensions

Score each item Pass = 10, Partial = 5, Fail = 0; dimension score = average x 10 (0-100), excluding not-assessed items.

### Citation (links and references earned)
- Referring-domain volume relative to competitors.
- Referring-domain quality (topical relevance, editorial placement, independent publishers).
- Topical relevance of linking pages.
- Link-source diversity (domain types, geographies, TLDs, IP ranges).
- Link velocity and retention (steady growth, low loss rate).
- Anchor profile natural (branded, URL, generic dominate; exact-match commercial anchors are a minority).
- Deep-page links (links to content, not only the homepage).
- Citations by reputable sources and, where testable, being named/cited in AI answers for niche questions.

### Identity (entity clarity)
- Consistent brand/entity name and description across the site and external profiles.
- About, contact, team, and editorial/authorship pages with real people and credentials where relevant.
- Organization and person structured data consistent with visible content.
- Presence in knowledge panels or open knowledge bases where eligible.
- Consistent profiles on relevant public platforms.

### Trust (absence of manipulation, presence of safety signals)
- Natural link profile (see anchors, velocity, uniqueness).
- Link-to-traffic coherence.
- HTTPS everywhere, no mixed content, no malware or spam injection flags.
- Clear privacy, terms, refund/shipping, and contact policies for transactional sites.
- No hidden text, cloaking, doorway pages, scaled low-value content, or expired-domain repurposing.
- Penalty and deindex history clean.
- Advertising and affiliate disclosure where applicable.

### Eminence (recognition and demand)
- Organic visibility trend and breadth of ranking keywords.
- Branded search demand and navigational queries.
- Share of voice for the topic versus competitors.
- Mentions, reviews, awards, speaking, press, and industry references (including unlinked mentions).
- Audience engagement signals (direct, returning, newsletter, community).

## Step 3: weight by domain type

| Dimension | Default | Content publisher | Product/service | Ecommerce | Community/UGC | Tool/utility | Institutional |
|---|---|---|---|---|---|---|---|
| Citation | 35% | 40% | 25% | 20% | 35% | 25% | 45% |
| Identity | 20% | 15% | 30% | 20% | 10% | 30% | 20% |
| Trust | 25% | 20% | 25% | 35% | 25% | 25% | 20% |
| Eminence | 20% | 25% | 20% | 25% | 30% | 20% | 15% |

These weights are a judgment template; adjust to the business. Overall = sum(dimension score x weight). Rating scale: 90-100 excellent, 75-89 good, 60-74 medium, 40-59 low, 0-39 poor.

## Step 4: verdict and priorities

- Trusted: no veto, healthy scores. Cautious: issues but no veto. Untrusted: veto failed.
- Top 5 improvements: rank items by (dimension weight x points lost); for each give the current state, potential gain, and a concrete action.
- Action plan buckets: quick wins (days), medium effort (weeks), strategic (months). No outcome promises.

## Diagnosis matrix with content quality

| Domain trust | Content quality | Direction |
|---|---|---|
| High | High | Maintain and expand |
| High | Low | Prioritise content quality |
| Low | High | Build domain authority (links, mentions, identity) |
| Low | Low | Fix content first, then build authority |

## Comparative audit

Score each domain on identical data. Present a side-by-side table of dimension scores and the 3 biggest gaps (for example, referring-domain quality, branded demand), then which gap is closable by internal linking and content versus requiring external earning.

## Report template

```
Domain / type / date / data sources and gaps
Verdict: TRUSTED | CAUTIOUS | UNTRUSTED  (veto status first)
Dimension scores, weights, weighted total, rating
Per-item table: ID, item, Pass/Partial/Fail/Not assessed, evidence
Top 5 improvements (weight x points lost)
Action plan: quick wins / medium / strategic
```

## Link-related remediation

Link acquisition tactics, prospect triage and links to avoid: `link-building.md`.

- Reclaim broken or lost backlinks by restoring or redirecting the target URL to the closest equivalent page.
- Disavow only for clear manipulation you cannot get removed, and when you carry an actual risk (manual action or paid/network links); routine disavow of merely low-quality links is unnecessary.
- Strengthen internal links to pages that earn external links so the equity spreads to priority pages.
