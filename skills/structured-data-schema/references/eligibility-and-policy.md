# Eligibility and policy

Status reflects recent Google behavior and changes over time. Confirm on the current Google Search Central documentation before committing a feature to a stakeholder.

## Rich-result status by type

| Status | Types |
|---|---|
| Active (candidate for rich results) | Product, ProductGroup, Offer, Article/BlogPosting/NewsArticle, Review, AggregateRating, BreadcrumbList, Event, JobPosting, Course, Recipe, VideoObject (with Clip/SeekToAction), SoftwareApplication, WebApplication, LocalBusiness, DiscussionForumPosting, ProfilePage, ImageObject (image metadata) |
| Entity signals (no guaranteed SERP feature) | Organization, WebSite, WebPage, Person, ContactPage, Service |
| Restricted | FAQPage: rich results only for well-known government and health sites (since Aug 2023) |
| Removed | HowTo rich results (2023); sitelinks search box (late 2024) |
| Retired in 2025 | ClaimReview, EstimatedSalary, LearningVideo, CourseInfo, VehicleListing, SpecialAnnouncement (the last earlier) |
| Narrow | Speakable: English-language news publishers only |

Consequences:
- Do not recommend FAQ or HowTo as a general rich-result tactic. They remain valid schema.org vocabulary; keep them only when they reflect visible content and cost nothing.
- Do not recommend WebSite SearchAction as a feature. Harmless if the endpoint works.
- Do not claim Organization or WebSite markup produces a visible result; it supports entity understanding.

## Policy violations (can trigger manual action or ineligibility)

| Violation | Rule |
|---|---|
| Hidden content | Marked-up text (Q&A, steps, prices, ratings) must be visible to users |
| Mismatched values | Price, availability, dates in markup must equal the page |
| Fake or incentivized reviews | Not allowed |
| Self-serving reviews | A business or product reviewing itself is against guidelines (LocalBusiness/Organization self-reviews in particular) |
| Ratings without reviews | `aggregateRating` requires real, visible reviews |
| Wrong main entity | Product markup on non-product pages; Review of unrelated item |
| Gated content | Login or paywalled content is not eligible for visibility-dependent features; paywalled articles need paywall markup |
| Promotional FAQ | Questions must be neutral and informational |
| Stale data | Expired events, offers and jobs left marked up |
| Irrelevant markup | Types that do not describe the page's main content |

## Heuristics that are NOT Google rules

Do not state these as requirements:

- "Minimum 2 FAQ pairs", "3-5 FAQ pairs shown", "minimum 2 HowTo steps".
- Article description "150-300 characters", "minimum ~300 words".
- "Only one Organization schema per domain". The sound practice is a single `@id` reused everywhere, not a ban.
- "Fix errors within 30 days or rich results are removed".
- "Nesting Product inside Article is always invalid". Nesting is legal; the real rule is not to mislabel the page's main entity.
- Traffic-count thresholds for prioritization (use relative traffic, not magic numbers).
- Claims that schema directly raises AI-assistant citations.

Documented and worth keeping: Article `headline` <= 110 characters; Article image >= 1200px wide; publisher logo max 600x60; Organization logo >= 112x112; video thumbnail >= 160x90.
