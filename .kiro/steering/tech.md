# Tech Stack

- **Framework:** React + TypeScript (strict mode)
- **Build tool:** Vite
- **Rendering:** HTML canvas for the race scene
- **Testing:** Vitest for unit tests
- **Linting / formatting:** ESLint + Prettier

## Persistence
Save progress in localStorage, accessed only through a storage interface (e.g. `IStorage`), so the implementation can be swapped for an API later without touching game logic.

No backend in v1.

## Dependencies
Ask before adding any dependency not listed above.
