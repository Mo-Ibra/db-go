# Architecture

DBGo is a Rust workspace with one SQLite core, one CLI, one Tauri shell, and a
React frontend. The core has no UI dependency; the frontend has no SQL.

## Shape

```text
crates/core/     SQLite engine, schema, import/export, project files, audit
crates/cli/      the `dbgo` command-line interface
src-tauri/       Tauri commands, app state and window
src/             React UI (Vite)
```

The dependency direction is one-way:

```text
React UI ──► Tauri commands ──► db-go-core ──► SQLite
dbgo CLI ─────────────────────► db-go-core ──► SQLite
```

`db-go-core` does not import Tauri, React or windowing crates. A command should
be usable from the CLI, the GUI, or a future integration with the same result.

## Core module map

```text
crates/core/src/
├── lib.rs                 Database struct + module wiring
├── models.rs              shared serde types (Page, Row, TableDesign, filters…)
├── database/
│   ├── project.rs         open/create, project files, backups, restore
│   ├── read.rs            tables, pages, query, explain, stats, data_version
│   ├── schema.rs          create/alter table, indexes, views, details
│   ├── write.rs           insert, upsert, update, delete, save_changes, sessions
│   ├── migrations.rs      list/apply numbered migration files
│   ├── import.rs          CSV/JSON/JSONL import
│   ├── export.rs          CSV/JSON export, D1 bundle
│   └── maintenance.rs     exec, drop/rename, triggers, vacuum/analyze/pragma
├── agent.rs               AGENTS.md generation and merge markers
├── schema_doc.rs          schema.md generation
├── d1.rs                  D1 SQL escaping, ordering and file writer
├── db_utils.rs            cell conversion, identifiers, table checks
├── exec_utils.rs          low-level execution, JSON rows, audit sessions
├── filters.rs             filter specs and SQL clauses
├── import_data.rs         source parsing, mapping and type inference
├── project.rs             dbgo.json, backup paths, migration file helpers
├── sql.rs                 SQL validation helpers
└── tests.rs               unit tests for the core
```

`Database` owns one `rusqlite::Connection` plus the database path and an
optional project directory. There is no connection pool and no background
writer.

## Connection setup

`Database::open` applies:

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA temp_store = MEMORY;
PRAGMA cache_size = -64000;          -- ~64 MB
PRAGMA mmap_size = 268435456;        -- 256 MB
PRAGMA busy_timeout = 5000;
PRAGMA foreign_keys = ON;
```

A WAL database can be read by the GUI while the CLI writes. The 5 s busy
timeout covers short write contention; long writes should be split or retried.

`PRAGMA data_version` is polled by the desktop app. It changes when another
connection commits, which is how CLI writes trigger a refresh without a file
watcher.

## Tauri boundary

`src-tauri/src/state.rs` stores:

```rust
AppState { db: Arc<Mutex<Option<Database>>> }
```

Every command:

1. clones the `Arc`,
2. moves the work into `tauri::async_runtime::spawn_blocking`,
3. locks the database for the duration of the core call,
4. maps `DbError` to a `String` for the frontend.

Commands are intentionally thin. They do not build SQL, infer types, or format
files; that all happens in the core. The frontend calls commands through
`src/lib/api.ts`.

Blocking work never runs on the UI thread. A long import, query, migration or
D1 export therefore does not freeze the window.

## Reading a table

The default data view loads one page:

```text
loadPage(table, cursor, "next", 200)
  └─ SELECT rowid AS __dbgo_rowid, *
       FROM "table"
      WHERE rowid > ?cursor
      ORDER BY rowid ASC
      LIMIT ?limit
```

`has_more` is a single `SELECT 1 ... WHERE rowid > last LIMIT 1` probe, so the
next/previous buttons stay correct without a `COUNT(*)`.

Keyset pagination breaks when the user sorts or filters, because the result is
no longer ordered by `rowid`. `table_page` therefore uses:

```text
SELECT rowid, * FROM "table"
 WHERE <filter>
 ORDER BY <column> <direction>, rowid <direction>
 LIMIT ? OFFSET ?
```

The GUI picks the loader:

- no filter and no sort → keyset `load_page`;
- filter or sort → offset `load_table_page`.

Rows are converted from SQLite values to tagged JSON:

```text
NULL → { kind: "null" }
INTEGER → { kind: "integer", value }
REAL → { kind: "real", value }
TEXT → { kind: "text", value }
BLOB → { kind: "blob", value: base64, size }
```

BLOBs are never sent as raw bytes to the webview.

Row counts are capped at 1,000,000. If the cap is reached the UI reports a
capped count instead of scanning a huge table.

## Writing

CLI writes and GUI saves share the same low-level helpers:

1. validate column names and values against the live schema,
2. create `_dbgo_audit` if needed,
3. generate a session id (`<millis>-<pid>-<counter>`),
4. run the statements in one transaction,
5. record a `before_json` / `after_json` audit row per change,
6. commit.

`save_changes` runs deletes first, then updates, then inserts. This lets a save
delete a row and reuse its key, or free a unique value before inserting a
replacement. A failed statement rolls the whole save back.

GUI edits are staged in React and only reach the core through `save_changes`.
The core never receives a cell-at-a-time autosave.

## Schema changes

`create_table`, `alter_table`, `create_index`, `drop_index`, `create_view`,
`drop_view`, `drop_table`, `rename_table`, and trigger changes all return a
`SchemaChange` containing the SQL. The GUI shows the SQL preview before the
call; the CLI has `--sql-only` for the same reason.

Schema changes:

- write a numbered SQL file into `migrations/`,
- insert a row into `_dbgo_migrations`,
- refresh `schema.md`,
- record an audit row.

SQLite cannot change a column's type or constraints in place. DBGo does not
pretend otherwise: use `dbgo exec` or a migration file with a table rebuild.

## Migrations

```text
dbgo migrations .   # list applied and pending files
dbgo migrate .      # apply pending files in filename order
```

A migration is a `.sql` file containing plain statements. It must not contain
`BEGIN` / `COMMIT`; DBGo owns the transaction. Applied files are tracked by
name, so renaming an applied migration makes it look pending again.

## Backups and restore

Backups use SQLite's `VACUUM INTO`, which produces a compact consistent copy
without locking the source for the whole file copy.

```text
project/backups/db.sqlite.bak-<millis>
<bare-db-dir>/<file>.bak-<millis>          # single-file mode
```

Restore:

1. validate the snapshot can be opened and queried,
2. copy the current database aside as a safety backup when possible,
3. replace the live file and remove stale `-wal` / `-shm` sidecars,
4. reopen the connection, refresh agent files, and audit the restore.

Backups are manual by design. Normal writes and migrations never create one
implicitly.

## Import and export

Imports are preview-first. The core parses the source, infers types, resolves
mapping, and only then writes. `create_table` builds a `TableDesign` from
inferred columns; existing tables match names case-insensitively unless an
explicit mapping overrides them.

Exports reuse the same query/filter/sort path as the screen, then stream CSV
or JSON. D1 export orders tables by foreign-key dependencies and splits data
at roughly 500 rows or 500 KB per file. See
[import-export.md](import-export.md).

## Live refresh

`useExternalDataSync` polls `PRAGMA data_version`:

- if the value is unchanged, do nothing;
- if it changed and edits are pending, keep the staged rows and show a notice;
- otherwise reload the current table, schema and diagram.

Polling is cheaper and more reliable across editors than watching `-wal` file
changes, and it works when the writer is the `dbgo` CLI.

## Failure model

- Missing file: reported as a readable error before any project files change.
- Invalid `dbgo.json`: the folder is not treated as a project.
- `WITHOUT ROWID` table: browsing fails clearly; query it with SQL instead.
- Read-only query with a write statement: the core rejects it.
- Missing `--yes` on a destructive CLI command: the command refuses to run.
- A failed migration or save: transaction rolls back.
- A failed restore: the original file is not replaced.
- Preview/import parse errors: reported in the dialog, database untouched.

## Invariants

- The database file is never edited by hand; all changes go through SQLite.
- Project paths are stored in `dbgo.json` relative to the project folder.
- Internal tables are prefixed `_dbgo_`; they never appear in normal lists.
- Schema changes create a migration, an audit row, and a fresh `schema.md`.
- A GUI save is one transaction and one audit session.
- A page never loads the whole table.
- The core knows nothing about React, Tauri windows or dialogs.
