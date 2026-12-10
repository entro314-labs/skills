# International site structure and geo-targeting

## URL structure options

| Option | Example | Pros | Cons |
|---|---|---|---|
| ccTLD | example.de | Strongest country signal; local trust; separate hosting possible | Authority split; costly; one domain per country; ccTLDs per language impractical |
| Subdirectory | example.com/de/ | Consolidates authority; single site to maintain; cheap | Weaker country separation; server location irrelevant |
| Subdomain | de.example.com | Separate hosting/CMS possible | Treated more like a separate site; weaker authority sharing |

Default: subdirectories. Use ccTLDs when country-specific legal, commercial or trust needs justify separate operations. Avoid URL parameters (`?lang=fr`) and cookie/session-only language switching; each version needs its own crawlable URL.

## Targeting signals

- Language versus country: language targeting (`fr`) serves any French speaker; country targeting (`fr-CA`) is for genuinely different content (currency, legal terms, spelling, shipping). Do not create region variants that are identical copies; use one language-only version instead.
- Signals engines use: hreflang, ccTLD, content language, local currency/address/phone, links from local sites. A generic TLD (.com) with subdirectories is geo-targeted through hreflang and content.
- Generic TLDs and hosting location are weak country signals.

## Practical rules

- Fully localize navigation, titles, descriptions, headings, image alt text, structured data, internal links (link to same-language pages), currency, units, date formats, contact details.
- Add a visible language/region selector linking to crawlable URLs; do not rely on JavaScript-only switching.
- Do not auto-redirect by IP or browser language; suggest with a dismissible banner.
- Set `<html lang="xx">` to match the page; it helps accessibility and tooling but is not a substitute for hreflang.
- Each version gets its own sitemap entries and its own self-referencing canonical.
- Keep duplicate-language variants (e.g. en-US and en-GB near-identical) consistent via hreflang, never via canonicals to one of them if both should be eligible.
- When migrating to HTTPS or changing URL structure, regenerate all hreflang sets and verify return tags.
- Monitor in Search Console: indexing per version, and hreflang-related errors in the pages report; check that the right version ranks in each country via localized searches.

## Local plus international

Businesses with locations in several countries: one location page per place, in the language of that market, each carrying its own NAP, schema and Business Profile, and joined by hreflang only when pages are genuine equivalents (for example a country landing page in two languages), not for different physical locations.
