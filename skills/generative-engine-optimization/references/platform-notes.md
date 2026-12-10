# Platform notes (directional; verify before acting)

Sources disagree on several points, and platforms change without notice. Use these to prioritize, not to promise outcomes. Do not infer engine-specific tactics from thin data; several engines now retrieve live web content.

## What each platform reads

| Platform | Retrieval | Priorities |
|---|---|---|
| Google AI Overviews | Google index; `Googlebot` | Rank in organic first (practical prerequisite; exact overlap with top 10 unknown); direct answer in first 200 words; FAQ/steps; backlinks; allow snippets |
| Gemini | Google index | Same fundamentals; conversational phrasing; `Google-Extended` controls Gemini/training use |
| ChatGPT search | Reportedly Bing-based plus `OAI-SearchBot` | Bing indexing; authoritative/reference domains; definitions and steps; author bylines; original data |
| Perplexity | Own crawler plus other indexes | Strong recency bias; numbered lists, definitions, tables; dated specifics; reported heavy use of community sites; cover the query more completely than alternatives |
| Claude | Reportedly a third-party search index | Factual density and accuracy; expert authorship; long well-researched pieces over thin listicles |
| Copilot | Bing index | Bing index coverage and change notification; professional/B2B content |

If you are cited by one engine only, check that engine's crawler access and the index it draws from.

## Cross-platform habits

- Allow search/retrieval bots; keep Googlebot and Bingbot unrestricted.
- Submit a sitemap and use a change-notification protocol for Bing-fed platforms.
- Visible published and updated dates; refresh data. Reported freshness windows (30 days for ChatGPT, 2-6 months for Perplexity) are unsourced; treat as "refresh dates and numbers regularly".
- Typical citations per answer vary by platform (roughly a few to ten); competition is for a handful of slots. Do not set per-engine citation-count targets from this.
- Fast, mobile-friendly pages with good Core Web Vitals (thresholds: `technical-seo`).

## Unverified figures not to repeat

Share of queries showing AI Overviews, overlap of AI Overview citations with organic top 10, Wikipedia/Reddit citation shares, ChatGPT weekly users, citation multipliers for freshness or domain count, "FAQ schema +40%", "llms.txt +35%", per-engine "engine X shows N sources" counts. All lack a stated base or source.
