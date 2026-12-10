# Voice-of-customer research

Goal: collect the exact words customers use so positioning and copy mirror them. Never write cold: collect customer language first, then copy it and refine it. Do not invent language.

## Rules

1. Verbatim quotes only. No paraphrase, no summary, no AI-generated quotes. Preserve typos and slang.
2. Record source and context for each quote: where, and why it was said.
3. Date every quote; customer language changes.
4. Gold rule: a phrase recurring across 3 or more independent sources is strong messaging language. Cross-reference sources and record how often each phrase recurs.

## Sources, ranked by value

| Priority | Source | What it gives |
|---|---|---|
| High | Support tickets and chat logs | Real problems, exact words, recurring confusion |
| High | Sales-call recordings/transcripts | Objections, decision triggers, buying criteria |
| High | Customer interviews | Before-state, alternatives tried, what almost stopped them, their description of you |
| High | Review sites (competitors' negative reviews included) | Frustrations, desired outcomes, exact phrases |
| High | Niche and industry forums, discussion communities, user groups | Unfiltered pain and desire language |
| Medium | Survey answers ("why did you buy / not buy?") | Reasons, triggers, alternatives considered |
| Medium | Competitor landing pages | Claims made and gaps left open |
| Medium | Social comments on competitor posts | Reactions, objections |
| Medium | Your own testimonials | Value language, outcomes |

Working minimums (not statistical thresholds): 3-5 customer interviews, ~50 survey responses, 10-20 support tickets reviewed, competitor reviews analysed.

## Categories (tags)

Tag each quote with one category. Capture buying criteria and trigger events (what makes them search now) separately from pain language.

| Category | Typical openers or signal |
|---|---|
| `pain_point` | "I hate when...", "Why can't...", "This is ridiculous..." |
| `symptom` | "I noticed...", "Whenever I...", "The problem is..." |
| `dream_outcome` (desire) | "I wish...", "If only...", "Imagine if..." |
| `failed_solution` | "I tried X but...", "Nothing works", "I've already done..." |
| `buying_decision` (value) | "What sold me was...", "The reason I switched..." |
| `objection` | What almost stopped them buying, or why they did not buy |
| `trigger` | The event that made them look for a solution now |

Mark quotes that carry strong feeling with `emotional: true`; they are candidates for the internal-problem and emotional-benefit lines.

## Record shape

```json
{
  "quote": "verbatim text",
  "source": "where/when",
  "date": "YYYY-MM-DD",
  "category": "pain_point | symptom | dream_outcome | failed_solution | buying_decision | objection | trigger",
  "emotional": false,
  "sentiment": -100,
  "keywords": ["invoice", "late", "chasing"],
  "is_gold": false
}
```

`sentiment` ranges -100 to 100. Set `is_gold` when the phrase appears in 3+ independent sources.

## Voice-of-customer brief

| Field | Content |
|---|---|
| who | A specific person, not a demographic |
| current_state | Where they are now |
| desired_state | Where they want to be |
| biggest_frustration | In their exact words |
| trigger_event | What makes them look now |
| primary_desire | The one outcome they want most |
| objections | Top 3 |
| proof_they_need | What would convince them |
| words_they_use | Phrases to mirror |
| words_to_avoid | Jargon, internal terms |

## Split-screen method

VoC quotes on one side, draft on the other. Copy the customer's phrasing, tighten it, keep their nouns and verbs.

Raw to copy: "every month I'd spend 8 hours just reconciling data" becomes "Tired of losing 8+ hours every month to spreadsheet reconciliation?"

## Use VoC before

Positioning work, landing page copy, campaign creation, brand messaging updates, client onboarding, A/B test hypotheses. Feed gold phrases into headlines, pillar names and objection responses.

## Page-brief questions

When VoC feeds a page brief, answer: page type; the ONE primary action and any secondary action; ideal customer and the problem; objections and what they already tried; differentiation; key transformation; proof points; traffic source; what the visitor saw before the page. Page structure itself: `landing-page-copy`.
