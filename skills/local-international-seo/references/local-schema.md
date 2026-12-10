# Local structured data

Local-only specifics. General JSON-LD rules (format and placement, `@id`/`@graph` linking, value formats, the BreadcrumbList pattern, validation workflow, rich-result eligibility including FAQ) live in `structured-data-schema`. Google's local business guidance treats `name` and `address` as required and the rest as recommended. Keep every value equal to the visible page content and the Business Profile.

## LocalBusiness (homepage or per location page)

Use the most specific subtype (`Plumber`, `Electrician`, `Restaurant`, `Dentist`, `LegalService`, `RealEstateAgent`, `MedicalBusiness`, ...). Fall back to `LocalBusiness`.

```json
{
  "@context": "https://schema.org",
  "@type": "Plumber",
  "@id": "https://example.com/#business",
  "name": "Example Plumbing",
  "url": "https://example.com/",
  "image": "https://example.com/images/storefront.jpg",
  "telephone": "+1-512-555-1234",
  "priceRange": "$$",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main St",
    "addressLocality": "Austin",
    "addressRegion": "TX",
    "postalCode": "78701",
    "addressCountry": "US"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": 30.2672, "longitude": -97.7431 },
  "openingHoursSpecification": [{
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
    "opens": "08:00",
    "closes": "17:00"
  }],
  "areaServed": [{ "@type": "City", "name": "Austin" }],
  "sameAs": ["https://www.facebook.com/example"]
}
```

Property notes:
- `address` must be a `PostalAddress` with `streetAddress`, `addressLocality`, `addressRegion`, `postalCode` (add `addressCountry`).
- Recommended: `geo`, opening hours, `url`, `image`, `priceRange`, `sameAs`, `areaServed`.
- Hours: prefer `openingHoursSpecification` (supports closed days, split shifts, special dates). The shorthand `openingHours` string is valid schema.org but less expressive.
- Service-area businesses without a public storefront: omit the street address only if the Business Profile also hides it; keep `areaServed`.
- Multi-location: one `LocalBusiness` node per location on its own page, each with a distinct `@id`; link them to an `Organization` parent via `parentOrganization`.

## Service (service pages)

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Water heater repair",
  "serviceType": "Water heater repair",
  "provider": { "@id": "https://example.com/#business" },
  "areaServed": { "@type": "City", "name": "Austin" },
  "description": "Same-day repair of tank and tankless water heaters in Austin."
}
```

## Reviews

- `AggregateRating` / `Review` must reflect reviews visible on the same page, from real customers.
- Reviews a business writes or aggregates about itself under `LocalBusiness`/`Organization` are not eligible for star rich results; markup is harmless but do not promise stars. Use on-page review display for conversion rather than schema for SERP appearance.

## Schema per page type

| Page | Schema |
|---|---|
| Homepage | `LocalBusiness` (subtype), `BreadcrumbList` (pattern: `structured-data-schema`) |
| Location page | `LocalBusiness` for that location, `BreadcrumbList` |
| Service page | `Service` (provider references the business), `BreadcrumbList` |

## Audit procedure

Detect the business type from schema type or page content -> flag missing properties -> emit corrected JSON-LD in the report.
