# Content Structure for On-Page SEO

These are editorial principles that improve scanning, snippet eligibility, and retrieval by search and answer systems. None depends on a specific chunk size or token count; ignore claims that do.

## Answer-first layout

- Answer the core query in the first 100-150 words.
- Place a fast-scan element in the first screen: 3-5 bullets with concrete facts, a key-takeaways box, or a comparison table.
- Each H2 starts with the direct answer in its first 2-3 sentences; no preamble and no generic definition.
- Front-load strength: bottom line and key recommendations in the first third, not the last.
- Conclusion: decision summary and next action, not a restatement.

## Section design

- One job per section (explain, compare, price, warn, instruct). Sections stand alone when read in isolation.
- Never stack two H2s without substantial content between them. Keep a data table whole in one section.
- Proof-term proximity: the number, entity name, or operational detail that supports a claim sits in the same section as its heading.
- Spell out full official names once alongside abbreviations.
- Use real `<table>` elements for comparisons, prices, and specs, with meaningful columns ("Best for", "Main tradeoff", "Typical cost"). Do not fake tables with bullets.
- Prefer semantic containers (`<main>`, `<article>`, `<section>`, `<aside>`) to generic `<div>`s. This is accessibility and structure hygiene; no crawler benefit is documented.
- Headings phrased as the real next question a reader would ask (people-also-ask style) help both scanning and retrieval.

## Page-type notes

| Type | Requirements |
|---|---|
| Listicle | Each item substantively different: name, best-for line, reason for inclusion, differentiator, tradeoff. Strongest first; no padding |
| Comparison | Table high on the page; stated selection criteria; real tradeoffs; a simple recommendation rule |
| Pricing / comparison | Consider an interactive element (calculator, comparison tool) |
| Local | City, region, neighborhoods, landmarks, transit references; internal link to the location/map page from relevant informational pages |
| Any | A "not for you" block naming scenarios where the option is a poor fit; specific, honest lines build trust |

## Depth, originality and verification

What an on-page audit expects here (information gain over the top results, the practitioner test, at least two hard facts with named sources, `{{VERIFY}}`-style tags for unverified specifics, no thin or padded sections, a draft quality gate) is defined in the `seo-content-writing` skill. Score the page against it; do not redefine it here.

## Internal linking

Link architecture, anchors and hub-and-spoke rules: see the `links-and-authority` skill. Keep site sections topically coherent; off-topic posts dilute focus.
