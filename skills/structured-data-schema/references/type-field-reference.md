# Type field reference

Required = needed for the rich result or for a meaningful entity. Recommended = improves eligibility or disambiguation. Google's own docs differ per feature; when in doubt check the current feature page.

## Article / BlogPosting / NewsArticle

| Field | Status | Notes |
|---|---|---|
| `headline` | Required | Max 110 characters |
| `image` | Required (strong recommendation) | Absolute URL; >= 1200px wide; array of several aspect ratios (16:9, 4:3, 1:1) is good; ImageObject with width/height when known |
| `datePublished` | Required | ISO 8601 with timezone |
| `author` | Required | Person or Organization; array for multiple. Include `name` and `url`; add `sameAs` to real profiles |
| `dateModified` | Recommended | Never earlier than `datePublished`; update only on substantive edits |
| `publisher` | Recommended | Organization with `logo`; publisher logo max 600px wide, 60px high |
| `description` | Recommended | Match meta description |
| `mainEntityOfPage` | Recommended | Canonical URL of the page |

Use BlogPosting for blogs, NewsArticle for news; Article otherwise. Description length and word-count rules seen in the wild are heuristics, not requirements.

## Product

| Field | Status | Notes |
|---|---|---|
| `name` | Required | |
| `image` | Required | Absolute URL(s) |
| `offers` | Required for price display | Offer or AggregateOffer |
| `offers.price` | Required | Number, no symbol: `29.99`. Must equal visible price |
| `offers.priceCurrency` | Required | ISO 4217 |
| `offers.availability` | Required | Full URL: `https://schema.org/InStock` |
| `aggregateRating` | Optional | `ratingValue`, `reviewCount` or `ratingCount`, `bestRating`; only with real visible reviews |
| `review` | Optional | Nested; real reviews only |
| `sku`, `brand`, `description`, `gtin*`, `mpn` | Recommended | Identifiers help merchant matching |
| `priceValidUntil`, `itemCondition`, `seller` | Recommended | |

Availability values: `InStock`, `OutOfStock`, `PreOrder`, `BackOrder`, `LimitedAvailability`, `Discontinued`, `OnlineOnly`, `InStoreOnly`, `SoldOut`. Variants: use ProductGroup with `hasVariant` rather than one Product per variant when variants share a page. Price ranges: `AggregateOffer` with `lowPrice`, `highPrice`, `priceCurrency`.

## Organization

| Field | Status | Notes |
|---|---|---|
| `name`, `url` | Required | |
| `logo` | Recommended | Absolute; at least 112x112 px; crawlable |
| `sameAs` | Recommended | External profile URLs only; not self-referencing |
| `contactPoint` | Recommended | `contactType`, `telephone` with country code (`+1-...`) |
| `foundingDate`, `address`, `description` | Optional | |
| `@id` | Recommended | `https://example.com/#organization`, reused across pages |

## LocalBusiness (and subtypes)

| Field | Status | Notes |
|---|---|---|
| `name` | Required | |
| `address` | Required | PostalAddress: `streetAddress`, `addressLocality`, `addressRegion`, `postalCode`, `addressCountry`; must match Business Profile |
| `telephone` | Recommended | With country code |
| `geo` | Recommended | GeoCoordinates, numeric latitude and longitude |
| `openingHoursSpecification` | Recommended | `dayOfWeek` array, `opens`/`closes` as 24h `HH:MM`; one entry per group of days with same hours; omit closed days |
| `priceRange` | Recommended | e.g. `$$` |
| `image`, `url`, `aggregateRating` | Recommended | Rating only if real and visible; self-serving review rules apply |

Multi-location: one LocalBusiness node per location page, each with its own `@id`, all linked to the parent Organization via `parentOrganization` or `branchOf`-style references.

## BreadcrumbList

`itemListElement`: array of ListItem with `position` (integer, from 1, no gaps), `name`, `item` (absolute URL). The last item may omit `item`; including it is safer. Must match the visible breadcrumb trail.

## VideoObject

| Field | Status | Notes |
|---|---|---|
| `name`, `description` | Required | |
| `thumbnailUrl` | Required | Absolute, crawlable, at least 160x90 |
| `uploadDate` | Required | ISO 8601 |
| `duration` | Recommended | ISO 8601 (`PT12M30S`) |
| `contentUrl` or `embedUrl` | Recommended | Without either, indexing of the video may fail |
| `interactionStatistic` | Optional | View counts |
| `hasPart` (Clip) | Optional | Key moments: `name`, `startOffset`, `endOffset` in seconds, `url` ending `#t=<start>` |

Videos behind login or paywall are not eligible.

## Event

`name`, `startDate` (ISO 8601), and either `location` (Place with PostalAddress, or VirtualLocation with `url`) or `eventAttendanceMode`.

- `eventAttendanceMode`: `OnlineEventAttendanceMode`, `OfflineEventAttendanceMode`, `MixedEventAttendanceMode` (full schema.org URLs).
- `eventStatus`: `EventScheduled`, `EventCancelled`, `EventPostponed`, `EventRescheduled`, `EventMovedOnline`. Update rather than delete markup when an event changes.
- Recommended: `endDate`, `image`, `description`, `offers` (with `validFrom`, `price`, `priceCurrency`, `availability`, `url`), `organizer`, `performer`.

## Review

Nest inside the reviewed entity or use `itemReviewed`. Required: `itemReviewed`, `author` (Person, with `name`), `reviewRating` (`ratingValue`, `bestRating`, `worstRating`). Reviews of your own business/product written by you are self-serving and violate guidelines. Reviews must be visible on the page.

## Recipe

Use Recipe (not HowTo). Provide `name`, `image`, `recipeIngredient[]`, `recipeInstructions` (array of HowToStep with `text`), plus recommended `author`, `datePublished`, `prepTime`/`cookTime`/`totalTime` (ISO 8601), `recipeYield`, `nutrition`, `aggregateRating`, `video`.

## JobPosting

`title`, `description` (HTML allowed), `datePosted`, `validThrough` (ISO 8601), `hiringOrganization` (Organization with `name`, `sameAs`/`logo`), `jobLocation` (Place with PostalAddress) or `jobLocationType: "TELECOMMUTE"` with `applicantLocationRequirements`, and `baseSalary` (MonetaryAmount) when available. Remove or expire postings when filled.

## ItemList (carousel / comparison)

`itemListElement`: ListItem with `position`, `url` (and optionally `name`, `image`). For ranked roundups add `itemListOrder` (e.g. `https://schema.org/ItemListOrderDescending`) and `numberOfItems` as an integer. Each item should link to a page that has its own markup; items must be visible on the page. Summary-page carousels need item URLs that resolve to distinct pages.

## SoftwareApplication

`name`, `applicationCategory`, `operatingSystem`, `offers` (Offer with `price`, `priceCurrency`). Add `aggregateRating` only with real, visible, non-self-serving reviews.

## Person (author entity)

`@id`, `name`, `url` (author page), `sameAs` (real profiles), optionally `jobTitle`, `worksFor` (reference to the Organization `@id`), `image`. Keep consistent across all articles by that author.

## WebSite

`@id`, `url`, `name`, `publisher` (Organization `@id`). Add `potentialAction` SearchAction only if the `urlTemplate` (`https://example.com/search?q={search_term_string}`) points to a working search endpoint, with `"query-input": "required name=search_term_string"`.
