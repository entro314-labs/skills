# llms.txt

Convention from llmstxt.org: a Markdown file at `/llms.txt` giving LLM-based tools a curated map of the site. It is a navigation aid, not a permission mechanism and not an access-control file.

Limits:
- It does not unblock anything. If listed pages are blocked, erroring or unindexed, it does nothing.
- Whether AI platforms actually read it, or use it for citation selection, is unconfirmed. Treat it as low-cost insurance with low expected effect.
- It never substitutes for entity quality, content quality or indexation.

## Structure (in order)

1. `# Site or project name` (required; exactly one; first heading)
2. `> One-to-two sentence summary` of what the site is and who it is for (optional, recommended)
3. Optional free paragraphs (no headings): scope, audience, update cadence
4. `## Section` headings with link lists, one link per line: `- [Name](https://example.com/page): Short description`
5. `## Optional` section for secondary links consumers may drop under length pressure

Companions: `llms-full.txt` (concatenated Markdown of key pages; requires crawling every page, a skeleton first is acceptable; same caveats apply) and `.md` mirrors of individual pages.

```markdown
# Acme Docs
> Acme is a job-scheduling library for Python. These pages cover install, API and migration.

## Docs
- [Quickstart](https://acme.dev/docs/quickstart): Install and run a first job in five minutes
- [API reference](https://acme.dev/docs/api): All public classes and functions

## Optional
- [Changelog](https://acme.dev/changelog): Release history
```

Serve as `text/plain` or `text/markdown` at the root. Keep descriptions factual.

## Validation rules

| # | Rule | Severity |
|---|---|---|
| 1 | Exactly one H1 | FAIL |
| 2 | H1 is the first heading | FAIL |
| 3 | Valid Markdown (no broken link syntax, unclosed brackets) | FAIL |
| 4 | Links use `- [Name](url): description` | WARN |
| 5 | At least one H2 | FAIL |
| 6 | No empty H2 sections | WARN |
| 7 | Blockquote after H1 | INFO |
| 8 | `## Optional` present | INFO |
| 9 | No H3 or deeper | WARN |
| 10 | Every link has `: description` | WARN |

Presence audit: HTTP 200 at `/llms.txt`; `llms-full.txt` at the same path (INFO); spot-check up to 5 linked URLs return 200.

## Generation

1. Read homepage title, meta description and nav; read sitemap (`/sitemap.xml`, `/sitemap_index.xml`). With no sitemap, follow nav links, up to about 50 pages.
2. Blockquote from meta description or hero text.
3. Descriptions from each page's meta description or first paragraph, truncated to about 100 characters.
4. Group by URL pattern, first match wins:

| Section | Patterns |
|---|---|
| Docs | `/docs/`, `/documentation/`, `/guides/`, `/reference/` |
| Blog | `/blog/`, `/articles/`, `/posts/`, `/news/` |
| API | `/api/`, `/developers/` |
| Products | `/products/`, `/features/`, `/pricing/`, `/solutions/` |
| About | `/about/`, `/team/`, `/company/`, `/contact/` |
| Legal | `/privacy/`, `/terms/`, `/legal/` |
| Optional | other useful pages |

`/reference/` is ambiguous between Docs and API; pick one and apply consistently.
5. Include only canonical, indexable, 200-status URLs. Keep entity facts (name, what it does, contact/authority info) accurate and consistent with Organization schema and the About page.

## Maintenance

Regenerate when sections are added or removed; check for dead links.
