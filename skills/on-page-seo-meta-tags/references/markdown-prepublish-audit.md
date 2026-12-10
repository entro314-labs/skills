# Markdown Pre-Publish Audit

Input: path to a local `.md` file (resolve relative paths first). For a directory, glob `**/*.md` and let the user choose files. Thresholds are advisory heuristics; report them as warnings unless marked critical.

Implementation pitfalls: detect headings, links, and images only outside fenced code blocks; strip frontmatter and fenced code before counting words.

## Categories

| # | Category | Checks |
|---|---|---|
| 1 | Title / H1 | Exactly one `# ` heading (critical at 0 or more than 1); H1 over 60 chars warns |
| 2 | Meta description (frontmatter) | Must exist; warn under 120 or over 160 chars (optimal 150-160); contains primary topic |
| 3 | Heading hierarchy | H1 then H2 then H3; no H3 before the first H2; no skipped levels; no duplicate heading text; warn when no H2s |
| 4 | Keyword placement | Primary keyword taken from the H1; present in first 100 words after the H1 and in at least one H2; no density target |
| 5 | Length (words, excluding frontmatter and code) | Critical under 300; warn under 800; note over 3,000 (consider splitting) |
| 6 | Readability | Average sentence length over 25 words warns; paragraph over 5 sentences without a subheading flagged |
| 7 | Links | Flag generic anchors ("here", "click here", "this link", "read more", "link"); warn on zero internal (relative) links; note zero external links |
| 8 | Images | Flag empty alt `![](url)` and generic alt ("image", "photo", "screenshot", "picture", "img"); warn if no images on content over 500 words |
| 9 | Frontmatter completeness | `title` and `description` required; `date`, `author`, `tags`/`categories` recommended; title over 60 chars warns |
| 10 | Technical | Unclosed link/image syntax; raw HTML mixed into markdown (flag as inconsistent); more than 2 consecutive blank lines |
| 11 | Markdown syntax | Space after `#`; one list delimiter per list; blank line before and after headings and fenced blocks; ordered lists start at 1 |

## Output

- Overall score: number of categories without critical or high issues, out of 11.
- Four sections: critical, high, medium, low; each issue has category, line number, and fix.
- Summary table: category, PASS / WARN / FAIL, one-line note.

```
| Category            | Status | Note                          |
|---------------------|--------|-------------------------------|
| Title/H1            | PASS   | One H1, 54 chars              |
| Meta description    | WARN   | 112 chars, below 120          |
| Heading hierarchy   | FAIL   | H3 before first H2 (line 14)  |
```

## Frontmatter example

```yaml
---
title: "How to Size a Heat Pump (Worked Example)"   # <= 60 chars
description: "Step-by-step heat pump sizing with load calculation, climate zone adjustments, and common mistakes to avoid."  # 120-160
date: 2026-03-02
author: Jane Doe
tags: [heat-pump, hvac]
---
```
