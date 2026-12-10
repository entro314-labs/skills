---
name: ux-writing
description: >-
  Write, edit and review interface text (UX writing, microcopy, UI strings) for apps,
  websites and software - buttons and CTAs, links, form labels, placeholders, helper text,
  error messages, empty states, confirmations, success messages, toasts, notifications,
  tooltips, loading states, onboarding and permission prompts. Use when drafting or
  rewriting UI copy, reviewing UI strings, auditing screens or screenshots for copy
  problems, checking product content for consistency, adapting tone to the user's
  emotional state, applying length benchmarks, making strings accessible and
  localization-safe, or setting up a UX writing style guide, glossary and copy
  governance. For marketing pages use landing-page-copy; for persuasive copy, ads and
  email use copywriting; to define the brand voice itself use brand-voice; for
  long-form editing passes and readability scoring use copy-editing.
---

# UX Writing

Interface text exists to help someone finish a task. Unlike marketing copy, clarity beats persuasion: every word must reduce friction, not add charm. Every string should answer: what is this, what happens next, what do I do now. Write for a distracted, possibly frustrated user on a small screen.

## Core rules (in priority order)

1. **Clarity over cleverness.** Plain words, one meaning. "Send money", not "Initiate transfer". Humor and personality only in low-stakes moments.
2. **Say what the user can do next.** Every error, empty state, and dead end ends with a next step.
3. **Specific over generic.** Name the object and the action: "Delete project", "Loading your projects...", "Enter a valid email, like name@example.com".
4. **Front-load meaning.** Put the important word first; strings get truncated on small screens and scanned, not read. "Password must be 8 characters", not "Must be 8 characters for your password".
5. **Be consistent.** One term per concept everywhere (UI, docs, API, emails). One capitalization style. One pattern per element type.
6. **Match tone to stakes.** Changing a theme is not deleting an account. Billing, security, data loss, and health get calm and literal copy. Never joke when something broke or data was lost.
7. **Cut words, then re-check meaning survived.** "Save changes", not "Please click the button below to proceed".
8. **Never put essential information only in a placeholder, tooltip, color, or icon.** These vanish, hide, or are not perceivable by everyone.
9. **User language, not system language.** "We can't find that page", not "Query failed"; "Save time with shortcuts", not "We offer shortcuts".

### The four quality standards

Every string must be **purposeful** (helps the user or business reach a goal), **concise** (fewest words without losing meaning; every word has a job), **conversational** (sounds human; write how you'd say it) and **clear** (unambiguous, accurate, front-loaded). Edit in that order: purpose, cut words, read aloud, verify precision.

## Mechanics (apply by default)

| Topic | Rule |
|---|---|
| Capitalization | Sentence case for buttons, labels, titles, menus ("Save your changes", not Title Case). Capitals only for proper nouns, product names, acronyms. No ALL CAPS in strings (style with CSS if needed; screen readers may spell caps). |
| Punctuation | No periods on buttons, labels, short headings, single-sentence tooltips. Periods in body copy and multi-sentence text. |
| Exclamation marks | Never in errors. At most one per screen, normally on success. |
| Voice | Active voice (about 85% of the time), positive framing ("Enter a date in the future" over "Don't enter past dates"), "We couldn't save your changes" over "An error occurred". |
| Imperatives | Buttons use the active imperative: "Delete account", not "Account deletion". |
| Contractions | Fine and human; avoid in legal or very formal copy. |
| Reading level | Grade 7-8 for a general audience, 9-10 for professional tools; short sentences, lists over paragraphs. A rule of thumb, not a standard; readability scoring lives in `copy-editing`. |
| Jargon | Avoid or explain acronyms (2FA, SSH) on first use; link to an explanation when unavoidable. |
| Plurals and numbers | Handle "1 notification" / "2 notifications" as a pattern (plural rules), not by string hacking. |
| Dates | Relative time ("2 hours ago") when recency matters; absolute when precision matters. |
| Delete vs Remove | "Delete" = permanent; "Remove" = detach or reversible (the thing still exists elsewhere). Pick per meaning and keep the distinction. |

## Benchmarks

Commonly cited targets. Treat them as heuristics to flag outliers, not pass/fail standards; clarity wins when they conflict.

| Element | Target |
|---|---|
| Buttons/CTAs | 2-4 words (max 6); 15-25 characters |
| Titles | 3-6 words, 40 characters or fewer |
| Error messages | 12-18 words including the solution |
| Instructions | 20 words or fewer, 14 ideal |
| Notifications | 10-15 words, title + body |
| Tooltips | One sentence, about 150 characters max |
| Line length | 40-60 characters |
| Sentence comprehension | 8 words about 100% understood, 14 words about 90%, 25 words a hard ceiling |
| Toasts | Max 2 lines, one action max |

## Patterns by element

Detail, templates and before/after tables: [references/components.md](references/components.md) and [references/states-and-feedback.md](references/states-and-feedback.md).

**Buttons and links.** Verb + object: "Save changes", "Create account", "Start free trial". Never "Submit", "OK", "Yes", "Click here", "Proceed", "Do it"; no "Learn more" when a specific object exists ("Download free guide"). Destructive actions name the consequence ("Delete project", "Delete forever"). One primary action per screen. Commitment of the label matches the action: "See how it works" < "Start free trial" < "Buy now". "Cancel" abandons an action in progress; "Close" dismisses something where nothing was started. Links name their destination: "Read our privacy policy".

**Labels, placeholders, helper text.** Labels are always visible noun phrases ("Email address"); never placeholder-only fields. Placeholder = format example only (`name@example.com`, `MM/DD/YYYY`). Helper text sits below the field and states the rule before the user errs ("At least 8 characters, including a number") and why the info is needed when that reduces hesitation ("We'll send a confirmation link"). Mark the minority: "(optional)" if most fields are required; otherwise mark required ones consistently.

**Error messages.** `[What happened]. [Why, only if it helps]. [How to fix].` Always include the fix; never blame the user; never dead-end.

| Type | Pattern | Example |
|---|---|---|
| Inline validation | `[Field] [specific requirement]` | "Password must be at least 8 characters" |
| System error | `[Action failed]. [Cause]. [Recovery].` | "Couldn't save changes. Connection lost. Reconnect and try again." |
| Blocking | `[What's blocked]. [Why]. [Action needed].` | "Update required. This version is no longer supported. Update now to continue." |
| Access denied | `[What's blocked]. [Who can fix it].` | "You don't have access to this project. Ask the owner to invite you." |

No bare codes ("Error 403") as the message (offer codes only as secondary reference detail), no "Invalid input", no "An error has occurred", no "Something went wrong" without recovery. "Oops" or "Uh oh" only for trivial, recoverable cases and only if the brand allows. On login, follow security policy on not revealing whether an account exists. Place errors next to the field, in text, programmatically tied to it. Rewrite the ~10 most frequent error states first and agree each factual cause with engineering.

**Empty states.** What belongs here + why empty (if not obvious) + CTA to fill it. First-use, no-results, filtered-to-zero, and cleared ("You're all caught up", no CTA) need different framing. Example: "No projects yet" + "Projects keep your files and tasks together." + [Create first project]. Replace "No data" with the next action.

**Confirmations.** Only for risky or irreversible actions; prefer Undo when reversible ("Item deleted · Undo"). Title = the question ("Delete this project?"), body = the consequence ("This permanently deletes 'Website Redesign' and all its files. This can't be undone."), primary = specific verb ("Delete project"), secondary = "Cancel" / "Keep editing". Never "Are you sure?" or "Warning: Are you sure?" with Yes/No.

**Success.** Past tense, specific, proportional: "Changes saved", "Email sent to john@example.com", optional next step ("View post"). Not "Operation completed successfully"; don't over-celebrate routine actions.

**Toasts and notifications.** Toasts state what happened; errors and anything essential persist until dismissed and are announced to assistive tech. Notifications: say who/what plus the action ("New comment on your post" + [View comment]); action-required can interrupt, passive stays quiet; every notification must be worth the interruption.

**Tooltips.** Answer "What is this?" or "Why do I need this?"; never restate the label ("Click to delete" fails). Never the only place for essential info.

**Loading.** Name the thing ("Creating your account...", "Loading your projects..."), show progress when known ("Uploading image (2/5)...", "Uploading... 45%"), set expectations for longer waits ("This usually takes about a minute"), offer Cancel; for very long waits, "We'll email you when it's ready". Never bare "Loading..." for long operations.

**Onboarding.** Show value before asking for effort, one idea per step, allow skip, label progress ("Step 2 of 4"), coach marks name the benefit ("Add teammates to collaborate in real time").

## Voice and tone

Voice is stable: 3-5 attributes, each with a "does not mean" anti-pattern (e.g. clear, calm, helpful, confident; not cute, not corporate). Developing the brand voice itself belongs to `brand-voice`; this skill applies it to the interface. Tone flexes by the user's state:

| User state / moment | Tone | Example |
|---|---|---|
| Frustrated (error) | Calm, empathetic, solution-focused, no blame | "Payment failed. Your card was declined. Try a different payment method." |
| Confused (first use, onboarding) | Patient, explanatory, encouraging | "Connect your bank to see spending insights. We'll guide you through it." |
| Confident (routine) | Efficient, minimal | "Saved" |
| Cautious (warning, destructive) | Serious, literal, transparent | "Delete account? You'll lose all data and this can't be undone." |
| Successful | Warm, brief, proportional | "Profile updated. Your changes are live." |
| Waiting | Reassuring, informative | "Importing your contacts. This usually takes about a minute." |
| Empty state | Inviting | "No projects yet. Create your first one." |
| Billing, security, health | Minimal personality | "Your card was declined. Use a different card or contact your bank." |

Drop marketing tactics in product UI: urgency lines and social-proof numbers ("Join 10,000+ users", "Limited time") only when true and appropriate, and never dark patterns such as confirm-shaming. Persuasion technique for marketing surfaces lives in `copywriting`. Voice attributes, full tone map, glossary and governance: [references/voice-tone-and-governance.md](references/voice-tone-and-governance.md).

## Accessibility and localization (summary)

- Every interactive element has an explicit, standalone accessible name ("Submit application", not "Submit"); icon-only buttons need one too.
- Error messages must make sense when a screen reader reads them with the field label; tie them with `aria-describedby`.
- Never rely on color alone: pair with text and an icon ("Error: Email required").
- Text contrast at least 4.5:1 (WCAG AA for normal-size text).
- Descriptive link text; "Click here" and repeated "Learn more" are inaccessible.
- No idioms, puns or cultural references; whole-sentence strings with named placeholders, never concatenation; design for text expansion.

WCAG-mapped form rules, ARIA example and the localization problem/fix table: [references/accessibility-and-localization.md](references/accessibility-and-localization.md).

## Process

1. Know the context: user goal on this screen, emotional state, expertise, character limits, platform.
2. Draft, then cut. Check: comprehension, actionability, brevity, consistency, tone.
3. Test: read it aloud (would you say it to a person?), cover everything except the copy (does the screen still make sense?), try it frustrated and one-handed, check truncation on narrow widths.
4. Record the pattern (term, template, example) in the style guide so it is reused, not reinvented.

Six-stage engagement, writing tests, screen audit checklist and ship checklist: [references/workflow-and-audit.md](references/workflow-and-audit.md).

## Audit and review mode

For each existing string check: standalone clarity, consistent terminology, pattern conformance, tone-state match, benchmark lengths, accessibility, localization safety. Findings from screenshots are hypotheses; validate with analytics or testing when stakes are high.

## Output formats

- **Single string request**: context assumed, recommended copy, one-line rationale, 1-2 variations with trade-off.
- **Audit**: summary, voice check (current vs target), issue table (location | current copy | problem | suggested copy | severity), patterns to establish per element type, top quick wins.

## Common mistakes

Generic button labels · blaming users in errors · clever humor in serious contexts · inconsistent terminology · system-oriented language · placeholder-only form fields · robotic corporate tone · relying on color for meaning · hidden or late instructions · essential info only in a tooltip.

## Routing

| Need | File |
|---|---|
| Buttons, labels, forms, errors: patterns, templates, before/after tables | [references/components.md](references/components.md) |
| Empty, success, confirmation, toast, tooltip, loading, onboarding, notifications, permission prompts | [references/states-and-feedback.md](references/states-and-feedback.md) |
| Voice attributes, tone map, glossary, plurals, governance, marketing vs product copy | [references/voice-tone-and-governance.md](references/voice-tone-and-governance.md) |
| Screen-reader and WCAG-mapped text rules, localization-safe strings | [references/accessibility-and-localization.md](references/accessibility-and-localization.md) |
| Engagement stages, writing tests, screen/screenshot audit checklist, output formats | [references/workflow-and-audit.md](references/workflow-and-audit.md) |

## Related skills

- `brand-voice` - establish the product voice this skill applies.
- `copywriting` - marketing surfaces where persuasion matters (ads, email, product descriptions).
- `landing-page-copy` - marketing and website pages, page-level conversion audits.
- `copy-editing` - long-form editing passes and readability scoring.
