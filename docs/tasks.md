# Typing Race — Tasks (v1)

> Status: draft, awaiting approval before implementation begins.

Each task is sized for one commit. After every task: all Vitest tests pass, ESLint and TypeScript report zero errors, `npm run build` succeeds, and README / `docs/architecture.md` / `CHANGELOG.md` are updated.

---

## Phase 0 — Project setup, tooling, documentation skeleton

### Task 0.1 — Initialise Vite + React + TypeScript project
**Satisfies:** REQ-02, REQ-03  
**Work:**
- Run `npm create vite@latest` with the React + TypeScript template.
- Configure `tsconfig.json` with `"strict": true`.
- Add ESLint (with `@typescript-eslint` and `eslint-plugin-react-hooks`) and Prettier; wire `npm run lint` and `npm run format`.
- Add Vitest and `@testing-library/react`; wire `npm run test`.
- Add `npm run build` smoke check to confirm Vite builds without errors.
- Keep existing `CREDITS.md`, `.gitignore`, and `public/assets/` untouched.

**Tests:** A trivial `src/main.test.ts` that asserts `1 + 1 === 2` to verify the test runner works.  
**Docs:** Initialise README with project name, tech stack, and `npm` commands. Create `CHANGELOG.md` with `## [Unreleased]` stub.  
**Commit:** `chore: initialise Vite + React + TypeScript project with ESLint, Prettier and Vitest`

---

### Task 0.2 — Create folder skeleton and documentation stubs
**Satisfies:** REQ-02 (folder structure prerequisite)  
**Work:**
- Create all source directories: `src/engine/`, `src/data/`, `src/storage/`, `src/canvas/`, `src/components/screens/`, `src/components/ui/`, `src/hooks/`.
- Add a `.gitkeep` in each empty directory.
- Confirm `docs/architecture.md` and `docs/requirements.md` exist (already written); confirm `docs/tasks.md` exists (this file).

**Tests:** None (structural only).  
**Docs:** Update README to describe folder layout.  
**Commit:** `chore: create source folder skeleton`

---

### Task 0.3 — Add passage validation script
**Satisfies:** REQ-47, REQ-49, REQ-51, REQ-52  
**Work:**
- Create `scripts/validatePassages.ts` that imports `src/data/passages.ts` and asserts:
  - Every character is in ASCII 0x20–0x7E.
  - Every passage is 120–250 characters.
  - Every passage has a non-empty `title` and `tags` array.
  - At least 5 passages per level band (1–3, 4–6, 7–10).
  - At least one passage tagged for each letter a–z.
- Wire as `npm run validate-passages` in `package.json`.
- Create `src/data/passages.ts` with a placeholder empty array; the script should fail gracefully on an empty array (reports missing coverage, doesn't throw).

**Tests:** Vitest unit tests for each validation rule using synthetic passage arrays.  
**Docs:** Add `npm run validate-passages` to README.  
**Commit:** `chore: add passage validation script`

---

## Phase 1 — Typing engine, scoring, ghost logic, levels data

### Task 1.1 — Data types and level configuration
**Satisfies:** REQ-48, REQ-50, REQ-55, REQ-56  
**Work:**
- Define all shared TypeScript interfaces in `src/engine/types.ts`: `Passage`, `KeystrokeEvent`, `KeyStats`, `RunSummary`, `GhostEvent`, `Ghost`, `FingerMap`, `StarTargets`, `MissionDef`, `LevelConfig`, `PlayerProfile`, `PlayerProgress`.
- Include `passageBests` in `PlayerProgress` (REQ-90a).
- Create `src/data/levels.ts` exporting `LEVELS: LevelConfig[]` with 10 entries (placeholder values to be tuned in Phase 5).

**Tests:** Import `LEVELS` in a Vitest test; assert it has exactly 10 entries, all fields present and numeric, `placementWpmThreshold` strictly ascending.  
**Docs:** Update `docs/architecture.md` §3 to note types are in `src/engine/types.ts`.  
**Commit:** `feat(data): add shared TypeScript types and level configuration`

---

### Task 1.2 — Typing engine core
**Satisfies:** REQ-16, REQ-39, REQ-42, REQ-43  
**Work:**
- Implement `src/engine/typing.ts` exporting:
  - `TypingState` type (`IDLE | RACING | STALLED | FINISHED`).
  - `processKey(state, passage, cursorIndex, key, elapsedMs): { newState, event: KeystrokeEvent }` — pure function; no browser globals.
  - Rule: a key is accepted only if `key.length === 1`. Correct → advance cursor; wrong → STALLED. Final char correct → FINISHED regardless of previous state.

**Tests (all in `src/engine/typing.test.ts`):**
- Correct key on RACING advances cursor, stays RACING.
- Wrong key on RACING → STALLED, cursor unchanged.
- Wrong key on STALLED → stays STALLED, cursor unchanged.
- Correct key on STALLED → RACING, cursor advances.
- Final correct key from RACING → FINISHED.
- Final correct key from STALLED → FINISHED.
- Key with `length > 1` (e.g. `"Enter"`) is rejected (returns current state unchanged).

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement core typing state machine`

---

### Task 1.3 — Scoring engine
**Satisfies:** REQ-44, REQ-45, REQ-46  
**Work:**
- Implement `src/engine/scoring.ts` exporting:
  - `computeWpm(correctChars: number, elapsedMs: number): number` — raw float.
  - `computeAccuracy(correct: number, total: number): number` — raw fraction.
  - `displayWpm(raw: number): number` — `Math.round`.
  - `displayAccuracy(raw: number): number` — `Math.round(raw * 100)`.

**Tests (all in `src/engine/scoring.test.ts`):**
- `computeWpm(100, 60000)` → 20.0.
- `computeWpm(103, 60000)` → 20.6; `displayWpm(20.6)` → 21.
- `computeAccuracy(8, 10)` → 0.8; `displayAccuracy(0.8)` → 80.
- `computeWpm(0, 60000)` → 0.
- `computeAccuracy(0, 0)` → 1 (or defined sentinel — document the choice).

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement WPM and accuracy scoring`

---

### Task 1.4 — Nitro streak logic
**Satisfies:** REQ-68  
**Work:**
- Implement `src/engine/scoring.ts` additions (or a new `nitro.ts`):
  - `updateNitroStreak(streak: number, event: KeystrokeEvent, passage: string): { newStreak: number; fired: boolean }`.
  - A word boundary is a space character. Streak increments on completing an error-free word (last char before space or end of passage typed correctly with no errors since the previous word boundary). Resets to 0 on any error.
  - `fired` is true when `newStreak` reaches 5; streak resets to 0 on fire.

**Tests:**
- 5 error-free words → `fired: true`, streak resets.
- Error on word 4 → streak resets to 0.
- Completing a word with prior errors in that word does not increment the streak.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement nitro streak logic`

---

### Task 1.5 — Ghost record and interpolation
**Satisfies:** REQ-70, REQ-71, REQ-72, REQ-24  
**Work:**
- Implement `src/engine/ghost.ts` exporting:
  - `buildGhost(runId: string, passageId: string, wpm: number, keystrokes: KeystrokeEvent[]): Ghost` — filters to correct-only, maps to `GhostEvent[]`.
  - `interpolateGhost(ghost: Ghost, elapsedMs: number, totalChars: number): number` — returns progress (0–`totalChars`). Before first event: 0. After last event: `totalChars`. Between: linear interpolation of `charIndex + 1`.
  - `shouldReplaceGhost(newWpm: number, existing: Ghost | null): boolean` — raw comparison.

**Tests (all in `src/engine/ghost.test.ts`):**
- `interpolateGhost` before first event → 0.
- `interpolateGhost` after last event → `totalChars`.
- `interpolateGhost` between two events → correct linear interpolation.
- `buildGhost` filters out incorrect keystrokes.
- `shouldReplaceGhost(21.0, null)` → true.
- `shouldReplaceGhost(20.9, { wpm: 21.0 })` → false.
- `shouldReplaceGhost(21.1, { wpm: 21.0 })` → true.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement ghost recording and interpolation`

---

### Task 1.6 — Heatmap and weakest-key computation
**Satisfies:** REQ-78, REQ-80  
**Work:**
- Implement `src/engine/heatmap.ts` exporting:
  - `buildKeyStats(keystrokes: KeystrokeEvent[]): KeyStats[]` — aggregates per expected character: `attempts`, `errors`, `totalMs` (sum of inter-keystroke intervals for correct hits).
  - `findWeakestKey(stats: KeyStats[]): string | null` — highest error rate among keys with ≥ 3 attempts; null if none qualify.

**Tests:**
- Key with 2 attempts not included in weakest-key candidates.
- Key with 3 attempts, 2 errors is weaker than key with 4 attempts, 1 error.
- All keys < 3 attempts → returns null.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement heatmap and weakest-key computation`

---

### Task 1.7 — Level-up and streak evaluation
**Satisfies:** REQ-20, REQ-21, REQ-22, REQ-23, REQ-24  
**Work:**
- Implement `src/engine/progression.ts` exporting:
  - `getLevelBand(level: number): 1 | 4 | 7` — returns band start (1 for 1–3, 4 for 4–6, 7 for 7–10).
  - `passageInCurrentBand(passage: Passage, level: number): boolean`.
  - `updateStreak(streak: number, stars: number, passageInBand: boolean): number` — returns new streak; ignores run if `!passageInBand`; resets to 0 if stars < 3; increments if stars === 3.
  - `shouldLevelUp(streak: number): boolean` — true when streak reaches 2.
  - `evaluateStars(displayedWpm: number, displayedAccuracy: number, levelConfig: LevelConfig, override?: StarTargets): 0 | 1 | 2 | 3`.

**Tests:**
- Current-band 3-star run increments streak.
- Lower-band 3-star run leaves streak unchanged.
- Current-band 2-star run resets streak to 0.
- Streak of 2 → `shouldLevelUp` = true.
- Star evaluation: finish only → 1 star; finish + accuracy → 2; all three → 3.
- Star check uses displayed (rounded) values: raw 20.4 with threshold 21 → no speed star.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(engine): implement level-up streak and star evaluation`

---

### Task 1.8 — Storage interface and localStorage implementation
**Satisfies:** REQ-90, REQ-90a, REQ-91, REQ-92, REQ-93  
**Work:**
- Write `src/storage/IStorage.ts` with the full interface from architecture §10.
- Implement `src/storage/LocalStorage.ts`:
  - `load()` wraps all JSON access in `try/catch`; returns `null` on any error.
  - `save()` serialises to `typing-race-v1:<profileId>`.
  - Profile list under `typing-race-v1:profiles`.
  - `deleteProfile` removes both keys atomically (best-effort: profile first, then progress).
  - 50-summary cap with oldest-first eviction.
  - `storageVersion` migration chain (start at version 1; stub for future migrations).
- Write `src/storage/InMemoryStorage.ts` — a test-only implementation with the same interface backed by a `Map`.

**Tests (using `InMemoryStorage`):**
- `load` on missing key → null.
- `load` on corrupt JSON → null, no throw.
- 51st summary evicts oldest.
- `deleteProfile` removes both profile entry and progress.
- `passageBests` persisted correctly; not evicted by summary cap.
- Migration: v1 payload + `CURRENT_VERSION` bumped to 2 → new field gets default.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(storage): implement IStorage interface, localStorage, and in-memory test implementation`

---

### Task 1.9 — Passage and mission data files (initial content)
**Satisfies:** REQ-47–54, REQ-86, REQ-87  
**Work:**
- Populate `src/data/passages.ts` with ≥ 15 passages (≥ 5 per band), all ASCII, 120–250 chars, real English words, properly tagged.
- Ensure at least one passage is tagged for each letter a–z.
- Create `src/data/missions.ts` with at least 3 missions (one per key group: home, top, bottom), each referencing a valid passage.
- Run `npm run validate-passages`; it must exit 0.

**Tests:** `npm run validate-passages` as a CI step. Unit test: each mission's `passageId` exists in `passages.ts`.  
**Docs:** Record manual age-appropriateness review sign-off in `CHANGELOG.md`.  
**Commit:** `feat(data): add initial passage and mission data`

---

## Phase 2 — Race scene, game loop, canvas rendering

### Task 2.1 — Spritesheet loader
**Satisfies:** REQ-63 (prerequisite), REQ-04  
**Work:**
- Implement `src/canvas/SpriteSheet.ts`:
  - `loadSpriteSheet(imagePath: string, xmlPath: string): Promise<SpriteSheet>` — fetches image and XML, parses `<SubTexture>` entries, throws `SpriteSheetLoadError` on any failure.
  - `drawSprite(ctx, sheet, name, x, y)` — clips and draws the named sprite.
- Implement asset loading orchestration in `src/canvas/assetLoader.ts` that loads all four sheets; on any failure renders the error screen message to a provided container.

**Tests (jsdom + canvas mock):**
- Parsing a valid XML string produces the correct `SubTexture` map.
- Parsing XML missing a `name` attribute throws.
- `drawSprite` with an unknown name throws.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(canvas): implement spritesheet loader with error handling`

---

### Task 2.2 — Track renderer and seamless tiling verification
**Satisfies:** REQ-63, REQ-64, REQ-65, REQ-67  
**Work:**
- Implement `src/canvas/TrackRenderer.ts` interface and `AsphaltTrackRenderer` class.
- Tile layout: left column `road_asphalt75`/`road_asphalt69`, centre × `LANE_CENTRE_COLS` `road_asphalt85`/`road_asphalt70`, right column `road_asphalt73`/`road_asphalt71`. Finish line row at Y=0, start line row at `canvasHeight − 128`. Grass fill left and right.
- Render a full-height test strip to a `<canvas>` on a temporary `TestStripScreen` (visible in Phase 2 dev build only) — developer verifies no seams visually.
- `scrollOffset` is applied only to scenery objects; tile positions are not affected.

**Tests:**
- `AsphaltTrackRenderer` renders without throwing when given a mocked spritesheet.
- `LANE_CENTRE_COLS = 3` produces a lane 4 × 128 = 512 → no, 4 total at default 2 → 512 px. Test that rendered tile count changes correctly with the constant.

**Docs:** Note in CHANGELOG that seamless tiling was verified visually.  
**Commit:** `feat(canvas): implement AsphaltTrackRenderer with seamless tile layout`

---

### Task 2.3 — Game loop
**Satisfies:** REQ-33, REQ-40, REQ-66  
**Work:**
- Implement `src/canvas/GameLoop.ts`:
  - `start(tickFn)` / `stop()` using `requestAnimationFrame`.
  - Passes `{ deltaMs, elapsedMs }` to `tickFn`; `deltaMs` capped at 100 ms.
  - Accepts injectable `rafFn` for tests (defaults to `requestAnimationFrame`).
  - When `paused`, skips the update call but still calls `requestAnimationFrame` to keep rendering a freeze frame.

**Tests:**
- With a fake RAF, one tick delivers correct `deltaMs` and `elapsedMs`.
- `deltaMs` is capped at 100 when time gap is large.
- `stop()` prevents further ticks.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(canvas): implement frame-rate-independent game loop`

---

### Task 2.4 — Car sprite and canvas layout
**Satisfies:** REQ-63, REQ-66, REQ-32  
**Work:**
- Implement `src/canvas/CarSprite.ts`:
  - `drawCar(ctx, sheet, carName, x, y, alpha)` — draws vehicle sprite at given position and opacity.
  - `computeCarY(progress: number, totalChars: number, trackHeight: number, startY: number): number` — `startY − (progress / totalChars) × trackHeight`.
- Implement the full canvas layout in `RaceScreen`: track, player car, ghost car (if active), nitro bar overlay.

**Tests:**
- `computeCarY(0, 100, 500, 550)` → 550 (start).
- `computeCarY(100, 100, 500, 550)` → 50 (finish).
- `computeCarY(50, 100, 500, 550)` → 300 (midpoint).

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(canvas): implement car sprite drawing and car position formula`

---

### Task 2.5 — Plain race screen (typing only, no UI polish)
**Satisfies:** REQ-25, REQ-26, REQ-28, REQ-32, REQ-34–43, REQ-66, REQ-67  
**Work:**
- Implement `src/components/screens/RaceScreen.tsx` and `src/hooks/useTypingEngine.ts`.
- State machine: COUNTDOWN → RACING ↔ STALLED → FINISHED.
- `keydown` handler attached on mount; `Backspace`, `Space`, `'`, `/` suppressed (except while dialog open); printable single-char keys scored.
- `elapsedMs` = `performance.now() − raceStartTime − totalPausedMs`.
- Passage text displayed with per-character correct/incorrect/pending styling: incorrect char is red + underline.
- No results navigation yet (phase 4).

**Tests (Testing Library):**
- Correct key advances cursor.
- Wrong key sets STALLED; correct key un-stalls.
- Final correct key from STALLED sets FINISHED.
- Backspace does not change cursor.
- Space does not scroll (can't test scroll, but `preventDefault` is called).
- Keys with `length > 1` do not score.

**Docs:** README updated with "run dev" instructions.  
**Commit:** `feat(race): implement race screen with typing engine integration`

---

### Task 2.6 — Countdown component
**Satisfies:** REQ-25, REQ-26, REQ-27, REQ-29, REQ-30  
**Work:**
- Implement `src/components/ui/Countdown.tsx`: renders "3", "2", "1", "Go" at 1-second intervals; calls `onGo` callback when complete.
- Under `prefers-reduced-motion: reduce`: skip CSS transition but still wait the full duration.
- Announce each value via `aria-live="assertive"`.
- Escape during countdown opens leave-race dialog; dismissing resets the countdown from 3.

**Tests:**
- After ~3 s (using fake timers), `onGo` is called.
- Under reduced-motion, no CSS transition class applied.
- Escape triggers `onEscapeRequest`.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ui): implement countdown component`

---

### Task 2.7 — Escape / leave-race dialog
**Satisfies:** REQ-31, REQ-32, REQ-33, REQ-33a, REQ-41  
**Work:**
- Implement the leave-race confirmation dialog (inline in `RaceScreen` or as `src/components/ui/LeaveRaceDialog.tsx`).
- On open: pause clock (record `pauseStart`); initial focus on "Stay in race" button; trap focus within dialog.
- Escape again → dismiss (same as "Stay in race").
- "Leave race" → navigate home without saving.
- On dismiss: `totalPausedMs += performance.now() − pauseStart`; resume from exact previous state.
- During COUNTDOWN dismiss: restart countdown from 3.

**Tests:**
- Opening dialog suspends scoring; a correct key typed while open does not advance cursor.
- `totalPausedMs` correctly accumulates across two pauses.
- Escape within dialog closes it without leaving.
- Initial focus is on "Stay in race" button.
- Tab from "Stay in race" goes to "Leave race" and wraps back.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(race): implement leave-race dialog with pause, focus trap, and Escape-to-dismiss`

---

## Phase 3 — Ghost recording and replay

### Task 3.1 — Ghost recording after a run
**Satisfies:** REQ-70, REQ-72  
**Work:**
- After FINISHED in `RaceScreen` (or in `useTypingEngine`): call `buildGhost(...)` from `engine/ghost.ts`.
- Call `shouldReplaceGhost`; if true, save via `IStorage`.
- Update `passageBests` for the passage (raw WPM and stars).
- Ghost `elapsedMs` values use the pause-adjusted formula.

**Tests:**
- After a run faster than the stored ghost, `IStorage.save` is called with an updated ghost.
- After a slower run, the ghost is unchanged.
- `passageBests` is updated after every free-race run.
- Paused time is excluded from ghost event timestamps.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ghost): record ghost and update passageBests after run`

---

### Task 3.2 — Ghost replay on race screen
**Satisfies:** REQ-71, REQ-72, REQ-73  
**Work:**
- Load ghost from storage in `PreRaceScreen` when "Race your best" is selected; pass to `RaceScreen`.
- In the game loop, call `interpolateGhost(ghost, elapsedMs, totalChars)` and draw ghost car at the resulting Y with `globalAlpha = 0.5` and "(GHOST)" label.
- Ghost uses pause-adjusted `elapsedMs`.

**Tests:**
- Ghost car Y matches `interpolateGhost` output at a given `elapsedMs`.
- Ghost car remains within canvas bounds at any progress value (0–totalChars).
- With no ghost loaded, no ghost car is drawn.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(ghost): implement ghost replay on race canvas`

---

## Phase 4 — Results screen and heatmap

### Task 4.1 — Results screen
**Satisfies:** REQ-74, REQ-75, REQ-76, REQ-77, REQ-81, REQ-82, REQ-83  
**Work:**
- Implement `src/components/screens/ResultsScreen.tsx`.
- Display: WPM (displayed), accuracy (displayed), time, nitro boosts, stars.
- "New best!" — shown when `run.wpm > passageBests[id].bestWpm` and a previous best exists.
- "Level up!" — shown when the run triggered a level-up.
- Both indicators: text label + icon, never icon/colour alone.
- Announce result on mount via `aria-live="polite"`.
- Results in `<dl>`.
- "Race again" and "Home" buttons.

**Tests:**
- "New best!" present when new raw WPM > stored bestWpm.
- "New best!" absent on first completion.
- "New best!" absent when new WPM ≤ stored best.
- "Level up!" present when progression engine returns `shouldLevelUp`.
- `<dl>` present with correct `<dt>`/`<dd>` pairs.
- Both indicators have text content that survives `filter: grayscale(1)` (checked by asserting text node is non-empty, not by visual CSS).

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(results): implement results screen with stars, New best!, Level up!`

---

### Task 4.2 — Keyboard heatmap
**Satisfies:** REQ-78, REQ-79, REQ-80  
**Work:**
- Implement `src/components/ui/HeatmapDisplay.tsx`.
- Uses `buildKeyStats` from `engine/heatmap.ts`.
- Keys with ≥ 3 attempts: colour intensity + average-ms label.
- Keys with < 3 attempts: neutral, no label.
- Finds weakest key via `findWeakestKey`; looks up a matching drill passage from data; displays it as a suggestion.

**Tests:**
- Key with 2 attempts renders with neutral class and no label.
- Key with 3 attempts renders with intensity class and label.
- Weakest key's drill passage suggestion is present in the DOM.
- With all keys < 3 attempts, no suggestion is rendered.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(results): implement keyboard heatmap and drill suggestion`

---

## Phase 5 — Placement drive, profiles, free race, missions, progress screen

### Task 5.1 — Player profile flow
**Satisfies:** REQ-05–REQ-14  
**Work:**
- Implement `HomeScreen.tsx`: lists profiles; "Create profile" button (disabled at 40); select active profile.
- Implement profile creation form: generated default nickname, reroll button, text input, trim + validate (1–20 chars, unique case-insensitive, no empty).
- Implement `ProfileSettingsScreen.tsx`: switch profile, redo placement, delete another profile (non-active only, with confirmation dialog).
- Implement `deleteProfile` confirmation dialog with correct copy.
- Touch-only device detection → dismissible warning overlay with "Continue anyway".

**Tests:**
- Saving nickname with leading spaces stores trimmed version.
- Duplicate nickname (case-insensitive) shows error.
- 40 profiles → create button disabled.
- Delete button absent for active profile.
- Delete confirmation: cancelling leaves profile; confirming removes it and its progress.
- Touch-device warning: "Continue anyway" dismisses overlay and renders home screen.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(profiles): implement player profile creation, settings and deletion flow`

---

### Task 5.2 — Placement drive
**Satisfies:** REQ-15–REQ-19  
**Work:**
- Implement `PlacementScreen.tsx`: shows a fixed placement passage; runs the race (countdown + typing engine); on FINISHED computes level from displayed WPM against `LEVELS[].placementWpmThreshold`; sets `placementComplete = true`; saves progress; navigates to home.
- Placement run: no RunSummary saved, no ghost updated, no streak contribution.

**Tests:**
- Completing placement with displayed WPM = 25 assigns the correct level per `LEVELS`.
- After placement, `placementComplete === true` in storage.
- No RunSummary or ghost entry created for the placement passage.
- Streak count unchanged after placement.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(placement): implement placement drive and level assignment`

---

### Task 5.3 — Free race flow
**Satisfies:** REQ-57–REQ-62  
**Work:**
- Implement `FreeRaceListScreen` (or inline in `HomeScreen`): lists passages for the player's current and all lower level bands; each row shows title, best WPM/stars from `passageBests`, ghost indicator.
- Implement `PreRaceScreen.tsx`: passage title, 60-char preview, best WPM/stars, "Start", "Race your best" (iff ghost exists), "Back".
- After FINISHED: update `passageBests`; update streak; check level-up; save RunSummary; navigate to ResultsScreen.

**Tests:**
- Level-5 player (band 4–6) sees bands 1–3 and 4–6 passages; band 7–10 passages absent.
- Pre-race screen shows "Race your best" only after first run.
- "Back" navigates to list without recording a run.
- `passageBests` updated after run; list entry reflects new best.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(freerace): implement free-race list, pre-race screen and post-run persistence`

---

### Task 5.4 — Driving school missions
**Satisfies:** REQ-84–REQ-89  
**Work:**
- Implement `MissionsScreen.tsx`: grouped list; locked/unlocked state per key group; stars per mission.
- Implement `FingerGuide.tsx`: renders keyboard diagram; highlights finger for current expected char using `MissionDef.fingerGuide`; shape + label (not colour alone).
- After mission FINISHED: update `missionStars`; update streak; check level-up; save RunSummary; navigate to ResultsScreen.
- Unlock rule: first mission always open; each next requires ≥1 star on previous; all open at level 5+.

**Tests:**
- Level-3 player, 0 stars on mission 1 → mission 2 locked.
- After earning 1 star on mission 1 → mission 2 unlocked.
- Level-5 player → all missions unlocked.
- FingerGuide: disabling CSS colour leaves finger label readable (assert text content non-empty on highlighted finger).
- Mission star target uses override when present; falls back to `LevelConfig` when absent.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(missions): implement driving school missions with unlock rules and finger guide`

---

### Task 5.5 — Progress screen
**Satisfies:** REQ-90b, REQ-90c  
**Work:**
- Implement `ProgressScreen.tsx`: shows current level, streak count, last 10 runs (reverse chrono) with date, passage title, WPM (displayed), accuracy (displayed), stars; "Back" button.
- Link from `HomeScreen`.
- Passage titles looked up from `passages.ts` by `passageId`.

**Tests:**
- Three runs → all three shown in correct order.
- Eleven runs → only the 10 most recent shown.
- Level and streak values match `PlayerProgress`.
- All content reachable by Tab.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(progress): implement progress screen`

---

### Task 5.6 — Asset error screen
**Satisfies:** REQ-04  
**Work:**
- Implement the asset-load error screen in `App.tsx`: if any spritesheet fails to load, render "Could not load game assets. Please refresh the page." fullscreen; no game UI visible.

**Tests:**
- When `assetLoader` rejects, `App` renders only the error message; no canvas or home screen present.

**Docs:** None beyond CHANGELOG.  
**Commit:** `feat(app): implement asset-load error screen`

---

### Task 5.7 — Tune level thresholds and passage content
**Satisfies:** REQ-15, REQ-50, REQ-55  
**Work:**
- Play-test placement drive at each intended level to calibrate `placementWpmThreshold` values in `data/levels.ts`.
- Set `speedStarWpm` and `accuracyStar` per level to values appropriate for 10–16 year olds.
- Expand passage set if any letter a–z is untagged or any band has fewer than 5 passages.
- Run `npm run validate-passages`; must exit 0.

**Tests:** `npm run validate-passages` passes; Vitest test on `LEVELS` checks all 10 entries have plausible non-zero values.  
**Docs:** Record calibration rationale in CHANGELOG.  
**Commit:** `feat(data): calibrate level thresholds and complete passage coverage`

---

## Phase 6 — Testing, accessibility, documentation review, v1 tag

### Task 6.1 — Accessibility audit
**Satisfies:** REQ-101–REQ-105  
**Work:**
- Run `axe-core` (or `@axe-core/react`) against each screen in a Vitest + jsdom or Playwright test.
- Fix any WCAG AA contrast violations.
- Verify all interactive elements are Tab-reachable.
- Verify passage font ≥ 18 px and finger guide ≥ 14 px.
- Verify `filter: grayscale(1)` leaves heatmap, stars, "New best!", "Level up!" distinguishable (manual check; note in CHANGELOG).
- Verify reduced-motion behaviour (manual check; note in CHANGELOG).

**Tests:** Automated contrast audit reports zero AA violations.  
**Docs:** Record accessibility audit result in CHANGELOG.  
**Commit:** `fix(a11y): address accessibility audit findings`

---

### Task 6.2 — Screen reader annotation pass
**Satisfies:** REQ-94–REQ-97  
**Work:**
- Confirm `aria-live="assertive"` on countdown region.
- Confirm `aria-live="polite"` on error-announcement region (fires "Expected «char»" on wrong key; passage text node is NOT the live region).
- Confirm `aria-live="polite"` on results region (announces on mount).
- Confirm `<dl>` on results screen.
- Manual smoke test with a screen reader; note results in CHANGELOG.

**Tests:** Testing Library: wrong key → error region text = "Expected f" (or relevant char); passage text unchanged.  
**Docs:** Screen reader smoke-test notes in CHANGELOG.  
**Commit:** `fix(a11y): complete screen reader annotation`

---

### Task 6.3 — Browser compatibility check
**Satisfies:** REQ-03  
**Work:**
- Build the app and serve from `dist/`.
- Manually smoke-test on latest stable Chrome, Edge, and Firefox on desktop.
- Document Safari result (best-effort).
- Fix any compatibility issues found.

**Tests:** None automated; results recorded in CHANGELOG.  
**Docs:** Add compatibility matrix to README.  
**Commit:** `chore: browser compatibility smoke test and fixes`

---

### Task 6.4 — Network and safety audit
**Satisfies:** REQ-98–REQ-100, REQ-106–REQ-108  
**Work:**
- Open Network tab in devtools during a full play-through; confirm:
  - All asset requests go to the app's own origin.
  - Zero requests after startup asset load.
  - Zero requests with a non-empty body at any point.
- Code review: confirm no ad SDK, analytics, telemetry, or chat UI.

**Tests:** None automated; results recorded in CHANGELOG.  
**Docs:** Note audit pass in CHANGELOG.  
**Commit:** `chore: network and safety audit`

---

### Task 6.5 — Full documentation review
**Satisfies:** Definition of done  
**Work:**
- Review and update `docs/architecture.md` to match the final implementation.
- Review and finalise `docs/requirements.md` (mark as approved/implemented).
- Ensure `CHANGELOG.md` has an entry for every task.
- Write a full README: project overview, screenshots (placeholder), tech stack, folder structure, `npm` commands, known limitations.

**Tests:** None.  
**Docs:** All three doc files updated.  
**Commit:** `docs: final documentation review and README completion`

---

### Task 6.6 — v1 release tag
**Satisfies:** All  
**Work:**
- Run the full test suite: `npm run test -- --run`.
- Run `npm run lint`.
- Run `npm run build`.
- Run `npm run validate-passages`.
- Confirm zero failures.
- Move CHANGELOG `[Unreleased]` section to `[1.0.0] — YYYY-MM-DD`.

**Tests:** All pass.  
**Docs:** CHANGELOG `[1.0.0]` section written.  
**Commit:** `chore: release v1.0.0`  
**Tag:** `git tag v1.0.0`
