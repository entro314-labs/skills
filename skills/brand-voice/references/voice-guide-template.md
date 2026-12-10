# Voice Guide Template

Use this skeleton to produce or audit a brand voice guide (the verbal identity). Keep the finished guide short enough that a writer, or an AI prompt, can apply it without interpretation.

The full verbal identity has eight components; the sections below cover each:

| # | Component | Section |
|---|---|---|
| 1 | Voice attributes: 3-5 traits with definitions and "this but not that" | 1-3 |
| 2 | Tone guidelines: adaptation across contexts, channels, emotional states | 4 |
| 3 | Messaging architecture | Link to the `positioning-messaging` output; don't rewrite it here |
| 4 | Naming conventions: product and feature naming system | 5 |
| 5 | Verbal distinctive assets: ownable phrases, signature words | 5 |
| 6 | Vocabulary guidelines: use/avoid, jargon policy, inclusive language | 6 |
| 7 | Grammar and mechanics: contractions, punctuation, emoji policy | 7 |
| 8 | Examples library: before/after rewrites, good/bad pairs | 9-10 (the most-used part; invest here) |

Add an AI-usage section (11): voice guidelines that don't work as AI instructions go stale immediately.

## 1. Voice summary

2-3 sentences: who the brand sounds like and how it relates to the reader. Prefer a relationship image ("a knowledgeable friend, not a salesperson") over adjectives.

## 2. Voice attributes (3-5)

For each attribute:

| Part | Content |
|---|---|
| Definition | What the attribute means in this brand's terms |
| This but not that | The constraint that prevents misreading ("confident but not cocky") |
| How it sounds | 2-3 bullets (sentence length, word choice, stance) |
| On-brand example | One real sentence that embodies it |
| Off-brand counter-example | One sentence that violates it |

Sample on-brand / off-brand pairs:

| Attribute | Do | Don't |
|---|---|---|
| Confident | "This works." | "This might work." |
| Clear | "Sign up free" | "Complete registration" |
| Helpful | "Save 2 hours" | "Advanced automation" |

## 3. Voice spectrum

Score 1-5 on each scale and write a one-line rationale per scale. Avoid 3 on every scale.

| Scale | 1 | 5 |
|---|---|---|
| Formality | Formal | Casual |
| Seriousness | Serious | Playful |
| Energy | Reserved | Enthusiastic |
| Complexity | Technical | Simple |
| Attitude | Respectful | Irreverent |

## 4. Tone by context

| Context | Tone | Energy |
|---|---|---|
| Marketing | Confident, enthusiastic, benefit-focused | High |
| Support | Empathetic, calm, reassuring, patient, clear | Medium-low |
| Error messages | Empathetic, solution-oriented | Low |
| Legal | Clear, direct, neutral, formal, precise | Low |
| Product UI | Concise, action-oriented | Low-medium |
| Social | Casual, conversational, playful, reactive | Varies |
| Newsletter | Personal, valuable | Medium |

By situation (good news, bad news, onboarding, upsell, win-back, complaint, support, legal) and by reader state (happy, confused, frustrated, anxious): use the tables in `SKILL.md`. Interface microcopy detail: `ux-writing`.

Channel adjustments (voice constant, tone shifts): professional networks more formal, minimal emoji, insight-led; short-post networks punchy and reactive; visual networks lifestyle-led; short-video platforms casual and entertainment-led.

## 5. Naming and distinctive assets

- Naming system: how products, features, plans and tiers are named (descriptive vs coined, length, pattern), with examples.
- Verbal distinctive assets: ownable phrases, signature words and one signature line the brand repeats across touchpoints. Tagline development: `positioning-messaging`.

## 6. Vocabulary

Three lists:

| List | Columns |
|---|---|
| Words we love | Word, why it fits |
| Industry terms | Term, when to use it, plain alternative |
| Branded terms | Term, definition, usage sentence |

Jargon policy: which audiences get technical terms, and whether to define on first use.

Banned/avoid table (word, why, use instead):

| Avoid | Why | Use instead |
|---|---|---|
| synergy | Vague | collaboration |
| leverage | Jargon | use, apply |
| revolutionary | Unprovable hype | better, improved (with a specific) |
| seamless | Empty promise | smooth, easy |
| best-in-class | Unverifiable | a specific, sourced claim |

Exclusionary terms: guys -> everyone, team, folks; man-hours -> work hours; whitelist -> allowlist; master/slave -> primary/secondary.

## 7. Mechanical style decisions

Decide and record each; undecided items become inconsistency.

- Oxford comma: yes/no.
- Exclamation points: sparingly or never.
- Emoji: social only, or never.
- Headline and CTA case: Title Case or sentence case.
- Contractions: yes/no.
- Person: first person (we/I) and second person ("you", always).
- Numbers: spell out one through nine, numerals from 10; percentages as 25%; money as $10.
- Names: product names always capitalized; feature names lowercase unless trademarked.

## 8. Rhythm and formatting

Typical sentence and paragraph length, how pieces open, header style, list use, emphasis, where CTAs sit and how they are worded.

## 9. Phrase bank

3 on-brand phrases and 3 off-brand phrases, each with the reason.

## 10. Examples library and Do / Don't rules

- Before/after rewrites of real copy, one per common content type (homepage line, email opener, support reply, error, social post), each with the reason for the change.
- 3-5 Do and 3-5 Don't rules. Each must be checkable on a draft ("open with the reader's problem, not 'We'").

## 11. AI usage

- The 3-5 attributes distilled, each with a one-line explanation.
- Extensive on-brand and off-brand examples (models follow examples more reliably than adjectives).
- Ready-to-use prompts: a drafting prompt and an editing prompt that embed the attributes, spectrum, banned words and examples. Preservation workflow: [ai-voice-preservation.md](ai-voice-preservation.md).

## Audit procedure for existing copy

1. Read the whole piece, then compare against the attributes and spectrum.
2. Flag sections whose rhythm or vocabulary differs sharply (drift, often a different writer or an AI patch).
3. Check tone against the situation and reader-state tables.
4. Scan for banned words, filler and mechanical-style violations.
5. Rewrite flagged lines and give a reason per rewrite.

Keep the guide alive: schedule audits and keep the examples library current; a guide that is created and then forgotten stops being used.

## Guideline document outline (full brand book)

Purpose and values; positioning one-liner; story summary; voice, tone, words to avoid and prefer; logo rules; colors (HEX, RGB, CMYK); typography; imagery. This skill covers the verbal parts; visual specs apply the same decisions across surfaces, so keep the verbal and visual guides consistent.
