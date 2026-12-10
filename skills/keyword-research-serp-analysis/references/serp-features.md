# SERP Features

## Taxonomy

| Category | Features |
|---|---|
| Knowledge | knowledge panel, AI-generated answer, featured snippet |
| Engagement | People Also Ask, related searches, things to know |
| Rich results | review, recipe, event, product (and others Google still supports) |
| Media | image pack, video, web stories |
| Commerce | shopping, local pack, ads |

## Outdated or restricted features (do not plan around)

- FAQ rich results: limited by Google to a narrow set of sites since 2023.
- HowTo rich results: deprecated for most sites in 2023.
- Sitelinks search box: removed in late 2024.
- Claim "FAQ schema increases People Also Ask eligibility": not supported by Google documentation.

Feature availability changes often. Verify against current search documentation before building a plan around a feature, and treat structured data as a way to clarify page content, not a guarantee of any display.

## Featured snippet

| Sub-type | Triggered by | Format |
|---|---|---|
| Paragraph | what is, why is | direct definition, about 40-60 words (heuristic, not a rule) |
| Ordered list | how to | numbered steps |
| Unordered list | types of, best | bulleted list |
| Table | comparisons, data | real table |
| Video | how-to with visuals | video with chapters or timestamps |

Playbook:
1. Check whether a snippet exists and who holds it.
2. Match its format.
3. Put the answer directly beneath a heading that repeats the query.
4. Use real `<ol>`, `<ul>`, `<table>` markup.
5. Elaborate after the answer, not before.
6. Ranking on page one is a precondition; a snippet is usually taken from an already-ranking page.

## People Also Ask mining

1. Search the keyword; note the visible questions (usually 4).
2. Expand to collect 15-20 more (new questions appear as you expand).
3. Group by subtopic.
4. Answer each group as an H2 or H3 with a concise answer first.

## AI-generated answers

- Formats seen: summary paragraph (definitional), bullets (multi-factor), steps (how-to), comparison, table.
- Trigger rate is highest for informational and question-format queries; lower for navigational and transactional.
- Content that gets cited: definitions, original statistics, step sequences, comparison tables, attributed expert statements.
- Front-load the answer in the first one to two sentences of each section; keep claims specific and verifiable.
- Traditional features reward format; AI answers reward source authority and original data. Well-structured, substantively authoritative content covers both.
- Optimizing pages for AI citation (crawler access, passage structure, entity clarity, citation monitoring): `generative-engine-optimization`.
- For gap work: list questions competitors are cited for, definition-style terms, and comparison queries where you have no content; score each topic on traditional SEO value and AI-answer value.

## Feature combinations

| Seen together | Implication |
|---|---|
| AI answer plus snippet | high-information query |
| Video plus PAA plus snippet | multi-format guide |
| Shopping plus ads plus reviews | strong commercial intent |
| No features | low-feature or new topic |

## Prioritizing by effort and traffic

| Feature | Traffic potential | Effort |
|---|---|---|
| Featured snippet | very high | medium |
| People Also Ask | medium-high | low-medium |
| Video | medium | high |
| Knowledge panel | brand-level | medium-high, slow |
| Local pack | high for local intent | medium |

Informational content: snippet and PAA first.

## Feature-to-format alignment

| Content element | Target |
|---|---|
| Question headings with short answers | PAA, paragraph snippet |
| Numbered steps | list snippet |
| Data table | table snippet |
| Glossary definition | paragraph snippet, AI-answer citation |
| Product data (price, availability, reviews) | product and review results |
| Video with chapters | video results |

## Knowledge panel and local pack levers

- Knowledge panel: consistent name, address and phone; Organization structured data; a claimed entity; mentions in authoritative databases.
- Local pack: complete business profile, consistent citations, review volume and recency, location pages, local backlinks (details: `local-international-seo`).

## Structured data

Markup must match visible content and be validated; types, eligibility and validation live in the `structured-data-schema` skill.

## Monitoring

Featured snippet ownership for target keywords weekly (investigate losses within 48 hours); PAA and overall composition monthly.
