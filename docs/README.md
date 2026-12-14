# DBGo documentation

| Document | What it covers |
| --- | --- |
| [architecture.md](architecture.md) | Workspace crates, the Tauri boundary, SQLite pragmas, read/write flows, migrations, backup/restore, live sync and invariants |
| [frontend-architecture.md](frontend-architecture.md) | React composition, screens, feature hooks, state ownership and styling rules |
| [project-format.md](project-format.md) | Project folder, `dbgo.json`, `AGENTS.md` merge markers, `schema.md`, migrations and the internal audit tables |
| [cli.md](cli.md) | Every `dbgo` command, filter expressions, write guards and machine-readable output |
| [import-export.md](import-export.md) | CSV/JSON/JSONL import, type inference, mapping, CSV/JSON export and the D1 bundle |
| [testing.md](testing.md) | Unit tests, frontend tests, build checks and the manual GUI checklist |
| [adr/0001-rust-rusqlite-and-tauri.md](adr/0001-rust-rusqlite-and-tauri.md) | Why the app is Rust + rusqlite wired through Tauri |
| [adr/0002-agent-ready-project-folder.md](adr/0002-agent-ready-project-folder.md) | Why every database becomes a project folder with agent files |
| [adr/0003-keyset-pagination-and-virtual-grid.md](adr/0003-keyset-pagination-and-virtual-grid.md) | Why browsing uses `rowid` keyset pages and a virtualized grid |
| [adr/0004-staged-edits-and-audit.md](adr/0004-staged-edits-and-audit.md) | Why edits are staged, committed once and audited |
| [adr/0005-react-feature-hooks.md](adr/0005-react-feature-hooks.md) | Why the UI is split into feature hooks and one workspace controller |

## The short version

- **Goal:** open local SQLite, browse it fast, and leave an agent-ready trail.
- **Core:** `crates/core` owns SQLite, schema, imports, exports, project files
  and audit. No UI dependency.
- **Shell:** `src-tauri` keeps one `Database` behind a `Mutex` and exposes thin
  async commands.
- **UI:** React feature hooks and `useWorkspaceController`; components do not
  call `api` directly.
- **Browsing:** virtualized grid + `rowid` keyset pages. Filtered/sorted views
  use `LIMIT/OFFSET`.
- **Writes:** staged in the browser, validated in the core, committed in one
  transaction with one audit session.
- **Project:** `dbgo.json` + database + `AGENTS.md` + `schema.md` +
  `migrations/` + `backups/`.

## Screenshots

- [Welcome](screenshots/welcome.png) — create, open, or reopen a database.
- [Data](screenshots/data.png) — filter bar, virtualized grid, pager.
- [Row detail](screenshots/row.png) — a full record with copy and row actions.
- [Structure](screenshots/structure.png) — DDL, columns and storage stats.
- [Designer](screenshots/designer.png) — table design with a live SQL preview.
- [Diagram](screenshots/diagram.png) — tables and foreign-key edges.
- [SQL](screenshots/sql.png) — editor and results in the shared grid.
- [Query plan](screenshots/query-plan.png) — full-scan and index warnings.
- [Cards](screenshots/cards.png) — schema-driven card reader.

## Reading order

1. `architecture.md`
2. `frontend-architecture.md`
3. `project-format.md`
4. `cli.md` and `import-export.md`
5. ADRs for the reasoning behind the big choices.
