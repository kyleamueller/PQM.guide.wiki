# Content Format Reference

All content on PQM.guide is written as MDX files with YAML frontmatter. This page documents every frontmatter field and body convention.

---

## Function Page Frontmatter

Full example:

```yaml
---
title: "Table.AddColumn"
slug: "table-addcolumn"
category: "table"
description: "Adds a column to a table using a function applied to each row."
syntax: "Table.AddColumn(table as table, newColumnName as text, columnGenerator as function, optional columnType as nullable type) as table"
returnType: "table"
returnDescription: "The original table with a new column appended on the right."
parameters:
  - name: "table"
    type: "table"
    description: "The source table."
  - name: "newColumnName"
    type: "text"
    description: "Name for the new column. Must not already exist in the table."
  - name: "columnGenerator"
    type: "function"
    description: "A function that receives each row as a record and returns the cell value."
  - name: "columnType"
    type: "nullable type"
    isOptional: true
    description: "Optional type annotation for the new column."
compatibility:
  powerBiDesktop: true
  powerBiDataflows: true
  fabricDataflows: true
  excel: true
  analysisServices: false
  sqlServerDataTools: true
relatedFunctions:
  - "table-transformcolumns"
  - "table-selectcolumns"
relatedConcepts:
  - "row-context"
---
```

### Field Reference

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | string | Yes | Display name, e.g. `"Table.AddColumn"` |
| `slug` | string | Yes | Filename without `.mdx`, e.g. `"table-addcolumn"`. Must match the [official M spec](https://learn.microsoft.com/en-us/powerquery-m/power-query-m-function-reference). |
| `category` | string | Yes | Category slug, e.g. `"table"`, `"list"`, `"text"` |
| `description` | string | Yes | One sentence, shown in listings and meta tags |
| `syntax` | string | Yes | Full signature from official docs |
| `returnType` | string | Yes | Return type, e.g. `"table"`, `"text"`, `"number"` |
| `returnDescription` | string | Yes | One sentence describing what is returned |
| `parameters` | array | Yes | See parameter fields below |
| `compatibility` | object | Yes | Six boolean keys — see below |
| `relatedFunctions` | string[] | No | Slugs of related function pages |
| `relatedConcepts` | string[] | No | Slugs of related concept pages |

#### Parameter Fields

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | Exact parameter name from official docs |
| `type` | Yes | M type, e.g. `"table"`, `"text"`, `"nullable type"` |
| `description` | Yes | What this parameter does |
| `isOptional` | No | `true` for optional parameters |

#### Compatibility Keys

All six must be present and set to `true` or `false`:

- `powerBiDesktop`
- `powerBiDataflows`
- `fabricDataflows`
- `excel`
- `analysisServices`
- `sqlServerDataTools`

---

## Function Page Body

### Required Sections

```markdown
## Examples

### Example Title

Description of what this example does.

Input: `SalesTable`

```powerquery
// Your M code here
```

<!--output {"columns": ["Col1", "Col2"], "rows": [["Val1", "Val2"]]} -->
```

**Rules:**
- Use the shared sample tables (Sales, Customers, Products, Employees, OrderLog) — never `Table.FromRecords`
- All non-connector examples must include `<!--output ... -->` JSON
- The `powerquery` language identifier is required on code fences

### Optional Sections

```markdown
## Remarks

Any gotchas, performance notes, or behavioural quirks go here.
Use this section to call out edge cases from PQLint rules or Chris Webb's blog.

## Related
```

The `## Related` section is auto-generated — do not write it manually.

---

## Output Comment Format

```html
<!--output {"columns": ["ColumnA", "ColumnB"], "rows": [["row1val1", "row1val2"], ["row2val1", "row2val2"]]} -->
```

- `columns` — array of column header strings
- `rows` — array of row arrays (values as strings or numbers)
- Place the comment immediately after the closing code fence
- Use `null` for null values in the JSON

---

## Code Blocks

Always use the `powerquery` language identifier:

````markdown
```powerquery
Table.AddColumn(Sales, "Total", each [Quantity] * [UnitPrice])
```
````

---

## File Naming

`category-functionname.mdx` — all lowercase, hyphenated.

Examples:
- `Table.AddColumn` → `table-addcolumn.mdx`
- `List.Accumulate` → `list-accumulate.mdx`
- `Text.Contains` → `text-contains.mdx`
