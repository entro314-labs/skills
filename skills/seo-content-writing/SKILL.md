---
name: seo-content-writing
description: Write and QA SEO blog posts, articles, landing pages, comparison/alternatives pages, listicles, how-tos, reviews, pillar and FAQ pages. Covers brief and intent matching, keyword placement, heading hierarchy, answer-first and snippet blocks, E-E-A-T and information gain, fact verification, schema pairing, AI-tell removal and scoring. Use when drafting, rewriting or auditing long-form web copy meant to rank or be cited by AI answers.
---

# SEO Content and Landing Page Writing

Goal: a page that satisfies the query better than the current top results, is easy to scan and quote, and is factually checkable. Rankings follow usefulness; keyword mechanics are hygiene, not strategy.

## Workflow

1. **Brief.** Collect: primary keyword, 2-5 secondary keywords, content type, audience, search intent, tone, CTA goal, target length, top-ranking competitor URLs. If a field is missing and it changes the outcome (intent, audience), ask; otherwise state the assumption.
2. **Read the SERP.** Record dominant format (list, guide, review, comparison), average length, common H2s, SERP features (featured snippet, People-Also-Ask (PAA), AI answer). When results are mixed, follow the majority type. Match intent first: an informational query needs a guide, not a sales page.
3. **Find the gap and write the angle.** One sentence stating what this page contains that the top 10 lack (original data, first-hand test, cost math, a recent change, a specific gotcha). No angle = generic output; do not outline until you have one.
4. **Outline** from the template for the content type ([references/content-templates.md](references/content-templates.md)), mapping keywords to placements and PAA questions to H2/H3/FAQ.
5. **Draft section by section.** Answer first under every heading, then evidence, then nuance.
6. **Verify** every number, price, quote and link ([references/verification-and-sourcing.md](references/verification-and-sourcing.md)). Tag what you cannot verify; never invent.
7. **QA and score** ([references/qa-checklists-scoring.md](references/qa-checklists-scoring.md)); fix only flagged items; at most 3 fix rounds.

## Intent to content type

| Intent | Query cues | Page type |
|---|---|---|
| Informational | what, how, why, guide | Blog guide, how-to, pillar, FAQ |
| Commercial investigation | best, review, vs, alternatives, top | Listicle, comparison, review, alternatives |
| Transactional | buy, price, free trial, download | Landing, product, service, location page |
| Navigational | brand, login, official | Do not write long-form; fix the brand page |

Confirm intent from the SERP, not the cue words. Sub-types, classification procedure and mixed-intent handling: `keyword-research-serp-analysis`.

## Core rules (ordered by importance)

1. **Answer first.** The core answer appears within the first 150 words, and the first 2-3 sentences after every H2 answer that heading directly, with no preamble. This is what snippets and AI answers extract.
2. **Information gain.** Include material absent from the top results: at least 2 hard specifics (numbers with units, break-even math, a layout/process detail, a recent change, a real gotcha). Test: would a knowledgeable practitioner find this useful or call it filler?
3. **Be checkable.** Every statistic needs a fetched, dated, named source; otherwise hedge or omit. No fabricated stats, no invented expert quotes.
4. **Honest "not for you" content.** Name the bad-fit scenarios, including at least one line a competitor would not publish. In comparisons, concede where the alternative wins.
5. **Intent before keywords.** Title promise must match what the page delivers. Never stuff; density is a sanity check only (see below).
6. **Self-contained sections.** Each H2 section can be read alone: one topic, 3-5 sentence paragraphs, own answer, own evidence. Keep at least ~150 words of substance per H2 and do not stack two H2s with nothing between them. Never split a table across a section break.
7. **Plain, specific, human prose** ([references/ai-patterns-and-voice.md](references/ai-patterns-and-voice.md); full AI-tell catalogue and rewrite method in `ai-writing-patterns-and-humanizing`, if installed). Specifics beat adjectives; prove or cut.

## Keyword placement

| Where | Rule |
|---|---|
| Title tag | Primary keyword near the front, 50-60 chars (cap ~70; mobile truncates near 55); formulas, truncation and CTR rules: `on-page-seo-meta-tags` |
| H1 | One only; primary keyword plus the hook; may run to ~70 chars |
| First 100 words | Primary keyword once, naturally |
| H2/H3 | At least one H2 with the primary; others use secondary terms, PAA questions or entity-style phrasing; avoid repeating the exact keyword in every heading |
| Conclusion | Primary once |
| Meta description | 150-155 chars (Google truncates by pixel width, so counts are heuristic): one value proposition plus CTA or hook; keyword naturally, not mechanically repeated; templates: `on-page-seo-meta-tags` |
| URL slug | Short, contains the keyword |
| Body | Related and semantic terms; cover 3+ query variants (synonyms, long-tail) |
| Images | Descriptive alt text; informative captions |

**Density:** do not target a percentage. Use 2% only as a repetition flag (swap some instances for semantic variants) and 3% as a stuffing red flag. Below 0.5% can indicate a coverage gap, not a defect. Semantic coverage beats exact repetition.

## Structure and readability

- One H1; H1 > H2 > H3 with no skipped levels; headings are descriptive and scannable. Question-form H2s should mirror real queries/PAA.
- Intro 100-150 words: hook, promise, direct answer, who it is for. No throat-clearing.
- Paragraphs: 2-4 sentences preferred, 5 max; one idea each. Vary sentence length (5-10, 15-20, occasional 25-30; split anything over 35 words).
- Use real tables for comparisons, costs and specs (HTML or Markdown table, never bullets pretending to be one). Use numbered lists for steps and bullets for parallel items. Bold sparingly.
- Table of contents with jump links for articles with 3+ H2s or over ~1,500 words. TL;DR or key-takeaways box near the top of long pages.
- Add an explicit contrast inside sections: X vs Y with numbers.
- Readability: Flesch Reading Ease around 60-70 for general audiences, average sentence 15-20 words, passive under ~15%. These are accessibility proxies, not ranking factors.
- Length: coverage drives length; the ranges in the templates are guides, not gates. Word count is not a ranking factor. If you are far below the competitive median, check for missing subtopics.
- Year in a title only when the content is genuinely time-sensitive; use the current year or a placeholder, never a stale one.

## Snippet and AI-answer blocks

| Target | Block |
|---|---|
| Definition | "[Term] is ..." in 40-60 words directly under the heading (on landing pages a 25-40 word standalone sentence after the H1) |
| List | Numbered/bulleted list directly under an H2 phrased as the query |
| Table | Comparison table with explicit column headers |
| How-to | Verb-first heading, numbered steps ("Step 1:") |
| FAQ | 3+ PAA-derived questions, answer first, about 40-60 words each (heuristic; no evidence length is required) |

For AI citation: quotable sentences containing a number and a named source, full entity names (people, orgs, products) once at first mention, tables and lists for comparisons, visible publish and updated dates, topical clusters rather than isolated pages. Treat AI citation as a visibility metric alongside rankings. Do not rely on unverified claims about retrieval chunk sizes; the safe practice is short self-contained sections with the answer on top. AI crawler access, passage structure for extraction, entity clarity and citation monitoring: `generative-engine-optimization`.

## Links

- Internal: contextual, descriptive anchors (never "click here"), a handful per article rather than a quota; hub-and-spoke, anchor and density rules are in the `links-and-authority` skill. No orphan pages.
- External: link each named product once to its official site and each factual claim to its most authoritative source. 8 strong links beat 15 weak ones. Roughly one external citation per 500 words for data-heavy content.
- Further-reading block: hub plus 2-3 closest siblings, ordered by relevance.

## E-E-A-T in the draft

Show experience (own tests, before/after results, process documentation, original photos, proprietary data), expertise (named author with credentials, depth matched to audience), authority (citations to and from credible sources), trust (visible dates, corrections, contact, disclosures, HTTPS). Low-quality markers to eliminate: generic phrasing, no original insight, repetitive structure across pages, no author, factual errors. Details: [references/eeat-and-information-gain.md](references/eeat-and-information-gain.md).

Helpful-content assessment is part of the core ranking system and runs continuously: write people-first, satisfy the intent, demonstrate E-E-A-T. Do not rely on claims that raters or Google formally detect "AI origin"; the practical risk is thin, unoriginal, unattributed content, however produced.

## Landing pages (summary)

Order: Hero (H1, one-sentence answer, CTA) > Problem (no product yet) > Solution > Features as benefits (map each feature to a user outcome) > Social proof > mid-page CTA > How it works (numbered) > Honest comparison table (one row where the alternative wins) > FAQ (6+, each under ~50 words) > Trust signals > Final CTA. Lead with the reader's pain, use objective data, avoid superlatives without proof. Full template: [references/content-templates.md](references/content-templates.md). For conversion copy (offer, headline, CTA wording) use `landing-page-copy`, if installed.

## Comparison and alternatives pages (summary)

Verdict up front, comparison table, per-category winners, "Choose A if / Choose B if", pricing "as of [date]" with source links, disclosed affiliation, stated methodology, honest strengths of rivals. Avoid rating markup on comparison pages unless ratings are sourced and eligible. Details: [references/comparison-pages.md](references/comparison-pages.md).

## Schema pairing

Use JSON-LD that matches visible text, and validate every block. Schema supports eligibility and machine understanding; it does not guarantee rankings or rich results. Fields, templates, eligibility and validation: `structured-data-schema`.

| Page | Types |
|---|---|
| Blog/article | Article (headline, description, author as Person, publisher as Organization, datePublished, dateModified), BreadcrumbList, FAQPage if a visible FAQ exists |
| How-to | HowTo (no rich result since 2023; keep only if it mirrors visible steps) + FAQPage + BreadcrumbList |
| Comparison | FAQPage + BreadcrumbList (+ ItemList for roundups) |
| Service / location | LocalBusiness + FAQPage + BreadcrumbList |
| Product | Product + Offer (AggregateOffer for price ranges) + FAQPage + BreadcrumbList |
| Software | SoftwareApplication |

FAQPage answer text equals the visible answer; Google restricts FAQ rich results, so do not expect a SERP feature.

## Automatic red flags

Duplicate title on the site; missing H1 or more than one H1; zero statistics or specifics; far below competitive coverage; no FAQ/PAA coverage on a query that has them; density above 3%; unverifiable numbers presented as fact; near-duplicate sections or pages across the site; templated repetition across list items; padding to hit a count.

## Routing table

| Need | Read |
|---|---|
| Section skeletons per content type, landing page, local/service pages, SERP-driven framework choice | [references/content-templates.md](references/content-templates.md) |
| Brief fields, SERP research record, keyword-to-placement matrix | [references/keywords-intent-brief.md](references/keywords-intent-brief.md) |
| Title formulas, meta descriptions, CTR rewrite triggers, A/B variables | `on-page-seo-meta-tags` skill |
| Fact-checking, source tiers, link verification, VERIFY tags | [references/verification-and-sourcing.md](references/verification-and-sourcing.md) |
| E-E-A-T actions, information-gain and practitioner tests, "not for you" block | [references/eeat-and-information-gain.md](references/eeat-and-information-gain.md) |
| Banned phrases, voice calibration, AI-tell checks, heuristic detector (full catalogue: `ai-writing-patterns-and-humanizing`, if installed) | [references/ai-patterns-and-voice.md](references/ai-patterns-and-voice.md) |
| Competitor, alternatives, roundup, feature-matrix pages | [references/comparison-pages.md](references/comparison-pages.md) |
| Pre-delivery checklist, scoring rubric, auto-fix vs ask rules, publish-readiness gate | [references/qa-checklists-scoring.md](references/qa-checklists-scoring.md) |
