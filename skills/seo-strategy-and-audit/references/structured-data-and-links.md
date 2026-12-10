# Structured Data and Links

## Structured data checks

Types, required fields, templates, eligibility (including deprecated FAQ and HowTo results) and validation are in the `structured-data-schema` skill. For the audit, check only that:

- JSON-LD is present on the page types that expect it (Article, Product, LocalBusiness, Organization, BreadcrumbList) and parses.
- Required properties hold real values; no placeholders or empty strings.
- Every marked-up value is visible on the page and matches it; markup for hidden content is a policy risk.
- Dates are ISO 8601 and URLs absolute.
- The page validates in a schema validator and a rich-results test.

## Link hygiene

- Descriptive anchors; no link schemes (purchased links, link exchanges, manipulative placement).
- Qualify outbound links: paid `rel="sponsored"`; user-generated `rel="ugc"`; affiliate `sponsored` or `nofollow`.
- No link rot; link to relevant authorities; over 100 outbound links on one page is a flag.
- Do not flag `rel="noopener"` as an SEO issue (browsers imply it for `target="_blank"`).
- Linkability: original data, tools and guides; About/contact page; clean shareable URLs.

## Competitor link-gap method

This is the one home of the link-gap method. Acquisition tactics, prospect triage, outreach and domain credibility scoring (domain trust audit) live in `links-and-authority`. Off-page authority cannot be audited from the site alone; it needs an external backlink index. Without one, state that the Backlinks category is "not assessed" (exclude it and renormalize weights, see `scoring-and-grading.md`) or score only on-site linkability signals. With one:

1. Pick 3-5 competitors ranking for the target keywords.
2. Compare authority metrics from whichever backlink index you have.
3. List referring domains competitors have and you lack.
4. Rank targets by relevance, authority and likelihood of linking.
5. Find competitor pages earning the most links and build a better resource (skyscraper pattern).
6. Find broken links on competitor or resource pages that your content can replace.
7. List relevant directory and citation profiles you are missing (local and niche).
