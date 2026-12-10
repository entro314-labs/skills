# QA Checklists and Scoring

## Pre-delivery checklist

Content
- [ ] Information gain over the top 10 results; passes the practitioner test
- [ ] Core answer within the first 150 words; fast-scan summary (TL;DR/key takeaways) within ~200 words on long pages
- [ ] Direct answer in the first 2-3 sentences under each H2
- [ ] At least 2 hard specifics (numbers, math, operational detail, recent change)
- [ ] Every section unique and self-contained; no near-duplicate sections
- [ ] "Not for you" block present on commercial pages
- [ ] Intent matches title promise; conclusion answers the opening question and gives next steps
- [ ] Audience statement ("this is for ...")
- [ ] At least 5 precise numbers with units where the topic supports it; every claim mapped to evidence
- [ ] Full entity names at first mention; consistent terminology; no filler
- [ ] 3+ query variants covered (synonyms, long-tail)
- [ ] Templates, checklists or calculators where useful

Structure and on-page
- [ ] One H1; H1 > H2 > H3, no skipped levels
- [ ] Primary keyword in title, H1, first 100 words, one H2, conclusion, meta description, slug
- [ ] No keyword stuffing in H2-H4; density not above ~2% repetition flag
- [ ] Title 50-60 chars; meta description 150-155 chars; no mechanical keyword repetition in meta
- [ ] At least one real table where comparison, cost or specs appear
- [ ] FAQ with 3+ PAA questions (4-6 for articles, 6+ for landing pages)
- [ ] TOC with jump links for 3+ H2s
- [ ] Descriptive alt text and informative captions
- [ ] Paragraphs 2-5 sentences; no sentence over 35 words

Links and schema
- [ ] Contextual internal links with descriptive anchors; hub/spoke links in place (rules: `links-and-authority`)
- [ ] External links authoritative, each tied to a claim, all verified
- [ ] Schema type matches page; markup matches visible text; validated

Trust and honesty
- [ ] All specifics verified or tagged and tags resolved; citations name publisher and page
- [ ] Each claim checked against 2+ sources (or marked as original research with method)
- [ ] Visible author, publish and updated dates; disclosures present
- [ ] No banned words or phrases; passes read-aloud test
- [ ] Page is within the site's topical scope and does not duplicate another page

## 100-point rubric (content page)

| Area | Points |
|---|---|
| Title | 10 |
| Meta description | 10 |
| Heading structure | 15 |
| Content depth | 25 |
| Search intent match | 15 |
| Technical/on-page SEO (links, schema, alt, slug) | 15 |
| Readability | 10 |

Bands: 90-100 ship; 80-89 minor tweaks; 70-79 fix flagged items; 60-69 significant revision; under 60 rewrite.

Alternative weighting for brand-sensitive work (sums to 100): on-page SEO 40, content quality 30, linking 20, brand and authority 10 (voice, no AI tells, stats verified, no red-line claims). Industry variants shift weights (for example a SaaS page may weigh linking higher). Pass thresholds: express 65, standard 75, expert 85.

For a quick draft score, rate 10 factors out of 10: title, meta description, H1, keyword placement, H2s, internal links, external links, FAQ, readability, word count/coverage.

## Automatic fails

Duplicate title on the site; missing H1 or multiple H1s; zero statistics or specifics; coverage far below the competitive median; no FAQ/PAA coverage where PAA exists; no schema where the page type expects it; density above 3%; unverifiable numbers presented as fact.

## Auto-fix vs ask

| Auto-correct and log in a "Changes made" table | Ask first |
|---|---|
| Meta over 160 chars; title over 60 chars | H1 wording (brand voice) |
| Missing alt text | Density under 0.5% |
| Duplicate H2s (differentiate with modifiers) | Tone shifts |
| Density over 2% (swap in variants) | Claim strength ("best" to "top-rated" for compliance) |
| Missing TOC on 3+ H2 articles | Length more than 30% off target |
| Paragraphs over 5 sentences | Removing or replacing external links |
| | Unverifiable statistics |

## Fix loop

Maximum 3 QA rounds. Each round fixes only the listed FAIL items; verify each fix by re-reading the changed text before the next round.

## Quality report layout

Overall score and band; critical issues (must fix); warnings; link verification counts with replacements; brand compliance checks; changes made; data-source labels (automated, user-supplied, estimated).

## Publish-readiness gate (rubric audit for a finished page)

Use when the question is "is this ready to publish" or when a deeper audit than the score above is needed. Score a checklist of about 10 items per dimension across eight dimensions in two groups.

| Group | Dimensions |
|---|---|
| Content body (citability) | Contextual clarity (intent match, direct answer, defined terms, closure), Organization (structure, scannability), Referenceability (sourced, quotable, verifiable data), Exclusivity (original data, firsthand material, information gain) |
| Source credibility | Experience (first-person evidence), Expertise (credentials, depth), Authority (recognition, citations), Trust (disclosure, accuracy, transparency) |

Scoring: each item Pass 10, Partial 5, Fail 0; dimension score = scored points / (scored items x 10) x 100. Content-body score = mean of its four dimensions; credibility score = mean of the other four. Weight dimensions by content type (a product review weighs exclusivity and experience above authority; a how-to guide weighs clarity and organization), state the weights used, and rank fixes by weight x points lost.

Not assessable items (backlinks, brand recognition, site-level schema): mark N/A with the reason and exclude them. If more than half of a dimension is N/A, flag it "insufficient data", drop it from the weighted total and renormalise the remaining weights to 100%. Do not penalise a page for signals visible only at site level.

Veto items override every score; check them first:
- Undisclosed commercial relationship (affiliate, sponsorship, own-product bias): add the disclosure at the top of the page.
- Intent mismatch between title and opening and what the query asks for: rewrite title and first paragraph.
- Inconsistent facts (numbers, names, dates contradicting each other or the sources): verify all data before publishing.

Verdict: SHIP (no veto, dimensions above threshold), FIX (issues, no veto), BLOCK (any veto). State it first in the report.

Stop and ask only when: content is below the minimum for its type (about 300 words for articles, 150 for product or landing pages, FAQ under 3 substantial entries), the content type cannot be detected, the page is mostly media (audit transcript, alt text, or skip), or a veto fires (stop to fix, or finish the audit and flag). Do not stop for individual Partial scores, missing tool data, or a low overall score; the report is the deliverable. When the type is not given, detect it and state the assumption. Re-audit after fixes to confirm gains and catch regressions.
