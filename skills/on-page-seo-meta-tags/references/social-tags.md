# Open Graph and Twitter/X Cards

## Tag sets

| Tag | Rule |
|---|---|
| `og:title` | Page title or shorter version without brand; ceiling about 60-70 chars |
| `og:description` | Can be longer than meta description; keep under about 200 chars |
| `og:image` | Absolute HTTPS URL, public, 1200x630 |
| `og:url` | Canonical URL, no tracking params |
| `og:type` | `website`, `article`, `product`, `business.business`, `video.other`, `profile` |
| `og:site_name` | Brand name |
| `og:locale` | e.g. `en_US`, `en_AU` |
| `og:image:width` / `height` / `alt` | Optional but recommended |

`og:type` by page: home/service/location = `website`; blog post = `article`; product = `product`; business profile = `business.business`; video = `video.other`; person = `profile`.

Article extras: `article:published_time`, `article:modified_time` (ISO 8601 with offset), `article:author` (prefer a profile URL), `article:section`, repeated `article:tag`.

Twitter/X: `twitter:card` (`summary_large_image` for articles and landing pages; `summary` for small square images), `twitter:title`, `twitter:description`, `twitter:image`, `twitter:image:alt`, optional `twitter:site`, `twitter:creator`. Define og:* first; add twitter:* where values differ. Fallback from twitter:* to og:* has varied between versions, so verify in the platform validator rather than relying on it. Legacy minimum sizes (144x144 summary, 300x157 large) are dated; use 1200x630 for large cards.

## Image specification

- 1200x630 px (1.91:1). Tolerated minimums: about 600x315 (Facebook), 1200x627 (LinkedIn).
- JPG at about 80% quality or PNG; under 1 MB, ideally under 300 KB.
- Keep text and logo inside the central safe zone (about 1000x530); at most two lines of large text; logo in a corner. Some feeds crop to square or other ratios, so do not place critical content at the edges.
- Must be reachable without cookies/auth and via HTTPS; not blocked in robots.txt.

## Example block

```html
<meta property="og:type" content="article">
<meta property="og:title" content="Emergency Plumber in Austin | Acme Plumbing">
<meta property="og:description" content="24/7 licensed plumbers in Austin. Upfront pricing, same-day arrival.">
<meta property="og:image" content="https://example.com/img/og/austin-plumber-1200x630.jpg">
<meta property="og:image:alt" content="Acme Plumbing technician fixing a kitchen sink">
<meta property="og:url" content="https://example.com/austin/emergency-plumber">
<meta property="og:site_name" content="Acme Plumbing">
<meta property="og:locale" content="en_US">
<meta name="twitter:card" content="summary_large_image">
```

## Validation procedure

1. Update tags; deploy.
2. Re-scrape the URL in each platform's own sharing debugger (previews are cached).
3. Share-test on mobile and desktop.
4. Confirm the image loads and text is readable at thumbnail size.
5. Confirm `og:url` equals the canonical and `og:title` is unique per page.

## Common mistakes

Relative image URL; HTTP image URL; image behind auth; wrong size or ratio; same `og:title`/image on every page; missing `og:image` entirely; stale cache after edits; tracking parameters in `og:url`.
