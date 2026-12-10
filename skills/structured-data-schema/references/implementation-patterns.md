# Implementation patterns

## Generate from data, render on the server

Build JSON-LD from the same record that renders the page, in a server component or template, and serialize it once.

```tsx
// React / Next.js server component
type JsonLdProps = { data: Record<string, unknown> };

export function JsonLd({ data }: JsonLdProps) {
  return (
    <script
      type="application/ld+json"
      // escape "<" so user-supplied strings cannot close the script tag
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, "\\u003c") }}
    />
  );
}
```

Rules:
- Never build JSON by string concatenation; quotes and newlines in titles break it.
- Compute absolute URLs from a single site-origin constant.
- Format dates with `toISOString()` or a timezone-aware formatter; do not output locale strings.
- Omit a property when the data is empty rather than emitting `""` or `null`.
- Do not inject via a tag manager or client effect.

## Entity IDs

Use fragment IDs on the canonical URL and reuse them across all pages.

| Entity | `@id` |
|---|---|
| Organization | `https://example.com/#organization` |
| WebSite | `https://example.com/#website` |
| Author | `https://example.com/authors/<slug>/#person` |
| Page article | `https://example.com/<path>/#article` |
| Local location | `https://example.com/locations/<slug>/#business` |

Reference with `{ "@id": "..." }` instead of repeating the whole object (publisher, author, organizer, worksFor, parentOrganization). The full definition lives on one canonical page (Organization on the homepage or in the site template) or in the same `@graph`.

## Which graph on which page

| Page | Nodes in `@graph` |
|---|---|
| Homepage | Organization, WebSite |
| Article | Article (author and publisher by `@id`), Person, BreadcrumbList; Organization if not site-wide |
| Product | Product with Offer, BreadcrumbList |
| Location | LocalBusiness subtype, BreadcrumbList |
| Category | CollectionPage, ItemList (optional), BreadcrumbList |
| Video page | VideoObject, BreadcrumbList; Article if it is the main content |

## Maintenance

- Keep one source of truth per fact (price, availability, hours); the visible HTML and JSON-LD read from it.
- Unit-test generators: required fields present, absolute URLs, ISO dates, `dateModified >= datePublished`.
- Add CI check that parses each template's output as JSON and verifies `@context`.
- When content changes materially, update `dateModified`; when it does not, leave it alone.
- Expired events, offers and jobs: update status or remove the markup.
- After migrations or domain changes, regenerate and re-test; absolute URLs are the usual breakage.

## Prioritization procedure

1. Inventory page templates and their traffic.
2. Ship site-wide Organization + BreadcrumbList first.
3. Add the content type for each high-traffic template (Article, Product, LocalBusiness).
4. Add supporting entities (Person, `sameAs`).
5. Add niche types (Event, VideoObject, Recipe, JobPosting) only where the content exists and the feature is still supported.
6. Validate each template with both validators, then monitor Search Console.
