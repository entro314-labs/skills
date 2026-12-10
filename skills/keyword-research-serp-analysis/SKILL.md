---
name: keyword-research-serp-analysis
description: Keyword discovery, search-intent classification, topic clustering, keyword difficulty and priority scoring, SERP composition and feature analysis, and competitor content-gap analysis. Use when planning what content to create, choosing target keywords, judging whether a keyword is winnable, reading a SERP to decide page format, or finding topics competitors rank for that you do not cover.
---

# Keyword Research, SERP and Content Gap Analysis

The SERP is ground truth. Keyword lists, volumes and difficulty scores are estimates; what currently ranks, in what format, for which intent, decides what you should publish.

## Core rules (in order of importance)

1. **Scope before searching.** Confirm: product/topic, audience, business goal (traffic, leads, sales), site maturity (domain authority, existing rankings), geography, language. A keyword that is right for an established site is often wrong for a new one.
2. **Classify intent from the SERP, not from the words.** Signal words give a first guess; the top results confirm or overturn it. Never pick a page format before looking at the SERP. See `references/intent-taxonomy.md`.
3. **Every recommendation carries a number** (volume, difficulty, position, count) and a stated source. "Target long-tail keywords" is not a recommendation; "target `<keyword>` (volume X, difficulty Y)" is. Label each metric as tool-collected, user-provided, or estimated. Never invent volumes; if no data source is available, say so and rank qualitatively.
4. **Difficulty is relative to your site.** Judge by who ranks (domain strength, page strength, backlinks needed, content quality bar, SERP stability), not by a single tool score. Vendor difficulty scales are not comparable to each other. See `references/serp-analysis-procedure.md`.
5. **Match the winning format.** If lists rank, write a list; if a paragraph snippet holds position zero, answer in a paragraph; if the SERP is products, a blog post will not rank.
6. **Weak domains ranking high are the signal.** A low-authority page in the top 5 means an intent, freshness or format mismatch you can exploit. Study outliers before the leaders.
7. **Cluster, then calendar.** Group keywords by topic and intent into pillar plus cluster pages with explicit internal-linking rules before scheduling content. See `references/topic-clusters.md`.
8. **Treat formulas as triage.** Scoring formulas rank items within one list; they are not standards. Use them to order work, then sanity-check the top and bottom against the SERP.
9. **Check the trend, not a snapshot.** Rankings, SERP features and AI answer layouts move; record the date, location, device and language of every SERP you analyze.

## Workflow

Run in order and announce each phase so progress is trackable.

| Phase | Output | Detail |
|---|---|---|
| 1 Scope | Answers to the scope questions above | rule 1 |
| 2 Discover | Seed list from five angles: core product terms, problem terms, solution terms, audience-specific terms, industry terminology | `references/keyword-discovery.md` |
| 3 Expand | Variations via modifiers (best, vs, how to, for `<audience>`, template, free, examples...) | `references/keyword-discovery.md` |
| 4 Classify | Intent type, sub-type, funnel stage, target format per keyword | `references/intent-taxonomy.md` |
| 5 SERP check | Composition, top-10 profile, difficulty verdict, feature opportunities | `references/serp-analysis-procedure.md`, `references/serp-features.md` |
| 6 Score | Priority score and tier per keyword | `references/prioritization-scoring.md` |
| 7 AI-answer check | Which queries trigger AI-generated answers, who is cited, what is citable | `references/serp-features.md` |
| 8 Cluster | Pillar and cluster map with linking plan and publish order | `references/topic-clusters.md` |
| 9 Gap analysis (when competitors are in scope) | Gaps by type, scored and grouped | `references/content-gap-analysis.md` |
| 10 Deliver | Prioritized list, cluster map, per-keyword format brief | `references/templates.md` |

## Intent in one table

| Intent | Typical signals | Page that wins |
|---|---|---|
| Informational | what, how, why, guide, tutorial, examples, checklist, steps | Guide, explainer, tutorial |
| Commercial investigation | best, top, vs, review, alternative, pricing, worth it | Comparison, best-of list, review |
| Transactional | buy, price, discount, free trial, demo, download, hire, near me | Product, pricing, signup, landing page |
| Navigational | brand alone; brand + login/docs/pricing/download | The brand's own page |

Frequent misclassifications: "best X" is commercial, not informational; "how much does X cost" is commercial or transactional; "`<brand>` blog" is navigational. Ambiguous modifiers (overview, comparison, review, list of, types of) need a SERP check. For mixed-intent SERPs, lead with the dominant intent, bridge to the secondary, and mirror the mix the SERP shows.

## Priority scoring in one table

Score each factor 1-5 (higher is better for you), take the weighted sum (no further division):

| Factor | Weight |
|---|---|
| Business relevance | 30% |
| Keyword difficulty (5 = easy for your site) | 25% |
| Search volume | 20% |
| Intent match | 15% |
| Trend direction | 10% |

Tiers: 4.0-5.0 P0 create now; 3.0-3.9 P1 next; 2.0-2.9 P2 schedule; 1.0-1.9 P3 monitor. Why this weighting: relevance converts, difficulty gates whether you rank at all, raw volume is the least reliable and most overrated factor. Details and the opportunity heuristic in `references/prioritization-scoring.md`.

## SERP analysis in one list

1. Fix query, location, device, language, date.
2. Record composition: AI answer, ads, featured snippet, organic, People Also Ask, knowledge panel, image/video/local/shopping/news blocks, related searches.
3. Profile each top-10 page: URL, domain type, content type, word count, dates, title, H1, H2s, media, tables/lists/FAQ, referring domains, why it ranks.
4. Find patterns in the top 5 (length, authority, links, freshness, HTTPS, mobile, format mix, domain type).
5. Read intent from the composition (shopping + ads + reviews = commercial; snippet + PAA + AI answer = informational).
6. Score difficulty and give realism verdicts for a new site (domain authority under about 20), a growing site (20-40) and an established site (40+), plus easier alternative keywords.
7. Recommend format, depth, and the features worth targeting.
8. Compare across keyword variants, locations and mobile vs desktop before generalizing.

## SERP features: what is still worth targeting

- Featured snippets and People Also Ask remain the usual first targets for informational content: put a direct answer under a heading that repeats the query, use real list/table markup, elaborate after the answer. The 40-60 word paragraph length is a heuristic, not a rule.
- AI-generated answers reward source authority, original data, definitions, step sequences, comparison tables and attributed expert statements; front-load the answer in the first one to two sentences of each section.
- Do not plan around FAQ or HowTo rich results: Google restricted FAQ rich results to a narrow set of sites and deprecated HowTo rich results for most sites in 2023, and the sitelinks search box was removed in late 2024. Structured data is still worthwhile for entity clarity, but it must match visible content and be validated; FAQ markup is not a documented way to earn People Also Ask placement.
- Knowledge panel and local pack depend on entity and profile consistency, not page markup alone. See `references/serp-features.md`.

## Content gap analysis in one list

1. Pick at least 2-3 real competitors (those who rank for your target SERPs, not just business rivals).
2. Segment keyword overlap: A only you, B shared, C only competitors (your gaps), D nobody ranks (untapped).
3. Filter C and D: minimum volume (about 100/month, adjust for niche), difficulty within reach, business relevance, a format you can produce.
4. Label gap type: topic, depth, angle, format, freshness.
5. Score with the five-factor gap score, group into clusters, sequence pillar first then quick wins then dependent subtopics.
6. Validate after publishing: indexed, ranking in top 100, top 20 or improving, traffic near projection, gap closed.

See `references/content-gap-analysis.md` for the score, funnel-stage audit, and drop-off signals.

## Validation checklist

Input: seed terms or 2-3 or more competitor URLs present; scope, location and language confirmed; SERP date recorded.
Output: every recommendation cites a data point and source; keyword-level volume and difficulty present; keywords grouped by intent and mapped to a format; clusters show pillar-to-cluster links; heuristics are labeled as heuristics.

## Reference routing

| Need | File |
|---|---|
| Seed generation, expansion modifiers, discovery angles | `references/keyword-discovery.md` |
| Intent sub-types, signal words, classification procedure, format and funnel mapping | `references/intent-taxonomy.md` |
| Scoring formulas, difficulty bands, opportunity heuristic, seasonality | `references/prioritization-scoring.md` |
| Pillar viability, cluster architectures, linking rules, publish order, health scorecard | `references/topic-clusters.md` |
| Step-by-step SERP analysis, top-10 profile fields, difficulty scoring | `references/serp-analysis-procedure.md` |
| Feature taxonomy, snippet and PAA playbooks, AI-answer citation, outdated features | `references/serp-features.md` |
| Gap types, gap score, funnel audit, post-publish validation, competitor SEO benchmark | `references/content-gap-analysis.md` |
| Report skeletons for keyword lists, clusters, SERP briefs, gap reports | `references/templates.md` |
