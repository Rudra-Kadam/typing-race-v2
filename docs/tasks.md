# Typing Race — Tasks (v1)

> Status: draft, awaiting approval before implementation begins.

Each task is sized for one commit. After every task: all Vitest tests pass, ESLint and TypeScript report zero errors, `npm run build` succeeds, and README / `docs/architecture.md` / `CHANGELOG.md` are updated.

**Traceability:** Every REQ-ID from `requirements.md` appears in at least one task. A traceability matrix is maintained at the bottom of this file.

---

## Phase 0 — Project setup, tooling, documentation skeleton

### Task 0.1 — Initialise Vite + React + TypeScript project
**Satisfies:** REQ-02, REQ-03  
**Work:**
- Run `npm create vite@latest . -- --template react-ts` and choose "Ignore files" when prompted about existing content.
- Review `git diff` immediately after scaffolding; restore any overwritten content in `README.md` and `.gitignore` that should be preserved (project-specific lines in `.gitignore`, existing README sections).
- Add `.nvmrc` containing `24.24.0` and add `"engines": { "node": ">=24.24.0" }` to `package.json`.
- Configure `tsconfig.json` with `"strict": true`.
- Add ESLint (with `@typescript-eslint` and `eslint-plugin-react-hooks`) and Prettier; wire `npm run lint` and `npm run format`.
- Add Vitest and `@testing-library/react`; wire `npm run test`.
- Keep existing `CREDITS.md` and `public/assets/` untouched.

**Tests:** A trivial `src/main.test.ts` that asserts `1 + 1 === 2` to verify the test runner works.  
**Docs:** Initialise README with project name, tech stack, Node version requirement, and `npm` commands. Create `CHANGELOG.md` with `## [Unreleased]` stub.  
**Commit:** `chore: initialise Vite + React + TypeScript project with ESLint, Prettier and Vitest`

---

### Task 0.2 — Create folder skeleton and documentation stubs
**Satisfies:** (structural — no REQ directly)  
**Work:**
- Create all source directories: `src/engine/`, `src/data/`, `src/storage/`, `src/canvas/`, `src/components/screens/`, `src/components/ui/`, `src/hooks/`.
- Add a `.gitkeep` in each empty directory.
- Confirm `docs/architecture.md`, `docs/requirements.md`, and `docs/tasks.md` exist (already written).

**Tests:** None (structural only).  
**Docs:** Update README to describe folder layout.  
**Commit:** `chore: create source folder skeleton`

---

### Task 0.3 — Add passage validation script
**Satisfies:** REQ-47, REQ-48, REQ-49, REQ-51, REQ-52, REQ-53  
**Work:**
- Create `scripts/validatePassages.ts` that imports `src/data/passages.ts` and asserts:
  - Every character is in ASCII 0x20–0x7E.
  - Every passage is 120–250 characters.
  - Every passage has a non-empty `title`, `tags` array, and a valid `band` value (`1 | 4 | 7`).
  - At least 5 passages per band value (1, 4, 7).
  - At least one passage tagged for each letter a–z.
  - Exactly one passage tagged `"placement"`; that passage is not also tagged `"free-race"`.
- Wire as `npm run validate-passages` in `package.json`.
- Create `src/data/passages.ts` with a placeholder empty array; the script reports missing coverage gracefully without throwing.

**Tests:** Vitest unit tests for each validation rule using synthetic passage arrays.  
**Docs:** Add `npm run validate-passages` to README.  
**Commit:** `chore: add passage validation script`

---

## Phase 1 — Typing engine, scoring, ghost logic, levels data

### Task 1.1 — Data types and level configuration
**Satisfies:** REQ-48, REQ-50, REQ-55, REQ-56  
**Work:**
- Define all shared TypeScript interfaces in `src/engine/types.ts`: `Passage` (with `band: 1 | 4 | 7`), `KeystrokeEvent`, `KeyStats`, `RunSummary`, `GhostEvent`, `Ghost`, `NitroState`, `FingerMap`, `StarTargets`, `MissionDef`, `LevelConfig`, `PlayerProfile`, `PlayerProgress`, `CompleteRunResult`.
- Include `passageBests` in `PlayerProgress`.
- Create `src/data/levels.ts` exporting `LEVELS: LevelConfig[]` with 10 entries (placeholder values to be tuned in Task 5.7).

**Tests:** Import `LEVELS` in a Vitest test; assert exactly 10 entries, all fields present and numeric, `placementWpmThreshold` strictly ascending.  
**Docs:** Note in `docs/architecture.md` §3 that types live in `src/engine/types.ts`.  
**Commit:** `feat(data): add shared TypeScript types and level configuration`

---

### Task 1.2 — Typing engine core
**Satisfies:** REQ-16, REQ-39, REQ-42, REQ-43  
**Work:**
- Implement `src/engine/typing.ts` exporting:
  - `TypingState` type (`IDLE | RACING | STALLED | FINISHED`).
  - `processKey(state, passage, cursorIndex, key, elapsedMs): { newState, newCursorIndex, event: KeystrokeEvent }` — pure, no browser globals.
  - Rule: accepted only if `key.length === 1`. Correct → advance cursor, RACING. Wrong → STALLED, cursor unchanged. Final char correct from RACING or STALLED → FINISHED.

**Tests:**
- Correct key on RACING → cursor advances, stays RACING.
- Wrong key on RACING → STALLED, cursor unchanged.
- Wrong key on STALLED → stays STALLED, cursor unchanged.
- Correct key on STALLED → RACING, cursor advances.
- Final correct key from RACING → FINISHED.
- Final correct key from STALLED → FINISHED.
- Key with `length > 1` → current state unchanged, no event recorded.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement core typing state machine`

---

### Task 1.3 — Scoring engine
**Satisfies:** REQ-44, REQ-45, REQ-46  
**Work:**
- Implement `src/engine/scoring.ts` exporting:
  - `computeWpm(correctChars: number, elapsedMs: number): number` — raw float.
  - `computeAccuracy(correct: number, total: number): number` — raw fraction; returns 1 when `total === 0` (documented).
  - `displayWpm(raw: number): number` — `Math.round(raw)`.
  - `displayAccuracy(raw: number): number` — `Math.round(raw * 100)`.

**Tests:**
- `computeWpm(100, 60000)` → 20.0.
- `computeWpm(103, 60000)` → 20.6; `displayWpm(20.6)` → 21.
- `computeAccuracy(8, 10)` → 0.8; `displayAccuracy(0.8)` → 80.
- `computeWpm(0, 60000)` → 0.
- `computeAccuracy(0, 0)` → 1 (sentinel; documented).

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement WPM and accuracy scoring`

---

### Task 1.4 — Nitro streak logic
**Satisfies:** REQ-68  
**Work:**
- Implement `src/engine/nitro.ts` exporting:
  - `initialNitroState(): NitroState` — `{ streak: 0, wordClean: true, active: false, remainingMs: 0 }`.
  - `updateNitroStreak(state: NitroState, event: KeystrokeEvent, passage: string): NitroState`.
  - Rules: an error sets `wordClean = false` and resets `streak = 0`. Completing the last character of a word (char before a space or final char) with `wordClean === true` increments `streak`. When `streak` reaches 5: set `active = true`, `remainingMs = 1500`, reset `streak = 0`.
  - First key's timing is measured from Go via `event.elapsedMs` (already pause-adjusted).

**Tests:**
- 5 error-free words → `active: true`, `streak` resets to 0.
- Error on word 4 → `streak` = 0, `wordClean` = false.
- Completing a word after an error does not increment streak (`wordClean` was false).
- After passing a word boundary following an error, `wordClean` resets to true so the next word can contribute to the streak again; completing two clean words after the error gives streak = 2.
- State object is never mutated; each call returns a new object.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement nitro streak logic`

---

### Task 1.5 — Ghost record and interpolation
**Satisfies:** REQ-70, REQ-71, REQ-72, REQ-24  
**Work:**
- Implement `src/engine/ghost.ts` exporting:
  - `buildGhost(runId, passageId, wpm, keystrokes): Ghost` — filters to correct-only, maps to `GhostEvent[]`.
  - `interpolateGhost(ghost, elapsedMs, totalChars): number` — progress (0–`totalChars`). Before first event: 0. After last: `totalChars`. Between: linear interpolation of `charIndex + 1`.
  - `shouldReplaceGhost(newWpm: number, existing: Ghost | null): boolean` — raw comparison.

**Tests:**
- `interpolateGhost` before first event → 0.
- `interpolateGhost` after last event → `totalChars`.
- `interpolateGhost` between two events → correct linear value.
- `buildGhost` filters out incorrect keystrokes.
- `shouldReplaceGhost(21.0, null)` → true.
- `shouldReplaceGhost(20.9, { wpm: 21.0, … })` → false.
- `shouldReplaceGhost(21.1, { wpm: 21.0, … })` → true.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement ghost recording and interpolation`

---

### Task 1.6 — Heatmap and weakest-key computation
**Satisfies:** REQ-78, REQ-80  
**Work:**
- Implement `src/engine/heatmap.ts` exporting:
  - `buildKeyStats(keystrokes: KeystrokeEvent[]): KeyStats[]`.
  - Per key: `attempts` = total times it was the expected char. `errors` = wrong presses while it was expected. `totalMs` = sum of time between the previous correct keystroke and each correct hit on this key (first key measured from Go, i.e. `event.elapsedMs` of the first correct hit on that key). Average time = `totalMs / (attempts - errors)` (correct hits only).
  - `findWeakestKey(stats: KeyStats[]): string | null` — highest error rate among keys with ≥ 3 attempts; null if none qualify.

**Tests:**
- Key with 2 attempts not a weakest-key candidate.
- Key with 3 attempts, 2 errors is weaker than key with 4 attempts, 1 error.
- All keys < 3 attempts → returns null.
- Average time for first key uses its `elapsedMs` (from Go), not an inter-key delta.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement heatmap and weakest-key computation`

---

### Task 1.7 — Level-up and streak evaluation
**Satisfies:** REQ-20, REQ-21, REQ-22, REQ-23, REQ-24  
**Work:**
- Implement `src/engine/progression.ts` exporting:
  - `getLevelBand(level: number): 1 | 4 | 7`.
  - `passageInCurrentBand(passage: Passage, level: number): boolean` — uses `passage.band`.
  - `updateStreak(streak: number, stars: number, passageInBand: boolean): number` — if `!passageInBand` returns `streak` unchanged; if `stars === 3` returns `streak + 1`; otherwise returns `0`.
  - `shouldLevelUp(streak: number, currentLevel: number): boolean` — true when `streak >= 2` AND `currentLevel < 10`.
  - `evaluateStars(displayedWpm, displayedAccuracy, levelConfig, override?): 0 | 1 | 2 | 3`.

**Tests:**
- Current-band 3-star run increments streak.
- Lower-band 3-star run leaves streak unchanged.
- Current-band 2-star run resets streak to 0.
- Streak 2, level < 10 → `shouldLevelUp` = true.
- Streak 2, level === 10 → `shouldLevelUp` = false (no level-up at max).
- After level-up, streak must reset to 0 (tested in Task 1.10).
- Star evaluation: finish only → 1; finish + accuracy → 2; all three → 3.
- Star check uses displayed values: raw WPM 20.4 with threshold 21 → no speed star.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement level-up streak and star evaluation`

---

### Task 1.8 — Storage interface and localStorage implementation
**Satisfies:** REQ-90, REQ-90a, REQ-91, REQ-92, REQ-93  
**Work:**
- Write `src/storage/IStorage.ts` with the full interface.
- Implement `src/storage/LocalStorage.ts`: `load()` in full `try/catch`; `save()` to `typing-race-v1:<profileId>`; profile list under `typing-race-v1:profiles`; `deleteProfile` removes both keys; 50-summary cap with oldest-first eviction; `storageVersion` migration chain (version 1; stub for future).
- Write `src/storage/InMemoryStorage.ts` — test-only, `Map`-backed.

**Tests (using `InMemoryStorage`):**
- `load` on missing key → null.
- `load` on corrupt JSON → null, no throw.
- 51st summary evicts oldest.
- `deleteProfile` removes both profile entry and progress.
- `passageBests` persisted; not evicted by summary cap.
- Migration: v1 payload + `CURRENT_VERSION` bumped to 2 → new field gets default value.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(storage): implement IStorage interface, localStorage, and in-memory test implementation`

---

### Task 1.9 — Passage and mission data files (initial content)
**Satisfies:** REQ-47–54, REQ-86, REQ-87  
**Work:**
- Populate `src/data/passages.ts` with ≥ 15 passages (≥ 5 per band), all ASCII 120–250 chars, real English words, properly tagged, each with a `band` value.
- Add exactly one passage tagged `"placement"` (not tagged `"free-race"`).
- Ensure ≥ 1 passage tagged for each letter a–z.
- Create `src/data/missions.ts` with ≥ 3 missions (home, top, bottom key groups), each referencing a valid `passageId`.
- Run `npm run validate-passages`; must exit 0.

**Tests:** `npm run validate-passages` as a CI step. Unit test: each mission's `passageId` exists in `passages.ts`; placement passage excluded from `band`-based free-race listing.  
**Docs:** Record manual age-appropriateness review sign-off in `CHANGELOG.md`.  
**Commit:** `feat(data): add initial passage and mission data`

---

### Task 1.10 — completeRun: unified post-run state transition
**Satisfies:** REQ-20, REQ-21, REQ-23, REQ-24, REQ-70, REQ-71, REQ-72, REQ-75, REQ-90a, REQ-91  
**Work:**
- Implement `completeRun(progress, run, passage, levelConfigs, keystrokes, missionDef?): CompleteRunResult` in `src/engine/progression.ts`.
- `CompleteRunResult` gains an `updatedGhost: Ghost | null` field (null when the existing ghost is faster).
- Responsibilities in order:
  1. `evaluateStars` to get star count (using displayed WPM/accuracy).
  2. Compute `newBest`: `run.wpm > passageBests[id].bestWpm` AND entry already existed.
  3. Update `passageBests` (replace `bestWpm` and `bestStars` where strictly greater).
  4. Append `run` to `summaries`; evict oldest if length > 50.
  5. `updateStreak` → new streak value.
  6. `shouldLevelUp(newStreak, level)` → if true: increment `level`, reset streak to 0.
  7. Call `buildGhost` and `shouldReplaceGhost`; if replacing, store new `Ghost` in `progress.ghosts[passageId]` and set `result.updatedGhost`; otherwise leave ghosts unchanged.
  8. If `missionDef` is provided and `result.stars > progress.missionStars[missionDef.id]` (or no entry exists), update `progress.missionStars[missionDef.id] = result.stars`.
  9. Return `{ progress: updatedCopy, stars, newBest, levelUp, updatedGhost }`.
- Placement drive must not call `completeRun`; it sets level directly.
- `keystrokes` are the full `KeystrokeEvent[]` from the run (available in the race screen before they are discarded).

**Tests:**
- `newBest` is false on first completion (no previous best).
- `newBest` is true when new raw WPM > previous `bestWpm`.
- `newBest` is false when new raw WPM ≤ previous `bestWpm`.
- Star count flows through correctly from `evaluateStars`.
- 51st summary evicts oldest.
- `passageBests.bestStars` updated only when new stars > current best.
- Streak increments on 3-star current-band run, resets on 2-star.
- Level-up at streak 2: level increments, streak resets to 0.
- No level-up at level 10 even with streak 2.
- Lower-band passage: streak unchanged.
- Ghost replaced in `progress.ghosts` when new run is faster; `updatedGhost` is non-null.
- Ghost unchanged when new run is slower; `updatedGhost` is null.
- Ghost built only from correct keystrokes.
- `missionStars` updated when `missionDef` provided and `result.stars > stored value`.
- `missionStars` unchanged when new stars are equal to or fewer than stored value.
- `missionStars` unchanged when no `missionDef` is provided.
- Input `progress` object is not mutated.

**Docs:** Update `docs/architecture.md` §11 to reference `completeRun`.  
**Commit:** `feat(engine): implement completeRun unified post-run state transition`

---

## Phase 2 — App shell, race scene, game loop, canvas rendering

### Task 2.0 — App shell: router, storage context, active-profile context
**Satisfies:** REQ-09, REQ-15  
**Work:**
- Implement `src/components/App.tsx` with a state-based screen router (no external router library). Screens are values of a `Screen` discriminated union; `App` renders the matching screen component.
- Implement `StorageProvider` (React context) that creates a single `LocalStorage` instance and passes it to descendants via `useStorage()` hook.
- Implement `ActiveProfileProvider` (React context) with `{ profile, progress, setProfile, reload }` via `useActiveProfile()` hook. `reload()` calls `storage.load(profile.id)` and updates context.
- In development (`import.meta.env.DEV`), if no profiles exist, auto-create a profile named "Dev" so the game is immediately reachable without manual setup.
- Initial route: load profiles; if none → `ProfileCreateScreen`; if `placementComplete === false` → `PlacementScreen`; otherwise → `HomeScreen`.

**Tests (Testing Library):**
- With no profiles in storage, app renders `ProfileCreateScreen`.
- After creating a profile with `placementComplete = false`, app renders `PlacementScreen`.
- After creating a profile with `placementComplete = true`, app renders `HomeScreen`.
- Dev auto-profile: in a DEV environment with empty storage, a "Dev" profile exists and `HomeScreen` is reachable without interaction.

**Docs:** Update README with dev auto-profile note.  
**Commit:** `feat(app): implement screen router, StorageProvider, and ActiveProfileProvider`

---

### Task 2.1 — Spritesheet loader
**Satisfies:** REQ-63 (prerequisite), REQ-04, REQ-106  
**Work:**
- Implement `src/canvas/SpriteSheet.ts`: `loadSpriteSheet(imagePath, xmlPath): Promise<SpriteSheet>` — fetches image and XML from same origin, parses `<SubTexture>` entries, throws `SpriteSheetLoadError` on any failure. `drawSprite(ctx, sheet, name, x, y)`.
- Implement `src/canvas/assetLoader.ts`: loads all four sheets; on any failure calls a provided `onError` callback with an error message.

**Tests (jsdom + canvas mock):**
- Parsing valid XML → correct `SubTexture` map.
- XML missing `name` attribute → throws.
- `drawSprite` unknown name → throws.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(canvas): implement spritesheet loader with error handling`

---

### Task 2.2 — Track renderer and seamless tiling verification
**Satisfies:** REQ-63, REQ-64, REQ-65, REQ-67, REQ-103 (reduced-motion)  
**Work:**
- Implement `src/canvas/TrackRenderer.ts` interface and `AsphaltTrackRenderer`.
- Column layout: left `road_asphalt75`/`road_asphalt69`, centre × `LANE_CENTRE_COLS` `road_asphalt85`/`road_asphalt70`, right `road_asphalt73`/`road_asphalt71`. Finish-line row at Y=0, start-line row at `canvasHeight − 128`. Grass fill left and right.
- Scenery (`tribune_full`, `tree_large`, `cone_straight`, `barrier_red_race`) at fixed canvas positions.
- `scrollOffset` applies to scenery only; tile positions are unaffected.
- **Reduced motion:** when `window.matchMedia('(prefers-reduced-motion: reduce)').matches`, pass `scrollOffset = 0` unconditionally; scenery stays fixed.
- Render a temporary `TestStripScreen` in the dev build showing the full-height strip; note visual seam check in CHANGELOG.

**Tests:**
- `AsphaltTrackRenderer` renders without throwing with a mocked spritesheet.
- Default `LANE_CENTRE_COLS = 2` → total lane width = (1 + 2 + 1) × 128 = 512 px. `LANE_CENTRE_COLS = 3` → 640 px. Test that the number of tile-draw calls changes accordingly.

**Docs:** Note in CHANGELOG that seamless tiling was verified visually.  
**Commit:** `feat(canvas): implement AsphaltTrackRenderer with seamless tile layout and reduced-motion support`

---

### Task 2.3 — Game loop
**Satisfies:** REQ-33, REQ-40, REQ-66  
**Work:**
- Implement `src/canvas/GameLoop.ts`: `start(tickFn)` / `stop()` using rAF. Passes `{ deltaMs, elapsedMs }` to `tickFn`; `deltaMs` capped at 100 ms. Injectable `rafFn`. When `paused`, renders freeze frame, skips update.

**Tests:**
- One tick delivers correct `deltaMs` and `elapsedMs`.
- `deltaMs` capped at 100 ms on large gap.
- `stop()` prevents further ticks.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(canvas): implement frame-rate-independent game loop`

---

### Task 2.4 — CarSprite and computeCarY
**Satisfies:** REQ-66, REQ-103 (reduced-motion)  
**Work:**
- Implement `src/canvas/CarSprite.ts`:
  - `drawCar(ctx, sheet, carName, x, y, alpha)`.
  - `computeCarY(progress, totalChars, trackHeight, startY): number` — `startY − (progress / totalChars) × trackHeight`.
- **Reduced motion:** the caller passes `progress` directly (no easing); the car jumps to its computed position each frame. This is enforced in the game loop caller, not inside `CarSprite`.

**Tests:**
- `computeCarY(0, 100, 500, 550)` → 550.
- `computeCarY(100, 100, 500, 550)` → 50.
- `computeCarY(50, 100, 500, 550)` → 300.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(canvas): implement CarSprite and car position formula`

---

### Task 2.5 — Plain race screen (typing only, no countdown yet)
**Satisfies:** REQ-32, REQ-34–43, REQ-66, REQ-67  
**Work:**
- Implement `src/components/screens/RaceScreen.tsx` and `src/hooks/useTypingEngine.ts`.
- State machine: IDLE → RACING ↔ STALLED → FINISHED. (Countdown added in Task 2.6; until then, Go fires immediately on mount so the race is testable.)
- `keydown` handler attached on mount; suppression rules apply (except while dialog open); printable single-char keys scored.
- `elapsedMs = performance.now() − raceStartTime − totalPausedMs`.
- Passage text: per-character correct/incorrect/pending styling; incorrect char red + underline.
- Canvas layout: track + player car + ghost car (if active) + nitro bar placeholder.
- Results navigation placeholder (wired in Task 4.1).

**Tests (Testing Library):**
- Correct key advances cursor.
- Wrong key → STALLED; correct key → un-stalls.
- Final correct key from STALLED → FINISHED.
- Backspace does not change cursor; `preventDefault` called.
- Space `preventDefault` called.
- Key with `length > 1` does not score.

**Docs:** README updated with `npm run dev` instructions.  
**Commit:** `feat(race): implement race screen with typing engine integration`

---

### Task 2.6 — Countdown component
**Satisfies:** REQ-25, REQ-26, REQ-27, REQ-29, REQ-30  
**Work:**
- Implement `src/components/ui/Countdown.tsx`: "3" → "2" → "1" → "Go" at 1-second intervals; `onGo` callback. `aria-live="assertive"`.
- Under reduced motion: no CSS transition; full 3-second wait preserved.
- Escape during countdown → `onEscapeRequest` callback.
- Wire into `RaceScreen`: COUNTDOWN state replaces the instant-Go from Task 2.5.

**Tests:**
- After ~3 s (fake timers), `onGo` called.
- Reduced motion: no transition class applied.
- Escape calls `onEscapeRequest`.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ui): implement countdown component`

---

### Task 2.7 — Escape / leave-race dialog
**Satisfies:** REQ-31, REQ-32, REQ-33, REQ-33a, REQ-41, REQ-23  
**Work:**
- Implement `src/components/ui/LeaveRaceDialog.tsx`.
- On open: pause clock; initial focus on "Stay in race"; focus trap; Escape again → dismiss.
- "Leave race" → navigate home without saving.
- On dismiss: `totalPausedMs += performance.now() − pauseStart`; resume exact previous state.
- During COUNTDOWN dismiss: restart countdown from 3.

**Tests:**
- Correct key while dialog open does not advance cursor.
- `totalPausedMs` accumulates correctly across two pauses.
- Escape within dialog closes it.
- Initial focus is on "Stay in race".
- Tab cycles only between dialog buttons.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(race): implement leave-race dialog with pause, focus trap, and Escape-to-dismiss`

---

### Task 2.8 — NitroBar and boost animation
**Satisfies:** REQ-68, REQ-69  
**Work:**
- Implement `src/components/ui/NitroBar.tsx`: renders a visual bar; fill driven by `nitroState.streak / 5`. Shows full/firing state.
- In `RaceScreen` game loop: each frame, decrement `nitroState.remainingMs` by `deltaMs`; when `remainingMs <= 0` clear `active`. While `active`, apply a velocity multiplier to the car's visual easing (the computed `carY` from `computeCarY` is unchanged — only the render smoothing speed is affected).
- Under reduced motion: no acceleration animation; car jumps as normal.
- NitroBar is colour-coded but also labelled (REQ-102): e.g., `aria-label="Nitro: 3 of 5 words"`.

**Tests:**
- After 5 error-free words, `nitroState.active === true`.
- `remainingMs` decreases each frame; reaches 0 and clears `active`.
- Error resets streak; NitroBar fill drops to 0.
- Under reduced motion: no easing class applied.
- NitroBar has an accessible label.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ui): implement NitroBar and 1.5 s nitro boost animation`

---

## Phase 3 — Ghost recording and replay

### Task 3.1 — Ghost recording after a run
**Satisfies:** REQ-70, REQ-72  
**Work:**
- After FINISHED in `RaceScreen` for free-race/mission runs: call `completeRun(progress, run, passage, LEVELS, keystrokes, missionDef?)`.
- Call `storage.save(result.progress)` and `activeProfile.reload()`. That is the only save call needed — ghost replacement, `passageBests`, summaries, streak and level-up are all handled inside `completeRun`.
- Ghost `elapsedMs` values use pause-adjusted formula (already in `keystrokes` before they are passed in).
- Placement drive FINISHED must not call `completeRun`.

**Tests:**
- Faster run → `result.progress.ghosts[passageId]` updated; `result.updatedGhost` is non-null.
- Slower run → ghost unchanged; `result.updatedGhost` is null.
- Paused time excluded from ghost event timestamps (verified via `KeystrokeEvent.elapsedMs`).
- Placement drive FINISHED does not call `completeRun`.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ghost): record ghost and persist via completeRun after run`

---

### Task 3.2 — Ghost replay on race screen
**Satisfies:** REQ-71, REQ-72, REQ-73  
**Work:**
- Load ghost from storage in `PreRaceScreen` when "Race your best" selected; pass to `RaceScreen`.
- Game loop: `interpolateGhost(ghost, elapsedMs, totalChars)` → ghost canvas Y. Draw with `globalAlpha = 0.5`, contrasting colour, "(GHOST)" label.

**Tests:**
- Ghost car Y matches `interpolateGhost` output.
- Ghost car within canvas bounds at all progress values.
- No ghost drawn when none loaded.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ghost): implement ghost replay on race canvas`

---

## Phase 4 — Results screen and heatmap

### Task 4.1 — Results screen
**Satisfies:** REQ-74, REQ-75, REQ-76, REQ-77, REQ-81, REQ-82, REQ-83  
**Work:**
- Implement `src/components/screens/ResultsScreen.tsx`.
- Receives `CompleteRunResult` (from `completeRun` called in Task 3.1 / 5.3 / 5.4).
- Display: WPM (displayed), accuracy (displayed), time, nitro boosts, stars.
- "New best!": from `result.newBest` (raw WPM comparison already done in `completeRun`).
- "Level up!": from `result.levelUp`.
- Both: text label + icon.
- Mount: announce result via `aria-live="polite"`.
- Results in `<dl>`.
- "Race again" and "Home" buttons.

**Tests:**
- "New best!" present when `result.newBest === true`.
- "New best!" absent when `result.newBest === false`.
- "Level up!" present when `result.levelUp === true`.
- `<dl>` with correct pairs.
- Both indicators have non-empty text nodes.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(results): implement results screen with stars, New best!, Level up!`

---

### Task 4.2 — Keyboard heatmap
**Satisfies:** REQ-78, REQ-79, REQ-80  
**Work:**
- Implement `src/components/ui/HeatmapDisplay.tsx`.
- Uses `buildKeyStats`; ≥ 3 attempts → colour intensity + average-ms label; < 3 → neutral.
- Finds weakest key via `findWeakestKey`; looks up drill passage from data; displays suggestion.

**Tests:**
- 2-attempt key: neutral class, no label.
- 3-attempt key: intensity class, label present.
- Weakest-key drill suggestion in DOM.
- No suggestion when all keys < 3 attempts.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(results): implement keyboard heatmap and drill suggestion`

---

## Phase 5 — Placement drive, profiles, free race, missions, progress screen

### Task 5.1 — Player profile flow
**Satisfies:** REQ-05–REQ-14  
**Work:**
- Implement `HomeScreen.tsx` (profile list, create button disabled at 40).
- Profile creation form: generated nickname, reroll, trim, validate (1–20, unique case-insensitive, non-empty).
- `ProfileSettingsScreen.tsx`: switch profile, redo placement, delete non-active profile with confirmation.
- Touch-only detection → dismissible warning with "Continue anyway".

**Tests:**
- Trimmed nickname saved.
- Duplicate nickname error.
- 40 profiles → create disabled.
- Delete button absent for active profile.
- Delete confirmation: cancel preserves; confirm removes profile + progress.
- Touch warning: "Continue anyway" shows home screen.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(profiles): implement player profile creation, settings and deletion flow`

---

### Task 5.2 — Placement drive
**Satisfies:** REQ-15–REQ-19  
**Work:**
- Implement `PlacementScreen.tsx`: placement passage (tagged `"placement"`); countdown + race; on FINISHED compute level from `displayWpm` vs `LEVELS[].placementWpmThreshold`; show brief results screen (WPM, accuracy, assigned level); then set `placementComplete = true`; save; navigate to `HomeScreen`.
- Placement: no `completeRun`, no `RunSummary`, no ghost, no streak change.

**Tests:**
- displayWpm = 25 → correct level assigned.
- `placementComplete === true` in storage after completion.
- No `RunSummary`, no ghost, streak unchanged.
- Brief result screen shows WPM, accuracy, assigned level.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(placement): implement placement drive with result display`

---

### Task 5.3 — Free race flow
**Satisfies:** REQ-57–REQ-62  
**Work:**
- Implement `FreeRaceListScreen`: passages for player's current and lower bands (using `passage.band`); placement passage excluded; each row shows title, `passageBests` WPM/stars, ghost indicator.
- Implement `PreRaceScreen.tsx`: title, 60-char preview, `passageBests` WPM/stars, "Start", "Race your best" (iff ghost), "Back".
- After FINISHED: call `completeRun(progress, run, passage, LEVELS, keystrokes)`; call `storage.save(result.progress)`; call `reload()`; navigate to `ResultsScreen` with `result`.

**Tests:**
- Level-5 player sees bands 1 and 4; band 7 absent.
- Placement passage not in list.
- "Race your best" absent on first play; present after.
- "Back" records no run.
- `passageBests` updated; list reflects new best.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(freerace): implement free-race list, pre-race screen and post-run persistence`

---

### Task 5.4 — Driving school missions
**Satisfies:** REQ-84–REQ-89  
**Work:**
- Implement `MissionsScreen.tsx`: grouped list; locked/unlocked; stars per mission.
- Implement `FingerGuide.tsx`: keyboard diagram; highlights finger using `MissionDef.fingerGuide`; shape + label.
- After FINISHED: call `completeRun(progress, run, passage, LEVELS, keystrokes, missionDef)`; call `storage.save(result.progress)`; call `reload()`; navigate to `ResultsScreen` with `result`.
- Unlock: first always open; next needs ≥ 1 star on previous; all open at level 5+.

**Tests:**
- Level-3, 0 stars on mission 1 → mission 2 locked.
- 1 star on mission 1 → mission 2 unlocked.
- Level 5 → all unlocked.
- FingerGuide: highlighted finger has non-empty text label.
- Star target uses override when present; falls back to `LevelConfig`.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(missions): implement driving school missions with unlock rules and finger guide`

---

### Task 5.5 — Progress screen
**Satisfies:** REQ-90b, REQ-90c  
**Work:**
- Implement `ProgressScreen.tsx`: current level, streak, last 10 runs (reverse chrono) with date, passage title, WPM (displayed), accuracy (displayed), stars; "Back".
- Passage titles looked up from `passages.ts` by `passageId`.

**Tests:**
- Three runs → all three shown in correct order.
- Eleven runs → only 10 most recent.
- Level and streak match `PlayerProgress`.
- All content reachable by Tab.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(progress): implement progress screen`

---

### Task 5.6 — Asset error screen
**Satisfies:** REQ-04  
**Work:**
- In `App.tsx`: if `assetLoader` rejects, render "Could not load game assets. Please refresh the page." fullscreen; no game UI visible.

**Tests:**
- When `assetLoader` rejects, only error message rendered; no canvas or home screen.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(app): implement asset-load error screen`

---

### Task 5.7 — Tune level thresholds and passage content
**Satisfies:** REQ-15, REQ-50, REQ-55  
**Work:**
- Play-test placement at each intended level; calibrate `placementWpmThreshold`, `speedStarWpm`, `accuracyStar` for 10–16 year olds.
- Expand passage set if needed; run `npm run validate-passages`.

**Tests:** `validate-passages` exits 0; `LEVELS` test checks all 10 entries non-zero.  
**Docs:** Calibration rationale in CHANGELOG.  
**Commit:** `feat(data): calibrate level thresholds and complete passage coverage`

---

## Phase 6 — Testing, accessibility, documentation review, v1 tag

### Task 6.1 — Accessibility audit with Playwright
**Satisfies:** REQ-101–REQ-105  
**Work:**
- Install Playwright (`@playwright/test`) and `axe-playwright` (or `@axe-core/playwright`).
- Write Playwright tests that navigate to each screen and run `checkA11y()`.
- Fix any WCAG AA contrast violations found.
- Verify Tab-reachability of all interactive elements in Playwright.
- Verify passage font ≥ 18 px and finger guide ≥ 14 px (Playwright `getComputedStyle`).
- Verify reduced-motion behaviour manually; note in CHANGELOG.
- Verify `filter: grayscale(1)` leaves heatmap/stars/indicators distinguishable manually; note in CHANGELOG.

**Tests:** Playwright `checkA11y()` passes on all screens; computed font size assertions pass.  
**Docs:** Accessibility audit result in CHANGELOG.  
**Commit:** `fix(a11y): address accessibility audit findings`

---

### Task 6.2 — Screen reader annotation pass
**Satisfies:** REQ-94–REQ-97  
**Work:**
- Confirm `aria-live="assertive"` on countdown region.
- Confirm `aria-live="polite"` on error region (fires "Expected «char»"; passage text node is NOT live).
- Confirm `aria-live="polite"` on results region.
- Confirm `<dl>` on results screen.
- Manual smoke test with a screen reader; note in CHANGELOG.

**Tests (Testing Library):** Wrong key → error region text = "Expected f"; passage text unchanged.  
**Docs:** Screen reader smoke-test notes in CHANGELOG.  
**Commit:** `fix(a11y): complete screen reader annotation`

---

### Task 6.3 — Browser compatibility check
**Satisfies:** REQ-03  
**Work:**
- Serve `dist/`; manually smoke-test on latest stable Chrome, Edge, Firefox. Document Safari (best-effort).
- Fix any compatibility issues.

**Tests:** None automated; results in CHANGELOG.  
**Docs:** Compatibility matrix in README.  
**Commit:** `chore: browser compatibility smoke test and fixes`

---

### Task 6.4 — Network and safety audit with Playwright
**Satisfies:** REQ-98–REQ-100, REQ-106–REQ-108  
**Work:**
- Write a Playwright test that intercepts all network requests during a full play-through (profile creation → placement → free race → results) and asserts:
  - All requests go to the app's own origin.
  - Zero requests after the initial asset load.
  - Zero requests with a non-empty POST/PUT body at any point.
- Code review: confirm no ad SDK, analytics, or telemetry.

**Tests:** Playwright network-intercept test passes.  
**Docs:** Audit pass noted in CHANGELOG.  
**Commit:** `chore: automated network and safety audit`

---

### Task 6.5 — Full documentation review
**Satisfies:** Definition of done  
**Work:**
- Update `docs/architecture.md` to match the final implementation.
- Finalise `docs/requirements.md`.
- Ensure `CHANGELOG.md` has an entry for every task.
- Write full README: overview, screenshots (placeholder), tech stack, folder layout, `npm` commands, known limitations.

**Tests:** None.  
**Docs:** All three doc files updated.  
**Commit:** `docs: final documentation review and README completion`

---

### Task 6.5b — Pilot test with students
**Satisfies:** REQ-41 (age-appropriateness), REQ-55 (level calibration)  
**Work:**
- Run the game with 3–5 students aged 10–16.
- Observe: can they complete the placement drive? Do the star targets feel achievable vs. too easy? Are any passages confusing or inappropriate?
- Record observations in `CHANGELOG.md` under a "Pilot test" heading.
- Apply any threshold or passage changes identified; re-run `npm run validate-passages` and `npm run test`.

**Tests:** `validate-passages` exits 0 after any changes; full test suite passes.  
**Docs:** Pilot observations in CHANGELOG; any threshold changes reflected in `data/levels.ts` and noted in `docs/architecture.md`.  
**Commit:** `chore: pilot test observations and threshold adjustments`

---

### Task 6.6 — v1 release tag
**Satisfies:** All  
**Work:**
- Run `npm run test -- --run`, `npm run lint`, `npm run build`, `npm run validate-passages`.
- Confirm zero failures.
- Move CHANGELOG `[Unreleased]` to `[1.0.0] — YYYY-MM-DD`.

**Tests:** All pass.  
**Docs:** CHANGELOG `[1.0.0]` section written.  
**Commit:** `chore: release v1.0.0`  
**Tag:** `git tag v1.0.0`

---

## Requirements traceability matrix

Every REQ-ID must appear in at least one task.

| REQ | Task(s) |
|---|---|
| REQ-01 | 0.1 |
| REQ-02 | 5.1 |
| REQ-03 | 0.1, 6.3 |
| REQ-04 | 2.1, 5.6 |
| REQ-05 | 5.1 |
| REQ-06 | 5.1 |
| REQ-07 | 5.1 |
| REQ-08 | 5.1 |
| REQ-09 | 2.0, 5.1 |
| REQ-10 | 5.1 |
| REQ-11 | 5.1 |
| REQ-12 | 5.1, 6.4 |
| REQ-13 | 5.1 |
| REQ-14 | 5.1 |
| REQ-15 | 2.0, 5.2 |
| REQ-16 | 5.2 |
| REQ-17 | 5.2 |
| REQ-18 | 5.2 |
| REQ-19 | 5.2 |
| REQ-20 | 1.7, 1.10 |
| REQ-21 | 1.7, 1.10 |
| REQ-22 | 1.7 |
| REQ-23 | 1.10 |
| REQ-24 | 1.5, 1.7, 1.10 |
| REQ-25 | 2.6 |
| REQ-26 | 2.6 |
| REQ-27 | 2.7 |
| REQ-28 | 2.5 |
| REQ-29 | 2.6 |
| REQ-30 | 2.6 |
| REQ-31 | 2.7 |
| REQ-32 | 2.5, 2.7 |
| REQ-33 | 2.7 |
| REQ-33a | 2.7 |
| REQ-34 | 2.5 |
| REQ-35 | 2.5 |
| REQ-36 | 2.5 |
| REQ-37 | 2.5 |
| REQ-38 | 2.5 |
| REQ-39 | 1.2, 2.5 |
| REQ-40 | 2.5 |
| REQ-41 | 2.7, 6.5b |
| REQ-42 | 1.2, 2.5 |
| REQ-43 | 1.2, 2.5 |
| REQ-44 | 1.3 |
| REQ-45 | 1.3 |
| REQ-46 | 1.3 |
| REQ-47 | 0.3, 1.9 |
| REQ-48 | 1.1, 1.9, 0.3 |
| REQ-49 | 0.3, 1.9 |
| REQ-50 | 1.1, 1.9, 5.7 |
| REQ-51 | 0.3, 1.9 |
| REQ-52 | 0.3, 1.9 |
| REQ-53 | 0.3, 1.9 |
| REQ-54 | 1.9 |
| REQ-55 | 1.1, 5.7, 6.5b |
| REQ-56 | 1.1, 5.4 |
| REQ-57 | 5.3 |
| REQ-58 | 5.3 |
| REQ-59 | 5.3 |
| REQ-60 | 5.3 |
| REQ-61 | 5.3 |
| REQ-62 | 5.3 |
| REQ-63 | 2.1, 2.2, 2.4, 2.5 |
| REQ-64 | 2.2 |
| REQ-65 | 2.2 |
| REQ-66 | 2.3, 2.4, 2.5 |
| REQ-67 | 2.2, 2.5 |
| REQ-68 | 1.4, 2.8 |
| REQ-69 | 2.8 |
| REQ-70 | 1.5, 1.10, 3.1 |
| REQ-71 | 1.5, 3.2 |
| REQ-72 | 1.5, 3.1, 3.2 |
| REQ-73 | 3.2 |
| REQ-74 | 4.1 |
| REQ-75 | 1.10, 4.1 |
| REQ-76 | 1.10, 4.1 |
| REQ-77 | 4.1 |
| REQ-78 | 1.6, 4.2 |
| REQ-79 | 4.2, 6.1 |
| REQ-80 | 1.6, 4.2 |
| REQ-81 | 1.7, 1.10, 4.1 |
| REQ-82 | 4.1 |
| REQ-83 | 4.1 |
| REQ-84 | 5.4 |
| REQ-85 | 5.4 |
| REQ-86 | 1.9, 5.4 |
| REQ-87 | 1.9, 5.4 |
| REQ-88 | 5.4 |
| REQ-89 | 1.1, 5.4 |
| REQ-90 | 1.8, 3.1, 5.3, 5.4 |
| REQ-90a | 1.1, 1.10 |
| REQ-90b | 5.5 |
| REQ-90c | 5.5 |
| REQ-91 | 1.8, 1.10 |
| REQ-92 | 1.8 |
| REQ-93 | 1.8 |
| REQ-94 | 6.2 |
| REQ-95 | 6.2 |
| REQ-96 | 4.1, 6.2 |
| REQ-97 | 4.1, 6.2 |
| REQ-98 | 6.4 |
| REQ-99 | 6.4 |
| REQ-100 | 6.4 |
| REQ-101 | 6.1 |
| REQ-102 | 2.8, 4.1, 6.1 |
| REQ-103 | 2.2, 2.4, 2.6, 2.8 |
| REQ-104 | 6.1 |
| REQ-105 | 6.1 |
| REQ-106 | 2.1, 6.4 |
| REQ-107 | 6.4 |
| REQ-108 | 6.4 |
