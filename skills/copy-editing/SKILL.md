---
name: copy-editing
description: >-
  Edit, review, score and audit existing marketing copy without rewriting it.
  Seven sweeps (clarity, voice, so-what, prove-it, specificity, emotion, zero
  risk), quick word and sentence cuts, plain-English substitutions, readability
  metrics with a scorer script, weighted copy scoring, an A-D page rubric and
  line-by-line review reports. Use when the user says "edit this copy", "review
  my copy", "copy feedback", "proofread", "polish this", "tighten this", "make
  this better", or asks to score or audit copy, a landing page or a site's
  messaging. Not for writing new copy (use copywriting), page structure or
  conversion audits (landing-page-copy), defining a brand voice (brand-voice),
  positioning or value propositions (positioning-messaging) or interface text
  (ux-writing).
---

# Copy Editing

Edit, do not rewrite. The job is to make existing copy clearer, more specific, more credible and lower-friction while keeping the author's message and voice. Multiple focused passes beat one unfocused review.

## Core rules (in order of importance)

1. **Know goal, audience and desired action before editing.** If missing, ask: goal (awareness, conversion, retention), target action, audience, brand voice (casual, professional, playful, authoritative), known concerns, available proof (testimonials, data, case studies). Editing without this guarantees misaligned feedback. Read any product or brand context file in the project first; a brand voice guide, if present, overrides your taste on voice, tone and style. Project style rules beat defaults.
2. **Read once without editing.** Mark problems; do not fix on the first read.
3. **One dimension per pass.** Multi-concern edits hide problems. Use the seven sweeps below.
4. **Never change the core message.** Never alter quotes or testimonials. Every edit states its reason (a principle, not a preference). Preserve the author's voice.
5. **Never invent proof.** Sample numbers in examples are illustrative. If no real number, fact or testimonial exists, soften the claim, leave an explicit placeholder, or ask the author. Fabricated stats destroy trust and create legal exposure.
6. **Prioritize by conversion impact over writing taste.** Order: value proposition and headline, CTA clarity, missing proof, specificity, then grammar and polish.
7. **Deliver collaboratively.** Present findings sweep by sweep (not one dump), propose concrete edits (never just identify problems), let the author decide voice-level judgment calls, then re-check earlier sweeps. Rewrite the author's file inline only when permitted.

## The seven sweeps

Run in this order. Structural problems (clarity) must be fixed before tone, and persuasion layers (proof, emotion, risk) only work on clear, specific copy. For quick reviews use the quick pass instead.

| # | Sweep | Question | Typical fix |
|---|---|---|---|
| 1 | Clarity | Understood on first read? | Split sentences, name the pronoun's referent, explain or cut jargon, supply missing context, unbury the point. One main idea per section ("Rule of One"); copy addresses the reader ("You Rule"). |
| 2 | Voice and tone | Same personality throughout? | Unify formality, "we" vs "the company", mood shifts, off-brand word choices. Read aloud. |
| 3 | So what | Why should the reader care? | After each claim ask "so what?"; add a "which means..." bridge from feature to outcome. |
| 4 | Prove it | Is each claim substantiated? | Named testimonial, number with source, case study, third-party validation, guarantee, logos, review score; otherwise soften. |
| 5 | Specificity | Concrete or vague? | Replace "improve/enhance/optimize" with numbers, timeframes, examples; delete what cannot be made specific (it is probably filler). |
| 6 | Heightened emotion | Does the reader feel anything? | Name the pain of the current state, sensory language, micro-stories, reflective questions. Emotion serves the message; no manipulation. |
| 7 | Zero risk | What makes the reader hesitate near the CTA? | Answer each hesitation: guarantee, free trial, no card required, cancel anytime, proof beside the CTA, stated next step, privacy assurance, no hidden costs. |

Example (So what): "Our platform uses AI-powered analytics" becomes "Our analytics surface insights you'd miss manually, so you make better decisions in half the time" (only if "half the time" is true).

Return path: after each sweep re-check every earlier one (after 3: 2, 1; after 7: 6 down to 1), because added proof and emotion lengthen sentences and shift tone. Stop when a full pass finds nothing new. Procedure, examples and specificity table: [references/seven-sweeps.md](references/seven-sweeps.md).

## Quick pass (when a full review is not warranted)

- **Cut:** very, really, extremely, incredibly, just, actually, basically, "in order to" (-> "to"), optional "that", "things", "stuff".
- **Replace:** utilize/leverage -> use; implement -> set up; facilitate -> help; innovative/cutting-edge -> new; robust -> strong; seamless -> smooth. Full A-Z table, phrases to delete and structural cuts: [references/plain-english-alternatives.md](references/plain-english-alternatives.md).
- **Sentences:** one idea each, front-load the point, vary length, about 25 words is a ceiling (aim under 20 for web), at most 3 conjunctions. Active voice; kill nominalizations ("make a decision" -> "decide"); no exclamation points.
- **Paragraphs:** one topic, 2-4 sentences on web, strong first sentence, white space for scanning.

Editing style rules (confident over hedged, honest over sensational, three-pass shortcut, claim discipline, analytical long-form register): [references/style-rules.md](references/style-rules.md). AI-sounding wording is covered by the `copywriting` skill's AI-ism blocklist; do not restate it here.

## Common copy problems

| Problem | Symptom | Fix |
|---|---|---|
| Wall of features | Says what it does, not why it matters | "which means..." after each feature |
| Corporate speak | "Leverage synergies to optimize outcomes" | Ask how a person would say it |
| Weak opening | Company history, vague claim | Lead with the reader's problem or outcome |
| Buried or vague CTA | Ask is late, unclear or missing | Obvious, early, repeated; verb plus benefit |
| No proof | "Customers love us" | Named testimonials, numbers, case references |
| Generic claim | "We help businesses grow" | Who, how, by how much |
| About us, not the reader | More "we/our" than "you/your" | Search "we/our" and flip |
| Mixed audience or message | Speaks to everyone; several messages per page | One audience, one message |
| Feature overload | Every capability listed | Keep 3-5 benefits that matter to that audience |
| Clever over clear | Wordplay hides the point | Say the plain thing |
| Wall of text | No breaks; fails on mobile | Short paragraphs, subheads, bullets; check on a phone |
| Fake urgency | Countdown or scarcity that is not real | Remove it or state the real deadline |

Flag proactively, without being asked:
- No stated goal or audience: ask before starting.
- Multiple tone shifts: quote the exact lines under Voice.
- Features outnumber benefits 2:1 or more: raise So What first; it is the most common conversion killer.
- Superlatives without proof ("best", "leading", "most trusted"): flag each under Prove It.
- Vague or buried CTA: call it out first, under Zero Risk; it is the highest-impact fix.

## Measuring: readability

Run the scorer on the copy for Flesch Reading Ease, Flesch-Kincaid grade, sentence and word length, passive voice %, adverb density and filler words per 100 words:

```bash
python3 scripts/readability_scorer.py --file copy.txt        # human-readable report
python3 scripts/readability_scorer.py --file copy.txt --json # for pipelines
cat copy.txt | python3 scripts/readability_scorer.py         # stdin
```

Always pass `--file` or pipe text: with no input (or empty stdin) the script scores built-in demo text. Script: [scripts/readability_scorer.py](scripts/readability_scorer.py).

Targets are heuristics, not standards: Flesch Reading Ease 60-80 for most marketing copy; grade level by medium (social about 5th, email 6-8th, landing page 7-8th, blog 8-9th, technical docs 10-12th); passive voice under 10% of sentences; adverbs under 5% of words; 0-3 filler words per 100 words. Automated counts are approximate (syllable heuristics, passive false positives, sentence-splitting errors): use them for trends and before/after comparison, never as pass/fail, and do not dumb down precise terminology to hit a number. Formulas, bands, full targets and pitfalls: [references/readability-metrics.md](references/readability-metrics.md).

## Measuring: scoring scales

Pick one scale per report. All weights are hand-set, not validated against conversion data: use scores to compare drafts or variants, not to predict performance.

| Scale | Use for | Range |
|---|---|---|
| Weighted copy score | Single short pieces and variants (ads, posts, emails): hook 25, emotional resonance 25, technique 20, specificity 15, CTA 10, compliance 5 | 0-100 |
| 100-point page rubric | Final scoring of a page draft while writing: headline x4, clarity, persuasion, proof, CTA x3, voice, objection handling x2 | 0-100; 85+ ship |
| A-D page rubric | Auditing an existing page: value proposition, clarity, persuasion, CTAs, microcopy, tone, grammar; strict standard | A-D per category |
| Quick triage | First pass only: 8 factors rated 1-5 | 8-40; under 24 rewrite |
| Copy health check | Fast yes/no gate: 8 questions | under 6 yes: rewrite |

Specs, grade bands, compliance check, output contract, LLM-scoring rules and multi-page site audit: [references/scoring-and-page-rubric.md](references/scoring-and-page-rubric.md). Conversion audits and experiment ideas for a page belong to `landing-page-copy`; detailed interface-text rules for the microcopy category belong to `ux-writing`.

## Review modes and reporting

Choose the output that matches the ask:

| Request | Output |
|---|---|
| Full review | Seven-sweep report with proposed edits |
| Quick pass | Word- and sentence-level edits |
| Checklist run | Pass/fail per section plus priority fixes |
| Single sweep | Focused before/after examples |
| Final polish | Clean edited copy plus list of changes made |
| Line-by-line audit | Table: Location, Original (verbatim), Issue or rule, Suggested fix |
| Quick scan | Top 5 issues only |
| Score or page audit | One scale from the table above |

Reporting conventions:
- Bottom line first (overall copy health), then findings sweep by sweep, ordered by conversion impact.
- Each issue: what is wrong, why it hurts conversion, how to fix it.
- Tag each finding: **clear improvement**, **judgment call**, or **needs author input**.
- Quote original text verbatim; cite the rule. For subjective tone choices offer two options instead of picking silently.
- Rewrites must fit UI limits (button width, card height, character caps).
- In analysis-only tasks stay read-only; apply fixes only when asked.

Four-phase structured review (context, style-guide resolution, line-by-line, report), report template and AI-writing tells: [references/review-report.md](references/review-report.md).

## Final checklist

- Goal, audience and desired action known; read once unedited.
- Clarity: first-read comprehension, jargon explained, pronouns clear.
- Voice: formality consistent, no mood jumps, reads well aloud.
- So what: every feature tied to a benefit.
- Prove it: claims substantiated, proof specific and attributed, no unearned superlatives.
- Specificity: vague words replaced, numbers and timeframes present, filler gone.
- Emotion: pain feels real, aspiration feels reachable.
- Zero risk: objections answered near CTA, next step explicit, risk reversal stated.
- No typos, consistent formatting and terminology, no placeholder or broken interpolation (`{name}`, lorem ipsum), links work, core message unchanged.

## Related skills

- `copywriting`: the copy needs writing or rewriting from scratch, frameworks, headlines, the AI-ism blocklist, testing.
- `landing-page-copy`: page structure, section order, conversion audits and experiments.
- `brand-voice`: the copy is off-brand, or a voice definition or voice guide is needed.
- `positioning-messaging`: the core message or value proposition itself is wrong.
- `ux-writing`: buttons, errors, empty states and other interface text.
- Optional, if installed: `ai-writing-patterns-and-humanizing` (full AI-writing tell catalogue), `headlines-hooks-and-taglines` (headline variants).

Boundaries: content strategy, social adaptation and A/B test design are separate tasks; hand off rather than expanding the edit.
