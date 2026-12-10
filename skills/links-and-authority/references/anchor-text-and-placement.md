# Anchor text and link placement

## Anchor audit checks

| Check | Flag when |
|---|---|
| Generic anchors | "click here", "read more", "here", "this page", bare URLs used as primary links |
| Over-optimised | One exact-match commercial phrase makes up more than ~10-20% of anchors to a target, or is repeated mechanically across many pages |
| Ambiguous | The same anchor text points to more than one different URL |
| Mismatched | Anchor text describes a topic the target page does not cover |
| Image links | Missing or empty alt text on a linked image |
| Over-long | Entire sentences as anchors (keep to roughly 2-6 words) |

## Distribution guideline for one target's inbound internal anchors (sanity range only; not for backlinks)

| Type | Share |
|---|---|
| Exact match | 10-20% |
| Partial match (keyword plus extra words) | 30-40% |
| Branded | 10-20% |
| Natural / generic ("learn more", "this guide") | 20-30% |

Deviating from these is not a defect by itself; heavy exact-match repetition or generic-only anchors are the cases worth fixing.

## Writing good internal anchors

- Use the words a reader would expect to find on the target, taken from its H1, title, or main topic noun phrase.
- Make the anchor part of a natural sentence; do not bolt on "related: keyword" blocks.
- Vary the wording across sources for the same target (synonyms, partial phrases, branded form).
- Link the first relevant mention within a section rather than every mention.
- One link per target per section is enough; repeated links in the same paragraph add nothing.

## Placement

| Position | Value |
|---|---|
| Early in main content, near the topic mention | Strongest contextual relevance; seen by most readers |
| Mid-article, inside relevant paragraph | Good; use for deeper topic links |
| "Related articles" module at the end | Good for discovery and depth reduction; make it topic-driven, not just "latest" |
| Sidebar / footer sitewide | Low specificity; fine for navigation, not a substitute for contextual links |
| Breadcrumbs | Reinforce hierarchy; keep consistent with real structure |

## Link suggestion template

| Source URL | Target URL | Anchor text | Location in source | Reason |
|---|---|---|---|---|
| /guides/topic-a | /guides/topic-b | "descriptive phrase" | Section "Heading", paragraph 2 | Same cluster; target has 1 inbound link |

Every suggestion needs all four of: source URL, target URL, anchor text, location. Orphan lists need URL plus action (link from X / add to category / redirect / noindex / delete).

## Content-level linking habits

- When publishing a new page, add 3-5 links out to related existing pages and 2-3 links in from relevant existing pages.
- When updating a pillar, add links to new cluster pages.
- Cap link count per page to what supports the reader; link where the reader would plausibly want more detail.
- Avoid linking to pages that are noindexed, redirected, or near-duplicates of a better page.
