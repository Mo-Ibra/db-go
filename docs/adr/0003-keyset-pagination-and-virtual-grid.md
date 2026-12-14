# 0003 — Keyset pagination and a virtualized grid

## Status

Accepted.

## Context

SQL workbenches often load a whole table and let the browser sort it. That is
acceptable for small files and painful for a 1M-row table. `OFFSET` pagination
also gets slower as the offset grows, because SQLite still walks the skipped
rows.

DBGo needs to feel instant on the sample 10k-row table and remain usable on
much larger ones.

## Decision

- The default data view uses **keyset pagination on `rowid`**:

  ```sql
  SELECT rowid, * FROM "table"
   WHERE rowid > ?cursor
   ORDER BY rowid ASC
   LIMIT ?limit
  ```

- The grid is **virtualized** with TanStack Virtual, so only visible rows are
  painted.
- When the user sorts or filters, the result is no longer ordered by `rowid`,
  so the app switches to `LIMIT/OFFSET` with a stable `ORDER BY column, rowid`.
- The row count is loaded separately and capped at 1,000,000.

## Consequences

Good:

- Page N costs the same as page 1 in the default view.
- The DOM stays small regardless of table size.
- The cursor is a plain integer, so it is easy for the CLI to expose
  (`dbgo page --cursor`).

Costs:

- Two page loaders and two pagination models to keep correct.
- A `WITHOUT ROWID` table cannot be browsed by cursor; DBGo reports that and
  points at SQL.
- Sorted/filtered pages still pay an offset cost.

## Rejected alternatives

- **Load everything:** memory and paint cost grow with the file.
- **OFFSET everywhere:** the last pages of a large table become slow.
- **Infinite scroll only:** a pager is more predictable for a workbench, and
  keyset makes next/previous cheap.

Keyset is the default; offset is the correct fallback when the order changes.
