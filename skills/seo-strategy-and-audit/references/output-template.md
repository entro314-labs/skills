# Audit Output Template

Output: a full audit document plus a separate prioritized action plan (optionally desktop and mobile screenshots). Filename convention: `seo-audit-<domain>-<YYYY-MM-DD>.md`.

## Skeleton

```
# SEO Audit: <domain or scope>
Date | Mode (content-only / competitive / codebase / full site; single-page reports use the report layout in `on-page-seo-meta-tags`)
Scope and method: pages sampled, data sources, weight model used, limitations

## Executive summary
- Overall: <score> (<grade>) [capped by: <condition> if any]
- Top issues: 3-5 one-line items, most severe first
- Quick wins: 2-3 items
- Not assessed: <e.g. backlinks, field CWV> and why

## Scorecard
| Category | Weight | Score | Top finding |

## Technical findings
## On-page findings
## Content findings
## Structured data / images / performance / AI-answer readiness (as scoped)
## Keyword cannibalization (table, when found)
| Query | Competing URLs | Winner | Action (canonical / 301 / merge / re-target) |

## Action plan (always last)
1. Critical fixes blocking indexation or ranking
2. High-impact improvements
3. Quick wins
4. Long-term
```

## Finding template

```
Issue:    <what is wrong, with counts: "212 of 340 product pages share one title template">
Impact:   High | Medium | Low  (why: index, ranking, CTR, UX)
Evidence: <URL(s), header, HTML snippet, metric, tool/view used>
Fix:      <specific change; code or rule; where it is applied (template, config)>
Priority: Critical | High | Medium | Low
```

Order findings inside a section by priority, then by pages affected.

## Quality bar

- Every recommendation carries evidence or rationale; no generic advice ("improve content").
- Sort by (impact x pages affected) / effort, where impact is the effect on indexing, ranking or CTR. Quick wins listed separately from high-effort work.
- Quantities over adjectives: number of pages affected, status codes, character counts, metric values.
- Fixes are concrete: the exact canonical target, redirect mapping, title pattern, robots line.
- Separate verified facts from hypotheses; label estimates.
- Do not include invented benchmarks (traffic gains, point gains, hours per fix).

## Search-performance data

When the audit uses search-console data (period drops, low-CTR opportunities, striking-distance positions, query-level cannibalization), apply the methods in `search-performance-monitoring`. Competitive audits follow the competitive mode in `audit-modes-and-crawl.md`.

## Follow-up

Recommend a re-audit after fixes ship (and after any migration), compared with the previous scorecard. Re-crawl to confirm fixes rather than assuming deployment worked.
