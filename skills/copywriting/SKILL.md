---
name: copywriting
description: >-
  Write, rewrite or review persuasive marketing and sales copy for a single asset:
  ads, sales copy, emails and subject lines, headlines, subheadlines, CTAs, product
  descriptions, social posts, lead-gen and cold-outreach messages, and individual
  sections of homepage, pricing, feature or about pages. Applies customer-language
  research, Schwartz awareness levels, framework selection (AIDA, PAS, PASTOR, BAB,
  FAB, 4Ps, TIMER, Hormozi value equation), headline formulas, proof, objection
  handling, urgency and persuasion ethics, language rules with an AI-ism
  blocklist, testing basics and a pre-flight checklist. Triggers on "write copy",
  "headline", "CTA", "ad copy", "email copy", "product description", "value prop
  copy", "persuasive writing", "cold email". For whole pages of any type (landing,
  home, pricing, sales, about) use landing-page-copy; for positioning use
  positioning-messaging; for editing or scoring a draft use copy-editing; for brand
  voice and stories use brand-voice; for interface text use ux-writing.
---

# Copywriting

Copywriting moves one reader toward one decision. Research and structure decide the result more than wordsmithing: research before writing, framework before words, checklist before publishing.

> Great copy is discovered, not written. Find the words your buyer already uses, then play them back.

## Core rules (ordered by importance)

1. **Positioning comes first.** If the positioning is wrong, no copy saves it. When the problem is what to say rather than how to say it, use `positioning-messaging`.
2. **Clarity beats cleverness.** If clear and creative conflict, choose clear. One job per sentence, one idea per section. Puns and humour only when clarity is free.
3. **Specific beats vague.** "Cut weekly reporting from 4 hours to 15 minutes" beats "Save time on your workflow". Exact numbers read as credible; use only real ones.
4. **Customer's words, not company language.** Mirror phrases from reviews, tickets, calls and forums. Never invent them.
5. **Reader-first.** Open on the reader's problem or outcome, never "We..." or the company name. Keep "you" well ahead of "we" (aim for at least 3:1).
6. **Benefits over features.** Feature, then benefit, then outcome, bridged with "which means...". Write at the "so what" level.
7. **Copy channels existing desire; it does not create it.** Find the desire the reader already has and intensify it.
8. **One primary action.** One CTA per piece (per section on long pages, always the same action). Multiple asks dilute attention.
9. **Proof over claims.** Every claim needs evidence nearby. After a bold claim, the next line answers "prove it".
10. **Preempt objections** before the final CTA; do not wait for them.
11. **Honest over sensational.** No fabricated statistics, testimonials, guarantees, urgency or "early signals". Persuasion becomes manipulation when it bypasses informed choice by distorting reality.
12. **Direct and confident.** Lead with value, not qualifications; cut "very", "really", "almost"; no exclamation points. Read it aloud: if nobody would say it, rewrite.

## Workflow

### 1. Gather context

Check for existing product and brand context first (product-marketing context docs, the project CLAUDE.md, brand guidelines, prior messaging). A brand voice guide overrides the general voice rules here. Ask only for what is missing; otherwise state assumptions and proceed.

- **The one reader**: one specific person, not a demographic range. Their problem, what they already tried, their dream outcome, the objection they will raise.
- **Awareness and traffic source**: what the reader saw or knows before this piece (step 3).
- **The one action**: the primary action and any secondary one; what belief, feeling or action must change.
- **Format and channel**: ad, page, email, description, script, outreach; length and channel limits.
- **Offer and proof**: differentiation, key transformation, real numbers, testimonials, case studies, credentials.

Brief-lock mode (optional): if the user asks for a formal brief, summarise goal, audience, value proposition, CTA, awareness level and assumptions, then wait for confirmation. Do not require it for every request.

### 2. Collect customer language first

Never write cold. Collect customer language before drafting, then copy it and tighten it, keeping their nouns and verbs. Keep a message bank that maps each verbatim quote to where it gets used: pain to the headline, outcome to the subheadline, objection to the FAQ or objection section. Best sources: support tickets and chat logs, sales-call recordings, reviews (competitors' negative reviews too), forums and community threads, survey answers. Sources, tagging, verbatim rules, the gold-phrase test and the VoC brief live in `positioning-messaging` (its `references/voice-of-customer.md`).

Never invent customer language, statistics, testimonials or guarantees. Where proof is missing, insert a visible placeholder such as `[PROOF NEEDED: metric]`.

### 3. Set the awareness level

Match the message to where the reader is, not where you want them to be (Eugene Schwartz). Most copy fails by targeting the wrong level. Less aware means longer copy.

| Level | Reader knows | Lead with | Copy's job |
|---|---|---|---|
| Unaware | Not that they have a problem | Story, surprising fact, question naming a symptom | Make the problem visible; educate, do not sell |
| Problem-aware | The pain, not the fix | Their pain in their words, then "a better way exists" | Show the cost of inaction; name the solution category |
| Solution-aware | Fixes exist, not yours | Mechanism, case study, proof | Differentiate with proof |
| Product-aware | You, but has not bought | Offer, guarantee, bonuses, proof | Remove the last objections; stack value |
| Most-aware | Ready, needs a nudge | Price, deal, deadline, CTA | Close; get out of the way |

Traffic temperature: cold (paid ads, cold social) is usually unaware to problem-aware, so open with the problem or a story, never the product. Warm (email list, podcast, blog) is solution- to product-aware, so open with proof and differentiation. Hot (retargeting, sales follow-up, checkout) is most-aware, so open with the deal and guarantee. Per-level rules and examples: `references/frameworks.md`.

### 4. Pick the framework

| Situation | Framework |
|---|---|
| Unaware reader | Story hook or micro-story; educate, no selling |
| Problem-aware reader, obvious pain: short ad, social post, email, retargeting | PAS |
| Landing page, ad, long email, product launch, general purpose | AIDA |
| Long sales page, webinar, VSL; complex offer for a cold audience | PASTOR |
| High-ticket offer that needs proof built up; or an ad under ~100 words | 4Ps |
| Case study, testimonial, transformation; short space-constrained copy | BAB |
| Product bullets, descriptions, comparisons, technical readers | FAB |
| Nurture email sequence, brand narrative | Star-Story-Solution |
| Any offer description | TIMER levers plus value-equation audit |
| Executive memo, stakeholder update | BLUF (bottom line up front) |
| Quick quality check of a draft | 4 C's |

Templates, examples, the direct-response architecture and the "so what" ladder: `references/frameworks.md`.

Match the mechanism to the reader's state:

- **Anxious**: safety, certainty, support.
- **Frustrated**: relief and speed.
- **Aspirational**: identity, status, progress.
- **Skeptical**: proof, transparency, specificity; more evidence, less flourish.

Every block of copy needs a psychological job you can name (agitation, proof, identity, relief, objection removal). If a block has no job, cut it.

### 5. Write the headline first

Spend about half your effort here: far more people read the headline than the body. Its one job is to earn the next line.

- One core message, specific, benefit-led, front-loaded. Roughly 6-12 words; under about 10 above the fold; about 60 characters for search-result titles.
- At least 2 of the 4 U's: Useful, Urgent, Unique, Ultra-specific.
- Match the ad, email or link that brought the reader.
- Avoid puns nobody gets, questions the reader would answer "no" to, leading with the company name.
- Write many variants (aim for about 25), shortlist 2-3 with a one-line rationale each. Headlines are the first thing to test.

Formulas, subheadlines and the headline checklist: `references/headlines-and-ctas.md`. Deeper headline, hook and tagline work: `headlines-hooks-and-taglines` (if installed).

### 6. Write the body

Apply the framework structure, then:

- **Place proof at the resistance point**, where skepticism rises, not only at the end. Strongest first: named customer result with a metric, specific metric, independent statistic, named testimonial, volume, logos and awards, ratings. Discard generic praise. Match proof to the reader's industry and size.
- **Answer objections before they become exit reasons**: in the FAQ, in testimonials that answer them, and just before the CTA.
- **Layer 3-5 persuasion levers** where they do real work (social proof, authority, risk reversal, loss framing, reciprocity, reason-giving). If the copy reads engineered, strip levers back.
- **Urgency and scarcity only when real**: dated deadline, stated capacity, cohort, early-bird with a true end date, the real cost of delay.
- **Guarantees** state exact terms and the outcome covered; promise only what the business will honour.

Proof hierarchy, testimonials, objection table, urgency do/don't, price anchoring and the lever list: `references/proof-objections-and-persuasion.md`.

### 7. Apply the language rules

- Reading grade 5-7, average 14 words or fewer per sentence, one idea per sentence.
- Small words: "use" not "utilize", "buy" not "purchase", "help" not "facilitate".
- Active voice (the "by zombies" test).
- Enter the reader's world before introducing yourself; more "you" than "we".
- Their exact words, not industry jargon or internal terms.
- Vary sentence rhythm and read it aloud; if it sounds like a brochure, rewrite.
- No AI-isms or corporate filler: "leverage", "seamless", "delve", "game-changer", "unlock the power of", "Here's the thing", "It's worth noting".

Rules with examples and the full AI-ism blocklist: `references/language-and-readability.md`.

**Voice.** Fix formality and personality before drafting (casual, professional-friendly or formal; playful or serious; bold or understated; technical or accessible). Keep the voice consistent but vary intensity: headlines bolder, body clearer, CTAs action-oriented. Map internal terms to the customer's public terms. Defining or documenting a voice: `brand-voice`.

### 8. Write the CTA

One ask. Formula: action verb + what they get + friction reducer. "Start my free trial - no credit card required", "Get the complete checklist", "Book your free audit - takes 2 minutes".

- Never Submit, Sign up, Click here, Send, Get started or Buy now. "Learn more" only for unaware readers.
- Match commitment to temperature: cold "See how it works"; warm "Start free trial"; hot "Get instant access" or "See pricing".
- First person ("Start my trial") often beats "your", mainly for warm readers; it can feel presumptuous to cold traffic. Test it.
- A line under the button removes the last objection ("Cancel anytime", "Takes 2 minutes"). Only if true.
- Place it after the value is explained; on long pages repeat the same action after each major section and after objection handling.

Rewrites, placement, the outreach CTA ladder and power words: `references/headlines-and-ctas.md`. Buttons inside a product: `ux-writing`.

### 9. Check before delivery

Run `references/preflight-checklist.md`. Core gates:

- **Strategy**: one reader, awareness level matched, enters their existing conversation, one goal.
- **Structure**: framework applied, headline has 2+ U's, no buried lede.
- **Language**: grade 7 or below, 14 words or fewer per sentence on average, sounds human aloud, more "you" than "we".
- **Persuasion**: every claim specific and backed, urgency real, benefits not features.
- **CTA**: one ask, verb-led, names the outcome.
- **Competitor test**: if a competitor could swap their logo onto this copy, it is not differentiated enough.

For a full editing pass (seven sweeps, readability scoring, weighted copy score, review report) use `copy-editing`. For AI-pattern cleanup in depth: `ai-writing-patterns-and-humanizing` (if installed).

**Proactive flags** (raise without being asked): opens with "We" or the company name; vague value proposition ("the best platform for teams"); features without benefits; no social proof; weak CTA verbs; competing CTAs; walls of text; claims without evidence; fake urgency; ignoring mobile; never testing.

## Formats and industries

Per-format rules are in `references/formats-and-industries.md`:

- **Ads**: one promise that earns the click; the landing page headline repeats it.
- **Email**: subject line under about 50 characters, matching the tone inside; preview text is a second headline.
- **Product descriptions**: lead with the single most compelling benefit; bullets as "[feature] that [advantage], so you [benefit]".
- **Social posts**: PAS or BAB, short lines, one ask.
- **Cold outreach**: PAS, 2-3 sentences, under about 80 words, one low-friction ask, a real signal instead of personalization theater.
- **Industry angles**: B2B SaaS, professional services, e-commerce/DTC, healthcare and legal, financial services.

Whole pages (section orders, hero formula, page-level proof placement, pricing, enterprise, launch, long-form sales and VSL blueprints): `landing-page-copy`. Press releases and specialty formats: `press-launch-and-specialty-copy` (if installed).

## Testing

One variable at a time, hypothesis first, duration and sample size set before launch, no early stopping. Test the headline first, then CTA text and placement, then proof. Priority list, ICE scoring and validation without traffic: `references/testing.md`.

## Output format

- Deliver copy organised by its structure (headline, subheadline, CTA, section heads, body, secondary CTAs), not artificial labels like "FINAL COPY:".
- Give 2-3 options for headlines and CTAs, each with a one-line rationale, and a one-line principle note on each key choice.
- Add page title and meta description when relevant.
- Optionally tag elements by confidence: strong / test this / needs proof.
- Note the framework choice and assumptions briefly, in prose, before the copy.

## References

| File | Use for |
|---|---|
| `references/frameworks.md` | Awareness levels in full, framework selector, AIDA, PAS, BAB, FAB and the "so what" ladder, 4Ps, PASTOR, Star-Story-Solution, micro-story, direct-response architecture, TIMER, value equation, BLUF, 4 C's, classic principles |
| `references/headlines-and-ctas.md` | Headline rules, 4 U's, formulas, checklist, subheadlines, CTA rewrites and placement, outreach CTA ladder, power words |
| `references/proof-objections-and-persuasion.md` | Proof hierarchy, testimonials, guarantees, objection copy, urgency, price anchoring, persuasion levers and ethics |
| `references/language-and-readability.md` | Readability targets, writing-time language rules, AI-ism blocklist, warning signs |
| `references/formats-and-industries.md` | Ads, email, product descriptions, social, cold outreach templates, industry angles |
| `references/testing.md` | Test priority, hypothesis form, ICE, validation without traffic |
| `references/preflight-checklist.md` | Scored go/no-go checklist |

## Related skills

- `positioning-messaging`: what to say (positioning, value proposition, messaging hierarchy, voice-of-customer research).
- `landing-page-copy`: full page structure, section by section.
- `copy-editing`: systematic improvement and scoring of existing copy (use after drafting).
- `brand-voice`: how the brand sounds; founder and origin stories.
- `ux-writing`: interface text, where clarity beats persuasion.
