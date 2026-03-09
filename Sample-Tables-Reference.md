# Sample Tables Reference

PQM.guide uses five shared sample tables across all function examples. Using consistent data makes it easy to compare function output across pages. You can also fetch the raw data via the API.

**Rule:** Never use `Table.FromRecords` for sample data in function examples. Always reference one of these tables.

---

## Sales

Sales order data. 8 rows.

| Column | Type | Notes |
|---|---|---|
| `OrderID` | number | 1–8 |
| `CustomerName` | text | Alice, Bob, Charlie, Diana |
| `Product` | text | Widget A/C, Gadget B/D, Thingamajig E |
| `Category` | text | Widgets, Gadgets, Misc |
| `UnitPrice` | number | 15.00–120.00 |
| `Quantity` | number | 1–10 |
| `OrderDate` | date | 2024-01-15 through 2024-04-15 |
| `Region` | text | East, West, North |

**Sample rows:**

| OrderID | CustomerName | Product | Category | UnitPrice | Quantity | OrderDate | Region |
|---|---|---|---|---|---|---|---|
| 1 | Alice | Widget A | Widgets | 25.00 | 4 | 2024-01-15 | East |
| 2 | Bob | Gadget B | Gadgets | 50.00 | 2 | 2024-01-18 | West |
| 3 | Charlie | Widget C | Widgets | 15.00 | 10 | 2024-02-01 | East |
| 4 | Alice | Gadget D | Gadgets | 75.00 | 1 | 2024-02-10 | North |
| 5 | Diana | Widget A | Widgets | 25.00 | 6 | 2024-03-05 | West |
| 6 | Bob | Thingamajig E | Misc | 120.00 | 1 | 2024-03-12 | East |
| 7 | Charlie | Gadget B | Gadgets | 50.00 | 3 | 2024-04-01 | West |
| 8 | Diana | Widget C | Widgets | 15.00 | 8 | 2024-04-15 | North |

**API:** `GET /api/tables/Sales`

---

## Customers

Customer records. 4 rows.

| Column | Type | Notes |
|---|---|---|
| `CustomerID` | number | 1–4 |
| `Name` | text | Alice, Bob, Charlie, Diana |
| `Email` | text | person@example.com |
| `City` | text | New York, Chicago, Houston, Seattle |
| `State` | text | NY, IL, TX, WA |
| `JoinDate` | date | 2022–2023 |

| CustomerID | Name | Email | City | State | JoinDate |
|---|---|---|---|---|---|
| 1 | Alice | alice@example.com | New York | NY | 2022-03-15 |
| 2 | Bob | bob@example.com | Chicago | IL | 2022-06-01 |
| 3 | Charlie | charlie@example.com | Houston | TX | 2023-01-20 |
| 4 | Diana | diana@example.com | Seattle | WA | 2023-09-10 |

**API:** `GET /api/tables/Customers`

---

## Products

Product catalog. 5 rows.

| Column | Type | Notes |
|---|---|---|
| `ProductID` | number | 1–5 |
| `ProductName` | text | Widget A/C, Gadget B/D, Thingamajig E |
| `Category` | text | Widgets, Gadgets, Misc |
| `Price` | number | 15.00–120.00 |
| `InStock` | logical | true/false |

| ProductID | ProductName | Category | Price | InStock |
|---|---|---|---|---|
| 1 | Widget A | Widgets | 25.00 | true |
| 2 | Gadget B | Gadgets | 50.00 | true |
| 3 | Widget C | Widgets | 15.00 | false |
| 4 | Gadget D | Gadgets | 75.00 | true |
| 5 | Thingamajig E | Misc | 120.00 | false |

**API:** `GET /api/tables/Products`

---

## Employees

Employee directory with intentionally inconsistent casing and phone number formatting (useful for text function examples). 6 rows.

| Column | Type | Notes |
|---|---|---|
| `EmployeeID` | text | E001–E006 |
| `FullName` | text | Mixed case intentionally (lowercase, uppercase, title case) |
| `Department` | text | Sales, Engineering, Marketing |
| `Title` | text | Job titles |
| `HireDate` | date | 2018–2024 |
| `Salary` | number | 52000–95000 |
| `Phone` | text | (555) NNN-NNNN format |

| EmployeeID | FullName | Department | Title | HireDate | Salary | Phone |
|---|---|---|---|---|---|---|
| E001 | alice smith | Sales | Sales Rep | 2021-03-15 | 55000 | (555) 123-4567 |
| E002 | BOB JONES | Engineering | Sr. Engineer | 2019-07-01 | 95000 | (555) 234-5678 |
| E003 | Charlie Brown | Marketing | Marketing Lead | 2022-01-10 | 72000 | (555) 345-6789 |
| E004 | diana PRINCE | Engineering | Engineer | 2023-06-20 | 68000 | (555) 456-7890 |
| E005 | Eve Martinez | Sales | Sales Manager | 2018-11-05 | 88000 | (555) 567-8901 |
| E006 | frank lee | Marketing | Analyst | 2024-02-14 | 52000 | (555) 678-9012 |

**API:** `GET /api/tables/Employees`

---

## OrderLog

Order event log with timestamps and durations. Contains null values in `DurationMinutes` for "Created" events. 8 rows.

| Column | Type | Notes |
|---|---|---|
| `LogID` | text | L001–L008 |
| `OrderID` | number | Matches Sales.OrderID |
| `Action` | text | Created, Shipped, Cancelled |
| `Timestamp` | datetime | ISO 8601 datetime |
| `DurationMinutes` | number | null for Created events |
| `Notes` | text | Free-form description |

| LogID | OrderID | Action | Timestamp | DurationMinutes | Notes |
|---|---|---|---|---|---|
| L001 | 1 | Created | 2024-01-15T09:30:00 | null | New order: Widget A |
| L002 | 1 | Shipped | 2024-01-16T14:15:00 | 1725 | Shipped via express |
| L003 | 2 | Created | 2024-01-18T11:00:00 | null | New order: Gadget B |
| L004 | 2 | Shipped | 2024-01-20T08:45:00 | 2745 | Standard shipping |
| L005 | 3 | Created | 2024-02-01T16:20:00 | null | New order: Widget C |
| L006 | 3 | Cancelled | 2024-02-02T10:05:00 | 1065 | Customer request |
| L007 | 4 | Created | 2024-02-10T13:00:00 | null | New order: Gadget D |
| L008 | 4 | Shipped | 2024-02-12T09:30:00 | 2670 | Shipped via express |

**API:** `GET /api/tables/OrderLog`

---

## Using Tables in Examples

In MDX, reference a table by name in the `Input:` line before your code block:

```markdown
Input: `SalesTable`

```powerquery
Table.SelectRows(Sales, each [Region] = "East")
```
```

See the [pqm.guide/sample-tables](https://pqm.guide/sample-tables) page for an interactive view of all tables.
