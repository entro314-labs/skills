# On-Page and Content Checks

Pass criteria for the audit. Writing rules and fixes: `on-page-seo-meta-tags` (titles, descriptions, headings, images, social tags, single-page scoring) and `seo-content-writing` (depth, intent, E-E-A-T in the draft).

## Titles, descriptions, headings

| Element | Rules | Common failures |
|---|---|---|
| Title | Unique per page; primary keyword near the front; brand at the end; target 50-60 chars; never missing; no stuffing | Missing, duplicated across templates, truncated brand-first titles |
| Meta description | Unique; primary keyword, value proposition, call to action; target 150-160 chars | Auto-generated or duplicated; empty |
| H1 | Exactly one, first heading on the page, contains the primary keyword | Zero or multiple; logo used as H1; H1 differs from the title's topic |
| H2/H3 | H2 for sections, H3 for subsections; no skipped levels (H1 to H3); no headings used only for styling | Skipped levels, headings used as styling |

Length caveat: Google truncates titles by pixel width and often rewrites snippets. Treat character ranges as proxies; missing or duplicate is FAIL, out-of-range is WARN.

## Keyword placement checklist

Primary keyword appears in: title (first 60 chars), H1, first 100 words, URL slug, meta description, at least one H2/H3, at least one image alt, internal-link anchor text.

Stuffing signals: the same exact phrase more than once in title or H1; keyword in every H2/H3; hidden text (`display:none`, `font-size:0`, text colored as background). Keyword density 1-3% is an old heuristic and not a ranking factor; do not report it as a requirement.

## Content depth and quality

Word-count guidance (heuristic, depth of intent coverage matters more; under 100 unique words is FAIL):

| Page type | Minimum | Target for competitive topics |
|---|---|---|
| Blog post | 800 | 1,500-2,500 |
| Product page | 300 | 500-1,000 |
| Landing page | 500 | 800-1,500 |
| Documentation | 500 | 1,000+ |
| Homepage | 300 | 500-800 |

Readability (heuristic): Flesch Reading Ease 60-70 for general audiences; average sentence 15-20 words, flag over 30; paragraphs 2-4 sentences; subheading at least every 300 words; no walls of text over 300 words; passive voice under about 10%.

Freshness: visible published and last-updated dates; time-sensitive topics reviewed within 12 months; no stale version numbers or dead links; no dates in URLs unless the content is date-specific.

Thin and duplicate content: pages with little unique copy, valueless tag/category archives, doorway pages, near-duplicates (over about 80% body overlap). Fix: merge and 301, noindex, or canonical. Check keyword cannibalization: two pages targeting one query, pick a winner and consolidate.

Search intent: the page must satisfy the intent on arrival; the title must not promise what the body does not deliver. Cover related People Also Ask questions where relevant.

The helpful-content evaluation is part of core ranking systems (not a separate penalty), so audit for people-first quality continuously rather than waiting for an update.

## Images

- `alt` on every `<img>`; decorative images use `alt=""`; alt describes the image, not the filename
- Descriptive file names; `width` and `height` attributes (prevents CLS)
- WebP or AVIF with fallback; `loading="lazy"` below the fold (never on the LCP image)
- Responsive sizing (`srcset`/`sizes`); no 4000 px image in a 400 px slot
- Open Graph and Twitter card images: 1200 x 630 works for both

## E-E-A-T

Scored under Content as signals, not as a score: use the audit signal checklist and the YMYL standard in `content-quality-eeat.md`.

## Internal linking

Scored under Architecture (`check-catalog.md`). Avoid repeated exact-match anchors and keep important pages linked from navigation or hubs; audit method, anchor rules and link suggestions: `links-and-authority`.
