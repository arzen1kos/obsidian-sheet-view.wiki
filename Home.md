# Sheet Views v.0.3.0
Version 0.3.0 introduces major quality-of-life improvements focused on data management, view customisation, URL handling, metrics, and workflow flexibility.

---

## ✦ Highlights

### Resize and Reorder Columns

Table View now supports:

- Column resizing
- Drag-and-drop column reordering
- Persistent column widths
- Persistent column order

Your preferred layout is remembered automatically.

---

## Manual Row Ordering

Rows can now be manually organised.

Features:

- Drag-and-drop row ordering
- Persistent ordering
- Compatible with filters

When a sort is active, manual edits mark the sort as stale instead of immediately reordering rows.

Use **Reapply Sort** whenever you want to restore the sorted view.

---

## Insert Rows Anywhere

New rows can now be inserted between existing rows.

Simply hover between rows and use the insertion control.

This is especially useful when organising applications, projects, CRM records, or research databases.

---

## Configurable Views

Gallery, Kanban, and Calendar views can now be customised independently.

Configure:

- Visible fields
- Field order
- Gallery card title field
- Calendar display templates
- Calendar date priorities

This allows each view to show only the information that matters.

---

## Custom URL Display Names

Website fields now support custom labels.

Instead of displaying:

https://company.com/job/123

you can display:

Software Engineer

while keeping the original URL stored internally.

Configuration:

1. Open Table View.
2. Click the Website column header.
3. Select **Customize display name...**
4. Choose the desired column.

The display label is used consistently across all views.

---

## Metrics Dashboard

Track your pipeline using built-in KPI cards.

Examples:

- Total Applications
- Submitted
- Wishlist
- Active Pipeline
- Offers
- Contacts
- Interviews
- Response Rate

Metrics automatically update when filters change.

---

## Improved Job Application Template

New sheets now start with a practical application-tracking schema including:

- Category
- Date Applied
- Status
- Priority
- Gaps
- Date Posted
- Website
- Role
- Company
- Address
- Location
- Job Type
- Mode
- Salary
- Contacts
- Tech Stack
- Note

All fields remain fully editable and can be adapted to other workflows.

---

## Canvas Integration

Continue linking rows directly to:

- Notes
- Canvas files
- Canvas nodes

Additional improvements include:

- Better node labels
- Improved node navigation
- Automatic link remapping on rename

---

## User Interface Refresh

0.3.0 introduces a cleaner toolbar experience:

- Icon-based view switcher
- Icon-based sorting controls
- Icon-based filtering controls
- Icon-based configuration controls
- Icon-based grouping controls

All controls remain keyboard accessible.

---

## Backwards Compatibility

Version 0.3.0 remains fully compatible with existing `.osheet` files.

Existing data, views, filters, sorting rules, and canvas links continue to work without migration.