# Validation and error fixing

## Tools and what each proves

| Check | Proves | Does not prove |
|---|---|---|
| validator.schema.org | JSON syntax and schema.org vocabulary validity | Google eligibility |
| Google Rich Results Test | Which rich results the page is eligible for; errors block, warnings are advisory | That Google will show it |
| Search Console rich-result/Enhancement reports | What Google actually indexed and found invalid (lags 1-2 weeks) | Pre-deploy status |
| View source (not DOM inspector) | Markup is in the server HTML | |
| Local JSON parse in CI | No trailing commas, unquoted keys | Semantics |

## Symptom / cause / fix

| Symptom | Cause | Fix |
|---|---|---|
| Nothing parsed | Missing `@context` | Add `"@context": "https://schema.org"` |
| Invalid JSON / "Unexpected token" | Trailing comma, unquoted key, smart quotes, unescaped quote in text | Fix syntax; build via `JSON.stringify` rather than string concatenation |
| Missing required field | Property absent | Add per [type-field-reference.md](type-field-reference.md) |
| URL is not absolute | Relative path | Prefix scheme and domain |
| Price not parsed | `"$29.99"` or symbol | Numeric `29.99` plus `priceCurrency` |
| Availability ignored | Shorthand `InStock` | `https://schema.org/InStock` |
| Ratings not shown | No visible reviews, or aggregate without real reviews, or policy issue | Show real reviews on the page or remove `aggregateRating` |
| Review not connected | No `itemReviewed` and not nested | Nest in the reviewed item |
| Duplicate entities | Organization and LocalBusiness separately describe one company | Merge, or link via `@id` |
| Date invalid | Non-ISO format, or `dateModified` < `datePublished` | ISO 8601; correct the data |
| Markup in browser but not in source | Client-only injection | Render JSON-LD server-side |
| Image warning | Article image under 1200px wide, or not crawlable | Larger source; allow crawling the image URL |
| Logo warning | Publisher logo over 600x60 | Resize |
| Video not indexed | No `contentUrl` / `embedUrl`, or thumbnail not fetchable | Add one; fix thumbnail |
| Rich result disappears after migration | Old URLs or domain in absolute URLs | Regenerate with new URLs; re-test |
| Coordinates ignored | Strings instead of numbers | Use numbers |
| Opening hours wrong | `"00:00"` used for closed days | Omit closed days |

## Debugging JS-rendered pages

1. `curl` the URL (or view source) and search for `application/ld+json`. If absent, markup is client-injected.
2. Move generation to the server render path (SSR/SSG component, template partial).
3. If a tag manager injects it, replace with a template-level output; client-side injection can be indexed late or missed.
4. Re-run the Rich Results Test on the live URL; it renders the page, so it can pass while real crawling lags.

## Pre-ship checklist

- [ ] Valid JSON, `@context` present
- [ ] Required fields per type present
- [ ] All URLs absolute
- [ ] Dates and durations ISO 8601
- [ ] Every marked-up value visible on the page and equal to it
- [ ] Entities linked via stable `@id`, no duplicates
- [ ] No policy violations (self-serving reviews, hidden content, fake ratings)
- [ ] Passes validator.schema.org and Rich Results Test
- [ ] Source HTML (not just DOM) contains the markup

## Ongoing

- After every template change, re-run tests on one URL per template.
- After site migration, verify schema on new URLs.
- Watch Search Console for new errors monthly; re-test key pages quarterly.
- Keep prices, availability, event status and dates current; stale markup that disagrees with the page is a policy problem.
