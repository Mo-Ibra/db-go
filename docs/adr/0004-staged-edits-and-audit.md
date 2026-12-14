# 0004 — Stage edits, save once, audit every change

## Status

Accepted.

## Context

A grid that writes every keystroke or every cell blur is easy to build and bad
for a database. It produces many partial transactions, makes undo impossible,
and can leave a table half-edited when a later cell fails.

DBGo also wants to tell users what changed and to group a command's changes for
later inspection.

## Decision

- The grid stages inserts, updates and deletes in React.
- Pending rows are visually marked; the save bar counts new/edited/deleted.
- **Save changes** sends the whole set to `Database::save_changes`.
- The core validates every column and value, then runs one transaction:
  deletes first, updates next, inserts last.
- Every affected row writes a `_dbgo_audit` row with `before_json` and
  `after_json`, grouped by one `session_id`.
- The GUI never autosaves. **Discard** drops the staged set without touching the
  database.
- Navigation that could change the target table is blocked while edits are
  pending.
- An external write during pending edits keeps the staged rows and shows a
  notice instead of reloading over them.

## Consequences

Good:

- One save is one transaction: either every change lands or none does.
- The audit trail is usable (`dbgo sessions .`).
- Users can review before committing.
- Deletes-before-inserts lets a save reuse a key freed in the same save.

Costs:

- The app must maintain staged state and a guard around navigation.
- A large save is a single potentially long transaction.
- Audit rows grow with write volume; there is no pruning command yet.

## Rejected alternatives

- **Cell-level autosave:** many tiny transactions and no coherent undo.
- **Undo via inverse SQL:** fragile for constraints and triggers.
- **No audit:** loses the "what changed" answer the audit session provides.

Staging is the unit of user intent, so it is the unit of commit.
