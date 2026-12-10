---
name: structured-data-schema
description: Implement, audit and debug schema.org JSON-LD structured data for search. Covers choosing types per page, required and recommended fields, @graph and @id linking, rich-result eligibility (including deprecated FAQ and HowTo), server-side rendering, validation workflow and common errors. Use when adding or reviewing JSON-LD, fixing Rich Results Test or Search Console errors, or deciding which markup is worth shipping.
---

# Structured Data and Schema.org (JSON-LD)

Structured data labels what a page already shows. It never substitutes for visible content, and it does not guarantee a rich result. Treat Organization, WebSite, Person and similar types as entity signals; treat Product, Article, Event, VideoObject, JobPosting etc. as rich-result candidates.

## Core rules (in order of importance)

1. **Markup must match visible content.** Every price, rating, review, date, question and answer in JSON-LD must be visible to users on that page. Hidden or mismatched markup is a policy violation and can lead to a manual action.
2. **Use JSON-LD.** It is Google's recommended format, needs no HTML changes, and is easiest to generate from data. Do not recommend Microdata or RDFa for new work.
3. **Server-render it.** Put JSON-LD in the initial HTML response (`<head>` or end of `<body>`). JS-injected or tag-manager-injected markup may be processed late or missed. Time-sensitive markup (Product, Offer, availability) must be in the initial HTML.
4. **Generate from real record fields** in a template or component, never hand-typed copies that drift from the page.
5. **Check current eligibility before promising a feature.** FAQ and HowTo no longer earn general rich results (see below). Verify against current Google documentation when a result type matters.
6. **Valid is not enough.** Passing validator.schema.org means syntactically valid schema.org; passing the Rich Results Test means eligible. Do both, and check Search Console after deploy.
7. **One entity per real-world thing**, linked by stable `@id`. Do not duplicate Organization and LocalBusiness for the same company.
8. **Most specific type wins.** Use `Restaurant`, `MedicalClinic`, `LegalService`, `Hotel` etc. rather than bare `LocalBusiness`; subtypes unlock extra properties.

## Format and placement

- Tag: `<script type="application/ld+json">`. Multiple blocks per page are fine (separate tags or one array).
- Always include `"@context": "https://schema.org"` (missing it means nothing is parsed).
- Combine types with `@graph`; give entities stable IDs and reference them:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    { "@type": "Organization", "@id": "https://example.com/#organization",
      "name": "Example Co", "url": "https://example.com/",
      "logo": "https://example.com/logo.png" },
    { "@type": "WebSite", "@id": "https://example.com/#website",
      "url": "https://example.com/", "publisher": { "@id": "https://example.com/#organization" } },
    { "@type": "Article", "@id": "https://example.com/post/#article",
      "headline": "Title", "datePublished": "2025-03-01T08:00:00+00:00",
      "author": { "@id": "https://example.com/#author-jane" },
      "publisher": { "@id": "https://example.com/#organization" },
      "mainEntityOfPage": "https://example.com/post/" }
  ]
}
```

- Site-wide (template): Organization, plus WebSite on the homepage. Per page: content-specific type plus BreadcrumbList matching the visible breadcrumb.
- Serialize with `JSON.stringify` from server-side data. When embedding in HTML, escape `<` as `\u003c` (for example `JSON.stringify(data).replace(/</g, '\\u003c')`) to prevent `</script>` injection from user-supplied strings.

## Choosing types

| Page | Primary | Supporting |
|---|---|---|
| Homepage | Organization | WebSite |
| Blog / news | Article, BlogPosting, NewsArticle | BreadcrumbList, Person (author) |
| Product page | Product | Offer, AggregateRating, Review, BreadcrumbList |
| Software / SaaS | SoftwareApplication | Offer, AggregateRating |
| Local location | LocalBusiness subtype | OpeningHoursSpecification, GeoCoordinates |
| Event / webinar | Event | Offer, Place or VirtualLocation |
| Video page | VideoObject | Article if embedded in one |
| Category / hub | CollectionPage | BreadcrumbList |
| Comparison / best-of | ItemList | BreadcrumbList, per-item ratings only if real |
| Recipe | Recipe (not HowTo) | AggregateRating, VideoObject |

- BreadcrumbList on every non-home page that shows breadcrumbs. Positions are sequential integers from 1.
- Do not mark a page as Product if it sells nothing. Do not stack Product on blog posts.
- Marking up a Review: nest it in the item it reviews (`itemReviewed`, or inside `Product.review`). A standalone Review is not connected to anything.
- Nesting types is legal (for example a Product inside an Article's `about`); do not claim a blanket prohibition, only avoid mislabeling the page's main entity.

## Required and recommended fields

Compact list; full per-type tables in [references/type-field-reference.md](references/type-field-reference.md).

| Type | Provide |
|---|---|
| Article | `headline` (<= 110 chars), `image` (absolute, >= 1200px wide), `datePublished`, `author`; plus `dateModified`, `publisher`, `mainEntityOfPage` |
| Product | `name`, `image`, `offers` (`price` numeric, `priceCurrency`, `availability` full URL); plus `sku`, `brand`, `description` |
| Organization | `name`, `url`; plus `logo`, `sameAs`, `contactPoint` |
| LocalBusiness | `name`, `address` (PostalAddress); plus `telephone`, `geo`, `openingHoursSpecification`, `priceRange`, `image` |
| BreadcrumbList | `itemListElement[]` of ListItem: `position`, `name`, `item` |
| VideoObject | `name`, `description`, `thumbnailUrl`, `uploadDate`; plus `duration`, `contentUrl` or `embedUrl` |
| Event | `name`, `startDate`, `location` or `eventAttendanceMode`; plus `eventStatus`, `offers` |

Google's Article documentation lists no strictly required properties; the fields above are what you should always supply, and `image` is a strong recommendation rather than a hard validation error.

## Value formats (most frequent errors)

| Rule | Right | Wrong |
|---|---|---|
| Absolute URLs everywhere (image, url, item, logo) | `https://example.com/a.jpg` | `/a.jpg` |
| ISO 8601 dates | `2025-01-15` or `2025-01-15T09:00:00+00:00` | `01/15/2025` |
| ISO 8601 durations, `PT` prefix mandatory | `PT1H30M`, `PT12M30S` | `90min` |
| Numeric price, currency separate (ISO 4217) | `"price": 29.99, "priceCurrency": "USD"` | `"$29.99"` |
| Availability as full URL | `https://schema.org/InStock` | `InStock` |
| Numeric geo | `"latitude": 40.7128` | `"40.7128"` |
| Arrays for multiples | `"image": ["a","b"]` | `"image": "a", "b"` |
| `dateModified` >= `datePublished` | | modified earlier than published |
| Opening hours 24h `HH:MM`; omit closed days | | `"00:00"` for closed |

## Current rich-result status

Recent Google behavior (verify live before relying on it):

- **FAQPage:** rich results only for well-known government and health sites (since Aug 2023). Elsewhere it earns no SERP feature. Markup is still valid schema.org; do not sell it as a rich-result tactic. There is no documented "minimum 2 pairs" or "3-5 shown" rule.
- **HowTo:** rich results removed (2023). Do not recommend it as a tactic.
- **WebSite SearchAction / sitelinks search box:** Google stopped showing the search box in late 2024. Keep SearchAction only if its `urlTemplate` hits a working search endpoint, and do not promise a feature.
- **Retired or deprecated:** SpecialAnnouncement, and several others during 2025 (for example ClaimReview, EstimatedSalary, LearningVideo, CourseInfo, VehicleListing). Do not invest in them.
- **Still rich-result-capable:** Product (and merchant listings), Article, Event, JobPosting, Course, VideoObject (including Clip key moments), Review/AggregateRating (within policy), Recipe, LocalBusiness, BreadcrumbList, SoftwareApplication, DiscussionForumPosting, ProfilePage.
- **Speakable:** limited to English news publishers; skip elsewhere.

Details and policy list: [references/eligibility-and-policy.md](references/eligibility-and-policy.md).

## Policy traps

- No fake, incentivized or self-written reviews. Self-serving reviews of your own business or product are against guidelines.
- `aggregateRating` only with real, visible reviews; show them on the page or drop the markup.
- Price, availability and dates must be current and equal to the visible values. Update `dateModified` only on real content changes.
- Content behind login or paywall is not eligible for visibility-dependent rich results (video, product, etc.). Paywalled articles need paywall markup (`isAccessibleForFree: false` with `hasPart` and `cssSelector`).
- FAQ questions must be neutral and informational, not promotional. Keep answers plain text where possible.
- `sameAs` lists external profiles only (LinkedIn, X, Facebook, Wikidata `https://www.wikidata.org/wiki/Q...`), never the page's own URL.
- Address in LocalBusiness must match the Google Business Profile record.

## Validation workflow

1. View page source (not the DOM inspector) and confirm the `@type` blocks are in server HTML.
2. validator.schema.org (URL or pasted code): fix all errors. Fixes syntax and spec problems.
3. Google Rich Results Test: errors block the rich result, warnings are advisory. Confirm which result types are detected.
4. After deploy: Search Console Enhancements/rich-result reports (can lag 1-2 weeks).
5. Re-test after content-template changes and after any migration (new URLs, absolute URLs updated).
6. Routine: check Search Console for new errors monthly and re-test key page templates quarterly.

Checklist before shipping: valid JSON; `@context` present; required fields present; all URLs absolute; ISO dates and durations; values match visible page; no policy violations; entities linked by `@id`; no duplicate entities.

Error-to-fix table: [references/validation-and-errors.md](references/validation-and-errors.md).

## Prioritization

Implement in this order: Organization, BreadcrumbList, WebSite (entity signal; SearchAction optional) -> Article/BlogPosting on content pages -> Product/Offer/Review/AggregateRating on commerce pages -> Person and `sameAs` -> industry-specific types (LocalBusiness subtypes, Event, VideoObject, Recipe, JobPosting). Within each tier, start with the highest-traffic templates and the pages that have no markup at all. Implement per template, not per page.

## AI search note (low confidence)

Accurate entity markup (Organization and author `sameAs` pointing to real profiles, correct `datePublished`/`dateModified`) is cheap and plausibly helps machine understanding, but there is no solid measurement that it raises AI citation rates. Do not promise it. Entity and citation work for AI answers: `generative-engine-optimization`.

## References

| File | Use for |
|---|---|
| [references/type-field-reference.md](references/type-field-reference.md) | Per-type field tables: Article, Product, Organization, LocalBusiness, BreadcrumbList, VideoObject, Event, Review, Recipe, JobPosting, ItemList, SoftwareApplication, Person, WebSite |
| [references/templates.md](references/templates.md) | Copy-paste JSON-LD templates (Product, LocalBusiness, Event, VideoObject with Clip, BreadcrumbList, Person, paywalled Article) |
| [references/validation-and-errors.md](references/validation-and-errors.md) | Symptom/cause/fix table, validation steps, debugging JS-rendered markup |
| [references/eligibility-and-policy.md](references/eligibility-and-policy.md) | Rich-result status by type, policy violations, heuristics that are NOT Google rules |
| [references/implementation-patterns.md](references/implementation-patterns.md) | Generating JSON-LD in frameworks, `@id` conventions, multi-page-type graphs, maintenance |
