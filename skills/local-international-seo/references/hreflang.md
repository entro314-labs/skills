# hreflang validation and implementation

## Validation rules

| Rule | Detail |
|---|---|
| Self-reference | Every page lists itself; the self URL equals the page's canonical URL exactly (protocol, host, path, trailing slash). |
| Return tags | If A lists B, B must list A. Full mesh: every version lists every version. |
| x-default | Recommended. At most one per set. Points to a language selector or the default-language page. Other versions must still carry return tags to it. |
| Language | ISO 639-1, two letters, lowercase. Wrong: `eng`, `jp` (use `ja`). `zh` is valid; prefer `zh-Hans`/`zh-Hant` when script matters. |
| Region | ISO 3166-1 alpha-2, as `language-REGION`. Wrong: `en-uk` (use `en-GB`), `es-LA` (not a country), region without language. |
| Canonical alignment | hreflang only on canonical URLs. Non-canonical URLs must not appear in any set; a page canonicalized elsewhere has its hreflang ignored. |
| Target health | Each target returns 200 and is indexable (no noindex, no redirect, not robots-blocked). A redirecting target breaks return-tag matching. |
| Protocol | One protocol across the set. After an HTTPS migration, update every hreflang URL. |
| Cross-domain | Return tags required on both domains. Sitemap method is the easiest way to manage this. |
| Methods | One method per URL set (HTML, header, or sitemap) to avoid conflicting annotations. |

## Severity

| Issue | Severity | Fix |
|---|---|---|
| Missing self-referencing tag | Critical | Add hreflang pointing to the page itself |
| Missing return tag | Critical | Add matching reverse annotations |
| Target redirects / noindex / 404 | Critical | Point to final canonical 200 URL or remove |
| Missing x-default | High (recommended) | Add to fallback or selector page |
| Invalid language code | High | ISO 639-1 |
| Invalid region code | High | ISO 3166-1 alpha-2 |
| hreflang on non-canonical URL | High | Annotate canonical URLs only |
| HTTP/HTTPS mismatch | Medium | Standardize to HTTPS |
| Trailing slash mismatch | Medium | Match canonical exactly |
| hreflang in both HTML and sitemap | Low | One method per set; sitemap for large sites |
| Language without region where geo-targeting matters | Low | Add region qualifier |

Treat self-reference as required practice, but do not assert that one missing tag voids the whole set.

## Implementation methods

**HTML head** (small sets; roughly under 50 variants per page is a practical heuristic since every page carries every tag):

```html
<link rel="alternate" hreflang="en-US" href="https://example.com/page" />
<link rel="alternate" hreflang="en-GB" href="https://example.co.uk/page" />
<link rel="alternate" hreflang="fr" href="https://example.com/fr/page" />
<link rel="alternate" hreflang="x-default" href="https://example.com/page" />
```

**HTTP Link header**: the only option for non-HTML files such as PDFs. Set in server config.

```
Link: <https://example.com/doc.pdf>; rel="alternate"; hreflang="en",
      <https://example.com/fr/doc.pdf>; rel="alternate"; hreflang="fr"
```

**XML sitemap**: best for large sites, many variants, cross-domain. Declare `xmlns:xhtml="http://www.w3.org/1999/xhtml"`. Each language URL is its own `<url>` listing the full set including itself. Sitemap files max 50,000 URLs (protocol limit; use a sitemap index beyond that).

```xml
<url>
  <loc>https://example.com/page</loc>
  <xhtml:link rel="alternate" hreflang="en-US" href="https://example.com/page" />
  <xhtml:link rel="alternate" hreflang="fr" href="https://example.com/fr/page" />
  <xhtml:link rel="alternate" hreflang="x-default" href="https://example.com/page" />
</url>
<url>
  <loc>https://example.com/fr/page</loc>
  <xhtml:link rel="alternate" hreflang="en-US" href="https://example.com/page" />
  <xhtml:link rel="alternate" hreflang="fr" href="https://example.com/fr/page" />
  <xhtml:link rel="alternate" hreflang="x-default" href="https://example.com/page" />
</url>
```

## Generation procedure

1. Detect variants from URL path, subdomain, TLD and the `lang` attribute.
2. Map equivalent pages across variants (same content, other language/region).
3. Validate every code (ISO 639-1 / ISO 3166-1).
4. Generate tags per page including self-reference.
5. Verify every relationship is bidirectional.
6. Add x-default per set.
7. Check each target returns 200, indexable, self-canonical.
8. Emit HTML, header, or sitemap output.

Pages with no translation: leave them out of any set; do not point hreflang at the homepage of another locale.

## Audit report shape

Summary: pages scanned, variants detected, issue counts by severity. Then a per-variant table:

| Language | URL | Self-reference | Return tags | x-default | Status |
|---|---|---|---|---|---|

Then generated tags and recommendations: missing tags, wrong codes, method migration.
