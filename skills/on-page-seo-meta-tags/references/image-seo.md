# Image SEO and Image Performance

## Alt text

- Every `<img>` has `alt`. Decorative images: `alt=""` (or `role="presentation"`).
- Describe the image content and its role on the page, about 10-125 characters. Include the topic naturally where it fits; at least one image per content page should carry it. Stuffing is a negative.
- Not alt text: filenames, "image", "photo", "picture", "click here".

## File names

Lowercase, hyphenated, descriptive: `blue-running-shoes.webp`. Not `IMG_1234.jpg`.

## Size bands (heuristic; pick one set per project and state it)

| Type | Target | Warn | Critical |
|---|---|---|---|
| Thumbnail | < 50 KB | > 100 KB | > 200 KB |
| Content image | < 100 KB | > 200 KB | > 500 KB |
| Hero/banner | < 200 KB | > 300 KB | > 700 KB |

Rule of thumb: photos under about 150-200 KB, graphics/icons under about 30-50 KB.

## Formats

AVIF and WebP first for photos, JPEG/PNG fallback, SVG for icons and vector art. AVIF and WebP are supported by all current major browsers; check a current support table before quoting percentages.

## Patterns

```html
<!-- Format fallback, below the fold -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Descriptive alt text" width="800" height="600"
       loading="lazy" decoding="async">
</picture>

<!-- Responsive widths -->
<img src="img-800.jpg"
     srcset="img-400.jpg 400w, img-800.jpg 800w, img-1200.jpg 1200w"
     sizes="(max-width: 600px) 100vw, 800px"
     alt="..." width="800" height="600">

<!-- LCP / hero image: eager, high priority, never lazy -->
<img src="hero.webp" alt="..." width="1200" height="600" fetchpriority="high">
```

- `sizes` must reflect the real rendered width at each breakpoint; a wrong `sizes` makes the browser download the wrong candidate.
- Resolution should cover device pixel ratios up to about 2x.
- Do not set `loading="lazy"` on the LCP image; lazy elsewhere below the fold.
- Every image has `width` and `height` attributes (or CSS `aspect-ratio`) to prevent layout shift; flag any without.
- Serve image-heavy sites from a CDN with edge caching and long-lived cache headers for fingerprinted files.
- Original images beat stock for editorial value; this is editorial advice, not a measured ranking factor.

## Audit output

Summary counts: total images, missing alt, oversized, wrong format, no dimensions, not lazy-loaded (excluding LCP). Then a list sorted by estimated byte savings, with file, issue, and fix.
