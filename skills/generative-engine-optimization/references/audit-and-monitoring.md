# GEO audit, scoring and monitoring

## Modes

- **URL mode**: live fetch. Can measure speed, CWV, redirects, SSL, bot responses.
- **Codebase mode**: reads source pre-deploy. Names exact files and lines, works offline, cannot measure runtime behavior.
- If a fetch fails, report which resource failed and why (403/empty body can be a WAF or bot block, not a 404). Do not silently skip; ask for pasted content or a codebase scan.

## Audit checklist (gating order)

Score each item pass / partial / fail with evidence. Fix in the listed order; earlier groups gate later ones. This checklist sets gating and fix order; the five-dimension table under Scoring produces the number. Blocked crawlers in group A (robots, WAF) trigger the crawler veto; the llms.txt and snippet-control items do not.

**A. Access and indexing**
- [ ] robots.txt reviewed; no unintended blanket blocks; per-agent policy documented (`ai-crawler-robots.md`)
- [ ] No WAF/bot challenge blocking legitimate crawlers; server logs show AI user agents receiving 200s
- [ ] Primary content present in raw HTML (no JS-only rendering)
- [ ] Target pages indexed, canonical correct, no `noindex`, in sitemap, no redirect chains
- [ ] Snippet controls (`nosnippet`, `max-snippet`) not accidentally suppressing extraction
- [ ] llms.txt (optional) valid, lists only canonical 200 URLs

**B. Retrieval relevance**
- [ ] Each target question has a page whose heading matches that question or a close paraphrase
- [ ] Page ranks or is at least indexed for the head term and obvious sub-queries
- [ ] Internal links from related pages with descriptive anchors

**C. Passage quality**
- [ ] Answer-first leads (40-60 words) under question headings
- [ ] Self-contained paragraphs (2-4 sentences); no dangling references
- [ ] Definition blocks, comparison tables, numbered steps where applicable
- [ ] Quantitative claims have metric, unit, scope, date, primary source
- [ ] No unverifiable statistics or unattributed quotes (run the claim pass)

**D. Entity and trust**
- [ ] Canonical naming consistent across site, schema, profiles
- [ ] Organization/Person/Article schema valid and matching visible content
- [ ] Author bylines with credentials; update dates visible
- [ ] Third-party descriptions accurate and consistent
- [ ] Original data or unique insight on key pages

**E. Freshness**
- [ ] Time-sensitive facts reviewed within 12 months (sooner in fast-moving topics)
- [ ] `dateModified` changes only with substantive edits

## Scoring

Items: Pass 10, Partial 5, Fail 0. Average items per dimension, then average the five dimensions.

| Dimension | Items |
|---|---|
| Extractability | Core answer within 150 words of heading; self-contained claims; tables/lists for data; TL;DR at top; capsule after question H2 |
| Quotability | Numbers with units ("improved 40%, from 500ms to 300ms"); named source and date on every statistic; "X is Y" definitions; comparisons in tables |
| Authority | Named author with credentials; named external expert quoted; primary sources linked; visible experience |
| Freshness | Visible published/updated date within ~18 months; stats from last 2 years; no superseded info |
| Entity clarity | Subject named in full early; Organization schema with `sameAs`; consistent brand name; llms.txt with accurate entity info |

**Veto**: a platform whose search/retrieval and user-fetch tokens are blocked (e.g. `OAI-SearchBot` + `ChatGPT-User`, `PerplexityBot`, `Googlebot` for AI Overviews), or whose only token is blocked, scores AI visibility 0 regardless of content. Training-only tokens (`GPTBot`, `CCBot`, `Google-Extended`) do not trigger the veto.

Bands: 8-10 strong (tune freshness/entities); 5-7 moderate (add citations and structure); 3-4 weak (restructure); 0-2 critical (blocked crawlers or missing content).

Quotability self-test (yes/no, 10 questions): quotable without context; specific numbers; source identified; precise language; expert would approve; scannable; current; independently verifiable; specific to a use case; answers a complete question without follow-up. 8-10 highly quotable, 5-7 needs work, below 5 rewrite.

Fast 7-check rubric: definition in first 200 words; numbered steps for process queries; FAQ section; stats with source and year; comparisons as tables; H1 phrased as answer or statement; schema present. 0-3 major restructure, 4-5 good baseline, 6-7 strong.

## SEO baseline in a GEO audit

Retrieval depends on SEO health, so the report carries an SEO score. Check: title and meta description length (`on-page-seo-meta-tags`); one H1, no heading skips; HTTPS; robots.txt allows key pages; XML sitemap; Open Graph/Twitter tags; image alt text; no broken internal links; Core Web Vitals (thresholds and fixes: `technical-seo`). For a full scored site audit use `seo-strategy-and-audit`.

Codebase grep starting points:
- Next.js App Router: `metadata|generateMetadata|openGraph|metadataBase` in `app/layout.tsx`, `app/page.tsx`; `app/robots.{ts,js}`, `app/sitemap.{ts,js}`
- Pages Router: `<Head>|<title>|meta name=.description` in `pages/_app.tsx`, `_document.tsx`
- Static: `<title>|<meta name=.description|<meta property=.og:` in `**/*.html`
- Astro/Vue/Svelte: `<title>|<meta|useHead|defineMetadata`
- Schema: `application/ld\+json|@type|schema.org|jsonLd`
- robots/sitemap/llms: `**/robots.txt`, `**/sitemap*.xml`, `**/llms.txt`, `public/`
- Missing alt text: `grep -P '<img(?![^>]*\balt=)'` (a trailing `(?!alt=)` after `[^>]*` matches every tag). Multi-line JSX needs a parser.

## Report format

1. Executive summary: SEO health X/10, AI visibility X/10, counts of P0, P1, quick wins; blockers from group A first.
2. SEO findings: priority, issue, impact, specific fix.
3. GEO findings: five-dimension score; crawler table (allowed/blocked/not configured per bot); llms.txt present/missing; platform readiness (Google/AIO, ChatGPT, Perplexity, Claude, Copilot: ready yes/no, key gap); per-page notes.
4. GEO methods: method, present yes/no, expected effect.
5. Action plan: Critical, High impact, Quick wins, Long-term; each names the exact change (file, line, text) with expected effect and effort.
6. Open questions.

State clearly which findings are verified facts (e.g. a blocked crawler) vs. judgment (e.g. "passage not quotable").

## Citation monitoring protocol

Dedicated tooling for AI-citation tracking is immature and results are non-deterministic, so sample with a repeatable protocol; never trust one run.

1. Build a query set of 20-50 prompts: questions real users ask, brand queries, comparison queries, "best X for Y", and definitional queries. Fix the wording.
2. Choose engines (e.g. AI Overviews, a chat assistant with search, an answer engine). Use the same account state/location; note logged-in vs logged-out.
3. Cadence: **weekly**, the top 10-20 target queries on Perplexity-style engines with visible sources; **monthly**, the full set on ChatGPT search, Copilot and the other engines, plus competitor citations. Run each prompt 2-3 times because outputs vary.
4. Record per run: date, engine, prompt, whether your domain is cited, position, which URL/passage, whether the brand is mentioned without a link, sentiment/accuracy, which competitors are cited and from which passages.
5. Compute: citation rate (prompts with at least one citation / total), mention rate, share vs top competitors, accuracy errors found.
6. Test deliberately: exact-match FAQ questions, defined terms, a cited statistic, a documented process; check whether the passage is reproduced and attributed.
7. After each content change record the date, so changes can be correlated (weakly) with movement. Avoid claiming causation from a single run.

Sheet columns: date | engine | prompt | run # | cited (Y/N) | position | cited URL | mentioned (Y/N) | accurate (Y/N) | competitors cited | notes.

Reading the log: cited 4/4 weeks = stable (protect); 2/4 = fragile (strengthen); never = gap (add extractable patterns).

Indirect signals:
- Search Console: AI Overview and AI Mode activity is included in the Web search performance data; check whether the console currently offers a separate filter. Use 90+ day ranges. Impressions up with clicks flat or down on informational queries suggests the AI answer is absorbing clicks. General Search Console analysis: `search-performance-monitoring`.
- Analytics: filter referrals by AI assistant hostnames. Volume is low, engagement tends to be high. Spikes in direct or branded traffic, and direct visits to deep pages, can reflect URLs copied from AI answers.
- Server logs: hits from AI user agents.

Actions on findings:
- Competitor cited, you are not: read their cited passage; identify the specific claim, format or source advantage.
- You are mentioned but not linked: strengthen entity signals and give the engine a distinct, attributable fact to cite.
- Inaccurate answer about you: find the source of the error (often an outdated third-party page or your own stale page), correct at the source, add a dated, scoped statement on your site.

## Citation drop diagnostic (in order)

1. robots.txt changed or AI bot blocked (also WAF rules) -> fix; recovery takes weeks.
2. Page structure changed (definition, FAQ, steps removed) or a deploy broke rendering -> restore.
3. Competitor published a more extractable page -> add specific data, tables, schema.
4. Page slowed, removed, `noindex` added, canonical changed -> fix technical issue.
5. Backlink/authority loss -> rebuild links, check manual actions.
6. Content outdated -> update data and year.

## Continuous monitoring: metrics, schema, alerts

Use when the manual protocol grows into an ongoing dashboard with alert rules. Because answers are non-deterministic, every metric is computed over a fixed prompt set with repeated runs, and alerts compare rolling windows, never single runs.

| Metric | Definition | Dimensions |
|---|---|---|
| Visibility rate | Sampled answers that cite the brand or use it as the primary source / total sampled answers, per intent | engine, intent cluster, locale |
| Share of model | Answers where the brand appears / answers where the brand or any tracked competitor appears, same intent; optionally weight by prominence (first mention vs list tail) | engine, intent, competitor |
| Citation volume | Count of links, brand mentions and product references in sampled outputs | engine, page, intent |
| Intent coverage | Number of intents with at least one brand citation | engine, intent cluster |
| Reaction latency | Days from a content publish or fix to first appearance in answers | page, engine |

Keep the team's own metric names where they exist and map them to this table; version the definition when it changes so history stays comparable.

**Schema (one row per run):** date, engine, prompt id, intent cluster, run number, cited (bool), cited URL, mentioned (bool), accurate (bool), competitors cited, locale, prompt-set version. Key: date + engine + prompt id + run. Store raw runs and compute rates in views; late or re-run data replaces by key.

**Dashboards by audience**
- Leadership: 3-7 KPIs (visibility rate, share of model, coverage), 30/90-day trend, against-target status.
- Operations: breakdown by intent, engine and page, with content launches overlaid as events to read cause and effect cautiously.
- Experiment: pre/post metrics for a page or cluster change, same prompt set, same window length.

**Alert rules**

| Pattern | Example condition | Severity |
|---|---|---|
| Sharp drop | 3-day average below 70% of the prior 14-day average for a core intent | Critical |
| Threshold breach | Visibility rate below target for 3 consecutive weeks | Warning |
| Competitor gain | Share of model down against one named competitor for 2 consecutive periods | Warning |
| Slow drift | Four consecutive weekly declines | Info |
| Positive spike | Citation volume above 150% of baseline | Info; find the cause before claiming a win |

Before acting on any alert, rerun the affected prompts and run the drop diagnostic: a drop often traces to a blocked crawler, a deploy that broke rendering or a removed page, not to engine behavior.

**Routines:** daily scan of alerts; weekly review of trend, launches and incidents; monthly review of prompt set, targets and definitions. Playbooks: visibility drop on a core intent (verify, check access, compare with competitor passages, refresh the page, log the date); competitor share gain (read their cited passages, close the evidence or format gap); unexpected spike (record the change that preceded it, keep the pattern).
