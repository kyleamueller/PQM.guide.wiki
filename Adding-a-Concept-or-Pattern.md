# Adding a Concept or Pattern

## Concept Guides

Concept guides explain M language fundamentals — things like lazy evaluation, query folding, the type system, or how the expression engine works. They are not tied to a single function.

### File Location

`src/content/concepts/your-concept-slug.mdx`

### Frontmatter

```yaml
---
title: "Your Concept Title"
slug: "your-concept-slug"
description: "One sentence description shown in listings and meta tags."
relatedConcepts:
  - "other-concept-slug"
relatedFunctions:
  - "function-slug"
---
```

| Field | Required | Notes |
|---|---|---|
| `title` | Yes | Display name |
| `slug` | Yes | Must match filename |
| `description` | Yes | One sentence |
| `relatedConcepts` | No | Slugs of related concept pages |
| `relatedFunctions` | No | Slugs of related function pages |

### Body

Standard Markdown. Use `powerquery` for all code fences:

````markdown
```powerquery
let
    x = 1 + 1
in
    x
```
````

Good concept guides:
- Start with a clear problem statement or definition
- Use concrete M code examples throughout
- Link to related functions and concepts in the frontmatter
- Reference official M spec or Ben Gribaudo's M Primer where relevant

---

## Pattern Pages

Patterns are practical recipes — "how to do X in M". They range from beginner (basic transformations) to advanced (query folding, custom functions, performance tuning).

### File Location

`src/content/patterns/your-pattern-slug.mdx`

### Frontmatter

```yaml
---
title: "Pattern Title"
slug: "pattern-slug"
description: "One sentence description."
difficulty: "beginner"   # beginner | intermediate | advanced
relatedFunctions:
  - "function-slug"
relatedConcepts:
  - "concept-slug"
---
```

| Field | Required | Notes |
|---|---|---|
| `title` | Yes | Display name |
| `slug` | Yes | Must match filename |
| `description` | Yes | One sentence |
| `difficulty` | Yes | `beginner`, `intermediate`, or `advanced` |
| `relatedFunctions` | No | Slugs of related function pages |
| `relatedConcepts` | No | Slugs of related concept pages |

### Body Structure

Patterns should follow a **problem → solution → explanation** structure:

```markdown
## Problem

What are you trying to do? What's the M challenge being solved?

## Solution

```powerquery
// Working M code here
```

## How It Works

Explanation of the key steps and why they work.

## Variations

Optional: alternative approaches, edge cases, or advanced versions of the pattern.
```

### Difficulty Guidelines

- **Beginner** — Basic transformations any M user would need (filtering, adding columns, type conversion)
- **Intermediate** — Requires understanding of M's evaluation model, common patterns like expand/aggregate
- **Advanced** — Performance-sensitive patterns, query folding awareness, custom function architecture

---

## Testing Your Content

```bash
npm run test
```

The `content-integrity` test validates all concept and pattern pages for:
- Required frontmatter fields present
- `slug` matches filename
- `difficulty` is one of the valid values (patterns only)
