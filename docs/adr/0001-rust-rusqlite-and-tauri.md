# 0001 — Rust, rusqlite and Tauri

## Status

Accepted.

## Context

DBGo is a local SQLite workbench for desktop developers. It needs to open large
files on disk, page quickly, run SQL, and ship as a native window on Linux
first. The database is the user's file; there is no server and no cloud.

The realistic options were:

1. Electron/Tauri UI over a Node SQLite driver.
2. A Rust desktop toolkit (egui, GTK).
3. Tauri with a Rust core and a React frontend.

## Decision

Use a Rust workspace:

- `crates/core` — a library over `rusqlite` (bundled SQLite).
- `crates/cli` — the `dbgo` binary using the same core.
- `src-tauri` — a thin Tauri 2 shell.
- `src/` — React 19 + Vite.

`rusqlite` is built with the `bundled` feature, so the app controls the SQLite
version. Connection pragmas (WAL, mmap, 64 MB cache, 5 s busy timeout, foreign
keys) live in one place.

## Consequences

Good:

- One SQLite implementation for GUI and CLI.
- The core is testable without a window.
- The UI can use the web ecosystem (CodeMirror, React Flow, Tailwind) without
  moving SQL into JavaScript.
- Bundled SQLite avoids version skew on user machines.
- Long work runs in `spawn_blocking`, not on the UI thread.

Costs:

- Two toolchains (Cargo + pnpm) and a Tauri build step.
- The Tauri command list is a manual boundary that must be kept in sync.
- A Rust rebuild is slower than a pure web dev loop.

## Rejected alternatives

- **Electron + better-sqlite3:** heavier runtime, and the database work would
  live in Node rather than a reusable core.
- **egui only:** excellent for small tools, but a SQL editor, ERD and card
  designer benefit from mature web components.
- **A local HTTP server:** extra port, extra lifecycle, and a security surface
  with no benefit for a single-user desktop app.

The chosen split keeps SQL in Rust and pixels in React.
