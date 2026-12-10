# Content structure and quotable templates

Principle: engines extract passages, not pages. Every section should survive being lifted out of context and still be correct, specific and attributable.

## Recommended page order (maximum extractability)

1. H1 phrased as the topic or answer
2. Definition block (opening section)
3. Key takeaways box (3-7 bullets)
4. Body: question-form H2s, each opening with an answer capsule; numbered steps or subsections
5. Sourced data throughout
6. Comparison table if the query is competitive
7. FAQ before the conclusion
8. One expert quote, dates visible, author byline

## Structure rules

| Element | Rule |
|---|---|
| Headings | H2/H3 phrased as the question a user asks ("How does connection pooling work?") rather than a topic label ("Pooling"); one topic per heading; clean H1 > H2 > H3, no skips; every H2 stands alone |
| Lead / answer capsule | 40-60 words directly under a question-form heading, self-contained, answers exactly the heading; context follows |
| Paragraphs | 2-4 sentences, one idea, no dependence on "as mentioned above" or "read more in section N" |
| Definitions | `**Term** is [category] that [function], [key characteristic].` 25-50 words, standalone, starts with the term (bold on first use), placed in the opening (first ~150 words; never later than ~300); add one sentence on why it matters and an example or sourced data point. Avoid "In the world of..." and "When it comes to..." |
| Comparisons | Table near the top; header row; criteria in first column; 5-10 rows; concrete values, Yes/No/Partial beats prose cells; a "Best for" row; one verdict sentence below |
| Processes | Numbered (not bulleted), verb-first, each step self-contained, 5-10 max; prerequisites first, expected time, success indicator, troubleshooting |
| Lists | `**Item**: description with key benefit` |
| Summary | Key-takeaways box near the top, 3-7 standalone bullets; a 1-2 sentence plain-language summary after complex explanations |
| FAQ | Visible Q&A, 5-10 pairs covering at least the top ~5 real user questions, phrased as users type them; 2-4 sentence complete answers with no dependence on other page content; schema optional and must match visible text |
| Pronouns/refs | Name the entity ("Product X supports...") instead of "it" or "this tool" at the start of a passage |
| Dates | Time-anchor volatile facts ("as of March 2026") and show a last-updated date |

## Answer capsule example

```html
<h2>What is Generative Engine Optimization?</h2>
<p>Generative Engine Optimization (GEO) is the practice of structuring website
content so AI search engines can extract, understand, and cite it in generated
answers. Unlike traditional SEO, which targets ranked links, GEO targets being
quoted.</p>
```

## Quotable templates

Fill with real, sourced values only.

- Statistic: `According to [Organization]'s [Report] ([Year]), [number with units]. [What it means].` Link the original. Own data: "In our 2025 survey of N respondents...".
- Expert quote: context sentence, then `"[substantive quote]," says [Full Name], [Title] at [Organization].` Quote a claim or data point, not an endorsement; a named, checkable person; never invent one.
- Comparison: `Unlike [A], [B] [specific difference], which means [implication].`
- Callout: `> **Key insight**: [short, attributed statement]`
- Scoped claim: `In [region/segment], [metric] was [value] in [year] ([Source]).`
- Method statement (for original data): `[N] respondents/samples, collected [dates], method [x], margin/limitations [y].`

## Before / after

Before: "Many companies struggle with cloud costs."
After: "According to [named report, year], [specific percentage] of surveyed enterprises exceeded their cloud budget in [fiscal year]." (replace brackets with a verified figure; if none exists, say what you can support or drop the sentence)

Before: "Our tool is very fast and popular."
After: "[Tool] processed [N] [units] per second in [benchmark name, date, hardware], measured by [method]."

Edit-review format: **Before** (weak) / **After** (strong) / **Why** (specificity, attribution, quantification).

## Factual density rules

- Every quantitative claim carries metric, unit, scope, timeframe and a primary source.
- Replace vague quantifiers ("many", "very") with sourced values or delete them.
- Use "about 5 million" for rounded or unverified figures instead of false precision.
- One claim per sentence; avoid stacking several figures in one sentence.
- Verification itself: `fact-checking-and-evidence.md`.

## Rewrite checklist for extractability

- Lead with the answer, then explain.
- Make every H2 stand alone.
- Replace vague claims with numbers and dates.
- Add a 1-2 sentence plain-language summary after complex explanations.
- Replace "experts say" with the named source.
- Remove keyword repetition; use ordinary prose.

## Authority elements (use those that are genuinely available)

Author byline with relevant credentials and a bio page; expert quotes with attribution; citations to primary or peer-reviewed sources; named case studies with outcomes; original data and methodology; visible update date and change note.

## Page-type specs and briefs

- **Explainer/pillar or article**: definition in the first 150 words; answer-first intro; 5-10 question H2s, a capsule after every H2; 2-3 sourced statistics per section; at least one expert quote per ~500 words; comparison table where relevant; FAQ (6 pairs as a default); sources section; Article schema with author, datePublished, dateModified.
- **How-to**: prerequisites, numbered steps with one action each, verification step, troubleshooting list. Pair with HowTo markup only if the steps are visible on the page.
- **Comparison / "X vs Y" / "best X"**: TL;DR verdict in the first 150 words; criteria stated; full table (pricing, features, limitations, ideal user) with a per-option "Best for"; answer capsule per H2; "When to choose X" / "When to choose Y"; alternatives table (3-4 options); FAQ with 6 self-contained answers; pricing and feature facts dated "(as of <month year>)" with sources; disclosure of conflicts; no unsupported superlatives. Balanced treatment: engines avoid citing visibly biased sources. (Ranking-side comparison-page structure: `seo-content-writing`.)
- **Data/research post**: headline finding in the first sentence, method, sample, downloadable data or full tables, limitations.

## Create or refresh a page to win a target prompt

1. Landscape: run the exact prompt and close variants in the target engines and a search engine; fetch the 5-10 pages that are cited or rank. For each record main points, structure, unique data or frameworks, gaps and errors, and last-updated date. Also read community discussions on the topic for real phrasing of questions.
2. Brief: mandatory sub-topics (everything the current answers cover), questions to answer, entities to include (people, tools, organizations, figures), one unique value angle (original data, own framework, practitioner view, deeper coverage, newer facts, clearer structure), outline with question-style H2/H3, target length and format. The unique angle is the most important decision: if ten pages say the same thing, the engine cites the one that adds something.
3. Write: lead every section with a quotable 1-2 sentence answer, cover every sub-question the engines currently answer, then go deeper on 2-3. Balanced treatment for "X vs Y" prompts. Use first-party data prominently.
4. Self-check against the cited sources: coverage, depth on 2-3 areas, uniqueness, extractability of each section, entity specificity, freshness.
5. Publish: byline with credentials, publication and updated dates, indexable and not gated, suitable schema matching visible content, internal links from related pages; re-run the prompt 2-4 weeks after indexing.

Refresh mode, in addition: audit the existing page first (structure, depth, dates, stale stats, what is already strong); diff it against the landscape (missing topics, outdated facts, missing entities, buried answers, freshness gaps); then edit surgically and keep sections that already work. Mark changes (added, updated, restructured, unchanged with the reason) and summarize before/after. Check that voice is preserved, links still resolve, and the date is updated.

## Programmatic pages

Only with real search demand and unique data per page. URL patterns and quality gates: the `programmatic-seo` skill.

## Other notes

- Multi-modal content (images, video, charts, calculators) is claimed to be selected more often; no solid evidence, so use where it serves the reader.
- Write clearly and specifically. There is no established evidence that AI-sounding prose is cited less; do not optimize against style tells.
- Classic keyword-density and "keyword in first 100 words" heuristics are SEO conventions, not AI-citation evidence.

Anti-patterns that cost citations: thin pages, pure aggregation without analysis, keyword stuffing, outdated facts, anonymous authorship, gated content.
