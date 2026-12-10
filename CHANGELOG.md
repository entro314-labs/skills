# Changelog

## Unreleased

### Added

- `seo` plugin with eleven skills: `seo-strategy-and-audit`, `technical-seo`, `on-page-seo-meta-tags`, `structured-data-schema`, `keyword-research-serp-analysis`, `seo-content-writing`, `links-and-authority`, `local-international-seo`, `programmatic-seo`, `search-performance-monitoring` and `generative-engine-optimization`. Strategy and site audit are one skill, link building sits with internal linking and domain trust, and the skills agree on URL length (not a ranking factor; about 100+ characters is a readability warning), the load-time grade cap (LCP over 10 s caps at D) and a single single-page scoring rubric.
- Claude Code plugin marketplace (`entro314-labs`) so skills install with `/plugin install <skill>@entro314-labs`.
- `ui-declutter` skill.
- `brand-writing` plugin with six skills: `positioning-messaging`, `brand-voice`, `copywriting`, `landing-page-copy`, `copy-editing` and `ux-writing`.
- `remotion` plugin with seven skills: `remotion-core`, `remotion-project-conventions`, `remotion-transitions`, `remotion-maplibre-maps`, `remotion-explainer-videos`, `remotion-promo-videos` and `remotion-rendering`.
- `remotion-product-film` skill in the `remotion` plugin: product video brief plus cinematic film production. It replaces the cinematic launch reference that was inside `remotion-promo-videos`.
- `crete` plugin (Athens to Crete methodology) in `plugins/crete/`, moved here from `entro314-labs/athens-to-crete`.
- Seven plugins (123 skills, 3 subagents) converted from earlier Claude Code slash commands, analysis prompts and guide collections: `codebase-analysis`, `business-analysis`, `drift-prevention`, `code-quality`, `thinking-tools`, `dev-guides` (with the `ui-engineer`, `ui-ux-designer` and `react-nextjs-expert` subagents) and `dev-workflow`.
- `ux-joy-audit` skill: a five-lens audit of pages and flows (comprehension, human copy and voice, onboarding, waiting states and micro-interactions, component fit), with references for dry-wit message pools and Iris UI component fit.
- `socratic-method` skill: asks the user one open question at a time so they reach their own conclusion about a claim, plan, design or concept, answers directly when asked to, and closes with what changed and what is still open.

### Removed

- `myroomie-guides` skill and its listing in the `dev-guides` plugin. It held one private project's internal documentation and does not belong in a public marketplace.
- MyRoomie-specific files from `drift-prevention-kit` (its project manifest, refactor plan and guide copy) and `clerk-supabase-guides` (`CLERK_INTEGRATION_GUIDE.md`, a project status report). The kit now ships one set of generic templates.

### Changed

- `generative-engine-optimization` absorbs a second GEO skill: AI crawler robots policy and llms.txt get their own references, platform notes are added, and blocking a training-only crawler (such as `GPTBot`) no longer counts as losing AI search visibility. The skill's `name` now matches its folder.
- `brand-writing` skills absorb six overlapping skills, so each writing request has one skill to load: `positioning-and-value-propositions` into `positioning-messaging`, `brand-voice-and-storytelling` into `brand-voice`, `copywriting-principles-and-frameworks` into `copywriting`, `landing-and-website-page-copy` into `landing-page-copy`, `copy-editing-and-review` into `copy-editing` and `ux-microcopy-and-ux-writing` into `ux-writing`. Each topic now has one home: brand, founder and origin stories are in `brand-voice`; voice-of-customer research and the customer-as-hero script are in `positioning-messaging`; page blueprints are in `landing-page-copy`; editing, readability and scoring are in `copy-editing`.
- `crete` 1.1.1: the plugin carries a display name, "Athens to Crete", so it is listed by its name where plugins are shown.
- `design-specs`: specs now target Next.js 16, React 19, TypeScript 7, Tailwind CSS 4 (CSS `@theme` blocks instead of `tailwind.config`), Motion 14 (`motion/react`, replacing `framer-motion`), Lenis 1.3 (`lenis`, replacing `@studio-freight/lenis`) and GSAP 3.15. `SKILL.md` is now a style picker and the only place package versions are written; the specs name packages without versions. Each style has its own folder under `references/styles/` with a `brief.md`, an `index.md` entry point and the full specification split into parts (`tokens.md`, `motion.md`, `components.md`, `sections.md`, `page.md`), replacing the single 1,000-2,800 line files and the combined master prompts file. Each colour value is now written once per spec, in the Tailwind theme. The three overlapping layout notes are merged into `technique-checklist.md`, and the two prompting notes and the prompt index into `prompting-notes.md`.
