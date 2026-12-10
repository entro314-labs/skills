# Scoring and Grading

## Formula

```
check score:     PASS=100  WARN=50  FAIL=0   (N/A checks are excluded, not scored)
category score:  mean(check scores)           # 0-100
overall:         sum(category_score * weight) / 100   # weights sum to 100
```

Worked example (default weights): Technical 80, On-page 60, Content 50, Architecture 70, Mobile 100, Schema 0, Backlinks 50.
Overall = 80*.25 + 60*.25 + 50*.20 + 70*.10 + 100*.10 + 0*.05 + 50*.05 = 20 + 15 + 10 + 7 + 10 + 0 + 2.5 = 64.5 -> C.

Why normalize: multiplying a raw sum of check scores by the weight yields numbers on inconsistent scales; the overall must stay 0-100 so grade bands apply.

## Bands

| Grade | Score | Meaning |
|---|---|---|
| A | 90-100 | Well optimized |
| B | 75-89 | Solid, targeted gaps |
| C | 60-74 | Noticeable weaknesses |
| D | 40-59 | Major indexing or ranking blockers |
| F | 0-39 | Fundamentally broken |

## Grade caps (apply after computing the band; the lower grade wins)

| Condition | Cap |
|---|---|
| robots.txt blocks all crawlers | F |
| No HTTPS | D |
| No mobile viewport | D |
| Noindex on important pages | D |
| LCP over 10 s (75th percentile of field data; the lab median if no field data) | D |
| No title tags on any page | D |
| Critical duplicate content | C |

Report both: "Score 82 (B), capped to D by: noindex on /pricing and /product".

Provenance of the LCP cap: the 10 s mark is an extreme-slowness cap, not a Google threshold (Google's LCP "poor" starts above 4 s); Google/SOASTA's 2017 mobile model estimated bounce probability rises 123% from 1 s to 10 s.

## Weight models

| Model | Weights |
|---|---|
| Default (7 categories) | Technical 25, On-page 25, Content 20, Architecture 10, Mobile 10, Schema 5, Backlinks 5 |
| Crawl-based (7 categories) | Technical 25, Content 25, On-page 20, Schema 10, Performance 10, Images 5, AI-search readiness 5 |

Pick one per report and print it in the methodology line. Do not blend. Adjust weights only with a stated reason (e-commerce: raise Performance/Mobile and Schema; mobile-heavy audiences: raise Performance/Mobile; publisher: raise Content). Backlinks not assessed (no external backlink index): exclude the category and renormalize the remaining weights to 100; say so in the methodology line.

## Assigning PASS / WARN / FAIL

- PASS: meets the rule on all or nearly all sampled pages.
- WARN: present but out of heuristic range, or fails on a minority of pages (roughly under 20%).
- FAIL: missing, broken, or failing on most pages; any item that blocks indexing.
- Heuristic-only checks (word count, readability, page weight, title/description length, URL length) should rarely be FAIL (URL length never); reserve FAIL for missing/duplicate/empty, under 100 unique words, or extreme values (page over 5 MB or 100+ requests).
- Site-level audits: sample page templates (home, category, product/article, search/filter, utility), score per template, then extrapolate by page count.

## Single pages

Single-page scoring is not done with this model: use the per-page audit rubric in `on-page-seo-meta-tags` (page audit scoring; its own weights and grade scale; the caps above do not apply).

## Severity vs score

Score summarizes health; severity drives ordering. A single Critical finding goes at the top of the report even if the overall score is high. Severity definitions are in SKILL.md (Priorities and severity).
