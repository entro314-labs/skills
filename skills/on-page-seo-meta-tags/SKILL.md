---
name: on-page-seo-meta-tags
description: On-page SEO and head-tag work - title tags, meta descriptions, heading structure, Open Graph and Twitter cards, canonicals, image SEO, per-page audit scoring, and pre-publish checks for markdown files. Use when writing or auditing page titles/descriptions, fixing social share previews, reviewing a page's head, scoring a single page, optimizing images for search, or checking a .md post before publishing.
---

# On-Page SEO and Meta Tags

Scope: what is in the `<head>` and on the page itself. Treat every length figure below as a heuristic; the real constraint is rendered pixel width and the search engine's right to rewrite titles and snippets.

## Priorities (highest impact first)

1. Search intent match: the page answers the query the title promises.
2. Unique, descriptive `<title>` with the primary term near the front.
3. One H1, logical heading hierarchy, answer-first opening.
4. Self-referencing canonical, correct robots, no duplicate-URL ambiguity.
5. Meta description written as a click-through pitch (not a ranking lever).
6. Social tags (Open Graph first) so shares render a real image and headline.
7. Image alt text, dimensions, formats, LCP handling.
8. Structured data that mirrors visible content.

## Title tag rules

- Length: about 50-60 characters. Google truncates by pixel width (wide letters like W/M cost more), so 65+ characters risks cutting key terms; under 30 wastes space. Bing about 55-60.
- Unique on every page. Duplicates cause cannibalization and let the engine pick the wrong page.
- Put the primary term in the first half. Brand last for non-branded queries and lesser-known brands; brand first only for established brands.
- Separators: `|` before the brand, `-` for a secondary subtitle.
- Match the pattern to page type and generate titles from a template (`${service} in ${location} | ${brand}`), not by hand:

| Page | Pattern |
|---|---|
| Home | `[Brand] - [Primary service] in [Location]` |
| Service | `[Service] in [Location] \| [Brand]` |
| Location | `[Service] [Area] \| [Brand]` |
| About | `About [Brand] - [USP]` |
| Contact | `Contact [Brand] - [Location] \| [Phone]` |
| Article | `[Specific title] \| [Brand] Blog` |

- Add at most one power word (urgency, value, specificity, curiosity) and only if the page delivers on it. Add credibility modifiers (Licensed, Free Quotes, Same-Day) only when true and when characters remain.
- Year in title ("2026") only for genuinely year-bound queries; refresh it every 3-6 months. It is a freshness cue, not a ranking guarantee.
- Never: "Welcome to...", keyword stuffing, ALL CAPS, emoji/decorative symbols, bare "Home"/"Services"/"Contact", clickbait the page does not satisfy.
- The engine may rewrite titles that are stuffed, generic, or mismatched with the H1; keep title and H1 consistent in topic.

More formulas, selection rules, testing: `references/titles-and-descriptions.md`.

## Meta description rules

- About 150-160 characters desktop; ~120 is safer for mobile truncation. The engine often rewrites the snippet, so this is a CTR lever, not a ranking factor.
- Formula: what the page offers + benefit to the user + call to action. Include one concrete element when true (number, timeframe, price, guarantee).
- Unique per page and faithful to the page; a misleading description raises bounce.
- Mention the primary topic naturally. Do not paste the exact target phrase into every description or heading; no documented penalty exists for exact match, but stuffing reads badly and gets rewritten.
- Missing descriptions are acceptable only on pages you do not care to control the snippet for; on key pages always write one.

## Headings

- Exactly one H1 per page; it states the page topic and normally contains the primary term.
- Sequential hierarchy: H1 > H2 > H3, no skipped levels, no empty headings, no two H2s stacked without content between them.
- H2s cover the subtopics of the query; phrase some as the real questions readers ask. Use plain language, not keyword-repeated labels.
- Add an H2 roughly every 200-300 words on long content.
- Fix multiple H1s by keeping one and demoting the rest to H2.
- Do not mimic headings with bold or styled `<div>`s.

## Canonicals and head basics

- Every indexable page: exactly one `<link rel="canonical">`, absolute URL, self-referencing unless the page is a true duplicate.
- Use a canonical to the preferred URL for duplicates: filter/sort parameters, print versions, syndicated copies, tracking-parameter variants. The target must be substantially the same content.
- Paginated series: give each page (2, 3, ...) its own self-referencing canonical. Do not canonicalize every page to page 1; that hides items on later pages from discovery. (Verify against current search-engine docs before applying.)
- Always present: `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<html lang="...">`. Robots meta only when deviating from the default (`noindex`, `nofollow`).
- Hreflang (full rules: `local-international-seo`) only for real multi-language/region sites; each version lists all alternates including itself. Translate titles by intent, not word-for-word; CJK scripts render wider, so budget fewer characters (about 30).
- Never combine `noindex` with a canonical pointing elsewhere on the same page; signals conflict.

## Open Graph and Twitter/X cards

Minimum set on every shareable page: `og:title`, `og:description`, `og:image`, `og:url`, `og:type`. Recommended: `og:site_name`, `og:locale`, `og:image:alt`, `og:image:width/height`.

- `og:image`: 1200x630 (1.91:1), absolute HTTPS URL, publicly fetchable (no auth), JPG/PNG, ideally under 300 KB (hard ceiling about 1 MB), important content in the central safe zone.
- `og:url`: the canonical URL, without tracking parameters.
- `og:type`: `website` (home, service, location), `article` (posts), `product`, `profile`, `video.other`.
- `og:title` may drop the brand; `og:description` may be longer than the meta description (up to about 200 characters is safe).
- Twitter/X: `twitter:card` (`summary_large_image` for most pages) is required; add `twitter:title/description/image` only when they differ, but verify with the platform's validator, because fallback to og values has varied over time.
- Articles: `article:published_time`, `article:modified_time` (ISO 8601 with offset), `article:author`, `article:section`, `article:tag`.
- Platforms cache previews aggressively: after any change, re-scrape with the platform's own debugger.
- Common mistakes: relative or HTTP image URL, image behind auth, same `og:title` site-wide, wrong dimensions, text too small to read at thumbnail size.

Full tag lists, example block, validation procedure: `references/social-tags.md`.

## Images

- Alt text on every content image: describe what it shows in about 10-125 characters, naturally including the topic where it fits. Decorative images: `alt=""`. Never filenames, "image", "photo", or stuffed keywords.
- Descriptive lowercase hyphenated filenames (`blue-running-shoes.webp`).
- Always set `width` and `height` (or CSS `aspect-ratio`) to prevent layout shift.
- LCP/hero image: never `loading="lazy"`; add `fetchpriority="high"`. Below-the-fold images: `loading="lazy" decoding="async"`.
- Serve AVIF/WebP with JPEG/PNG fallback via `<picture>`; SVG for icons. Use `srcset` + `sizes` for responsive widths.
- Size targets (heuristic): thumbnails < 50 KB, content images < 100 KB, hero < 200 KB.

Patterns, size bands, audit table: `references/image-seo.md`.

## Structured data

A head audit only confirms that server-rendered JSON-LD is present, uses the most specific `@type` for the page (BreadcrumbList on every non-home page, Article on posts, business type on home/contact) and mirrors visible content. Types, fields, templates, eligibility (FAQPage/HowTo limits) and validation: `structured-data-schema` skill.

## Content on the page (what an on-page audit looks at)

- Answer the core query in the first 100-150 words; add a fast-scan element (key bullets, takeaways box, or table) near the top.
- Each section opens with the direct answer; supporting numbers/names sit in the same section as their claim.
- Primary term placement: title, H1, first 100 words, at least one H2, image alt, URL slug. Do not target a keyword-density percentage.
- Internal links with descriptive anchors (never "click here"); external links to credible sources.
- Word count is a coverage proxy, not a ranking factor: benchmark against the median of results that satisfy the same intent.

Answer-first layout, section design and page-type notes: `references/content-structure.md`. Information gain, fact verification and draft QA: `seo-content-writing` skill.

## Auditing a page

Score eight sections with weights summing to 100: title 15, meta description 5, headers 10, content 25, keywords 15, links 10, images 10, technical 10. Grades: 90+ A+, 80-89 A, 70-79 B, 60-69 C, 50-59 D, below 50 F. Rules that keep audits honest:

- Score each section independently (no halo effect); score against criteria, not competitors.
- Intent mismatch lowers the content score even if the technical side is perfect.
- Mark a metric "unverified" when static analysis cannot measure it (Core Web Vitals from raw HTML are flags only).
- Every recommendation cites a data point and a location (title tag, H2 #3, paragraph 5).
- Change weights only with a stated reason (e-commerce: more on images/technical; long guide: more on content/keywords; local: technical/links).
- Core Web Vitals bands (diagnosis and fixes: `technical-seo`): LCP good <= 2.5 s, poor > 4.0 s; INP good <= 200 ms, poor > 500 ms; CLS good <= 0.1, poor > 0.25. FID is retired; do not score it.

Rubric, partial-credit rules, calibration, fix templates, report layout: `references/page-audit-scoring.md`. This is the one home for scoring a single page; site-level 0-100 audits with grade caps: `seo-strategy-and-audit`.

## Pre-publish check for markdown files

For a local `.md` post: one `#` H1 (outside code fences), frontmatter `title` and `description` (description 120-160 characters), sequential headings, primary keyword in the first 100 words and one H2, length (>= 300 words critical floor, < 800 warn), no generic link anchors, no empty/generic image alt, at least one relative internal link. Detect headings outside fenced code and strip frontmatter and fences before counting words. Full 11-category checklist and output table: `references/markdown-prepublish-audit.md`.

## Per-page head checklist

Title unique and in range; description unique and in range; one canonical; `lang`, charset, viewport; OG five tags plus image that actually loads; `twitter:card`; breadcrumb and type-appropriate JSON-LD; one H1; every image has alt and dimensions; LCP image not lazy.

## Routing

| Need | File |
|---|---|
| Title formulas, description templates, A/B method | `references/titles-and-descriptions.md` |
| OG/Twitter tag sets, image specs, validation | `references/social-tags.md` |
| Image formats, responsive and LCP patterns, audit table | `references/image-seo.md` |
| Scoring rubric, fix templates, report layout | `references/page-audit-scoring.md` |
| Answer-first structure, section design, page-type notes | `references/content-structure.md` |
| Markdown pre-publish checklist | `references/markdown-prepublish-audit.md` |
