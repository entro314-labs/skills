---
name: seo-strategy-and-audit
description: SEO entry point - how search engines crawl, index and rank, pipeline-order diagnosis, priorities and severity, search intent to page type, E-E-A-T, YMYL and spam policy, planning by site type and vendor-neutral KPIs, plus a scored, prioritized site audit method (audit modes, check categories and weights, 0-100 scoring with grade caps, severity, symptom diagnosis, report format). Routes to the specialist SEO skills for technical, on-page, schema, keyword, content, links, GEO, local, programmatic and monitoring detail and fixes. Use when planning, prioritizing or auditing SEO for any site; when asked to audit, review, health-check or score a site's SEO; after a traffic or ranking drop; to pre- or post-check a migration, replatform, redesign or launch; or to explain why a page is not ranking or not indexed.
---

# SEO Strategy and Audit

Search engines do three things in sequence: crawl (fetch URLs), index (understand and store them), rank (pick the best result for a query and intent). A page fails at the earliest broken stage, so diagnose, audit and fix in that order. Most SEO value comes from: (1) pages being crawlable and indexable, (2) content that matches intent better than the alternatives, (3) trust and authority signals, (4) a site structure that makes the first three easy to scale.

This skill is the entry point: the model and decision rules (sections 1-7), the scored audit method (sections 8-13), and routing to the specialist skills (section 14), which hold the detailed procedures and fixes.

## 1. Diagnose in pipeline order

| Stage | Question | Typical failures | Check | Audit categories |
|---|---|---|---|---|
| Crawl | Can the bot fetch it? | robots.txt block, 5xx, redirect chains/loops, orphan pages, blocked CSS/JS, crawl wasted on parameters | Server logs, URL inspection, site crawl | Technical, Architecture |
| Index | Is it stored and chosen as canonical? | `noindex` (meta or header), wrong canonical, soft 404, duplicate or thin content, JS content not rendered | Search-console indexing report, rendered HTML | Technical, Content |
| Rank | Does it beat competitors for the intent? | Intent/format mismatch, thin or generic content, no authority, weak internal links | SERP analysis, query data, content gap | Content, On-page, Architecture, Backlinks |
| Click | Does the snippet win the click? | Truncated or duplicate titles, no differentiator | Impressions vs CTR per query | On-page |
| Convert | Does the visit achieve the goal? | Slow page, layout shift, unclear CTA | Organic conversions, CWV field data | Mobile and performance |

Audit and fix in this order, always: crawlability and indexation (can bots reach it, is it allowed in the index, is the right URL canonical?); technical foundations (HTTPS, status codes, redirects, speed, mobile rendering); on-page (titles, descriptions, headings, internal links, images); content quality (depth, intent match, E-E-A-T signals, duplication, freshness); authority and links (anchors, link hygiene, gaps vs competitors). Fix the first two before polishing the rest: content improvements are wasted on pages that are noindexed, blocked or soft-404.

Rules:
- robots.txt blocks crawling, not indexing. To keep a page out of results use `noindex` and leave the page crawlable so the directive is seen.
- The search engine's webmaster console is the authoritative record of how it sees the site: verify the site, submit the sitemap, inspect critical URLs, check weekly.
- The engine may select a different canonical than the one declared.
- Mobile-first indexing is complete: the mobile version is what gets indexed and must carry all critical content, structured data and meta tags.

## 2. Priorities and severity

Leverage order (highest first):
1. Indexability of money pages (no accidental `noindex`, blocks, 5xx, redirect chains, soft 404s).
2. Search intent match: the page type must be the format that already ranks.
3. Content that adds something the top results lack (first-hand evidence, original data, clearer structure, completeness).
4. Internal linking: every indexable page has at least one internal link; priority pages get the most contextual links.
5. Titles and snippets that match the query and earn the click.
6. Core Web Vitals in the "good" range on field data (a tiebreaker, not a substitute for relevance).
7. Authority: editorial links and brand mentions earned through content worth citing.
8. Structured data for eligible, visible content.

Every finding gets one severity:

| Severity | Definition | Fix window |
|---|---|---|
| Critical | Blocks indexing or invites a penalty (site-wide noindex, robots block, hacked/spam content, manipulative links) | Immediately |
| High | Significant ranking impact (missing/duplicate titles at scale, canonical errors, redirect chains on key pages, LCP/INP failing, thin pages at scale) | Within 1 week |
| Medium | Optimization (description quality, heading hygiene, alt text, schema gaps) | Within 1 month |
| Low | Polish | Backlog |

Rank findings by (impact x pages affected) / effort, where impact is the effect on indexing, ranking or CTR. Separate quick wins (high impact, low effort: titles, canonicals, robots lines, noindex removal) from long-term items (content rewrites, architecture, link building). Windows are priority guidance, not delivery commitments.

## 3. Search intent decides the page type

| Intent | Signals | Format that ranks |
|---|---|---|
| Informational | how to, what is, guide | Guide, blog, video |
| Navigational | brand, product, login | Home, product, login page |
| Commercial | best, review, vs, top | Comparison, review, listicle |
| Transactional | buy, price, sign up | Product, landing, pricing page |

Mismatched formats rarely rank. Open the SERP, copy the dominant format, then beat it on depth, evidence and clarity. One primary keyword per page; map every cluster to one URL to avoid cannibalization. Method: `keyword-research-serp-analysis`; briefs, funnel mapping, build order and refresh cycle: `references/content-planning.md`.

## 4. Quality, E-E-A-T, YMYL and spam

- E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness) is a quality-rater framework, not a ranking score; trust is the most important element. Audit it as visible, verifiable signals: named author with credentials, first-hand evidence, cited primary sources, contact and policy pages, HTTPS, corrections and update history, external recognition.
- YMYL topics (health, finance, legal, news, civic) need the highest standard: credentialed author or reviewer, "last reviewed" date, official citations, disclaimers.
- AI-assisted content is not penalized for how it is made. Low-value mass content is.
- Spam to avoid: scaled content abuse, site reputation abuse, expired-domain abuse, cloaking, doorway pages, bought links, link exchanges.
- People-first quality (the helpful-content evaluation) is part of core ranking, not a separate penalty; audit it continuously rather than waiting for an update.

Signal checklist, YMYL specifics, spam categories, freshness cadence and refresh execution: `references/content-quality-eeat.md`. E-E-A-T evidence in the draft: `seo-content-writing`.

## 5. Links

Earn relevant, editorial, in-content links from pages with real traffic, with assets worth citing; never use PBNs, link farms, paid links or exchanges. Third-party authority scores are relative, proprietary metrics; never use fixed thresholds. Tactics, prospect triage, outreach, internal link architecture and domain trust audits: `links-and-authority`.

## 6. Planning by site type

Detect the type from signals (SaaS: pricing, /features, /integrations, /docs; local: phone, address, service area; e-commerce: /products, cart, Product schema; publisher: articles, authors, dates; agency: case studies, portfolio) and apply the matching architecture and page-priority order. Planning process, roadmap phases, architectures per type: `references/site-type-planning.md`.

## 7. KPIs and measurement

- Weekly: organic sessions and impressions versus the prior week, pages with Poor CWV, new indexing errors.
- Monthly: organic conversions, top-10 keyword count, quality backlinks acquired, brand search volume, AI-visibility spot checks.
- Quarterly: organic traffic and revenue year over year, technical-debt trend.
- Set targets from your own baseline; there is no portable industry benchmark. Technical fixes can show within days or weeks; content and authority gains take months.

Core metrics, KPI table shape, expectations: `references/measurement.md`. Period comparison, drop diagnosis and rank tracking: `search-performance-monitoring`.

## 8. Audit setup and modes

An audit finds what blocks crawling, indexing and ranking, scores it, and ranks fixes by impact over effort. The deliverable is a prioritized action plan with evidence, not a list of every imperfection.

Run one when: traffic or ranking drops; before AND after a migration, platform switch or redesign; before launch; on "why isn't this ranking" (run the on-page and intent checks before blaming external factors).

Ask (or infer and state assumptions): site type and primary SEO goal; priority queries and known issues; recent migrations, replatforms or redesigns (dates); access to Search Console and analytics (field data beats lab data); scope.

Pick exactly one mode per request:
- Single page: check indexability first (status, `noindex`, canonical, robots), then score with the per-page audit rubric in `on-page-seo-meta-tags` (page audit scoring). It uses that skill's own grade scale; the site-level weights and grade caps below do not apply.
- Content-only, competitive comparison, codebase audit, or full-site crawl: scored with sections 9-10.

Mode scopes, crawl settings, platform pitfalls and migration audits: `references/audit-modes-and-crawl.md`.

## 9. Check categories and weights

Default model (7 categories, 24 checks; pass criteria in `references/check-catalog.md` and `references/on-page-and-content.md`):

| Category | Weight |
|---|---|
| Technical (robots, sitemap, canonicals, redirects, HTTPS, status codes) | 25 |
| On-page (title, description, headings, keywords, images) | 25 |
| Content (depth, readability, freshness, duplication, E-E-A-T) | 20 |
| Architecture (URL structure, click depth, internal links, breadcrumbs) | 10 |
| Mobile and performance (viewport, CWV, tap targets) | 10 |
| Structured data | 5 |
| Backlinks/authority | 5 |

Use one weight set per report; never mix models. A crawl-based alternative (Technical 25, Content 25, On-page 20, Schema 10, Performance 10, Images 5, AI-search readiness 5) is acceptable if declared at the top of the report. Adjust weights only with a stated reason: e-commerce raises Performance/Mobile and Schema; mobile-heavy audiences raise Performance/Mobile; publishers raise Content. Without an external backlink index, mark Backlinks "not assessed", exclude it and renormalize the other weights.

## 10. Scoring and grade caps

- Each check: PASS = 100, WARN = 50, FAIL = 0; N/A checks are excluded. Checks weigh equally inside their category.
- Category score = average of its check scores (0-100).
- Overall = sum(category score x category weight / 100). Always normalize; do not multiply a raw sum by the weight.
- Bands: A 90-100, B 75-89, C 60-74, D 40-59 (major indexing/ranking blockers), F 0-39.
- Grade caps apply regardless of score (the lower grade wins):

| Condition | Max grade |
|---|---|
| robots.txt blocks all crawlers | F |
| No HTTPS | D |
| No mobile viewport | D |
| Noindex on important pages | D |
| LCP over 10 s (75th percentile of field data; the lab median if no field data) | D |
| No title tags on any page | D |
| Critical duplicate content | C |

Why caps: a weighted average hides single points of failure; one `Disallow: /` outweighs 20 passing checks. Score summarizes health; severity drives ordering. Worked formula, PASS/WARN/FAIL assignment and template sampling: `references/scoring-and-grading.md`.

## 11. Rules that decide scoring

Causes and fixes live in the specialist skills (section 14).

- Crawl and index: no accidental `Disallow: /`; noindex checked in both the meta robots tag and the `X-Robots-Tag` header; sitemap holds only canonical, indexable, 200 URLs (max 50,000 URLs / 50 MB uncompressed per file); one canonical host, HTTP to HTTPS 301; no redirect chains or loops; missing pages return 404/410, never 200; important pages within 3 clicks of home (under 1,000 pages; 4 up to 10,000), zero orphans; critical text, links and meta tags in server-rendered HTML.
- Performance (75th percentile field data): LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1. Audit INP, never FID (replaced March 2024). Page-weight targets (3 MB desktop / 1.5 MB mobile, under 50 requests) are heuristics, not Google thresholds; label them so.
- Mobile: Google indexes the mobile version for all sites, so content parity with desktop is mandatory; viewport, no horizontal scroll, no intrusive interstitials, body text >= 16 px.
- On-page: lengths are proxies (Google truncates titles by pixel width and rewrites snippets often), so missing/duplicate/stuffed fields are FAIL and out-of-range length only WARN. URL length is not a ranking factor and Google sets no limit; roughly 100+ characters is a readability WARN, never a FAIL.
- Content: judge intent match first, length second. Word counts, readability and density are heuristics; report them as such. Keyword density of 1-3% is not a ranking factor; use repeated-phrase counts only as a stuffing smell test.
- E-E-A-T: a checklist of signals (section 4), not a score.
- Structured data: present where expected, required values filled, matched to visible content. Do not promise rich results for FAQ/HowTo (removed or restricted in 2023); do not recommend sitelinks-search-box markup (removed 2024).
- Links: `rel="sponsored"` on paid, `rel="ugc"` on user-generated, `sponsored`/`nofollow` on affiliate; no link schemes. Off-page cannot be fully audited without an external backlink index; say so and scope it as a gap analysis (`references/structured-data-and-links.md`).

## 12. Diagnosing common symptoms

| Symptom | Check first |
|---|---|
| Page not indexed | noindex (meta and header), robots block, canonical pointing elsewhere, soft 404, orphaned, thin/duplicate, not in sitemap |
| Traffic drop after migration | redirect map coverage and chains, canonicals, robots/noindex left from staging, sitemap, lost internal links, changed titles/URLs |
| Traffic drop, no migration | in this order: indexing and crawl errors; deployment changes (noindex, robots, redirects, template); ranking and intent shifts; seasonality; SERP feature changes (AI answers reducing clicks while impressions hold) |
| Not ranking for target query | intent mismatch, title/H1 alignment, cannibalization (two pages one query), thin content, weak internal links |
| Impressions fine, clicks low | title/description quality, rewritten snippets, SERP features taking clicks |
| Good lab speed, bad field CWV | real-user data differs: third-party scripts, device mix, late-injected content, uncached TTFB |
| Indexed count far below page count | crawl budget waste on parameters/facets, duplicates, redirects, soft 404s, JS-only content |
| Indexed count far above page count | parameter/session URLs, tag/archive pages, missing canonicals |

Always state the evidence (URL, header, snippet, metric) behind a diagnosis; label a hypothesized cause as hypothesized. Data-driven drop analysis (period comparison, metric-pair matrix, decay, CTR, cannibalization from query data): `search-performance-monitoring`.

## 13. Report format

Lead with an executive summary (3-5 bullets: overall grade/score, top 3-5 issues, quick wins). Every finding uses: Issue, Impact (High/Medium/Low), Evidence (how found), Fix (specific, copy-pasteable where possible), Priority. Sections: technical, on-page, content, then others; quick wins called out separately; the action plan is always last, ordered: (1) critical blockers, (2) high-impact, (3) quick wins, (4) long-term. Include a keyword cannibalization table when overlaps exist. A single Critical finding goes at the top even if the score is high.

Do not report unverifiable numbers (traffic uplift, "+14 points", per-fix hours) as facts. Label estimates as estimates. Skeleton, finding template, quality bar and follow-up: `references/output-template.md`.

## 14. Routing

| Need | File |
|---|---|
| Briefs, funnel mapping, build order, sequencing, refresh cycle | `references/content-planning.md` |
| E-E-A-T signals, YMYL, spam, freshness, refresh execution | `references/content-quality-eeat.md` |
| Planning process, roadmap phases, architectures by site type | `references/site-type-planning.md` |
| Monitoring cadence, core metrics, KPI table, expectations | `references/measurement.md` |
| Audit modes, crawl settings, platform pitfalls, migration audits | `references/audit-modes-and-crawl.md` |
| Crawl, index, architecture, speed, mobile, security checks | `references/check-catalog.md` |
| Titles, headings, keywords, content depth, images checks | `references/on-page-and-content.md` |
| Schema checks, link hygiene, competitor link-gap method | `references/structured-data-and-links.md` |
| Answer-engine readiness checks | `references/answer-content-blocks.md` |
| Score math, caps, PASS/WARN/FAIL rules, weight models | `references/scoring-and-grading.md` |
| Report skeleton and finding template | `references/output-template.md` |

| Area | Skill |
|---|---|
| Crawl, index, robots.txt, sitemaps, redirects, migrations, CWV, JS rendering, mobile, security, logs | `technical-seo` |
| Titles, descriptions, headings, social tags, canonicals, images, single-page scoring | `on-page-seo-meta-tags` |
| JSON-LD types, fields, eligibility, validation | `structured-data-schema` |
| Keyword discovery, intent, SERP analysis, clusters, content gaps | `keyword-research-serp-analysis` |
| Writing posts, landing and comparison pages, E-E-A-T in the draft, content QA | `seo-content-writing` |
| Internal link architecture, orphans, anchors, URL design, link building, domain trust | `links-and-authority` |
| AI answer engines, AI crawler policy, llms.txt | `generative-engine-optimization` |
| Local SEO, NAP, hreflang, international structure | `local-international-seo` |
| Template pages at scale | `programmatic-seo` |
| Search-console analysis, drops, rank tracking | `search-performance-monitoring` |
