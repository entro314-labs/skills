# Search Intent Taxonomy

## Types and sub-types

| Type | Sub-types |
|---|---|
| Informational | educational, instructional, exploratory, troubleshooting |
| Navigational | brand, product/feature, login/access, support/docs |
| Commercial investigation | comparison, review-seeking, best-of, evaluation |
| Transactional | purchase, signup/trial, download, hire/engage |

## Signal words

| Intent | Signals |
|---|---|
| Informational | what, how, why, guide, tutorial, examples, definition, best practices, checklist, steps |
| Commercial | best, top, vs, review, alternative, for `<audience>`, worth it, pricing, features |
| Transactional | buy, price, discount, free trial, demo, download, hire, near me, cheap |
| Navigational | brand name alone; brand + login / pricing / docs / download |

Weak signals (overview, comparison, review, list of, types of) can be commercial or informational. Decide from the SERP.

## Classification procedure

1. Read the query literally.
2. Match signal words.
3. Verify against the SERP (ground truth): what page types and formats rank?
4. Narrow to a sub-type.
5. Check for mixed intent.
6. Map the target format.
7. Assign funnel stage.
8. Set the call-to-action expectation (soft for informational, comparison-oriented for commercial, direct for transactional).

## Mixed intent

Lead with the dominant intent, bridge to the secondary, mirror the mix the SERP shows, and segment calls to action by section instead of one CTA for the whole page.

## Common misclassifications

- "best X" is commercial, not informational.
- "how much does X cost" is commercial or transactional.
- "`<Brand>` blog" is navigational.
- A keyword with a how-to look but a SERP full of product pages is transactional in practice.

## Intent to format (starting ranges, then adjust to the SERP)

| Sub-type | Format | Length guide (words) |
|---|---|---|
| Informational, educational | guide / explainer | 1,500-3,000 |
| Informational, instructional | numbered steps, screenshots or code | 2,000-4,000 |
| Informational, exploratory | listicle, comparison table | 2,000-3,500 |
| Troubleshooting | problem-solution pairs | 800-2,000 |
| Commercial, comparison | feature and pricing tables, verdict | 2,500-4,000 |
| Commercial, best-of | criteria, mini-reviews, summary table | 3,000-5,000 |

Length figures are starting guides only; the top-10 average for the actual SERP overrides them. Longer is not better if the SERP rewards brevity.

## Funnel mapping

| Funnel stage | Intent |
|---|---|
| Awareness, Interest | Informational |
| Consideration, Evaluation | Commercial investigation |
| Decision | Transactional |
| Retention | Navigational (support, login) |
