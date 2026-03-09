# Adding a Function Page

This guide walks through creating a new function documentation page from scratch.

---

## Before You Start

1. Confirm the function exists in the [official M function reference](https://learn.microsoft.com/en-us/powerquery-m/power-query-m-function-reference)
2. Check that there isn't already a page for it: search [pqm.guide](https://pqm.guide) or look in `src/content/functions/`
3. Open an issue with the `content` label if you want to claim the function before writing

---

## Step 1 — Create the File

File location: `src/content/functions/`
File name: `category-functionname.mdx` (all lowercase)

Examples:
- `Table.AddColumn` → `table-addcolumn.mdx`
- `List.Accumulate` → `list-accumulate.mdx`

Use any existing file as a template. The easiest is to copy a function from the same category.

---

## Step 2 — Write the Frontmatter

See [[Content Format Reference]] for all fields. The key required fields:

```yaml
---
title: "Namespace.FunctionName"
slug: "namespace-functionname"
category: "namespace"
description: "One sentence. What does this function do?"
syntax: "Namespace.FunctionName(param1 as type1, param2 as type2) as returnType"
returnType: "type"
returnDescription: "What the function returns."
parameters:
  - name: "param1"
    type: "type1"
    description: "..."
compatibility:
  powerBiDesktop: true
  powerBiDataflows: true
  fabricDataflows: true
  excel: true
  analysisServices: false
  sqlServerDataTools: true
relatedFunctions: []
---
```

**Tips:**
- Copy the syntax exactly from the [official docs](https://learn.microsoft.com/en-us/powerquery-m/power-query-m-function-reference)
- For compatibility, most functions work everywhere except Analysis Services — check the official docs
- `slug` must match the filename exactly and must be in the official M spec (the spec validation test will catch mismatches)

---

## Step 3 — Write the Body

### Remarks (optional but encouraged)

Use `## Remarks` to document:
- Non-obvious behaviour (e.g. `Number.Round` uses banker's rounding)
- Performance implications (e.g. `Table.TransformColumnTypes` breaks query folding)
- Common mistakes and how to avoid them
- Links to related PQLint rules or Chris Webb's blog posts

### Examples (required)

At minimum, one example showing the basic usage. Use the shared sample tables — never `Table.FromRecords`.

```markdown
## Examples

### Basic usage

Adds a "FullName" column combining first and last name.

Input: `CustomersTable`

```powerquery
Table.AddColumn(Customers, "FullName", each [FirstName] & " " & [LastName], type text)
```

<!--output {"columns": ["CustomerID", "FirstName", "LastName", "Country", "FullName"], "rows": [[1, "Alice", "Smith", "USA", "Alice Smith"], [2, "Bob", "Jones", "UK", "Bob Jones"]]} -->
```

See [[Sample Tables Reference]] for the available tables and their schemas.

---

## Step 4 — Test Locally

```bash
npm install
npm run dev
```

Navigate to `http://localhost:3000/functions/your-slug` to preview the page.

Run the test suite to validate your frontmatter and output comments:

```bash
npm run test
```

The `content-integrity` test will catch:
- Missing required frontmatter fields
- Slug mismatches between filename and frontmatter
- `relatedFunctions` references to slugs that don't exist

---

## Step 5 — Submit a Pull Request

1. Fork the repo, create a branch
2. Add your file
3. Run `npm run test` — all 4 test suites must pass
4. Open a PR using the PR template

The spec validation test will fail if your slug doesn't exist in the official M reference — this is intentional to keep the site accurate.
