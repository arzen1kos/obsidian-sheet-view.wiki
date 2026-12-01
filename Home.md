# Sheet Views 0.3.8

Version 0.3.8 focuses on improving the Calendar experience for job-tracking workflows by reducing noise and surfacing only meaningful timeline events.

---

## ✦ Highlights

### Calendar Becomes Timeline-Focused

Calendar View now focuses on active application milestones rather than displaying every dated record.

Only rows with the following statuses are shown:

- Applied
- Interviewing

This helps eliminate clutter from completed, rejected, withdrawn, blocked, or wishlist entries.

---

## Automatic Status Filtering

Calendar View now automatically applies status filtering.

Included statuses:

- Applied
- Interviewing

Excluded statuses:

- Wishlist
- Screening
- Offer
- Accepted
- Rejected
- Withdrawn
- Ghosted
- Blocked

This filtering is applied automatically and does not affect filters used in Table, Gallery, or Kanban views.

---

## Event Types

Calendar entries are now displayed as two distinct event categories.

### Applied

Represents a job application submission.

Uses:

- Date Applied

Visual label:

```text
Applied
```

Displayed content:

```text
Applied

Software Engineer
Gallagher
```

---

### Interview

Represents a scheduled interview.

Uses:

- Interview Date

Visual label:

```text
Interview
```

Displayed content:

```text
Interview

Software Engineer
Gallagher

10:00 AM
76 Hereford Street, Christchurch
```

---

## Cleaner Event Cards

Calendar entries have been simplified.

Previous display:

```text
Role: Software Engineer
Company: Gallagher
```

New display:

```text
Software Engineer
Gallagher
```

Benefits:

- Easier scanning
- Less visual noise
- More compact layout
- More events visible at once

---

## Improved Interview Visibility

Interview events now surface scheduling information directly inside the calendar.

Displayed information:

- Role
- Company
- Interview Time
- Interview Address

Example:

```text
Interview

Software Engineer
Gallagher

2:30 PM
Christchurch Office
```

This allows interview logistics to be viewed without opening the row editor.

---

## Application Events Stay Minimal

Application events remain intentionally lightweight.

Displayed information:

- Role
- Company

Example:

```text
Applied

Software Engineer
Gallagher
```

Hidden:

- Time
- Address
- Additional metadata

This keeps application timelines uncluttered.

---

## Date Priorities

Calendar View now uses dedicated date sources depending on event type.

### Applied Event

Date source:

```text
Date Applied
```

### Interview Event

Date source:

```text
Interview Date
```

This replaces generic date selection for job-tracking workflows and ensures each event appears on the most meaningful date.

---

## Better Timeline Tracking

The Calendar View now acts more like an application timeline.

Typical flow:

```text
Applied
  ↓
Interview
  ↓
Interview
  ↓
Offer
  ↓
Accepted
```

Only active milestones are surfaced inside the calendar while later outcomes continue to exist in the sheet data.

---

## Backwards Compatibility

Version 0.3.8 remains fully compatible with existing `.osheet` files.

Existing:

- Rows
- Columns
- Filters
- Sorting
- Metrics
- Canvas links
- CSV imports
- CSV exports
- URL mappings
- View configurations

continue to function without migration.

Only Calendar View rendering and event selection behaviour have changed.