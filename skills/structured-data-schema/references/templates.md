# JSON-LD templates

Replace placeholders; dates and values are illustrative. Keep each field only if the page shows the same information.

## Product with offer and rating

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Trail Runner 2",
  "image": ["https://example.com/img/trail-runner-1x1.jpg", "https://example.com/img/trail-runner-16x9.jpg"],
  "description": "Lightweight trail running shoe.",
  "sku": "TR2-BLK-42",
  "brand": { "@type": "Brand", "name": "Example" },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/p/trail-runner-2",
    "price": 129.99,
    "priceCurrency": "USD",
    "priceValidUntil": "2026-12-31",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  },
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": 4.6, "reviewCount": 212, "bestRating": 5 }
}
```

Drop `aggregateRating` unless the reviews are on the page.

## LocalBusiness subtype

```json
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "@id": "https://example.com/locations/downtown/#business",
  "name": "Example Bistro",
  "url": "https://example.com/locations/downtown/",
  "image": "https://example.com/img/downtown.jpg",
  "telephone": "+1-212-555-0100",
  "priceRange": "$$",
  "servesCuisine": "French",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "12 Main St",
    "addressLocality": "New York",
    "addressRegion": "NY",
    "postalCode": "10001",
    "addressCountry": "US"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": 40.7506, "longitude": -73.9971 },
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
      "opens": "11:00", "closes": "22:00" },
    { "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Saturday"], "opens": "10:00", "closes": "23:00" }
  ],
  "parentOrganization": { "@id": "https://example.com/#organization" }
}
```

Sunday closed: omit it, do not write `"00:00"`.

## Event (hybrid)

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Product Workshop",
  "startDate": "2026-03-12T18:00:00-05:00",
  "endDate": "2026-03-12T20:00:00-05:00",
  "eventStatus": "https://schema.org/EventScheduled",
  "eventAttendanceMode": "https://schema.org/MixedEventAttendanceMode",
  "location": [
    { "@type": "Place", "name": "Example Hall",
      "address": { "@type": "PostalAddress", "streetAddress": "1 Plaza", "addressLocality": "Boston",
                   "addressRegion": "MA", "postalCode": "02108", "addressCountry": "US" } },
    { "@type": "VirtualLocation", "url": "https://example.com/live" }
  ],
  "organizer": { "@id": "https://example.com/#organization" },
  "offers": {
    "@type": "Offer", "url": "https://example.com/tickets", "price": 25, "priceCurrency": "USD",
    "availability": "https://schema.org/InStock", "validFrom": "2026-01-15T09:00:00-05:00"
  }
}
```

## VideoObject with key moments

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Setting up the router",
  "description": "Step-by-step setup walkthrough.",
  "thumbnailUrl": "https://example.com/thumbs/router.jpg",
  "uploadDate": "2025-06-01T08:00:00+00:00",
  "duration": "PT12M30S",
  "contentUrl": "https://example.com/video/router.mp4",
  "embedUrl": "https://example.com/embed/router",
  "hasPart": [
    { "@type": "Clip", "name": "Unboxing", "startOffset": 0, "endOffset": 90,
      "url": "https://example.com/video/router#t=0" },
    { "@type": "Clip", "name": "Configuration", "startOffset": 90, "endOffset": 400,
      "url": "https://example.com/video/router#t=90" }
  ]
}
```

## BreadcrumbList

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Guides", "item": "https://example.com/guides/" },
    { "@type": "ListItem", "position": 3, "name": "Schema Basics", "item": "https://example.com/guides/schema-basics/" }
  ]
}
```

## Author Person entity (referenced from articles)

```json
{
  "@type": "Person",
  "@id": "https://example.com/authors/jane-doe/#person",
  "name": "Jane Doe",
  "url": "https://example.com/authors/jane-doe/",
  "jobTitle": "Senior Editor",
  "worksFor": { "@id": "https://example.com/#organization" },
  "sameAs": ["https://www.linkedin.com/in/janedoe", "https://www.wikidata.org/wiki/Q000000"]
}
```

## Paywalled article

```json
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Headline",
  "image": "https://example.com/img/a.jpg",
  "datePublished": "2025-09-10T07:00:00+00:00",
  "author": { "@type": "Person", "name": "Jane Doe" },
  "isAccessibleForFree": false,
  "hasPart": { "@type": "WebPageElement", "isAccessibleForFree": false, "cssSelector": ".paywall" }
}
```

The `cssSelector` must match the element wrapping the gated content in the served HTML.

## Organization with contact and profiles

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://example.com/#organization",
  "name": "Example Co",
  "url": "https://example.com/",
  "logo": "https://example.com/logo-512.png",
  "sameAs": ["https://www.linkedin.com/company/example", "https://www.wikidata.org/wiki/Q000000"],
  "contactPoint": { "@type": "ContactPoint", "telephone": "+1-800-555-0100", "contactType": "customer service" }
}
```

## FAQPage (valid markup; no general rich result)

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "How long does shipping take?",
    "acceptedAnswer": { "@type": "Answer", "text": "Orders ship within 2 business days." }
  }]
}
```

Only keep it when the Q&A is visible on the page; do not expect a SERP feature outside government and health sites.
