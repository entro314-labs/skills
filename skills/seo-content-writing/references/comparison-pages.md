# Comparison, Alternatives and Roundup Pages

## Page types

| Type | Title pattern | Content |
|---|---|---|
| X vs Y | `[A] vs [B]: [Differentiator]` | Balanced feature analysis, clear justified verdict |
| Alternatives to X | `[N] Best [A] Alternatives (Free and Paid)` | Each alternative: summary, pros/cons, best for |
| Roundup | `[N] Best [Category] Tools - Compared and Ranked` | Ranking criteria stated up front |
| Feature matrix | n/a | Products as columns; rows for features, pricing, free tier; use text (Yes / No / Partial), not emoji |

Keyword patterns: `[A] vs [B]`, `[A] alternative(s)`, `best [category] tools`, `[A] vs [B] for [use case]`, `[A] review`, `[A] vs [B] pricing`, `is [A] better than [B]`. Add a year only if it will be maintained.

Heading length: title tag 50-60 characters; H1 up to ~70.

## Fairness and trust rules

- Every feature claim must be verifiable from public sources; link the source per competitor data point.
- Acknowledge competitor strengths; no false or misleading claims; no superlatives without data.
- Disclose that your product is the subject (or any affiliate relationship).
- State methodology and test features yourself where possible.
- Visible "last updated" date, author with relevant expertise, methodology section.
- Review quarterly and whenever a competitor ships a major change.

## Layout

1. Summary and primary CTA above the fold, with a "Quick answer" verdict.
2. Quick comparison table.
3. Per-option blocks, then per-category "Winner: A / B / Tie" with reason.
4. CTA after the comparison table; final recommendation with CTA at the bottom. Avoid aggressive CTAs inside competitor description sections.
5. Pricing section: side-by-side table, "as of [date]", highlight value not just lowest price, list hidden costs (setup, per-seat, overage), link to full pricing.
6. Social proof tied to the comparison criteria: third-party ratings with source links, migration stories.
7. "Choose A if / Choose B if", FAQ, final verdict by use case.

Deliverable set: outline with word target (aim for at least ~1,500 words), feature matrix, keyword strategy (primary, secondary, long-tail, gaps vs competitor pages), recommendations.

## Internal linking

Breadcrumb (Home > Comparisons > Page); cross-link related comparisons (A vs B to A vs C); related-comparisons block at the bottom; links to feature pages and case studies.

## Schema

- `ItemList` for roundups, `SoftwareApplication` for software, FAQPage and BreadcrumbList as usual (pairing table in SKILL.md; fields in the `structured-data-schema` skill).
- Do not add `aggregateRating` to comparison pages by default. Review-snippet guidelines restrict self-serving ratings and require ratings to reflect reviews on the page itself. Use ratings only when sourced and eligible; check current search-engine documentation first.
