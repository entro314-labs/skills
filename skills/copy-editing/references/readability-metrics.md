# Readability metrics

Measure with [../scripts/readability_scorer.py](../scripts/readability_scorer.py) (`--file path`, stdin, `--json`). With no input or empty stdin it scores built-in demo text, so always pass the copy.

## What the script reports

| Field | Meaning | Script target |
|---|---|---|
| Flesch Reading Ease | 0-100, higher is easier; band label | 60-80 |
| Flesch-Kincaid grade | US school grade | none (see targets below) |
| Stats | words, sentences, average sentence length, average word length, syllables per word | |
| Passive voice | count and % of sentences | under 10% |
| Adverb density | "-ly" words as % of words, with examples | under 5% |
| Filler words | count, breakdown, per 100 words | 0-3 per 100 words |

The overall score it prints is the rounded Reading Ease. Filler list it counts: very, really, just, actually, basically, literally, honestly, totally, absolutely, definitely, certainly, obviously, clearly, quite, rather, somewhat, fairly, pretty, simply, truly, genuinely, essentially.

## Formulas

- Flesch Reading Ease = 206.835 - 1.015 * (words / sentences) - 84.6 * (syllables / words); clamp to 0-100.
- Flesch-Kincaid Grade = 0.39 * (words / sentences) + 11.8 * (syllables / words) - 15.59.

| Reading Ease | Band |
|---|---|
| 90+ | very easy (about 5th grade) |
| 80-89 | easy (6th) |
| 70-79 | fairly easy (7th) |
| 60-69 | standard (8th-9th) |
| 50-59 | fairly difficult (10th-12th) |
| 30-49 | difficult (college) |
| under 30 | very confusing (professional) |

## Targets (heuristics, not standards)

| Metric | Target |
|---|---|
| Flesch Reading Ease | 60-80 for most marketing copy |
| Flesch-Kincaid grade | about 6-8 for general audiences; by medium below |
| Average sentence length | under ~20 words (hard ceiling ~25) |
| Paragraph length | 2-3 sentences (2-4 acceptable on web) |
| Passive voice | under 10% of sentences |
| Adverb density | under 5% of words |
| Filler words | 0-3 per 100 words |

By medium:

| Medium | Grade level | Words per sentence |
|---|---|---|
| Social | ~5th | 8-12 |
| Email | 6-8th | 10-15 |
| Landing page | 7-8th | 12-18 |
| Blog | 8-9th | 15-20 |
| Technical docs | 10-12th | 18-25 |

Adjust for audience: technical or B2B-expert copy may legitimately score lower; do not dumb down precise terminology to hit a number. Writing-time readability rules (short sentences, rhythm, scannable formatting) live in the `copywriting` skill.

## Pitfalls when automating

- Syllable counts from a vowel-group heuristic with a silent-e rule are approximate; scores are rough. Compare drafts of the same piece (trend); do not quote absolute grades.
- Passive detection by "be-verb + word ending in -ed" misfires on adjectives ("is excited"); treat the percentage as an upper bound.
- Sentence splitting on `[.!?]` plus whitespace mishandles abbreviations and decimals ("e.g.", "3.5").
- "-ly" adverb detection needs a stop list (family, early, only, likely, daily, July...).
- Headlines, bullets and buttons have no terminal punctuation; exclude or special-case them, or they merge into one long "sentence".
