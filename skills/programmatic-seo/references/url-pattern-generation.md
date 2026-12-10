# Generating and sanity-checking URL combinations

Generate URLs from a slug template and variable lists, drop invalid combinations, and review the size and shape before building pages.

```python
from itertools import product
from string import Formatter

def generate(template: str, values: dict[str, list[str]]) -> list[str]:
    """Cartesian product of variables; slugify values; skip self-pairs and mirrored pairs."""
    names = [f for _, f, _, _ in Formatter().parse(template) if f]
    missing = [n for n in names if n not in values]
    if missing:
        raise KeyError(f"no values for {missing}")
    slug = lambda v: v.strip().lower().replace(" ", "-")
    seen, urls = set(), []
    for combo in product(*(values[n] for n in names)):
        slugs = tuple(slug(c) for c in combo)
        if len(set(slugs)) < len(slugs):      # self-comparison, e.g. a-vs-a
            continue
        key = frozenset(slugs)                # a-vs-b == b-vs-a
        if key in seen:
            continue
        seen.add(key)
        urls.append(template.format(**dict(zip(names, slugs))))
    return urls

# generate("/compare/{a}-vs-{b}/", {"a": tools, "b": tools})
```

The mirrored-pair rule applies only to symmetric patterns (comparisons). Do not use it for `{service}/{city}` where order is meaningful and variables come from different lists.

## Review flags

| Flag | Prompt |
|---|---|
| Over ~1,000 pages | Confirm demand and data for each; consider a pilot |
| Over ~10,000 pages | Needs explicit justification and crawl-budget plan |
| URL roughly 100+ characters | Shorten slugs (readability heuristic, WARN/low priority; length is not a ranking factor and Google sets no limit) |
| Mirrored or self pairs | Pick one canonical ordering |

These limits are arbitrary review prompts, not search-engine rules. A clean URL list says nothing about content uniqueness; run the thin-content audit in `quality-and-indexation.md` on rendered pages.
