---
name: links-and-authority
description: Links and authority for SEO - internal link architecture (orphan pages, click depth, anchor text, link equity distribution, hub-and-spoke/silo/flat models, URL and navigation design, link-graph crawl audits, migrating link structure), link building and digital PR for earning external links (content-led assets, resource-page and broken-link outreach, guest contributions, prospect triage, links to avoid), and a heuristic domain trust and authority audit (backlink quality, veto checks, identity, penalty history, disavow and lost-link reclamation). Use when asked to fix internal links, find orphans, plan site structure or URLs, build or earn backlinks, run outreach or digital PR, judge a backlink profile, or judge how credible or strong a domain is versus competitors.
---

# Links and Authority

Three connected jobs: design the internal link graph so authority and crawlers reach the pages that matter, earn external links that bring authority in, and judge how trusted the domain is overall. Fix internal structure first (cheapest, most certain); external links are earned slowly; the trust audit's diagnosis matrix (`references/domain-trust-audit.md`) shows whether authority or content is the constraint.

Internal links do three jobs: let crawlers discover URLs, pass relative importance between pages, and tell search engines (and users) what a page is about via anchor text. Most wins come from fixing structural defects (orphans, deep pages, broken or redirected links), not from tuning anchors.

## Core model

- Authority enters a site mostly through external links to a few pages (usually the homepage and some content pages) and flows along internal links. Pages close to strong pages and linked from many relevant pages tend to be crawled more often and treated as more important.
- Search engines impose no hard cap on links per page and publish no "ideal" anchor ratios. Every numeric target below (depth, links per page, anchor mix) is a working heuristic for triage. Scale thresholds to site size and treat them as review flags, not defects.
- "Domain authority" / "domain rating" scores are third-party estimates built mainly from backlink counts. They are not a Google signal. Use them only to compare domains within one tool, never as a goal.

## Priority order of work (internal links)

1. Orphan pages and broken internal links (cheapest, highest certainty).
2. Primary architecture model and URL/category structure.
3. Cross-linking between related pages and clusters.
4. Anchor text quality.
5. Monitor and iterate (monthly checklist below).

Fix a sound base first: re-tuning anchors on a site with orphaned money pages is wasted effort.

## Link rules that matter

| Rule | Why |
|---|---|
| Links must be real `<a href>` elements with crawlable URLs | Links built only by click handlers, `onclick`, or `href="#"` are not reliably discovered or counted |
| Link to the canonical, final-status (200) URL | Links to redirects, 404s, non-canonical or parameterised URLs waste crawl and dilute signals |
| Every indexable page has at least one contextual inbound link from a relevant indexed page, plus a place in the hierarchy (category, hub, breadcrumb) | Sitemap inclusion alone does not make a page "linked" |
| Important pages sit within 3 clicks of the homepage (2 for sites under ~100 pages) | Shallow pages are crawled sooner and more often; depth is a proxy, not a ranking factor |
| Contextual links in body copy carry more topical context than nav/footer links | Sitewide links tell little about a specific relationship |
| Do not link to noindex, blocked, or thin utility pages from prominent positions | Pushes equity and crawl into pages that cannot rank |
| Link new content from at least 2-3 relevant existing pages within 48 hours of publish | New pages otherwise start as orphans; build this into the editorial process |
| Contextual density: about 3-10 internal links per 1,000 words; treat 15 as a ceiling | Above that, links become noise and anchors lose precision; this is a readability heuristic, not a Google limit |
| Review (do not auto-fix) pages with more than ~100 internal links | Usability and crawl-efficiency flag only; large mega-nav pages can be legitimate |

## Choosing an architecture model

| Model | Shape | Use when | Main risk |
|---|---|---|---|
| Hub-and-spoke (topic cluster) | Pillar pages with cluster pages, bidirectional links | Blogs, content sites, 50-500 pages | Pillars must be genuinely broad |
| Silo | Strict vertical categories, few or no cross-links | Large catalogues, 100+ categories, distinct taxonomies | Traps equity; cross-topic pages have no home |
| Flat | Everything within 2-3 clicks | Under ~100 pages | Does not scale past a few hundred pages |
| Pyramid | Home > category > subcategory > page (3-4 levels) | News, corporate, government | Top-heavy; deep pages starve |
| Mesh | Free contextual links wherever relevant | Docs, wikis, knowledge bases | Link sprawl without governance |

Default for medium and large sites: a hybrid. Silos for navigation and URL structure, hubs inside each silo for topical authority, bridge links across silos where intent genuinely overlaps (why: pure silos strand cross-topic pages; pure mesh dilutes topic focus). Details, metric targets by model and migration steps: `references/architecture-models.md`.

Cluster link rules:
- Pillar links to every cluster page; every cluster page links back to its pillar.
- Cluster pages link to 2-3 closely related siblings in the same cluster.
- Hub-to-hub links only for real topical overlap.
- Each cluster page gets at least 3-5 internal links in total.

## Orphan and under-linked page triage

An orphan is an indexable URL with zero internal inbound links from crawlable pages (including URLs found only in the sitemap, logs, or analytics). Under-linked means few inbound links relative to site size (fewer than 3 is a starting cut-off; scale it).

| Priority | Condition | Action |
|---|---|---|
| High | Has traffic, rankings, or backlinks | Link from 2+ relevant pages, add to hub/category, keep indexable |
| Medium | Valuable, no traffic yet | Add to a category/tag page and link from related content |
| Low | No traffic, no value, duplicate or thin | Redirect to the best matching page, or delete / noindex |

Before adding links, check why it was orphaned: accidental (fix), intentionally unlinked (landing/campaign page: leave and noindex if needed), or superseded (redirect).

## Anchor text (internal links)

- Descriptive and specific to the target page; the surrounding sentence should make the topic clear even without the link.
- Flag generic anchors ("click here", "read more", "this page") as non-descriptive, except where they are a secondary link next to a descriptive one.
- Flag over-optimised repetition: the same exact-match commercial phrase pointing to one target from many pages reads as manipulation. Keep exact match under ~10-20% of anchors to a target.
- Vary anchors for the same target (exact, partial, branded, natural); never point one identical anchor at several different pages (it blurs which page is relevant).
- Sanity ranges for a target's inbound internal anchors (heuristic, not measured; external anchors have no target mix, see `references/link-building.md`): exact match 10-20%, partial match 30-40%, branded 10-20%, natural/generic 20-30%.
- Image links: the alt text acts as the anchor; write it as descriptive text.
- Nofollow/sponsored/UGC attributes on internal links are rarely appropriate; do not use nofollow to "sculpt" equity.

Placement and templates: `references/anchor-text-and-placement.md`.

## Navigation, footer, breadcrumbs

Audit main nav, footer, sidebar, and breadcrumbs together. Put the pages that matter most (top categories, key hubs, converting pages) in persistent navigation; remove low-value entries; keep breadcrumbs consistent with the real hierarchy (and mark up with BreadcrumbList structured data if the site uses it; markup rules: `structured-data-schema`). Sitewide footer lists of dozens of keyword links add no useful specificity.

## Running an internal link audit (summary)

1. Crawl from the homepage (BFS, same host, respect robots.txt) and fetch the sitemap; normalise URLs (trailing slash, fragments, tracking params, canonical).
2. Build the link graph with anchors on every edge; compute inbound, outbound, and first-discovery depth per URL.
3. Flag orphans, under-linked pages, excessive depth (>3-4), broken or redirected targets, links to noindex/non-canonical URLs, generic and over-repeated anchors.
4. Weigh the findings by page value (traffic, conversions, backlinks) so the fix queue starts with pages that matter.
5. Output for every suggested link: source URL, target URL, anchor text, and location in the source (paragraph or section). Orphan lists carry URL plus an action.

Full procedure, a graph-computation snippet, and the report skeleton: `references/link-audit-method.md`.

## Monthly internal-link maintenance checklist

| Check | Action |
|---|---|
| Orphan count from a fresh crawl | Link or retire immediately |
| Average click depth and depth distribution | Add shortcuts (hub links, related-content modules) to deep pages |
| Inbound links on priority pages | Top up under-linked pages |
| Anchor diversity on top targets | Manual spot check, rewrite over-repeated anchors |
| Broken and redirected internal links | Update to final canonical URL |
| New content linked within 48 hours | Editorial process check |

## Changing the structure of a live site

- Crawl the current graph first, design the target, write a link change plan listing every add, remove, and anchor change.
- Implement in phases, one section at a time; re-crawl after each phase and watch indexing and rankings for 4-8 weeks before the next.
- Do not remove links that carry significant value without a replacement; change anchors gradually; never leave a phase with new orphans.
- URL changes need 301 redirects and updated internal links (do not rely on redirects to carry internal links long term).

## Link building and digital PR (summary)

External links are earned, not manufactured. Build assets worth citing (original research, data studies, free tools, definitive guides), then do targeted outreach: resource pages, broken-link replacement, digital PR with newsworthy data or fast credentialed expert quotes, and a few relevant guest contributions. Triage prospects by niche relevance, editorial standards, in-content placement and real traffic on the linking page; prioritise sites that link to two or more competitors but not to you. Never use PBNs, link farms, paid links, link exchanges or expired-domain tricks. Measure quality links acquired, not counts or a vendor score. Tactics table, triage, anchor rules for earned links and outreach practice: `references/link-building.md`.

## Domain trust and authority audit (summary)

Use when the question is "is this domain credible / how strong is it versus competitors / why is it not trusted". It is a judgment framework over four dimensions, not a ranking formula:

| Dimension | Looks at |
|---|---|
| Citation | Referring-domain volume, quality, relevance, diversity, growth; how often reputable sources cite or quote the site |
| Identity | Entity clarity: consistent brand name, about/contact/authorship pages, structured data, knowledge-panel or entity presence |
| Trust | Natural link profile, link-to-traffic coherence, security and policy pages, absence of manipulation or penalty history |
| Eminence | Organic visibility, branded search demand, share of voice, mentions and recognition in the industry |

Run the **veto checks first**; any one failing overrides all other scores:
1. Link-to-traffic coherence (a big link profile with almost no organic or branded demand suggests bought or manufactured links).
2. Backlink profile uniqueness (links coming from interlinked networks, shared hosting/IP clusters, template-like sites).
3. Penalty and deindexation history (manual actions, past deindexing, sudden unexplained visibility cliffs). Resolve these before any other optimisation.

Score items Pass / Partial / Fail, mark unverifiable items "not assessed" and exclude them from averages, weight dimensions by site type, and rank fixes by weight x points lost. Verdict: Trusted (no veto, healthy scores), Cautious (issues, no veto), Untrusted (veto triggered). Checklist, weight table, report template: `references/domain-trust-audit.md`.

## Pitfalls

- Treating the 100-link or depth figures as Google rules.
- Fixing anchors while important pages are orphaned or 6 clicks deep.
- Linking only from nav/footer and calling it "internal linking".
- Redirect chains and links to non-canonical URLs left after migrations.
- Quoting ROI figures (traffic uplift percentages) as expected results; outcomes depend on the starting state and cannot be promised.
- Chasing a third-party authority score instead of the underlying causes (link quality, topical relevance, content that earns citations).

## References

| File | Read when |
|---|---|
| `references/link-audit-method.md` | Running or scripting a crawl-based link audit, report format, issue definitions |
| `references/architecture-models.md` | Choosing or migrating site structure, depth and link-count targets per model |
| `references/url-and-navigation-design.md` | Planning URL depth and construction, structure by site type, navigation zones, extra linking patterns, redirect map |
| `references/anchor-text-and-placement.md` | Writing link suggestions, anchor audits, placement guidance, templates |
| `references/link-building.md` | Earning external links: tactics, prospect triage, links to avoid, outreach |
| `references/domain-trust-audit.md` | Auditing domain credibility, veto checks, scoring, comparative audits |
