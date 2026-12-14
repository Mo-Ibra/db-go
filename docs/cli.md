# `dbgo` CLI

The CLI uses the same core as the desktop app. Every command accepts a project
folder (`dbgo ... .`) or a database path.

```bash
cargo install --path crates/cli
# or, from the workspace:
cargo run -p db-go-cli -- tables ./samples/companies.db
```

Global output flags:

| Flag | Output |
| --- | --- |
| *(none)* | Human-readable text |
| `--json` | One JSON document |
| `--jsonl` | One JSON object per line |

`--json` and `--jsonl` conflict. Commands that print a single value still
respect the selected format.

## Create and open

```bash
dbgo init ./database              # project folder + db.sqlite
dbgo init ./database --force      # replace it, keep a timestamped backup
dbgo init ./app.db --single-file  # bare SQLite file
dbgo agent-guide ./path/to/file.db
dbgo agent-guide .
```

`init` creates `dbgo.json`, `AGENTS.md`, `schema.md`, `migrations/`, and
`backups/`. `agent-guide` adopts an existing database or refreshes the two
generated documents.

## Read

```bash
dbgo tables  ./database
dbgo schema  ./database companies
dbgo count   ./database companies --cap 1000000
dbgo page    ./database companies --limit 50 --cursor 201
dbgo page    ./database companies --limit 50 --direction prev --cursor 250
dbgo query   ./database "select id, name, city from companies limit 20"
dbgo explain ./database "select * from companies where domain = 'acme.test'"
dbgo graph   ./database --json
dbgo stats   ./database
```

- `count` stops at `--cap` and reports a capped/estimated count.
- `page` is keyset paginated on `rowid`; `--cursor` is a rowid.
- `query` is read-only and accepts one statement.
- `explain` does not run the statement.
- `graph` returns tables, columns, and relationships for the diagram and for
  agents.

## Write rows

```bash
dbgo insert . companies --file rows.jsonl
dbgo upsert . companies --key domain --file rows.jsonl
dbgo update . companies --where '{"column":"id","op":"eq","value":1}' --set '{"city":"Berlin"}' --yes
dbgo delete . companies --where '{"column":"id","op":"eq","value":1}' --yes
dbgo sessions .
```

- `rows.jsonl` contains one JSON object per line.
- `upsert` requires a `UNIQUE` or primary-key constraint on the key column.
- `update` and `delete` require `--yes`.
- Primary-key columns cannot be updated.
- Every command is one transaction and one audit session.
- No backup is created automatically.

### Filters

`--where` accepts the original single condition:

```json
{ "column": "id", "op": "gte", "value": 2 }
```

or an AND/OR/NOT tree:

```json
{
  "type": "and",
  "filters": [
    { "type": "condition", "column": "id", "op": "gte", "value": "2" },
    {
      "type": "or",
      "filters": [
        { "type": "condition", "column": "city", "op": "eq", "value": "Berlin" },
        { "type": "condition", "column": "city", "op": "eq", "value": "Paris" }
      ]
    }
  ]
}
```

```bash
dbgo update . companies \
  --where '{"type":"not","filter":{"type":"condition","column":"id","op":"eq","value":1}}' \
  --set '{"city":"Unknown"}' \
  --yes
```

Node types: `condition`, `and`, `or`, `not`. Operators: `contains`, `eq`,
`neq`, `gt`, `gte`, `lt`, `lte`, `is_null`, `not_null`. Values may be strings,
numbers, or booleans. For arbitrary SQL expressions, use `dbgo exec`.

## Schema

```bash
dbgo create-table . --file table.json
dbgo alter-table . companies --add-column '{"name":"country","type_name":"TEXT","primary_key":false,"not_null":false,"unique":false,"default_value":null,"references":null}'
dbgo alter-table . companies --rename-column city=location
dbgo alter-table . companies --drop-column legacy_id --yes
dbgo alter-table . companies --file alter.json --sql-only

dbgo drop-table . legacy_companies --yes
dbgo rename-table . companies organizations

dbgo index create . companies --name idx_companies_city --columns city
dbgo index create . companies --name idx_companies_domain --columns domain --unique
dbgo index list . companies
dbgo index drop . companies idx_companies_city --yes

dbgo view create . active_companies --sql "select * from companies where active = 1"
dbgo view create . active_companies --file view.sql
dbgo view list .
dbgo view drop . active_companies --yes
```

- A `ColumnDesign` is a JSON object with `name`, `type_name`, `primary_key`,
  `not_null`, `unique`, `default_value`, and `references`.
- `alter-table --file` accepts `{"operations":[...]}` or a JSON array.
- `--sql-only` validates and prints the SQL without writing.
- Added columns cannot be primary keys or `UNIQUE`.
- Added `NOT NULL` columns need a default.
- Dropping a column requires `--yes`.
- Column type/constraint changes are not a dedicated command; use `exec` or a
  migration with a table rebuild.

Every applied schema change writes a numbered migration file and refreshes
`schema.md`.

## Triggers and maintenance

```bash
dbgo trigger create . audit_companies --sql "create trigger audit_companies after update on companies begin select 1; end"
dbgo trigger create . audit_companies --file trigger.sql
dbgo trigger list . companies
dbgo trigger drop . audit_companies --yes

dbgo vacuum .
dbgo analyze .
dbgo pragma . user_version
dbgo pragma . user_version=3 --yes
```

`vacuum`, `analyze`, and write PRAGMAs are audited but do not create migration
files. `drop-table` and `trigger drop` require `--yes`.

## Migrations

```bash
dbgo migrations .   # applied and pending files
dbgo migrate .      # apply pending files in filename order
```

Migration files contain plain SQL, not `BEGIN` / `COMMIT`. Each applied file
gets an audit session. Do not edit a file after it has been applied.

## Backups and restore

```bash
dbgo backup .
dbgo backups .
dbgo restore . --latest --yes
dbgo restore . --backup backups/db.sqlite.bak-1794310717376 --yes
```

`restore` validates the snapshot first. If it can, it copies the current
database aside as a safety backup before replacing it. Take an extra backup
when the restore itself might need to be undone.

## Execute arbitrary SQL

`exec` is read-only unless writes are explicitly allowed.

```bash
dbgo exec . "select * from companies limit 20"

dbgo exec . "update employees set salary = salary + 1" --write --yes
dbgo exec . "insert into archive select * from employees" --write --yes
dbgo exec . --file script.sql --write --yes

dbgo exec . "update companies set city = 'Berlin' returning id, city" \
  --write --yes --returning

dbgo exec . "vacuum" --write --yes --no-transaction
dbgo exec . "attach database 'other.db' as other; insert into archive select * from other.t;" \
  --write --yes --no-transaction
```

- Normal writes run in one transaction.
- `--no-transaction` is for `VACUUM`, `ATTACH`, write PRAGMAs, or scripts with
  their own `BEGIN` / `COMMIT`.
- `--returning` executes one statement and returns rows.
- Without `--returning`, multi-statement writes report the total affected rows.
- Writes get one audit session and no automatic backup.
- `--limit` caps returned rows.

## Import and export

```bash
dbgo import . people --file people.csv --preview
dbgo import . people --file people.csv
dbgo import . --file people.csv --create-table
dbgo import . people --file people.csv --upsert-key domain
dbgo import . people --file people.csv --map "Full Name=name"
dbgo import . people --file people.csv --no-header --delimiter ';'
dbgo import . people --file rows.jsonl --format jsonl

dbgo export . companies --format csv --output companies.csv
dbgo export . companies --format json --where '{"column":"id","op":"gte","value":1}'
dbgo export . companies --format csv --sort name:asc --output companies.csv
dbgo export . --query "select * from companies order by id" --format json --output companies.json
```

- Format is inferred from the file extension for imports when `--format` is
  omitted.
- `--map "Source="` skips a source column.
- Omit `--output` to write data to stdout; the row count goes to stderr.
- Exports are read-only and do not create backups.

See [import-export.md](import-export.md) for inference and mapping rules.

## Cloudflare D1

```bash
dbgo d1 export . --output ./d1 --name my-db
dbgo d1 export . --output ./d1 --name my-db --force
```

The bundle contains `schema.sql`, `data-*.sql`, `wrangler.toml`,
`manifest.json`, and `README.md`. `--force` overwrites a non-empty output
directory. DBGo does not deploy the bundle.

## Exit behavior

- A command that needs `--yes` and does not get it exits non-zero.
- Write errors roll the transaction back and exit non-zero.
- Read errors print the SQLite message and exit non-zero.
- `--json` / `--jsonl` still print errors in a machine-readable shape where the
  command supports it.
