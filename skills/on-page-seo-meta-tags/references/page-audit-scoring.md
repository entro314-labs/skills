# Per-Page Audit Scoring

## Inputs (setup)

URL, target keyword, secondary keywords, page type, business goal. Without a page type and intent, scoring is guesswork.

## Rubric (raw points sum to 100)

| Section | Max | Criteria (points) |
|---|---|---|
| Title tag | 15 | keyword present 3, keyword position 2, length 50-60 chars 2, unique 2, compelling copy 2, intent match 2, brand 1, no truncation 1 |
| Meta description | 5 | keyword 1, length 150-160 1, CTA 1, unique 1, accurate 1 |
| Header structure | 10 | single H1 2, H1 has keyword 2, logical hierarchy 2, H2s cover subtopics 2, descriptive headers 1, keyword variations in H2s 1 |
| Content quality | 25 | length vs benchmark 4, topic coverage 4, unique value 4, freshness 3, formatting 3, readability 3, E-E-A-T signals 4 |
| Keyword optimization | 15 | title 2, H1 2, first 100 words 2, placement balance (replaces density) 2, secondary keywords 2, semantic terms 2, URL 1, image alt 1, meta description 1 |
| Links | 10 | internal count 2, relevance 2, descriptive anchors 2, external quality 2, no broken links 1, placement 1 |
| Images | 10 | all alt 3, alt keywords 2, descriptive filenames 1, file sizes 2, modern formats 1, lazy loading 1 |
| Technical | 10 | clean URL 2, canonical 2, mobile 2, LCP 2, HTTPS 1, schema 1 |

Alternative view: score each section out of 10, then overall = sum(section_score x weight_fraction) x 10, with weight fractions 0.15, 0.05, 0.10, 0.25, 0.15, 0.10, 0.10, 0.10 in table order. Both views give the same result for the same underlying scores; use the per-criterion table as canonical.

Grades: 90-100 A+ (minor tweaks), 80-89 A, 70-79 B, 60-69 C, 50-59 D, below 50 F.

Score-to-action: 10 excellent (none); 7-9 good (optional); 4-6 needs work (this week); 1-3 poor (fix now); 0 missing (blocking).

Keyword density is not scored; check placement (title, H1, first 100 words, one H2, alt, URL) instead.

## Partial credit for machine-checkable criteria

Apply to that criterion's points in the rubric:

| Criterion (points) | Rule |
|---|---|
| Title length (2) | 50-60 chars full; present but outside the range half; missing 0 |
| Meta description length (1) | 150-160 chars full; 100-149 or 161-200 half; any other length present 30%; missing 0 |
| Logical hierarchy (2) | Deduct 25% per skipped level |
| All alt (3) | Proportional to the share of images with alt; decorative `alt=""` counts as present |
| Internal count (2) | Also require internal links to be at least 50% of all links on the page |
| Length vs benchmark (4) | Under 300 words scores 0 (a floor, below the benchmarks that earn full marks) |
| Mobile (2) | `<meta name="viewport" content="width=device-width, initial-scale=1">` present |

These checks, plus single-H1 and HTTPS, can be computed from static HTML with a short stdlib HTML parser that emits JSON for a quick automated pass. That pass is a sanity check, not a substitute for crawl, Core Web Vitals or indexation checks.

## Benchmarks (heuristic, not rules)

| Query type | Content length for full marks |
|---|---|
| Informational | 1,500+ words |
| Commercial | 1,200+ |
| Transactional | 500+ |
| Local | 400+ |

Word count is a coverage proxy, not a ranking factor. Prefer the median length of top results that satisfy the same intent.

Internal links by length: under 500 words 2-4; 500-1,000 3-6; 1,000-2,000 5-10; 2,000+ 8-15; flag above about 25. Anchors describe the destination.

Core Web Vitals (flags only from static HTML): LCP good <= 2.5 s, poor > 4.0 s; INP good <= 200 ms, poor > 500 ms; CLS good <= 0.1, poor > 0.25. TTFB bands (800 ms / 1.8 s) are diagnostic, not CWV. FID is retired; do not score it.

Static flags: LCP candidates (oversized hero, render-blocking CSS/JS, lazy-loaded hero); INP candidates (heavy JS without `async`/`defer`); CLS candidates (images/embeds without dimensions, injected content above existing content).

## Calibration

- Score each section independently; no halo effect.
- Do not inflate for recent publication.
- Mark a metric "unverified" when the method cannot measure it.
- Score against the criteria, not against competitors.
- Intent mismatch lowers content score even with perfect technical SEO.
- Adjust weights only with a stated reason and record it in the report (e-commerce product: raise images and technical; long-form guide: raise content and keywords; local service: raise technical and links).
- Each recommendation cites a data point and location (title tag, H2 #3, paragraph 5).

## Fix templates

| Finding | Fix |
|---|---|
| Missing title | `[Primary keyword]: [Benefit] \| [Brand]` |
| Title over 60 chars | Move brand to end, drop filler words |
| Title under 30 chars | Add modifier, benefit, or year |
| Multiple H1 | Keep one; demote others to H2 |
| Skipped heading levels | Make sequential |
| Long content with no H2 | Add an H2 every 200-300 words |
| Under 300 words on an informational query | Add subtopics, examples, real questions |
| Repeated exact phrase everywhere | Use synonyms and natural variants |
| No structured data | Add type-appropriate schema that mirrors visible content |
| No images | Add 2-3 relevant images with alt and dimensions |
| Generic anchors | Rewrite to describe the destination |

## Report layout

1. Setup block (URL, keywords, page type, goal).
2. Title analysis table (current, length, issues, proposed).
3. Meta description table.
4. Heading hierarchy tree plus issues table.
5. Content quality notes.
6. Keyword placement table: title, meta, H1, first 100 words, H2s, body, URL, alt, conclusion (present or absent).
7. Internal and external links.
8. Images table.
9. Technical table (canonical, robots, OG, Twitter, hreflang, schema, CWV flags).
10. Summary: overall score and grade, sub-scores, findings by priority (critical, important, minor), quick wins, action checklist. State expected impact with caution; never promise rankings.

Single-page score card shape: overall /100, sub-scores (on-page, content, technical, schema, images), findings ordered critical > high > medium > low.
