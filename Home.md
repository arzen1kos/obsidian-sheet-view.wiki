# Sheet Views 0.3.5

Version 0.3.5 focuses on interoperability, performance, and workflow improvements for larger datasets.

---

## ✦ Highlights

### CSV Import & Export

Sheet Views can now exchange data with external spreadsheet tools.

Supported integrations include:

- Microsoft Excel
- Google Sheets
- LibreOffice Calc
- ATS exports
- CRM exports
- Generic CSV sources

---

### CSV Column Mapping

Imports now support interactive column mapping.

You can:

- Match incoming columns to existing columns
- Create new columns
- Ignore unwanted columns
- Detect CSV headers
- Preview import actions before applying

This makes it easier to migrate existing trackers into Sheet Views.

---

### Pagination

Large sheets now render significantly faster.

Features:

- Configurable page size
- Default page size of 25 rows
- Filter-aware pagination
- Sort-aware pagination

Pagination operates only on currently visible rows.

Example:

500 rows total

Filter applied:

75 rows visible

Page size:

25

Result:

- Page 1 = rows 1–25
- Page 2 = rows 26–50
- Page 3 = rows 51–75

---

### Dedicated Pagination Footer

Pagination controls are no longer part of the horizontally scrollable table area.

Instead:

- Controls remain visible below the table
- Easier navigation on wide datasets
- Better mobile usability

---

## Website Column Improvements

The Website field has been redesigned for faster workflows.

### New Behaviour

Valid URL:

- Left Click → Open URL
- Right Click → Edit URL

Missing URL:

- Left Click → Edit URL
- Right Click → Edit URL

---

### Globe Icon Display

Rather than displaying long URLs directly, website cells use a dedicated globe icon.

Benefits:

- More compact tables
- Cleaner layouts
- Better column resizing behaviour

---

### Custom Display Names

Website links can use another column as their label.

Examples:

- Role
- Company
- Contact
- Category

Example:

Stored:

Website:
https://company.com/job/123

Role:
Software Engineer

Displayed:

Software Engineer

The original URL remains unchanged.

---

## Salary Column Improvements

Salary data now supports richer compensation packages.

Examples:

$120,000

$120,000 - $140,000

$200,000 - $220,000 + super

$200,000 - $220,000 + super + ESOP

### Structure

Salary values are represented using three components:

- Minimum salary
- Maximum salary
- Notes

This allows future filtering and reporting while retaining human-readable compensation descriptions.

---

## Performance Improvements

Large-sheet performance has been improved through:

- Pagination
- Reduced DOM rendering
- Improved view updates
- Better filtered-row handling

These changes are especially noticeable for:

- Job application pipelines
- CRM databases
- Research trackers
- Large project boards

---

## Backwards Compatibility

Version 0.3.5 remains fully compatible with existing `.osheet` files.

Existing:

- Rows
- Columns
- Filters
- Sorts
- Metrics
- Canvas links
- URL mappings
- View configurations

continue to function without migration.