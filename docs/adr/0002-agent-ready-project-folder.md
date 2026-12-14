# 0002 — Every database becomes an agent-ready project folder

## Status

Accepted.

## Context

A bare `.db` file is enough for SQLite but not for a coding agent or a teammate.
They need to know:

- which file is the database,
- how to discover the schema,
- which CLI commands are safe,
- where migrations and backups belong.

DBGo could keep this metadata in a global app database, but that hides it from
the folder and from version control.

## Decision

Treat the folder as the project:

```text
database/
├── db.sqlite
├── dbgo.json
├── AGENTS.md
├── schema.md
├── migrations/
└── backups/
```

- `dbgo.json` names the database file and format version.
- `AGENTS.md` is a generated command guide with merge markers.
- `schema.md` is a generated snapshot with merge markers.
- `migrations/` holds numbered plain-SQL files.
- `backups/` holds manual `VACUUM INTO` snapshots.

Opening a bare file adopts its folder: DBGo creates the missing project files,
materializes existing migration records, and preserves user text outside the
generated markers.

## Consequences

Good:

- The project is self-describing on disk.
- Agents can follow `AGENTS.md` without GUI access.
- Migrations and backups sit next to the database, so moving the folder moves
  the project.
- Existing user notes survive regeneration.

Costs:

- A folder gains several files the first time it is opened.
- Generated files can drift if the database is changed outside DBGo;
  `dbgo agent-guide .` refreshes them.
- Merge markers must be respected by hand-edited files.

## Rejected alternatives

- **Global app metadata:** invisible to agents and not portable.
- **A zip/archive project:** opaque and hostile to git.
- **Overwrite `AGENTS.md`/`schema.md`:** destroys user notes.

The folder is the unit of work.
