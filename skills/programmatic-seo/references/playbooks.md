# The 12 playbooks

| Playbook | Query pattern | URL pattern | Minimum value per page |
|---|---|---|---|
| Templates | "[type] template" | /templates/[type]/ | Usable templates (not previews), several variants, easy download |
| Curation | "best [category]" | /best/[category]/ | Stated evaluation criteria, real testing, visible update date, not affiliate-only ranking |
| Conversions | "[X] to [Y]" | /convert/[from]-to-[to]/ | Accurate current data, fast functional tool, related conversions, mobile-friendly UI |
| Comparisons | "[X] vs [Y]", "[X] alternative" | /compare/[x]-vs-[y]/ | Balanced analysis, real feature data, recommendation by use case, updated when products change |
| Examples | "[type] examples" | /examples/[type]/ | Real examples with screenshots, filtering, analysis of why they work |
| Locations | "[service] in [location]" | /[service]/[city]/ or /locations/[city]/[service]/ | Local providers, local data (pricing, regulations), not a city-name swap |
| Personas | "[product] for [audience]" | /for/[persona]/ or /solutions/[industry]/ | Persona-specific copy, relevant features, segment testimonials, use cases |
| Integrations | "[A] [B] integration" | /integrations/[product]/ or /connect/[product]/ | Real setup steps, use cases for the combination, a working integration |
| Glossary | "what is [term]" | /glossary/[term]/ or /learn/[term]/ | Accurate definition, examples, related terms linked, more depth than a dictionary |
| Translations | same content, other language | /[lang]/[page]/ | Real translation plus localisation, hreflang, native-speaker review |
| Directory | "[category] tools" | /directory/[category]/ | Comprehensive coverage, filter/sort, per-listing detail, regular updates |
| Profiles | "[entity name]" | /people/[name]/ or /companies/[name]/ | Sourced accurate facts, regular updates, unique aggregation, not a rewrite of an encyclopedia entry |

## Selection logic

Pick the playbook your data supports, not the one with the biggest keyword pool. Proprietary data supports Stats/Directory/Profiles; a product with integrations supports Integrations; local presence supports Locations; a tool supports Conversions.

## Layering

Combine only when each combination has distinct data and real demand:

- Locations + Personas: "marketing agencies for startups in Austin"
- Curation + Locations: "best coworking spaces in San Diego"
- Integrations + Personas: "[tool] for sales teams"
- Glossary + Translations

## Per-playbook pitfalls

- Comparisons: symmetric duplicates (`a-vs-b` and `b-vs-a`), self-comparisons, "alternative" pages with no real data, claims that go stale as products change.
- Locations: identical text with the city swapped; no local providers or local numbers. Merge cities with too little data into a regional page.
- Personas: "best [tool] for [industry]" with no industry-specific features, examples or testimonials.
- Curation: affiliate-only rankings with no stated criteria or testing; missing update date.
- Conversions: wrong or outdated rates/units; tool that does not work on mobile.
- Translations: machine output without review; missing hreflang; untranslated templates around translated content.
- Glossary: dictionary-length entries; terms with no related-term links.
- Profiles: facts without sources; stale data.
- Directory: thin listings (name plus link only); no filters.
- Integrations: pages for integrations that do not exist or have no setup detail.

## Field requirements by playbook (data you need to hold)

| Playbook | Core fields |
|---|---|
| Locations | city (name, population, relevant stats), service (name, description, typical pricing), local providers (name, rating, review count, specialty), local data (regulations, average prices, market size) |
| Comparisons | per-product feature matrix, pricing, ideal-use-case, last-verified date |
| Integrations | integration name, auth/setup steps, supported actions, use cases, status |
| Glossary | term, definition, examples, related terms, category |
| Directory | listing name, category, attributes for filters, description, source, last-updated |
| Conversions | units/currencies, conversion factors or rate source, rate timestamp |
| Profiles | entity attributes, sources, last-updated |
