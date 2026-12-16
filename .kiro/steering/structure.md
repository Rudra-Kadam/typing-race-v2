# Code Structure

## Separation of concerns

Keep all game logic — typing engine, scoring, ghost/replay, missions — in pure TypeScript modules, separate from React components and canvas rendering code. This allows the logic to be reused on a server later without pulling in browser or UI dependencies.

## Data files

Passages and mission definitions live in data files (e.g. JSON or TypeScript constant modules), not hard-coded inside components or hooks.
