# Import and export

## Import

The desktop **Import** dialog and `dbgo import` share one path: parse, preview,
map, infer, then write. Nothing is written until the user confirms or the CLI
runs without `--preview`.

### Formats

| Format | Shape |
| --- | --- |
| CSV | Header row (default) and comma/semicolon/tab/pipe delimiter |
| JSON | One object or an array of objects |
| JSONL | One JSON object per line |

Format is inferred from the file extension when `--format` is omitted.

```bash
dbgo import . people --file people.csv --preview
dbgo import . people --file people.csv
dbgo import . --file people.csv --create-table
dbgo import . people --file people.csv --upsert-key domain
dbgo import . people --file people.csv --map "Full Name=name"
dbgo import . people --file people.csv --no-header --delimiter ';'
dbgo import . people --file rows.jsonl --format jsonl
```

### Preview

The preview shows:

- source column names,
- the suggested target name,
- the inferred SQLite type,
- the first rows,
- the suggested table name,
- the total row count.

`--preview` prints this and exits without writing.

### Type inference

For CSV, empty cells are ignored when deciding the type and become NULL.

| Observed values | Inferred type |
| --- | --- |
| Nothing but empty cells/NULL | `TEXT` |
| `true` / `false` | `BOOLEAN` |
| Canonical integers | `INTEGER` |
| Finite numbers (including decimals) | `REAL` |
| Anything else | `TEXT` |

Rules that matter:

- A numeric-looking column with significant leading zeros is `TEXT`, so
  `00123` survives.
- `+` / `-` signs and `0` are allowed.
- JSON numbers infer `INTEGER` or `REAL`; JSON strings stay `TEXT`.
- Boolean spellings are recognized only for CSV.
- A mixed column becomes `TEXT`.

### Mapping

- With an existing table, source and target names match case-insensitively.
- `--map "Full Name=name"` overrides one source column.
- `--map "Source="` skips that source column.
- Unmatched source columns are ignored and reported.
- `--upsert-key` must name a target column with a PRIMARY KEY or UNIQUE
  constraint.
- Create-table imports cannot use an upsert key.

### Create a table from a file

`--create-table` builds a table from the inferred columns:

- The table name defaults to the sanitized file name.
- Columns are sanitized into valid identifiers.
- Duplicate names get a numeric suffix.
- Primary keys, NOT NULL, UNIQUE and defaults are not inferred; edit the table
  afterwards if you need them.
- The new table gets a numbered migration and an audit row through the normal
  schema path.

### Value conversion

For an existing table, CSV strings are converted to the target column type:

- empty → NULL;
- `INTEGER` → parsed integer;
- `REAL` → parsed float;
- other → the original text.

A parse failure stops the import before writing.

### Write behavior

- One transaction and one audit session.
- No backup is created automatically.
- A failed row rolls back the whole import.
- The import result reports the row count, ignored columns, and whether a table
  was created.

## Export

### Table export

```bash
dbgo export . companies --format csv --output companies.csv
dbgo export . companies --format json --where '{"column":"id","op":"gte","value":1}'
dbgo export . companies --format csv --sort name:asc --output companies.csv
```

The export uses the same filter and sort specs as the data screen.

### Query export

```bash
dbgo export . --query "select * from companies order by id" --format json --output companies.json
```

The query must be read-only. The GUI's **Export** in the SQL tab uses this
path and does not apply the visible Max rows limit.

### Output rules

- Omitting `--output` writes data to stdout and the row count to stderr.
- CSV has a header row and escapes quotes/commas/newlines.
- JSON is one array of objects.
- BLOBs are base64-encoded in JSON and rendered as hex/base64 text in CSV.
- NULL stays NULL/empty according to the format.
- Exports are read-only and never create a backup.

## Cloudflare D1 export

```bash
dbgo d1 export . --output ./d1 --name my-db
dbgo d1 export . --output ./d1 --name my-db --force
```

The GUI has the same flow behind **D1 Export**.

### Bundle

```text
d1/
├── schema.sql        # tables, indexes, views, triggers
├── data-0001.sql     # batched INSERT statements
├── data-0002.sql
├── wrangler.toml     # D1 binding template
├── manifest.json     # tables, row counts, warnings
└── README.md         # Wrangler commands
```

### Behavior

- Internal `_dbgo_*` and `sqlite_*` objects are excluded.
- Tables are ordered by foreign-key dependencies.
- A foreign-key cycle falls back to alphabetical order and is reported.
- Data files rotate at roughly 500 rows or 500 KB.
- TEXT is SQL-escaped; BLOBs use `X'...'` hex literals; NULL is preserved.
- Virtual tables and their shadow tables are skipped with a warning.
- `wrangler.toml` contains a placeholder `database_id` for you to fill in.
- `--force` overwrites a non-empty output directory.
- No deployment: follow the generated README or run Wrangler yourself.

### Limits

- One-way export; there is no D1 import.
- D1-specific SQL differences are not rewritten beyond literal escaping.
- Triggers and views that reference skipped virtual tables are reported.
- Very large databases produce more data files, not one huge file.

## Safety summary

| Action | Transaction | Audit | Backup |
| --- | --- | --- | --- |
| Import | yes | one session | no |
| CSV/JSON export | read-only | no | no |
| D1 export | read-only | no | no |
| GUI save | yes | one session | no |
| Schema change | yes | yes | no |
| Migration apply | per file | per file | no |
| Restore | validated copy | yes | safety copy when possible |
