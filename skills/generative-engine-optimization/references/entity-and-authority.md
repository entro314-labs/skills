# Entity presence, authority and schema

Engines tie passages to entities (organizations, people, products, concepts). Ambiguous or inconsistent entities lose citations to clearer ones.

## Canonical naming and entity clarity

- Choose one canonical form of the brand/product/person name and one short descriptor ("Acme is a [category] for [audience]").
- Use it identically in: page titles, H1s, body copy, schema `name`, URLs/domain, social profiles, app-store and directory listings, docs, press boilerplate, author bios.
- Name the subject in full in the opening paragraph (no "it", "this tool" as first reference).
- Keep logo, description and contact details consistent across site, schema and profiles.
- Keep a disambiguation sentence on the About page if the name is shared with other entities.
- `llms.txt` entity information matches schema and the About page.

## Schema (JSON-LD) that supports entity understanding

Schema does not directly cause citation; it helps systems classify and attribute content. Markup must reflect content visible on the page. Full field lists, templates, eligibility and validation: `structured-data-schema`.

| Type | Use for | Key properties / notes |
|---|---|---|
| Organization | Company/brand | `name`, `url`, `logo`, `description`, `sameAs` |
| Person | Authors, founders, experts | `name`, `jobTitle`, `worksFor`, `sameAs`, `knowsAbout` |
| Article | Editorial pages | `headline`, `author` (Person), `datePublished`, `dateModified`, `publisher` |
| Product / SoftwareApplication | Offerings | `name`, `description`, `applicationCategory`, `offers` (price, availability), `aggregateRating` only if real and visible |
| FAQPage | Visible Q&A | `mainEntity` Q/A matching visible text exactly; helps Q&A parsing; Google restricts FAQ rich-result display, so do not expect rich results |
| HowTo | Step content visible on page | `step` entries matching visible steps; HowTo rich results were removed in 2023, so not a tactic; keep only when it mirrors visible steps |
| SpeakableSpecification | Voice | Narrow support, low value; skip unless targeting voice |

Rules: `sameAs` links only to profiles you control or authoritative records (official social profiles, Wikipedia/Wikidata entries when they exist, registries); keep `dateModified` honest (change it only with substantive edits); keep one `@id` per entity so references resolve.

HowTo template (no rich result since 2023; use only to mirror visible steps. The FAQPage template is in `structured-data-schema`):
```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to allow AI crawlers",
  "step": [
    { "@type": "HowToStep", "name": "Open robots.txt", "text": "..." },
    { "@type": "HowToStep", "name": "Add a group per bot", "text": "..." }
  ]
}
```

Implementation: JSON-LD in `<head>` or body, server-rendered. Client-injected markup can be invisible to curl-style fetchers; verify in the raw HTML and in a rendered context. Validate syntax with a schema.org validator and Google's Rich Results Test.

## External presence

Engines weigh what other sources say about an entity. Build consistent, accurate facts in places they draw from:
- Reputable publications and industry directories (accurate descriptions, founding date, location, category).
- Wikidata/Wikipedia only where notability criteria are genuinely met; never self-edit in violation of their rules.
- Author profiles on professional networks and publications, linked bidirectionally from the site.
- Reviews and comparison pages from third parties; correct factual errors where possible.
- Community discussions (forums, Q&A sites) and video where the entity is discussed naturally; no astroturfing.

Studies tie brand mentions to AI visibility more strongly than backlinks, but they are vendor-run correlations: use the direction, not the numbers.

## Content clusters

- Pick the entity or topic, define 5-10 supporting pages for its main sub-questions, link pillar <-> supporting pages with descriptive anchor text (linking method: `links-and-authority`).
- Keep terminology consistent across the cluster; each page answers a distinct question.
- Refresh the cluster together so facts do not contradict each other.

## Authority checklist

- [ ] Named authors with verifiable credentials, visible bylines, bio pages and Person schema
- [ ] Primary-source citations, not citations to other summaries
- [ ] Original data, with method and limitations
- [ ] Organization contact, address and ownership transparency
- [ ] Consistent facts across site, schema and third-party listings
- [ ] Update dates and corrections policy
- [ ] No contradictory claims between pages of the same site
