# Content Templates

Word ranges are coverage guides, not gates. Common rules for all: one H1; no skipped heading levels; each H2 at least ~150 words of substance; FAQ H3s use exact PAA questions or close variants; answer first under each heading; primary keyword in H1, first 100 words, one H2, conclusion.

## Choosing the template

Read the SERP and follow the majority format.

| SERP pattern | Template |
|---|---|
| "best / top N" | Listicle (A) |
| "how to / guide / step-by-step" | How-to (B) |
| "[tool] review / worth it" | Product review (C) |
| "[tool] alternatives / A vs B" | Alternatives or comparison (D, see comparison-pages.md) |
| what is X / explainer | Informational blog |
| broad head topic with many subtopics | Pillar page |
| service + city / "near me" | Service / location page |
| brand or product offer, conversion goal | Landing page |

## Informational blog (1,200-1,800 words)

1. H1: keyword + benefit/hook
2. Hook, problem, promise; "In this guide" bullets; audience statement ("this is for ...")
3. "What is X?" definition block, 40-60 words
4. "Why X matters"
5. 2-3 main H2s with H3 subtopics
6. Comparison or factor table
7. Best practices (numbered)
8. Common Mistakes: 3 items, each with why it is wrong and how to avoid it
9. FAQ (4-6 for articles; 3 minimum)
10. Conclusion that answers the opening question, gives next steps and CTA; related reading

## Comparison (1,500-2,500 words)

Hook; "Quick answer" verdict; quick comparison table (features, best for, starting price); one definition plus pros/cons block per option; detailed comparison by category with explicit "Winner: A / B / Tie, reason"; pricing; "Choose A if / Choose B if"; FAQ; final verdict by use case. Fairness and schema rules: comparison-pages.md.

## Listicle (1,500-2,500 words)

Summary table first (rank, item, best for, price); explicit selection criteria; one block per item (what it is, why it made the list, key features, pricing, pros, cons, best for); comparison table; "how to choose" factors; FAQ; top-pick conclusion.
- Each item must be substantively different; no templated repetition.
- Strongest items first; do not pad to reach a count; segment long lists (budget / premium / beginner).
- Use the exact count in the title.

## How-to (1,200-2,000 words)

Hook; direct answer; "What you'll need" (tools, time, skill level); one H2 per step with numbered sub-steps; per step: common mistake and "you'll know it's working when"; troubleshooting ("What to do if"); advanced tips; FAQ; next steps. Insert a PAA-derived H2 between steps where relevant.

## Product review (1,500-2,000 words)

Verdict up front (recommended yes/no/depends, best for, main strength, main limitation); pros/cons at a glance; "what it is" (category, use case, what it does not do); feature sections each ending in a verdict (strong / adequate / weak); test methodology with "what we tested / results / verdict"; pricing table; competitor table; "perfect for / not ideal for"; user feedback as patterns, not cherry-picked quotes; FAQ; final verdict. Disclose any affiliate relationship.

## Pillar page (3,000-5,000+ words)

Table of contents; ~5 chapters (fundamentals, two subtopics, tactical framework, case studies or implementation); glossary table; 8-10 FAQs; key takeaways; 8-15 internal links to cluster content; 5-10 external sources; scheduled review (quarterly for fast-moving topics).

## FAQ page (1,000-1,500 words)

Questions grouped (general, getting started, common problems, comparison, pricing, advanced); short direct answers; FAQPage markup matching visible text.

## Landing page

| Section | Notes |
|---|---|
| Hero | H1 with keyword, a single 25-40 word standalone "what is / what it does" sentence in a blockquote directly after the H1 (the extraction sentence), CTA |
| Problem | Reader pain, no product mention yet |
| Solution | Introduce the product as the answer |
| Features as benefits | Map every feature to a user outcome; table |
| Social proof | Specific, attributable |
| Mid-page CTA | |
| How it works | Numbered steps |
| Comparison | Honest table; include at least one row where the alternative wins |
| FAQ | 6+ entries, each under ~50 words |
| Trust signals | Guarantees, certifications, contact, policies |
| Final CTA | |

Keep paragraphs under 4 lines. Describe the offer as an evolution of how the reader works today, not a revolution. Use objective data without attacking alternatives.

## Page-type pairing (service, location, product)

Schema per page type: the pairing table in SKILL.md (Product pages add Review only if eligible).

| Page | Length | Notes |
|---|---|---|
| Service | 1,500-2,500 | City in title and opening; cost ranges; comparison table (service type vs cost, emergency vs standard, residential vs commercial); buyer questions people actually ask |
| Location | 1,200-2,000 | Specific local details (regulations, seasonality, landmarks, neighborhoods); local pricing; "nearby alternatives" section for internal links |
| Product | 1,500-2,500 | Specs table; pricing; who it is not for |
| Comparison | 2,000-3,500 | Comparison table near the top |
| How-to | 1,500-3,000 | |

Practical floors by page type (coverage guidance): homepage ~500, service ~800, blog ~1,500, product 300+ (400+ if complex), location 500-600 words.

Local and operational pages (venues, facilities, local services) gain information from: a site map or layout; capacity and when it fills, and what happens when full; break-even math versus the alternative; access and arrival specifics; schedule frequency and reliability; named peak-day warnings. Add contextual links from high-traffic informational pages to the location page. See `local-international-seo` for business-profile and local-page rules.

## Frameworks for SERP-driven articles

**A. Top/Best list.** H1 with keyword (60 chars); TL;DR of 3-6 bullets (12-18 words each); "What to look for" criteria H2 (100-150 words); comparison table near the top; one H2 per item (features, best for, limitations); a PAA-derived H2 between items; decision table; FAQ; final thoughts 150-200 words.

**B. How-to.** H1 "How to [Action]: [Outcome]"; intro 150-200 words with the direct answer in the first 150; TL;DR; prerequisites H2; one H2 per step with "What to do / Why this matters / Common mistakes" H3s; PAA H2 between steps; FAQ; conclusion ~150 words.

**C. Product review.** See the review template; H1 "[Product] Review: [verdict]"; verdict box; per-feature verdicts; pros/cons tied to user type; comparison table; who should use it.

**D. Alternatives.** H1 "[N] Best [X] Alternatives"; evaluation framework H2 (feature depth, ease of use, integration, scope); one H3 per alternative (what it does, main strength, best for, not ideal for, key difference); side-by-side table; "when you need more than a point solution"; choose-by-priority table; FAQ.

## Optional packaged output (for pipelines)

Four consistent blocks from one article: metadata (title, alternates, meta, keywords, slug, intent); full article; FAQ block (5-7) plus FAQPage JSON-LD; an AI-extraction block (25-50 word definition, ~5 quotable data sentences reusing article data, Q&A, comparison table). The extraction block must not introduce data that is absent from the article.
