# AI Patterns, Voice and Heuristic Detection

The full AI-tell catalogue (vocabulary tiers, pattern fixes, severity triage, rewrite method) lives in `ai-writing-patterns-and-humanizing`, if installed; this file keeps the short list and checks a content draft needs.

Default voice: plain, specific, human sentences. Avoid both filler and jargon. Specifics (tests run, numbers observed, named constraints) are the main differentiator from generic machine-style text.

## Rewrite triggers

| Category | Examples |
|---|---|
| Words | delve, tapestry, seamlessly, robust, leverage, harness, elevate, revolutionize, paradigm, synergy, holistic, empower, unlock, unleash, nestled, mosaic, game-changer, cutting-edge (unless about technology), "landscape" and "navigate" used metaphorically |
| Phrases | "at the end of the day", "without further ado", "it's no secret that", "in today's fast-paced world", "in conclusion", "in summary", "to sum up", "it's worth noting", "dive into", "deep dive", "unlock the potential", "Whether you're a ... or a ..." |
| Structures | Rhetorical questions used as transitions; triple-adjective stacks ("powerful, intuitive and elegant": pick one and prove it); conclusion clichés; generic intros; throat-clearing openers ("It's important to understand that ...") |
| Density | Em dashes over ~1 per 200 words (review heuristic, not a rule); sentences over 35 words |

## Per-section AI-tell check

After each H2, check only these four and rewrite only flagged sentences:
1. Banned words or phrases
2. Sentences over 35 words (split)
3. Throat-clearing openers (cut)
4. Em-dash density

Read-aloud test for the intro, conclusion and CTA: if it sounds like press copy, rewrite conversationally.

## Voice calibration

Score formality, energy and technical depth from 1 to 5 using 3 or more samples of the brand's own blog copy (prefer blog over homepage). Fewer than 3 samples: default formality 3, energy 3, technical depth 2. Practical tone rules: lead with the reader's pain before the product; practical benefits over adjectives; objective data without confrontation; hedge only where uncertainty is real.

## Heuristic text-statistics check (optional QA, not proof)

Use on body copy only (strip navigation, headers, footers). It is a style heuristic: thresholds are uncalibrated, and short texts, technical documentation, glossaries and list-heavy pages produce false positives. Never present the result as proof of authorship.

| Check | Weight | Flag | Warn | Pass |
|---|---|---|---|---|
| Sentence-length standard deviation (split on . ! ?, skip abbreviations) | 20 | under 3 words | 3-6 | over 6 |
| Type-token ratio (lowercase tokens; 500-word windows, worst window; also report full-text TTR; under 500 words use full text) | 20 | under 0.40 | 0.40-0.55 | above 0.55 |
| Stock phrases (list above, plus 3+ word phrases repeated 3+ times, excluding stop-word-only n-grams, code and proper nouns); 25 points per phrase, cap 100 | 20 | scored directly | | |
| Hedging per 1,000 words (may, might, could, perhaps, arguably, typically, in some cases, generally speaking) | 15 | over 8 | 4-8 | under 4 |
| Paragraph-length standard deviation (ignore paragraphs under 5 words) | 10 | under 15 | 15-30 | over 30 |
| First-person experience markers ("I tested", "in my experience", "we tested", "our team"); only for opinion or review content | 15 | 0 markers | 1-2 | 3+ |

Flag = 100 points, warn = 50, pass = 0; composite is the weighted average. Bands: 0-30 varied and specific, 30-60 mixed, 60-100 monotone or generic. The score measures stylistic monotony, not authorship. Weight the phrase list low (human writers use these phrases too).

What to do with a high score: add specific experience (tests, numbers, constraints), vary sentence and paragraph length, delete stock phrases, replace hedges with specific claims, add concrete first-person detail where the content type allows it. Do not add fake first-person experience to reference content.
