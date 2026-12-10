# Titles and Meta Descriptions

## Title length and display

| Surface | Budget |
|---|---|
| Google desktop/mobile | about 50-60 characters (pixel-width truncation; the character band is a proxy) |
| Bing | about 55-60 |
| Social cards (og:title / twitter:title) | about 60-70 |
| CJK-script titles | about 30 characters (wider glyphs) |

Character check: `title.length` is sufficient for the band; confirm borderline cases in a SERP preview.

## Formula families (pick one that matches content type)

| Content type | Formula |
|---|---|
| Step-by-step guide | How to [Outcome] ([Year or qualifier]) / How to [Goal] in [Timeframe] / ... Without [Objection] / ... (Even If [Limitation]) / ... Like [Expert] |
| List | [N] [Topic] Tips / Mistakes / Ways; [N] [Adjective] [Topic] [Qualifier] (use the real count of sections; specific numbers, under ~30) |
| Pillar | [Topic]: The Complete Guide ([Year]) / The Complete Guide to [Topic] / [Topic]: The Ultimate Guide for [Audience] / Everything You Need to Know About [Topic] |
| Definition / question | What Is [Topic]? [Clarifier or Benefit] / Why [Action] [Result] / Should You [Action]? [Answer] / When Should You [Action] |
| Comparison | [A] vs [B]: [Differentiator] / [A] vs [B]: Which Is Better for [Use Case]? / [A] or [B] for [Audience] |
| Alternatives | [N] Best [A] Alternatives (Free and Paid) |
| Mistakes | [N] [Topic] Mistakes [Qualifier] / Stop [Wrong]. Do [Right] Instead / Why Your [Topic] Isn't Working (And How to Fix It) |
| Checklist | [Topic] Checklist: [N] Must-Have Items |
| Before/after | From [Bad State] to [Good State]: [Method] |
| Curiosity | What [Experts] Know About [Topic] (That You Don't); sparingly, and only if the content delivers |
| Pricing | [Product] Pricing: [Value] |
| Tool | Free [Tool]: [What it does] |
| Local service | [Service] in [City] \| [Brand] or Best [Service] in [City] ([Year]) |
| Warning | Warning: [Problem] [Consequence] |

Selection rule: guide gets how-to; definition gets "What Is"; comparison gets "A vs B"; local service gets "[Service] in [City]".

## Power words

| Type | Examples | Caveat |
|---|---|---|
| Urgency | Now, Today, Fast | Only if time-sensitive |
| Value | Free, Complete | Must be true |
| Specificity | exact number, Step-by-Step, Checklist | Strongest default |
| Curiosity | open-loop phrasing | Page must pay it off |
| Authority | Expert, Proven | Only if actually expert |
| Emotion | Mistakes, Worst | Do not overdo |

Use at most one per title. Elements that tend to help CTR: specific numbers, a timeframe when relevant, brackets or parentheticals, naming the audience ("for Small Businesses"). Do not quote CTR uplift percentages for brackets, questions, or numbers; published figures vary widely and are unreliable.

## Title audit procedure

1. Search the target term; compare the title with the top results.
2. Confirm it states a benefit and matches the dominant intent (informational, commercial, transactional, local).
3. Confirm the primary term sits in the first half and nothing important is past character 60.
4. Confirm uniqueness across the site (export all titles, sort, look for duplicates).
5. Confirm title and H1 agree in topic. On content pages the H1 may be longer than the title and worded differently; the title stays accurate to the content.

## Meta description

- About 150-160 characters desktop; 120-130 for conservative mobile safety (rough figure).
- Formula A: [What the page offers] + [benefit] + [CTA].
- Formula B: [Value prop] [service] in [location]. [Differentiator]. [CTA].
- Drafting frameworks: AIDA (Attention, Interest, Desire, Action), PAS (Problem, Agitate, Solve), Benefit + Proof + CTA.

Templates by page type:

| Page | Template |
|---|---|
| Blog | Learn [topic] with our [qualifier] guide. Covers [point 1], [point 2], [point 3]. [CTA] |
| Service | Expert [service] in [city]. [Credential]. [Guarantee]. Book online or call [number]. |
| Local | [Service] in [city] by [brand]. [N] years experience. [Rating]. Call [phone] today. |

Rules: one concrete element (number, price, timeframe, guarantee) when true; unique per page; matches the page; natural primary-topic mention; never invented ratings or guarantees.

Scoring (5 points): keyword 1, length band 1, CTA 1, unique 1, accurate 1. A short, vague, no-CTA description scores about 3/5.

## CTR context

Click-through falls steeply from position 1 to position 3 and beyond; absolute figures vary by study, vertical and SERP layout, so quote none. Use it to prioritize pages ranking 2-10 with weak titles/descriptions, not as a forecast.

## A/B testing titles and descriptions

Rewrite triggers: CTR well below your own median for pages at the same average position (read CTR from search-console-type data; method in the `search-performance-monitoring` skill); ranking but not getting clicks; competitor titles have become stronger; the content was substantially updated.

1. Pick pages with stable impressions and a CTR below the typical range for their average position.
2. Change one element at a time (formula, number choice, power word and its position, question vs statement, year on/off, brackets on/off, benefit framing, modifier, description CTA).
3. Compare CTR for equal-length periods before and after, holding position roughly constant.
4. Keep the change for at least 2-4 weeks; the engine may rewrite the snippet, so check which version is displayed.

## Multi-language

Translate the formula, not the literal phrase; adjust length by script; do locale-specific keyword research; set `og:locale` per version.
