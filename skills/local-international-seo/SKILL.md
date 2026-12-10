---
name: local-international-seo
description: Audit and implement local SEO (NAP consistency, Google Business Profile signals, LocalBusiness/Service schema, service-area and location pages, citations, reviews) and international SEO (hreflang, x-default, language/region codes, canonical alignment, geo-targeting structure). Use when optimizing a site for local searches, multi-location pages, or multilingual/multi-region versions, or when hreflang is broken.
---

# Local and International SEO

Two related jobs: (1) make a business findable for "service + place" queries, (2) make the right language/region version of a page appear for the right searcher. Both fail mostly through inconsistency (different NAP strings, missing return tags, canonicals that disagree with annotations), so most of the work is auditing for consistency.

## Routing

| Need | Read |
|---|---|
| Run a local audit, score it, NAP/citation procedure | `references/local-audit.md` |
| LocalBusiness and Service JSON-LD, local review markup, schema per local page type (general JSON-LD rules: `structured-data-schema`) | `references/local-schema.md` |
| Service-area / location page and local content structure | `references/local-pages.md` |
| Lead-gen or referral-service sites: disclosure, safe claims, 30-day profile plan, enquiry log, consent basics | `references/lead-gen-site-guardrails.md` |
| Validate or generate hreflang, severity table, report shape | `references/hreflang.md` |
| URL structure and geo-targeting decisions for multi-region sites | `references/international-structure.md` |

## Local SEO: rules in priority order

1. **NAP is identical everywhere.** Name, Address, Phone must match character-for-character on every page (header, footer, contact, about), in schema markup, and in every directory listing and the Business Profile. This is the highest-weight local factor in the audit rubric. Different address or phone = critical; formatting-only differences (`(512) 555-1234` vs `512-555-1234`, "St." vs "Street", "TX" vs "Texas") = note, but pick one format and use it everywhere.
2. **Claim and complete the Google Business Profile** (primary category, hours, service areas, photos, services). Local pack ranking is driven by relevance, distance and prominence; distance is not controllable, so the other two (category accuracy, content, links, reviews) are the levers. Site-side signals: a responsive Maps embed or link to the listing, hours on the page, service-area text, link to the review profile.
3. **LocalBusiness JSON-LD** on the homepage (or on each location page for multi-location), using the most specific subtype (`Plumber`, `Restaurant`, `Dentist`...). Values must equal the visible NAP. See `references/local-schema.md`.
4. **One genuinely unique page per service area or location.** Unique = real local content (neighborhoods, landmarks, local project examples, local testimonials with the customer's area, local FAQs, staff or office details). Never clone a template with the city name swapped; that is a doorway page and is the most common local-SEO penalty trigger.
5. **On-page geo signals** (general title, description and heading rules: `on-page-seo-meta-tags`): title `[Service] in [City] | [Business]` (aim under ~60 chars), meta description under ~155 chars with a CTA, one H1 containing service + place, location in body copy, at least 3 contextual internal links per page, descriptive image alt text.
6. **Citations**: list the business on a small set of authoritative sources, ordered by priority: (1) data aggregators, (2) major platforms (Google Business Profile, other map and search-engine business listings, major review sites, accreditation bodies), (3) industry-specific directories, (4) general directories. Quality and accuracy beat quantity. Re-audit on a fixed cadence (monthly is a reasonable heuristic) and fix drift.
7. **Reviews**: ask for them systematically (a visible review-request CTA, a short link to the profile), respond to all of them, never buy or gate them (selectively soliciting only happy customers violates platform policies). Show real reviews on-page.
8. **Mobile**: viewport meta `width=device-width`; phone numbers as `<a href="tel:+15125551234">`; responsive map embed; fast load (under ~3 s is a heuristic, not a Google threshold). Local intent skews mobile, so click-to-call is a conversion factor.
9. **Technical baseline**: XML sitemap submitted to Search Console, robots.txt that does not block location pages, self-canonical URLs, HTTPS, `BreadcrumbList` schema.

### Local anti-patterns

- Keyword stuffing ("plumber Austin best plumber Austin TX").
- Duplicated service-area pages; a footer line "serving [city] and surrounding areas" with 40 cities listed on every page.
- Virtual offices or fake addresses for location pages/profiles (policy violation; risk of suspension).
- Different phone numbers per page without a deliberate tracking-number strategy (use a tracking number only as secondary, keep the primary number as the schema/citation number).
- Marking up self-served reviews as star-rich results: Google does not show review stars for `LocalBusiness`/`Organization` reviews that the business itself publishes about itself. Mark up reviews only if genuine and visible on the page; do not expect stars.
- Purchased backlinks; ignoring mobile.
- Service-area business showing a home address publicly when the profile is set to hide it (keep site and profile consistent).

### Local content (blog) guidance

Target striking-distance queries (positions ~4-20 in Search Console). Heuristics, not rules: 1,200-1,800 words for guides; open with a concrete local scenario; add local references; add an FAQ aimed at People Also Ask style questions; mix educational, project showcase, seasonal and local-guide posts. Depth and usefulness matter more than length.

## International SEO: rules in priority order

1. **Choose the URL structure first** (ccTLD, subdirectory, subdomain; see `references/international-structure.md`). Default for most sites: subdirectories on one domain (`/fr/`, `/de-at/`), because authority consolidates.
2. **Each language/region version is a distinct, indexable, self-canonical URL.** Never canonicalize the translated page to the original; that tells search engines the translation is a duplicate and hreflang on it is ignored.
3. **hreflang is an annotation set, not a directive.** It helps the engine swap the right version into results for equivalent pages; it does not boost rankings or fix thin/duplicate translations. Pages must be genuine equivalents (same content in another language/region).
4. **Hard requirements for every set:**
   - Self-reference: each page lists itself, and the self URL equals its canonical URL exactly (protocol, host, path, trailing slash).
   - Return tags: A lists B means B must list A. Use a full mesh: every version lists every version.
   - Every target URL returns 200, is indexable (no `noindex`, no redirect, not blocked by robots.txt) and is canonical. A redirecting or noindexed target breaks the return-tag match.
   - Codes: language = ISO 639-1 lowercase (`en`, `fr`, `ja`); optional region = ISO 3166-1 alpha-2 uppercase (`en-GB`). Optional script subtag when it matters (`zh-Hans`, `zh-Hant`).
5. **`x-default`**: recommended (not strictly required): at most one per set, pointing to a language selector or the fallback version, with return tags from the others.
6. **Pick one implementation method per URL set**: HTML `<link>` in head (small sets), HTTP `Link` header (only option for PDFs and other non-HTML), or XML sitemap with `xhtml:link` (large sites, many variants, cross-domain). Using the sitemap for large sites keeps page weight down and is easier to generate from a data source. Annotating the same URL in two methods is allowed but invites conflicts.
7. **Do not auto-redirect by IP or `Accept-Language`.** Crawlers (largely from US IPs) never see the other versions, and users lose control. Offer a dismissible banner or selector instead.
8. **Translate for real**: translated titles, meta descriptions, headings, alt text, structured data, and localized currency/units/addresses/phone formats. Machine-translated, unreviewed pages are thin content.

### Common hreflang errors (quick list)

`en-uk` (use `en-GB`; `uk` is Ukraine) · `eng` (ISO 639-2) · `jp` (use `ja`) · `es-LA` (not a country; list countries or use plain `es`) · region without language · missing self-reference · missing return tag · hreflang on non-canonical URL · HTTP vs HTTPS mismatch inside a set · trailing-slash mismatch against the canonical · target redirects or is `noindex`.

Note: `zh` alone is a valid code; prefer `zh-Hans`/`zh-Hant` only when Simplified vs Traditional matters. Do not claim that one missing tag makes Google discard the whole set; the safe stance is "required practice, inconsistent sets get ignored or unreliable".

## Working procedure

Local audit: fetch homepage, contact, about, location pages -> extract NAP strings -> extract JSON-LD -> check GBP signals, local content, citations, reviews, mobile -> score (`references/local-audit.md`) -> output corrected JSON-LD and a prioritized fix list.

hreflang: detect variants (path, subdomain, TLD, `lang` attribute) -> map equivalent pages -> validate codes -> generate tags per page including self-reference -> verify bidirectionality -> add x-default -> emit HTML, header or sitemap output -> report (`references/hreflang.md`).

Findings format: state severity (Critical / High / Medium / Low), the exact URL or string, and the fix. Mark heuristic numbers as heuristics.
