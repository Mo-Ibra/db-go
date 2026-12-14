# Project format

A DBGo project is an ordinary folder with a SQLite file and plain-text files
that make the folder useful to both humans and coding agents. DBGo does not
publish a proprietary archive.

## Folder

```text
database/
├── db.sqlite
├── dbgo.json
├── AGENTS.md
├── schema.md
├── migrations/
│   ├── 0001_alter_companies.sql
│   └── ...
└── backups/
    ├── db.sqlite.bak-1794321707311
    └── ...
```

The database filename is not hard-coded. It is whatever `dbgo.json` says, so a
project can keep `app.db`, `companies.sqlite`, or `db.sqlite`.

## `dbgo.json`

```json
{
  "name": "database",
  "database": "db.sqlite",
  "version": 1,
  "created_at": 1794321707
}
```

| Field | Meaning |
| --- | --- |
| `name` | Display name, usually the folder name |
| `database` | Database filename relative to the project folder |
| `version` | Project format version; currently `1` |
| `created_at` | Unix seconds when the project was created |

Rules:

- `database` is relative and may not escape the folder.
- Opening a folder reads `dbgo.json`; a `dbgo.json` that points at another file
  is rejected rather than guessed.
- Opening a bare database file creates `dbgo.json` beside it if none exists.
- A bare file opener never overwrites an existing `dbgo.json`.

## `AGENTS.md`

The generated guide lists the project's CLI commands and rules for agents:

- discover the schema with `dbgo graph`, `dbgo schema`, `dbgo tables`;
- read with `dbgo page` and `dbgo query`;
- write with `dbgo insert`, `dbgo upsert`, `dbgo update`, `dbgo delete`;
- take manual backups and prefer migrations for schema changes.

DBGo merges instead of overwriting when the file already exists:

```markdown
<!-- dbgo:agent-guide:start -->
...generated guide...
<!-- dbgo:agent-guide:end -->
```

Content outside the markers is preserved. On the next refresh DBGo replaces
only the marked section. A file that looks entirely generated is replaced.

## `schema.md`

Generated from the live schema:

- one section per table,
- column name, declared type, and constraints,
- foreign keys,
- indexes.

It uses the same marker scheme:

```markdown
<!-- dbgo:schema:start -->
...generated schema...
<!-- dbgo:schema:end -->
```

`schema.md` is a snapshot, not the source of truth. If the database is changed
outside DBGo, refresh it with `dbgo agent-guide .` or any schema change.

## Migrations

Schema changes write plain SQL files:

```text
migrations/0001_alter_companies.sql
migrations/0002_create_index_companies_city.sql
```

A file starts with a comment naming the action and may then contain one or
more statements:

```sql
-- alter table companies
ALTER TABLE "companies" RENAME COLUMN "city" TO "location";
```

Rules:

- Files are applied in filename order.
- A migration must not contain `BEGIN` / `COMMIT`; DBGo wraps the file in a
  transaction.
- Applied files are tracked by name in `_dbgo_migrations`.
- Renaming an applied file makes it look pending again.
- A failed file rolls back and stays pending.
- `dbgo migrate .` is the only command that applies files.

### `_dbgo_migrations`

```sql
CREATE TABLE _dbgo_migrations (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  sql TEXT NOT NULL,
  applied_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The table is internal, hidden from normal table lists, and excluded from D1
exports.

## Backups

Backups are SQLite copies produced with `VACUUM INTO`:

```text
project/backups/db.sqlite.bak-<millis>
<bare-db-dir>/<filename>.bak-<millis>
```

They are listed newest first. A restore validates the candidate, copies the
current database aside when possible, replaces the live file, removes stale
`-wal` / `-shm` sidecars, and records the restore in `_dbgo_audit`.

No automatic backup is taken for a normal write, import, or schema change.

## Audit table

Every write and schema change records one row per affected record:

```sql
CREATE TABLE _dbgo_audit (
  id INTEGER PRIMARY KEY,
  session_id TEXT NOT NULL,
  table_name TEXT NOT NULL,
  rowid INTEGER,
  action TEXT NOT NULL,
  before_json TEXT,
  after_json TEXT,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_dbgo_audit_session ON _dbgo_audit(session_id);
```

`session_id` groups one command or one GUI save. `before_json` and `after_json`
contain the row as JSON, or are NULL for inserts/deletes.

`dbgo sessions .` groups audit rows by session.

The audit table is also internal and excluded from D1 exports.

## Single-file mode

`dbgo init ./app.db --single-file` creates just the SQLite file. DBGo can still
use it, and opening it later in the app adopts the folder and creates the
project files. In single-file mode:

- backups sit next to the database;
- `dbgo agent-guide ./app.db` still creates the project files;
- `dbgo` commands that take `.` require a project folder.

## Adopting an existing file

When a bare database is opened:

1. `dbgo.json` is created if needed.
2. `migrations/` and `backups/` are created.
3. Existing `_dbgo_migrations` rows are materialized as `.sql` files when the
   files are missing.
4. `AGENTS.md` and `schema.md` are merged with the generated sections.
5. Existing user content outside the markers is preserved.

The database itself is opened read-write but not restructured.

## What is excluded

Internal objects are prefixed `_dbgo_`:

- `_dbgo_migrations`
- `_dbgo_audit`

They are skipped by the D1 exporter and hidden from the normal table list.
SQLite internal `sqlite_*` objects are also excluded.
