# Core Web Vitals and performance

## Metrics and thresholds

Evaluated at the 75th percentile of real-user (field) data, per page group, mobile and desktop separately.

| Metric | Good | Needs improvement | Poor |
|---|---|---|---|
| LCP (loading) | <= 2.5 s | 2.5-4 s | > 4 s |
| INP (responsiveness) | <= 200 ms | 200-500 ms | > 500 ms |
| CLS (visual stability) | <= 0.1 | 0.1-0.25 | > 0.25 |

- FID was replaced by INP in March 2024. Never report FID.
- TTFB is not a CWV but feeds LCP: aim well under 800 ms; above that check CDN, server-side caching, origin hosting.
- Field data (real-user) decides; lab data (Lighthouse) is for diagnosis and regression checks. Always say which a number is from.

## LCP

| Root cause | How to detect | Fix |
|---|---|---|
| Large hero image | Lighthouse "LCP element" | Modern format (WebP/AVIF), size to container, `fetchpriority="high"`, preload if discovered late; do NOT use `loading="lazy"` on it |
| Render-blocking CSS/JS | Coverage / waterfall | Defer non-critical JS, inline critical CSS |
| Slow server response | TTFB > 800 ms | CDN, server cache, origin tuning |
| Third-party scripts | Network waterfall | `async`/`defer`, facade pattern for embeds |
| Client-rendered content | LCP element absent from raw HTML | SSR/SSG so the LCP element is in the initial HTML |

`loading="lazy"` belongs on below-the-fold images only.

## INP

- Long JS tasks: split work, yield to the main thread (`scheduler.yield()` where available, otherwise chunked `setTimeout`).
- Heavy event handlers: keep handlers small, debounce input-triggered work, defer non-visual work after the next paint.
- Main-thread contention: move computation to a Web Worker; reduce third-party scripts.
- Do not use `requestIdleCallback` to fix interaction latency; it is for idle work, not responsiveness.
- Large DOM and expensive re-renders also inflate INP.

## CLS

- Images and video without dimensions: set `width`/`height` attributes or CSS `aspect-ratio`.
- Ads and embeds: reserve space with `min-height`.
- Web fonts: preload critical fonts, `font-display`, and size-adjusted fallback metrics (`size-adjust`, `ascent-override`) to cut swap shift.
- Content injected above existing content: reserve space or insert below the fold / on user action.
- Animate with `transform`, not layout-affecting properties.

## General speed levers

Server TTFB, caching headers, CDN, minified CSS/JS, removing unused JS and code splitting, responsive compressed images (WebP/AVIF), lazy loading below the fold, self-hosted or preloaded fonts, inlined critical CSS.

## Audit output

Per metric: mobile value, desktop value, target, status, data source (field/lab).
Resource table: count, total size and issues for images, JS, CSS, fonts.
Recommendations split into high and medium impact; give estimated gains only as ranges and label them estimates.
