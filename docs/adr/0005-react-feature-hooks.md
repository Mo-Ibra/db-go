# 0005 — Feature hooks and one workspace controller

## Status

Accepted.

## Context

The UI grew from a single table browser into Data, Cards, Structure, Diagram,
SQL, Import, Migrations, Backups, D1 and a designer. Keeping all state in the
top-level component would make every screen re-render on every change and make
the data flow hard to follow.

## Decision

- Each feature owns its data fetching and mutations in a hook under
  `src/features/<feature>/hooks/`.
- `useWorkspaceController` composes those hooks and exposes one controller
  through `WorkspaceContext`.
- Screens subscribe with `useWorkspaceSelector` / the typed slice hooks, so a
  component reads only the fields it needs.
- Presentational components do not call `api` directly.
- A new hook result is added to the controller only when a screen or dialog
  needs it.
- Shared Tailwind patterns live in `src/index.css` as `.btn`, `.field-input`,
  `.card`, etc.; feature components do not define their own class-string
  constants.
- Icons come from `lucide-react`; icon-only buttons need `aria-label` and
  `title`.

## Consequences

Good:

- Feature logic is testable in isolation (Vitest + jsdom).
- Narrow subscriptions reduce re-renders in a dense grid.
- Screens stay presentational and easy to move.
- The Tauri boundary stays in `src/lib/api.ts`.

Costs:

- The controller file is large and must be kept tidy.
- A field used by two features needs a deliberate home.
- Request-id guards are required wherever a stale async response could
  overwrite newer state.

## Rejected alternatives

- **One global store with broad subscriptions:** simpler at first, but the grid
  and diagram re-render too often.
- **Props drilled through every screen:** workable for three screens, not for
  ten dialogs and five views.
- **api calls inside components:** duplicates loading/error logic and makes
  testing harder.

Feature hooks keep the data flow explicit without turning the app into a
framework exercise.
