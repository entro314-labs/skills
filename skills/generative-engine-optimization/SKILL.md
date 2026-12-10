---
name: generative-engine-optimization
description: "Get pages, passages and entities retrieved and cited by AI answer engines (Google AI Overviews, Gemini, ChatGPT search, Perplexity, Claude, Copilot). Covers the RAG citation model, AI-crawler access and robots.txt policy (training vs search vs user-fetch bots), raw-HTML rendering checks, llms.txt, passage structure and answer capsules, entity clarity and authority, fact-checking and sourcing claims for citability, and AI-visibility audits, scoring and citation monitoring. Use when asked about GEO, AEO, LLM SEO, generative engine optimization, 'get cited by AI', AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended), llms.txt, why a page is not cited, rewriting pages to be citable, or verifying claims before publishing."
---

# Generative Engine Optimization (GEO / AEO)

Goal: get a page retrieved, then have one of its passages quoted or paraphrased with attribution inside an AI-generated answer. The metric is citation inclusion, not rank position. GEO is classic SEO fundamentals plus making individual passages extractable, attributable and trustworthy enough for a model to quote. Nothing guarantees citation: results vary by day, session, location and platform, and no engine offers a citation program. Optimize for influence, measure by sampling, and do not quote unsourced lift statistics.

## Core model: RAG pipeline

1. Retrieve candidate pages from a search index (query, often fanned out into sub-queries).
2. Extract passages (chunks) from those pages.
3. Feed passages to an LLM.
4. Generate an answer, with citations to the passages used.

A page must be **retrievable** (crawlable, indexed, ranking for the topic or a sub-query) AND **quotable** (a passage that stands alone, states a specific claim, and can be attributed). Failing either step means zero citations. Diagnose in this order: access, indexing, retrieval relevance, passage quality, entity/trust.

## Order of work

1. **Access** (veto): can AI crawlers fetch the page, and is key content in the raw HTML?
2. **Extractability**: self-contained answers directly under question-style headings.
3. **Evidence**: named, dated, linked sources; real numbers; expert attribution.
4. **Entity clarity**: who/what the page is about, consistently named, linked across the web.
5. **Freshness**: visible dates, current data.
6. **Measure**: sampled citation tracking, referral traffic, search-console trends.

If step 1 fails, content work is wasted. Audit it first.

## Standing rules

- **GEO supplements SEO; it does not replace it.** Engines mostly cite pages that are already indexed and rank. Indexability, crawlability, internal linking and authority are prerequisites; format tweaks cannot rescue a page that is never retrieved.
- **Name the target engine before tuning, and re-test regularly.** Tactics and engine behavior shift within months; avoid hard-coding per-engine "citation count targets".
- **Publish original data.** First-party surveys, benchmarks, measurements and documented methods are the strongest differentiator: nothing else can be cited for them.
- **Cluster, don't scatter.** 5-10 related pages around one entity/topic with dense internal links beat isolated pages.
- **Keep it fresh and dated.** Visible "last updated" date; review time-sensitive facts at least yearly (quarterly in fast-moving topics). Freshness weighting varies by engine.

## 1. Crawler access (do first)

- Check robots.txt, then the HTTP layer: a blanket `Disallow: /`, a legacy "block all bots" rule, a WAF/bot challenge, a login/cookie wall or JS-only content can remove a site from AI search.
- Classify each AI bot as **training**, **search/retrieval** or **user-initiated fetch**. Policy differs per role; blocking training does not necessarily block citation.
- Use each operator's own split. OpenAI: `OAI-SearchBot` (ChatGPT search index), `ChatGPT-User` (user-initiated fetch), `GPTBot` (training). To be cited in ChatGPT search, allow `OAI-SearchBot`; `GPTBot` only affects training.
- Google AI Overviews are governed by `Googlebot` and normal snippet controls (`nosnippet`, `max-snippet`, `data-nosnippet`, `noindex`). `Google-Extended` is a Gemini/training-use control token, not an AI Overviews or Search switch. Blocking `Googlebot` removes the site from Search and AI Overviews. Copilot draws on the Bing index, so `Bingbot` access matters.
- A named `User-agent` group overrides `*` entirely for that bot (RFC 9309 most-specific-group match). To allow a bot under a blanket `Disallow: /`, give it its own group with its own `Allow`. Most common misconfiguration.
- Policy defaults: SaaS, e-commerce and anyone who wants citations: allow all search/retrieval bots. Publishers protecting content: block training-only bots, allow search bots. Decide deliberately in both directions.
- **Veto:** if a platform's search/retrieval and user-fetch tokens are blocked (or its only token, where the operator does not split roles), treat AI visibility on that platform as zero. Recovery after unblocking takes weeks, not hours.
- robots.txt is advisory; WAFs and bot protection can still return 403 or empty bodies to AI crawlers. Check server logs/WAF rules, not just robots.txt.

Bot registry, status logic, ready-made policies, checklist: [references/ai-crawler-robots.md](references/ai-crawler-robots.md). General robots.txt syntax, sitemaps and indexing: `technical-seo`.

## 2. Rendering

AI crawlers generally do not execute JavaScript. Verify with the raw HTML response (`curl -s URL`), not the browser DOM. Server-render or statically render headings, answers, tables, FAQs and JSON-LD. Schema injected by client-side plugins may be invisible to plain fetchers. Content in tabs/accordions loaded after interaction, iframes, images or PDF scans is at risk.

## 3. Passage structure for extraction

Principle: each section must make sense if lifted out alone.

- **Question-form H2/H3** matching how users phrase queries, one topic per heading, clean H1 > H2 > H3 with no skips.
- **Answer capsule**: 40-60 word self-contained answer immediately under the heading. No pronoun-only references ("as mentioned above"), no "read more in section N". Name the entity instead of "it".
- **Definition block** in the opening: `**Term** is <precise definition>. <why it matters>.` Skip throat-clearing openers. A page without a self-contained definition in the opening will not win definitional answers.
- **Short paragraphs** (2-4 sentences). Lists and tables for structured facts; numbered, verb-first steps (5-10) for how-to queries.
- **Comparison tables** for "X vs Y": criteria in first column, 5-10 rows, Yes/No/Partial values, a "Best for" row, one verdict sentence below.
- **FAQ**: 5-10 Q&As, questions as users type them, 2-4 sentence complete answers.
- **Key takeaways** box (3-7 standalone bullets) after the intro.
- Dated pricing/stat claims: "(as of March 2026)". No unsupported superlatives.

Templates, page-order blueprint, before/after, page-type specs, create/refresh workflow for a target prompt: [references/content-structure-and-templates.md](references/content-structure-and-templates.md). General ranking-content briefs and drafting: `seo-content-writing`.

## 4. Evidence and quotability

Fact-dense, attributable statements are the strongest content lever. A 2023 academic study of generative-engine optimization (a simulated generative engine on a benchmark, plus a subset on a live answer engine) found that adding sourced citations, concrete statistics and attributed expert quotations, and fluent authoritative phrasing, tended to raise visibility, while keyword stuffing was weak. Effect sizes depend on the engine, query set and starting rank and do not transfer to production engines: use the direction, never quote the percentages.

- Every statistic: number with units, named source, year, link to the original. Own data: say so ("In our 2025 survey of N...").
- Expert quotes carry a claim or data point, with full name, title, organization. Never invent one.
- Prefer primary sources (research, official docs, datasets) over other blog posts. Replace "experts say" with the named source.
- **Never write a number you cannot trace to a primary source.** Fabricated or unsourced statistics get pages dropped when they conflict with known data.
- Run a claim pass before polishing format: list every number, date, ranking, superlative, competitor statement and quote; verify, correct or remove.

Claim extraction, status taxonomy, claim types, evidence attachment and report format: [references/fact-checking-and-evidence.md](references/fact-checking-and-evidence.md).

## 5. Entity clarity and off-site signals

- Name the subject in full in the opening paragraph; keep one canonical brand/product/person name identical in content, titles, schema, URLs, profiles and listings.
- Organization schema with `sameAs` to official profiles; Person schema for authors with bio, credentials, profile links; visible bylines.
- Presence in third-party sources engines draw on (reputable publications, directories, Wikipedia/Wikidata only where notability genuinely exists, community discussion, video, professional networks). Studies tying mentions to AI visibility are vendor-run correlations: use the direction, not the magnitude.
- Schema is a classification aid, not a proven citation lever. Priority: Article (author, datePublished, dateModified), Organization, Person, then FAQPage, HowTo, Product where the content is visible. Markup must match visible content.

Naming, schema table, external presence, clusters, authority checklist: [references/entity-and-authority.md](references/entity-and-authority.md). JSON-LD fields, templates, validation and rich-result eligibility: `structured-data-schema`.

## 6. llms.txt

Proposed convention (llmstxt.org), Markdown at `/llms.txt`: one H1 (first heading), blockquote summary, H2 sections of `- [Name](url): description` links, optional `## Optional` section for droppable links; optional `llms-full.txt` and per-page `.md` mirrors. It is a navigation aid, not a permission or access-control file. AI platform use of it is unconfirmed: treat it as cheap insurance, never as a ranking lever, never as the primary fix, and never ahead of access, rendering, indexing or content work. Layout, validation rules and generation steps: [references/llms-txt.md](references/llms-txt.md).

## 7. Platform differences (directional; verify before acting)

Google AI Overviews/Gemini draw on the Google index (rank in normal search first); Copilot and, reportedly, ChatGPT search draw on Bing (plus `OAI-SearchBot` for ChatGPT); Perplexity runs its own crawler with a strong recency bias; Claude reportedly uses a third-party search index. Universal: allow search bots, server-render, answer capsules, sourced stats, schema where true, fresh dates, fast mobile pages. Do not infer engine-specific tactics from thin data. Per-platform table, cross-platform habits and figures not to repeat: [references/platform-notes.md](references/platform-notes.md).

## Decision table

| Symptom | Likely cause | First action |
|---|---|---|
| Never cited, not even for brand queries | Blocked, unindexed, JS-only content | robots.txt, WAF, indexation status, fetch page without JS |
| Indexed and ranks, but competitors get cited | Passage not quotable, thin or vague claims | Rewrite lead paragraphs, add sourced specifics and tables |
| Cited with wrong facts | Ambiguous or outdated page, conflicting sources across web | Add dated, scoped statements; fix third-party listings; entity consistency |
| Brand named incorrectly or confused with another entity | Weak/inconsistent entity signals | Canonical naming, schema `sameAs`, disambiguating "About" copy |
| Cited by one engine only | Engine-specific retrieval (different index or crawler allowance) | Check that engine's crawler access and the index it draws from |
| Citations dropped | Access, structure, competitor, technical, authority or freshness change | Run the citation-drop diagnostic in the audit reference |
| Traffic from AI referrers but no conversions | Answer satisfies query; landing page weak | Provide value beyond the quoted passage; clear next step on page |

## Workflow: optimize a page

1. State target queries (the questions a user would ask an assistant) and the target engine(s).
2. Check access, rendering and indexing (sections 1-2). Stop and fix if blocked.
3. Run the claim pass (section 4). Do this before polishing format.
4. Restructure: answer-first intro, definition block, question headings with capsules, comparison table, steps, key takeaways, FAQ.
5. Add authority elements: byline with credentials, named sources, original data, update date.
6. Add structured data that matches visible content.
7. Record a baseline in the monitoring log and re-test on a schedule.

## Audit and monitoring

Gate on access and indexing first, then score five dimensions (Extractability, Quotability, Authority, Freshness, Entity clarity), each item Pass 10 / Partial 5 / Fail 0, average within then across dimensions; the crawler veto overrides. Report: crawler table, llms.txt status, per-platform readiness, methods present/missing, prioritized actions with exact changes, verified facts kept apart from judgment. Monitor by sampling a fixed prompt set with repeated runs. Checklist, scoring, codebase greps, report format, monitoring protocol, drop diagnostic, alert rules: [references/audit-and-monitoring.md](references/audit-and-monitoring.md). Search Console and rank tracking in general: `search-performance-monitoring`; whole-site scored audits: `seo-strategy-and-audit`.

Quick wins in order: allow search bots; definition at the top of the page; question H2s with 40-60 word capsules; sourced statistics; visible published/updated dates; author Person schema. Medium: llms.txt, author bios, SSR of key content, comparison tables, FAQs. Slow/high-impact: original research, entity linking across profiles, tools/calculators, earned mentions.

## Heuristics (not engine rules)

These numbers come from practice, not documented engine behavior. Use them as editing targets, never as pass/fail claims to clients.

- Answer capsule directly under a heading: 40-60 words. Definition block: 25-50 words, starts with the term, in the first ~150 words.
- Paragraph: 2-4 sentences. One claim per sentence where possible.
- At least one cited source per ~500 words; several quotable definitions and precisely quantified data points per pillar page; FAQ covering the top 5-10 questions.
- Content reviewed within 12 months.

## Pitfalls

- Promising or reporting "guaranteed citations": output is non-deterministic and varies by prompt, session, location and time. Sample several runs; treat answers as probabilistic.
- Treating `Google-Extended` as an AI Overviews switch, or blocking `GPTBot` and assuming ChatGPT search is blocked (or allowing it and assuming search is allowed).
- Reporting a fetch failure as "page broken": a 403/empty body may be a WAF or bot block. Verify which, and report what could not be fetched.
- Naked statistics, no dates, no named author; fake FAQ or expert quotes; auto-generated statistics.
- Keyword stuffing and classic keyword-density targets; they are not evidence for AI citation.
- Cloaking (serving engines different content than users) or hidden text for crawlers; schema for content that is not visible.
- Relying on FAQPage schema as a lever: Google restricted FAQ rich results to a narrow set of sites and the AI-extraction benefit is unproven. Visible Q&A content is still useful on its own.
- Repeating quoted figures (AI Overview share of queries, citation shares, 3x/8x multipliers, per-engine source counts, user counts) that have no base or source.
- Programmatic page farms: only with real demand and unique data per page (`programmatic-seo`).

## Related skills

| Need | Skill |
|---|---|
| robots.txt syntax, sitemaps, canonicals, rendering, Core Web Vitals, log analysis | `technical-seo` |
| JSON-LD types, templates, validation, rich-result eligibility | `structured-data-schema` |
| Briefs, drafting and QA of ranking articles, VERIFY tags, link checks | `seo-content-writing` |
| Titles, meta descriptions, headings, OG tags | `on-page-seo-meta-tags` |
| Cluster and pillar linking | `links-and-authority` |
| Search Console analysis, ranking/traffic drops | `search-performance-monitoring` |
| Whole-site scored audit | `seo-strategy-and-audit` |
| Templated pages at scale | `programmatic-seo` |

## References

| File | Read when |
|---|---|
| [references/ai-crawler-robots.md](references/ai-crawler-robots.md) | Auditing access, AI user agents, per-bot status, robots policies |
| [references/llms-txt.md](references/llms-txt.md) | Writing, validating or generating llms.txt |
| [references/content-structure-and-templates.md](references/content-structure-and-templates.md) | Rewriting pages: page order, capsule, definition, table, steps, quotable templates, briefs, create/refresh for a target prompt |
| [references/entity-and-authority.md](references/entity-and-authority.md) | Naming consistency, schema types, external presence, clusters, authority checklist |
| [references/fact-checking-and-evidence.md](references/fact-checking-and-evidence.md) | Verifying claims, status taxonomy, claim types, evidence attachment, report format |
| [references/audit-and-monitoring.md](references/audit-and-monitoring.md) | Running a GEO audit, scoring, report format, citation monitoring, drop diagnostic, alerts |
| [references/platform-notes.md](references/platform-notes.md) | Per-engine retrieval and priorities, figures not to repeat |
