# Content Quality, YMYL, Spam and Freshness

E-E-A-T signals in the draft, information gain and the on-page evidence checklist are in `seo-content-writing`. This file holds the strategy-level rules around them and the signal checklist the audit scores under Content.

## Principle
Trust is the most important element of E-E-A-T; an untrustworthy site fails regardless of the others. Fix contact information, author identity, HTTPS and deceptive elements first. E-E-A-T is a quality-rater framework, not a single ranking factor or direct score, and any scoring rubric built on it is a prioritization aid only.

## Audit signal checklist
- Visible author bio with credentials; first-hand experience markers; original data, screenshots or examples.
- Cited, linked primary sources; no unsourced statistics.
- Contact information, About page, privacy policy, terms; HTTPS.
- Corrections and update history; external recognition.
- YMYL pages held to the standard below.

## YMYL (health, finance, legal, news, civic)
- Health: reviewer with credentials, "last reviewed on" date, peer-reviewed citations, medical disclaimer, emergency guidance where relevant. Markup: MedicalWebPage with `reviewedBy`, `lastReviewed`.
- Legal: licensed author with jurisdiction, cite statutes and case law, "not legal advice" disclaimer, update when the law changes.
- Finance: verifiable credentials, cite official sources (regulators, tax authorities, central banks), risk disclaimers, conflict-of-interest disclosure, dated updates.
- News and civic: named reporters, sourcing, corrections policy.

## AI-assisted content
Not penalized for how it is made. Penalized when it is low-value at scale: generic phrasing, no first-hand experience, factual errors, the same structure repeated across pages, no author attribution. Add human experience, verification and editorial accountability.

## Spam categories
- Scaled content abuse: mass pages made primarily to rank.
- Site reputation abuse: low-quality third-party content hosted on a reputable domain.
- Expired domain abuse: buying expired domains for their links.
- Also: cloaking, doorway pages, link exchanges, bought links, forum spamming.

## Freshness
- Visible publication date; "last updated" when significantly revised (never fake dates).
- Review cadence by type: news within days; evergreen blog yearly; service pages quarterly; product pages when specs change.
- Refresh steps: update statistics, add sections, improve structure, rewrite title and meta, add internal links, validate schema, request recrawl.

## Refresh execution

Candidates: published 6+ months ago, dated years or statistics, declining clicks and impressions (method: `search-performance-monitoring`), lost keywords, broken links, topics competitors now cover, outdated UI screenshots.

| Traffic | Decline | Action |
|---|---|---|
| High | High | Refresh immediately |
| High | Low | Schedule |
| Low | High | Evaluate: refresh, merge into a stronger page, or retire |
| Low | Low | Low priority |

Procedure:
1. Score the page quickly on the quality dimensions (clarity of answer, structure, sourcing, originality, experience, expertise, authority, trust) and aim the work at the weakest two; do not spread effort evenly.
2. List outdated elements (year references, statistics, tool and product names, broken links, screenshots) with the replacement for each, and missing topics with the number of competitors covering each and the words needed.
3. Edit, do not rewrite: keep sections that already rank or are cited, add sections for gaps, replace dated facts, restructure buried answers, weave in missing entities naturally. Changing only the date or year is not a refresh.
4. Update title, meta description, headings, internal links to newer content and visible "last updated" date. Keep the original publication date visible; never fake dates, and bump `dateModified` only for substantive changes.
5. Run the publish-readiness gate in `seo-content-writing` before republishing.
6. Record the change date, then compare clicks, impressions and position against a pre-refresh baseline after several weeks.

Refresh versus rewrite: refresh when intent still matches and the structure is sound; rewrite or consolidate when intent has shifted, the page was never aligned with the query, or several thin pages split one topic.

## Depth gates
Word counts are not targets. Use length only as a prompt to check coverage against the SERP median for the same intent; cut padding rather than hit a count.
