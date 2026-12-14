# Testing

## Fast checks

```bash
cargo test -p db-go-core
cargo clippy --workspace --all-targets -- -D warnings
pnpm test
pnpm build
```

The core suite runs without a window. It covers:

- opening and adopting a database;
- keyset and offset pages, filters and sorts;
- table creation, alter-table SQL, indexes and views;
- import parsing, type inference, mapping and upsert;
- export and D1 file generation;
- migrations, audit sessions, backup and restore;
- agent-file merging and schema.md generation.

The frontend suite runs in jsdom with Vitest. It covers:

- table page loading and request-id guarding;
- navigation and row selection;
- pending edit normalization and clipboard parsing;
- card templates and layout persistence;
- SQL draft handling.

## Build checks

```bash
pnpm build                         # TypeScript + Vite
./build.sh                         # embedded standalone binary
pnpm tauri:build --no-bundle       # Tauri release binary
```

`build.sh` refuses to install a binary without embedded frontend assets, which
is the usual cause of a window that asks for `http://localhost:1420`.

## Manual GUI checklist

Use `samples/companies.db` or generate a fresh one:

```bash
python3 scripts/make_sample.py
./build.sh
./target/release/db-go samples/companies.db
```

### Welcome and open

- [ ] The welcome screen lists recent databases.
- [ ] A missing recent file is marked **missing** and cannot open.
- [ ] **Open database** opens a file picker and the selected file loads.
- [ ] **Create database** creates a folder with the project files.
- [ ] Reopening a recent entry goes straight to the data view.

### Data grid

- [ ] The first page loads 200 rows without a long freeze.
- [ ] Next / previous move by `rowid` and the footer shows the range.
- [ ] Clicking a header cycles ascending → descending → unsorted.
- [ ] Filtering by `contains` and a comparison updates the rows.
- [ ] Clicking a row opens the detail panel.
- [ ] Copy JSON / Copy CSV copy the selected row.
- [ ] A foreign-key value in the detail panel opens the referenced table.
- [ ] The grid stays smooth while scrolling a 10k-row table.

### Editing

- [ ] Double-click a cell and press `Enter` to stage an edit.
- [ ] `Tab` stages and moves; `Esc` cancels.
- [ ] Typing `<NULL>` sets a nullable cell to NULL.
- [ ] Multiple rows can be selected with checkboxes and `Shift`.
- [ ] `Ctrl/Cmd+C` and `Ctrl/Cmd+V` round-trip a TSV block.
- [ ] The save bar counts new, edited, and deleted rows.
- [ ] **Save changes** writes in one transaction and clears the accents.
- [ ] **Discard** leaves the database untouched.
- [ ] Switching tables while edits are pending is blocked with a notice.
- [ ] A CLI write during pending edits keeps the staged rows and shows a notice.

### Structure and schema

- [ ] Structure shows DDL, columns, indexes, and foreign keys.
- [ ] Storage stats show rows, table size, and index size.
- [ ] **Alter table** previews the SQL and applies one migration.
- [ ] Dropping a column asks for confirmation.
- [ ] Creating an index updates the list and the diagram.
- [ ] `schema.md` and `migrations/` update after a schema change.

### Designer

- [ ] **New table** opens with an `id` row.
- [ ] Adding a column updates the SQL preview.
- [ ] Primary key / NOT NULL / UNIQUE toggles update the preview.
- [ ] A foreign key can point at another table and optionally index the key.
- [ ] **Create table** creates the table and a numbered migration.
- [ ] Invalid names show an inline error and do not write.

### Diagram and Cards

- [ ] Diagram shows every table and foreign-key edge.
- [ ] Search highlights a table.
- [ ] Dragging a table persists its position after reopening the database.
- [ ] Auto layout re-runs Dagre.
- [ ] Double-clicking a table opens its rows.
- [ ] Cards loads a page, search filters it, and sorting works.
- [ ] Design changes the layout and fields and persists them.
- [ ] Opening a card shows the full record; Back returns to the grid.
- [ ] The card view never edits data.

### SQL

- [ ] The editor is prefilled with a `SELECT`.
- [ ] Autocomplete suggests table and column names.
- [ ] `Ctrl/Cmd+Enter` runs the current statement.
- [ ] Results render in the shared grid and respect Max rows.
- [ ] **Explain** shows the plan without running the query.
- [ ] A full scan is highlighted; an indexed lookup is marked as such.
- [ ] **Export** writes CSV/JSON for the current query.
- [ ] A write statement is rejected as read-only.

### Import and export

- [ ] Import preview shows columns, types, and rows.
- [ ] Column mapping and `Source=` skip behave as expected.
- [ ] Create-table import infers a sensible schema.
- [ ] Empty CSV cells become NULL.
- [ ] A leading-zero column such as `00123` stays TEXT.
- [ ] Export includes the active filter and sort.
- [ ] D1 export writes `schema.sql`, `data-*.sql`, `wrangler.toml`,
  `manifest.json`, and `README.md`.
- [ ] Internal `_dbgo_*` objects are absent from the D1 bundle.

### Backups, migrations, sync

- [ ] **Take backup** writes a timestamped file into `backups/`.
- [ ] Restore validates the snapshot and reopens the database.
- [ ] A stale `-wal` / `-shm` sidecar does not survive a restore.
- [ ] `dbgo migrate .` applies a pending file once.
- [ ] Re-running `dbgo migrations .` shows it as applied.
- [ ] A CLI write refreshes the open table, schema, and diagram.
- [ ] `dbgo sessions .` lists the write sessions.

## Screenshot capture

The screenshots in `docs/screenshots/` were captured from the release build
with the sample database. On X11:

```bash
GDK_BACKEND=x11 WEBKIT_DISABLE_COMPOSITING_MODE=1 \
  ./target/release/db-go samples/companies.db
```

For a clean set, capture at the window's client size (1400×900) and keep the
same sample data.

## Linux packaging check

```bash
./build.sh
./install.sh
```

- [ ] The app appears in the application menu with the green icon.
- [ ] The dock icon is green (no old scalable icon).
- [ ] Launching from the menu opens the app.
- [ ] Opening a `.db` file from the file manager works through the desktop
  entry.
- [ ] `./install.sh --uninstall` removes the binary, desktop entry, icons, and
  CLI link.
