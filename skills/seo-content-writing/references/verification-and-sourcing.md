# Verification and Sourcing

Verify before including. Unverifiable specifics are tagged or cut, never invented.

## Statistics

1. Search for the claim and fetch the source page.
2. Confirm the number, methodology, date and sample size.
3. Cite as "According to [Source], [stat] ([year] study)".
4. No verifiable source: use hedged wording ("Industry surveys suggest ...") or omit.
5. Confirm surrounding context does not contradict how you frame the number.

Round-looking, uncited statistics ("81% of small businesses", "3x more shares") are the most common fabrication; do not reuse any statistic from memory or from other drafts without a check.

## Quotes

Quote only exact words found on a fetched page, with name, title and company. A paraphrase is never presented as a direct quote.

## Prices, features, schedules

Compare against the official pricing or docs page. Note currency, billing frequency and tier differences. Label "as of [date]". Use conservative language when uncertain.

## Placeholder tags (for drafts with unverified specifics)

| Tag | Use |
|---|---|
| `{{VERIFY: claim \| source to check}}` | Price, rate, capacity, schedule, distance claims |
| `{{RESEARCH NEEDED: item \| where to look}}` | Missing hard data |
| `{{SOURCE NEEDED: claim \| where to look}}` | Claim needing a citation before publish |

No tags may remain at publish time.

## Citation specificity

Cite the named publisher and page or section (for example "City Transport Authority, published fare table"). Never "official website", "government data" or "studies show".

## Source tiers

| Tier | Examples | Use |
|---|---|---|
| A | Official sites, government, major research institutions, established media | Preferred |
| B | Industry publications, recognized experts | Good |
| C | Smaller publications | Sparingly |
| D | Personal blogs | Avoid |

Preference order: official > research > major media > industry.

## Consensus check

Check each factual claim against at least two other high-ranking sources. A claim that cannot be corroborated gets `{{SOURCE NEEDED: unique claim - no corroborating source found}}` unless it is genuine original research, in which case state the method and timeframe.

## Link verification

Fetch each external link.
- PASS: more than ~200 characters of relevant readable text, and the first ~300 characters relate to the cited claim.
- FAIL: empty, under ~50 characters, "not found"/404, or a generic homepage where a specific page was intended.
- Replace failures with an authoritative equivalent and note the replacement.

Link each named product once to its official site; each claim to its best source. Fewer, better links.

## Incremental writing discipline (agent workflows)

Write sections incrementally and read back after each write to confirm the content landed. Keep output as separate artifacts: article, QA report, schema JSON, research notes. State which metrics came from automated collection and which were user-supplied or estimated.

## Post-publish routine

Publish; submit the URL for indexing in the search console; add internal links from 2-3 high-traffic related posts; check indexing within a week; review rankings and CTR after about a month and update if needed. Show visible published and updated dates; flag content older than ~12 months on fast-changing topics.
