<p align="center">
  <img src="public/dbgo-logo.png" width="96" alt="DBGo logo" />
</p>

<h1 align="center">DBGo</h1>

<p align="center"><strong>A fast, local-first SQL workbench.</strong></p>

<p align="center">
  Open a SQLite database, browse tables without loading them into memory,
  write SQL, edit rows in one explicit save, and keep the whole project
  agent-ready with migrations, backups, and a generated schema snapshot.
</p>

<p align="center">
  <img src="docs/screenshots/data.png" alt="DBGo browsing a SQLite table" width="100%" />
</p>

DBGo is a native desktop app for the databases already on your disk. There is
no server, no account, and no cloud step: the database file, its project
folder, and every backup stay local.

## Why DBGo

- **Built for real SQLite files.** Open a bare `.db` and DBGo adopts its folder
  into a project with `AGENTS.md`, `schema.md`, migrations, and backups.
- **Fast on large tables.** A virtualized grid and `rowid` keyset pagination
  keep browsing independent of table size.
- **One explicit save.** Cell edits are staged, highlighted, and committed in a
  single transaction with one audit session.
- **Schema work is visible.** The table designer, alter-table dialog, migration
  list, and SQL preview show the DDL before it runs.
- **Local-first for agents and scripts.** Every GUI action has a `dbgo` CLI
  equivalent with human, JSON, and JSONL output.

## Screens

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/welcome.png" alt="DBGo welcome screen" />
      <br />
      <sub><strong>Welcome</strong> — create a project, open a file, or reopen a recent database.</sub>
    </td>
    <td width="50%">
      <img src="docs/screenshots/cards.png" alt="DBGo card explorer" />
      <br />
      <sub><strong>Cards</strong> — a schema-driven card view for reading a table.</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/row.png" alt="DBGo row detail panel" />
      <br />
      <sub><strong>Data</strong> — filter, sort, select rows, and inspect a full record.</sub>
    </td>
    <td width="50%">
      <img src="docs/screenshots/structure.png" alt="DBGo table structure" />
      <br />
      <sub><strong>Structure</strong> — DDL, columns, indexes, foreign keys, and storage stats.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/diagram.png" alt="DBGo schema diagram" width="100%" />
  <br />
  <sub><strong>Diagram</strong> — every table and foreign-key edge, with search and drag positions.</sub>
</p>

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/sql.png" alt="DBGo SQL editor and results" />
      <br />
      <sub><strong>SQL</strong> — schema-aware autocomplete and read-only results in the same grid.</sub>
    </td>
    <td width="50%">
      <img src="docs/screenshots/query-plan.png" alt="DBGo query plan" />
      <br />
      <sub><strong>Explain</strong> — SQLite's plan with full-scan and index warnings.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/designer.png" alt="DBGo table designer" width="100%" />
  <br />
  <sub><strong>Designer</strong> — types, keys, defaults, foreign keys, and a live SQL preview.</sub>
</p>

## Features

- Tauri 2 native desktop window; no browser app and no local server.
- Rust core over SQLite with WAL, memory-mapped I/O, and a 5 s busy timeout.
- Create a project: `db.sqlite`, `AGENTS.md`, `schema.md`, `dbgo.json`,
  `migrations/`, and `backups/`.
- Open an existing SQLite file; DBGo creates the agent files beside it and
  preserves any `AGENTS.md` or `schema.md` content you already have.
- Recent databases on the welcome screen, with missing-file detection.
- Virtualized data grid with keyset pagination, click-to-sort columns, and
  AND/OR/NOT filter expressions.
- Row detail panel with copy JSON/CSV, foreign-key links, and row actions.
- Staged inserts, updates, and deletes with one explicit **Save changes**.
- Inline cell editing, multi-row selection, TSV copy/paste, and pending-row
  highlighting.
- Visual table designer and alter-table dialog with a live SQL preview.
- Structure inspector: DDL, columns, indexes, foreign keys, views, triggers,
  and per-index storage sizes.
- Interactive ERD: foreign-key edges, Dagre auto-layout, search, and persisted
  node positions per database.
- Schema-driven **Cards** view with five layouts, design mode, search, sort,
  pagination, and a full-page record view.
- SQL editor (CodeMirror 6) with schema-aware autocomplete, query history,
  query plan, and CSV/JSON export.
- CSV/JSON/JSONL import with preview, column mapping, type inference, and
  create-table-from-file.
- Cloudflare D1 export bundle from the GUI or CLI.
- Manual backups, restore with validation, and numbered migrations.
- Live refresh when the CLI or another process changes the open database.
- `dbgo` CLI with human, JSON, and JSONL output plus `dbgo init`.
- Tailwind CSS v4 UI with Inter and a dark, compact layout.

## Requirements

- Rust 1.85+ (tested with 1.99)
- Node.js 20+ and pnpm
- Linux: `webkit2gtk-4.1`, `gtk+-3.0`, `libsoup-3.0`,
  `javascriptcoregtk-4.1`

On Ubuntu/Debian-ish systems:

```sh
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev libsoup-3.0-dev \
  libjavascriptcoregtk-4.1-dev build-essential curl file
```

## Run

```bash
pnpm install
pnpm tauri:dev
```

Build the standalone binary (embedded frontend, no dev server):

```bash
./build.sh           # target/release/db-go
./build.sh --debug   # target/debug/db-go
```

`cargo build` alone is not enough for a standalone app: the GUI must be built
with the `custom-protocol` feature so the frontend is embedded. Use `build.sh`
or `pnpm tauri:build --no-bundle`.

Open a database directly from the command line:

```bash
./target/release/db-go samples/companies.db
```

Build a release bundle:

```bash
pnpm tauri:build
```

## Install on Linux

```bash
./build.sh
./install.sh
```

This installs the binary to `~/.local/lib/db-go/db-go` (symlinked as
`~/.local/bin/db-go`), copies the green icon set into the hicolor theme, and
adds `~/.local/share/applications/db-go.desktop`. The desktop entry uses
`StartupWMClass=db-go`, so the window groups correctly in the dock.

Use `PREFIX=/usr/local ./install.sh` for a system-wide install, or
`./install.sh --uninstall` to remove it. Reinstalling replaces the scalable
icon as well, so an older icon in `hicolor/scalable/apps/` cannot win the
lookup.

## Quick start

1. **Create** a project with **Create database**, or **Open database** and pick
   a `.db` / `.sqlite` file.
2. Pick a table in the sidebar. DBGo loads the first 200 rows.
3. Sort by clicking a column header, or filter from the filter bar.
4. Click a row to open the detail panel.
5. Double-click a cell to edit it. Pending rows get an accent edge.
6. Press **Save changes** to commit everything in one transaction.
7. Use **Structure** for DDL and indexes, **Diagram** for relationships, and
   **SQL** for ad-hoc queries.

The sample database is generated with:

```bash
python3 scripts/make_sample.py
```

It contains 10,000 companies and 30,000 links, with NULLs, integers, reals,
text, BLOBs, and a table larger than one page.

## Projects

A DBGo project is a normal folder:

```text
database/
├── db.sqlite
├── AGENTS.md        # instructions for coding agents
├── schema.md        # generated schema snapshot
├── dbgo.json        # project config
├── migrations/      # numbered DDL, ready for D1
└── backups/         # timestamped snapshots
```

Opening a bare SQLite file creates the same files beside it and preserves
existing `AGENTS.md` / `schema.md` content by appending a marked section.
Existing migration records are materialized into `migrations/` when the files
are missing.

There is no hidden global library: the folder is the project. See
[docs/project-format.md](docs/project-format.md) for the exact file formats and
internal tables.

## CLI

Install the `dbgo` command:

```bash
cargo install --path crates/cli
```

For a fast development loop, run it from the workspace instead:

```bash
cargo run -p db-go-cli -- tables ./samples/companies.db
```

Common commands:

```bash
dbgo init ./database              # project folder
dbgo init ./app.db --single-file  # bare SQLite file

dbgo tables  ./samples/companies.db
dbgo schema  ./samples/companies.db companies
dbgo page    ./samples/companies.db companies --limit 50 --cursor 201
dbgo query   ./samples/companies.db "select id, name, city from companies limit 20"
dbgo explain ./samples/companies.db "select * from companies where domain = 'acme.test'"

dbgo index create . companies --name idx_companies_city --columns city
dbgo alter-table . companies --rename-column city=location
dbgo migrations .
dbgo migrate .

dbgo backup .
dbgo backups .
dbgo restore . --latest --yes

dbgo import . people --file people.csv --preview
dbgo export . companies --format csv --output companies.csv
dbgo d1 export . --output ./d1 --name my-db
```

Machine-readable output:

```bash
dbgo --json  tables ./samples/companies.db
dbgo --jsonl query  ./samples/companies.db "select * from companies limit 100"
```

The full command reference, filter expression format, write guards, and D1
bundle behavior live in [docs/cli.md](docs/cli.md).

## Editing data in the app

Row edits are **staged**, not written cell by cell. The grid highlights pending
rows and the **Save changes** bar shows how many rows are new, edited, or
deleted.

- **+ Row** opens the row editor and adds a pending insert.
- **Double-click a cell** (or press `Enter` / `F2`) to edit inline.
  - `Enter` stages the cell, `Tab` stages and moves, `Esc` cancels.
  - Type `<NULL>` to set a nullable cell to NULL.
- The row detail panel has **Edit row** and **Delete row** actions.
- Use row checkboxes to select multiple rows; `Shift` extends the range.
- **Copy TSV** copies selected rows with a header row. `Ctrl/Cmd+C` works from
  the grid, and `Ctrl/Cmd+V` pastes TSV blocks starting at the active cell.
- **Delete** stages selected rows for deletion; **Clear** only clears selection.
- **Save changes** commits every staged change in one transaction, with one
  audit session. It does not create a backup automatically.
- **Discard** throws away all staged changes without touching the database.

Navigation is blocked while changes are pending: switching tables, filtering,
sorting, paging, refreshing, opening another database, and creating a table
wait until you save or discard. If the CLI writes while edits are staged, DBGo
keeps your changes and shows a notice.

The GUI SQL editor remains **read-only**. Use the staging grid or the CLI for
arbitrary SQL writes.

## Schema changes

The **Structure** tab shows the table DDL, columns, indexes, foreign keys, and
storage stats, and lets you create or drop indexes. **Alter table** stages
add/rename/drop column operations with a live SQL preview, then applies them as
one migration.

```bash
dbgo alter-table . companies --add-column '{"name":"country","type_name":"TEXT","primary_key":false,"not_null":false,"unique":false,"default_value":null,"references":null}'
dbgo alter-table . companies --rename-column city=location
dbgo alter-table . companies --drop-column legacy_id --yes
dbgo alter-table . companies --file alter.json --sql-only
```

- Dropping a column requires `--yes`.
- Added `NOT NULL` columns need a default.
- Added columns cannot be primary keys or `UNIQUE`; create a unique index
  instead.
- A column used by an index must have its index dropped first.
- `--sql-only` validates and prints the SQL without touching the database.

Every schema change writes a numbered file into `migrations/` and records it in
the hidden `_dbgo_migrations` table. Apply files added by hand or by another
tool with:

```bash
dbgo migrations .   # applied and pending files
dbgo migrate .      # apply pending files in filename order
```

Each applied migration gets an audit session. Do not edit a migration that is
already recorded as applied. Migrations should contain plain SQL statements,
not `BEGIN` / `COMMIT`.

## Backups and restore

Backups are **manual**. DBGo never creates one automatically for normal data or
schema changes.

```bash
dbgo backup .                               # take a snapshot now
dbgo backups .                              # list snapshots, newest first
dbgo restore . --latest --yes               # restore the newest snapshot
dbgo restore . --backup <path> --yes        # restore one snapshot
```

- The app's **Backups** dialog has a **Take backup** button.
- A restore validates the snapshot before applying it.
- Take a backup before restoring if you need to undo the restore.
- The restore itself is recorded in `_dbgo_audit`.
- Backups live in `backups/` for project folders, next to the file for
  single-file databases.

## Sort, filter, inspect

- Click a column header to cycle ascending → descending → unsorted.
- Use the filter bar for `contains`, comparisons, or null checks.
- Click any row to open the detail panel, copy it as JSON or CSV, or edit/delete
  it as a pending change.
- Pending rows carry an accent edge until you **Save changes** or **Discard**.

Keyset pagination (`rowid`) is used for the unfiltered view. Filtered or sorted
views fall back to `LIMIT/OFFSET`, because the order is no longer `rowid`.
Row counts are capped at 1,000,000 so a count never blocks the UI.

## Diagram

Switch to the **Diagram** tab to see every table and its foreign-key
relationships.

- Columns show `PK` / `FK` badges and types.
- Drag tables to rearrange; positions persist per database.
- **Auto layout** re-runs Dagre; **Fit view** zooms to the whole schema.
- Search highlights matching tables.
- Double-click a table to open its rows.
- **New table** opens the designer; **Edit table** opens alter-table.

## Cards

The **Cards** tab turns a table into readable records. Five layouts are
available; **Design** opens the layout picker, card fields, and detail groups.
Card templates are stored locally per database. This view is read-only.

## Import and export

The header **Import** button opens a preview-first importer:

- CSV, JSON, or JSONL.
- CSV headers/no headers and comma, semicolon, tab, or pipe delimiters.
- Preview columns, inferred types, and the first rows before writing.
- Import into an existing table with column mapping, or create a new table from
  the file using inferred types.
- Optional upsert key for existing tables.

Export the current table view with its active filter and sort, or export a SQL
query:

```bash
dbgo export . companies --format csv --output companies.csv
dbgo export . --query "select * from companies order by id" --format json --output companies.json
```

**D1 Export** generates a Cloudflare D1 bundle (`schema.sql`, batched
`data-*.sql`, `wrangler.toml`, `manifest.json`, and a README). It is a one-way
export; DBGo does not deploy it for you.

See [docs/import-export.md](docs/import-export.md) for inference rules,
mapping behavior, and D1 ordering.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Open database | `Ctrl/Cmd+O` |
| Run current SQL | `Ctrl/Cmd+Enter` |
| Copy selected rows as TSV | `Ctrl/Cmd+C` |
| Paste TSV block | `Ctrl/Cmd+V` |
| Edit a cell | `Enter` / `F2` |
| Stage and move | `Tab` |
| Cancel cell edit | `Esc` |
| Close dialog | `Esc` |
| Previous / next card record | `←` / `→` |

## How it works

- **Core:** `crates/core` owns SQLite access, schema management, import/export,
  project files, and the CLI-facing API. It has no UI dependency.
- **Desktop shell:** `src-tauri` stores one `Database` behind a `Mutex` and
  exposes thin async Tauri commands over the core.
- **Frontend:** React 19 with feature hooks and a shared workspace context.
  Presentational components never call `api` directly.
- **Grid:** TanStack Virtual renders only visible rows; pages are loaded by
  `rowid` cursor or offset when filtered/sorted.
- **Writes:** the core validates values, stages nothing on its own, and commits
  GUI saves in one transaction. Every write records before/after JSON in
  `_dbgo_audit`.
- **Live refresh:** the app polls `PRAGMA data_version`; an external write
  refreshes the open table, schema, and diagram unless edits are pending.

The full architecture is in [docs/architecture.md](docs/architecture.md) and
[docs/frontend-architecture.md](docs/frontend-architecture.md).

## Project layout

```text
db-go/
├── crates/
│   ├── core/       SQLite engine, schema, import/export, project files
│   └── cli/        the dbgo command-line interface
├── src-tauri/      Tauri commands and app state
├── src/            React UI (Vite): app, screens, features, components, lib
├── docs/           guides, screenshots, and ADRs
├── samples/        generated companies.db + links
├── scripts/        make_sample.py
├── build.sh        frontend + embedded binary
└── install.sh      Linux menu, icons, and desktop entry
```

## Verification

```bash
cargo test -p db-go-core
cargo clippy --workspace --all-targets -- -D warnings
pnpm test
pnpm build
pnpm tauri:build --no-bundle
```

See [docs/testing.md](docs/testing.md) for the manual GUI checklist.

## Limitations

- SQLite only; Postgres and MySQL drivers are planned.
- The GUI SQL editor is read-only; use `dbgo exec` for arbitrary writes.
- Cell edits are staged per table; switching tables while edits are pending is
  blocked until save or discard.
- No automatic backups. A restore validates the snapshot but does not create a
  safety backup unless you do it yourself.
- Row counts are capped at 1,000,000.
- D1 export is one-way; deployment stays in Wrangler.
- Linux desktop first. The Rust core and CLI are portable, but the packaging
  and install scripts target Linux.

## Credits

- [Tauri](https://tauri.app/) for the native shell.
- [rusqlite](https://github.com/rusqlite/rusqlite) for SQLite access.
- [CodeMirror](https://codemirror.net/) and
  [React Flow](https://reactflow.dev/) for the editor and diagram.
- [Lucide](https://lucide.dev/) for icons.
- Inter is licensed under the SIL Open Font License.

## License

MIT
