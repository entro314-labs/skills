# Local SEO audit

## Procedure

1. Collect pages: homepage, contact, about, every service-area/location page, footer, schema blocks.
2. Extract NAP from: header, footer, contact page, about page, JSON-LD. Record the exact string per location.
3. Compare. Classify discrepancies:
   - Different street address, suite, city, or phone number: **Critical**.
   - Formatting only (phone punctuation, "Street"/"St.", full vs abbreviated state, "Suite"/"Ste"): **Note**; standardize on one format.
4. Check structured data (see `local-schema.md`).
5. Check GBP, review, local-content, citation and mobile signals using the checklists below.
6. Score, then write the report: score, per-factor findings, corrected JSON-LD, prioritized fixes.

For multi-location businesses: look for `/[city]/` URL patterns or a location listing page; every location needs its own NAP block and own schema.

## Checklists

**Google Business Profile signals (on-site)**
- Maps embed (iframe to `google.com/maps`) or link to the listing / Maps URL with place ID.
- Business hours visible on the site.
- Service-area mentions in body text.
- Review-request link to the profile.

**Local content signals**
- Geo-modifier in `<title>` ("Plumber in Austin").
- Location keyword in H1.
- Proximity phrases in body ("in [city]", "serving [area]", "near [landmark]"). "Near me" phrasing is not needed on the page; the engine resolves proximity from the searcher's location.
- Local testimonials with customer locations.

**Citations**
- Presence on the major platforms (Business Profile, other map and search-engine listings, one major review site, an accreditation body) plus vertical directories (restaurant, healthcare, legal, home services, real estate).
- Platforms the site already links to (note them).
- Each listing: identical NAP, correct category, correct URL, no duplicates (merge or remove duplicate listings).

**Reviews**
- `Review`/`AggregateRating` JSON-LD only if reviews are genuine and visible on the page (no star-snippet eligibility expected for self-served local business reviews).
- Links to review platforms; visible aggregate score; explicit review-request CTA.

**Mobile**
- `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- `tel:` links for phone numbers.
- Map embed responsive (no fixed pixel width).
- CTA tap-target size: subjective, note only.

## Scoring rubric (0-100)

| Factor | Points |
|---|---|
| NAP consistent across all pages | 20 |
| LocalBusiness schema present and valid | 20 |
| GBP signals (Maps embed + GBP link) | 15 |
| Local content signals (title + H1 + body) | 15 |
| Citation platform presence (3+ found) | 10 |
| Review signals | 10 |
| Mobile: click-to-call + viewport | 10 |

Caveats: hours and service-area mentions are on the GBP checklist but carry no points; a rubric score is a prioritization aid, not a ranking prediction. The audit only sees the site; verify the actual Business Profile and third-party listings manually.

## Citation cadence and cleanup

- Priority order: data aggregators, major platforms, industry directories, general directories.
- Re-audit monthly (heuristic); on any move, rebrand or phone change, update the Business Profile, the site, schema, and all listings in one pass, and keep a log of old NAP variants to search for stale listings.
