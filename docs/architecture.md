# Typing Race — Architecture (v1, revision 4)

> Status: approved.

---

## 0. Asset inventory

### Spritesheets (the only files loaded at runtime)

| File | Contents |
|---|---|
| `Spritesheets/spritesheet_tiles.png` + `.xml` | All road, terrain, and grass tiles — each **128 × 128 px** |
| `Spritesheets/spritesheet_vehicles.png` + `.xml` | All cars and motorcycles |
| `Spritesheets/spritesheet_objects.png` + `.xml` | Barriers, cones, barrels, tents, trees, tribunes, skidmarks, lights |
| `Spritesheets/spritesheet_characters.png` + `.xml` | Racer/character portraits (UI only) |

No individual PNGs are loaded at runtime. All four spritesheets and their XML atlases are loaded from the app's own origin at startup. No cross-origin asset requests are made.

### Tile size
Every tile is **128 × 128 px**.

### Vehicle sizes (from XML)

| Sprite | Width | Height | Orientation |
|---|---|---|---|
| `car_*_1` (large) | 71 px | 131 px | Faces **up** |
| `car_*_small_*` | ~39–40 px | ~62–70 px | Faces **up** |
| `motorcycle_*` | 44 px | 100 px | Faces **up** |

All vehicles face upward in the spritesheet. The track scrolls downward for a forward-motion illusion; no rotation is needed.

### Verified tile plan — three-column lane layout

Lane width is configurable via `LANE_CENTRE_COLS` (number of centre columns between the two kerb edges). Default is 2, giving 4 × 128 = 512 px total — wide enough for two 71 px cars side by side.

Every tile listed below was viewed and confirmed before inclusion.

| Column | Straight tile | Finish-line tile | Confirmed content |
|---|---|---|---|
| Left edge | `road_asphalt75` | `road_asphalt69` | Straight: left kerb pillar, plain asphalt body. Finish: left kerb pillar + chequered band. |
| Centre × N | `road_asphalt85` | `road_asphalt70` | Straight: flat asphalt, no kerbs. Finish: chequered band, no kerbs. |
| Right edge | `road_asphalt73` | `road_asphalt71` | Straight: right kerb pillar, plain asphalt body. Finish: right kerb pillar + chequered band. |

Grass shoulder: `land_grass04` (plain green, faint leaf texture) tiles left and right of the lane.

Scenery objects (`tribune_full`, `tree_large`, `cone_straight`, `barrier_red_race`) drawn from `spritesheet_objects` at fixed canvas positions — not scroll-relative.

**Finish line is fixed at canvas top. Start line is one finish-line row at canvas bottom. Scrolling is decorative only** — car positions are computed from typing progress, not scroll offset.

Seamless tiling is confirmed by a test strip rendered at the start of Phase 2, before any game logic is connected.

---

## 1. Platform scope

v1 targets **desktop and laptop with a physical keyboard**, English language, QWERTY layout. On touch-only devices (detected via `navigator.maxTouchPoints > 0 && !window.matchMedia('(hover: hover)').matches`) a dismissible warning is shown with a "Continue anyway" button.

---

## 2. Folder structure

```
typing-race/
├── public/
│   └── assets/racing-pack/Spritesheets/
├── src/
│   ├── engine/                      ← pure TS, zero browser/React imports
│   │   ├── typing.ts                ← character checker, stall logic
│   │   ├── scoring.ts               ← WPM, accuracy, nitro streak
│   │   ├── ghost.ts                 ← GhostEvent[] record + interpolate
│   │   ├── missions.ts              ← mission pass/fail evaluation
│   │   ├── placement.ts             ← placement drive, level assignment
│   │   └── heatmap.ts               ← per-key error/slowness aggregation
│   ├── data/
│   │   ├── passages.ts              ← Passage[] constant
│   │   ├── missions.ts              ← MissionDef[] constant
│   │   └── levels.ts                ← LevelConfig[] (see §3)
│   ├── storage/
│   │   ├── IStorage.ts              ← interface (see §9)
│   │   └── LocalStorage.ts          ← localStorage implementation
│   ├── canvas/
│   │   ├── TrackRenderer.ts         ← interface + AsphaltTrackRenderer
│   │   ├── SpriteSheet.ts           ← XML-atlas loader, drawSprite()
│   │   ├── CarSprite.ts             ← player/ghost car from atlas
│   │   └── GameLoop.ts              ← rAF wrapper with injectable tick
│   ├── components/
│   │   ├── screens/
│   │   │   ├── HomeScreen.tsx
│   │   │   ├── ProfileSettingsScreen.tsx
│   │   │   ├── PlacementScreen.tsx
│   │   │   ├── PreRaceScreen.tsx    ← Start / Race your best
│   │   │   ├── RaceScreen.tsx
│   │   │   ├── ResultsScreen.tsx
│   │   │   ├── ProgressScreen.tsx   ← level, streak, last 10 runs
│   │   │   └── MissionsScreen.tsx
│   │   ├── ui/
│   │   │   ├── Countdown.tsx
│   │   │   ├── TypingArea.tsx
│   │   │   ├── NitroBar.tsx
│   │   │   ├── HeatmapDisplay.tsx
│   │   │   ├── StarBadge.tsx
│   │   │   └── FingerGuide.tsx
│   │   └── App.tsx
│   ├── hooks/
│   │   ├── useTypingEngine.ts
│   │   └── useGameLoop.ts
│   └── main.tsx
├── docs/
│   └── architecture.md
├── CHANGELOG.md
└── README.md
```

**Module boundary rule:** `src/engine/` and `src/data/` have no imports from `src/components/`, `src/canvas/`, or any browser global. Timing values are passed in as parameters, never read from globals inside engine functions.

---

## 3. Data models

```ts
// ── Passages ────────────────────────────────────────────────────────────────

interface Passage {
  id: string;
  title: string;       // short display name shown in passage lists
  text: string;        // single line, no newlines, ASCII printable only
  tags: string[];      // e.g. ["home-row", "level-1", "a", "s", "d"]
  band: 1 | 4 | 7;     // level-band start: 1 = levels 1–3, 4 = levels 4–6, 7 = levels 7–10
  wordCount: number;   // cached at build time
}

// ── Level configuration (data/levels.ts) ────────────────────────────────────

// One entry per level (index 0 = level 1).
interface LevelConfig {
  level: number;                // 1–10
  placementWpmThreshold: number; // minimum WPM to reach this level from placement
  speedStarWpm: number;          // WPM needed for the speed star on free-race runs
  accuracyStar: number;          // accuracy fraction needed for the accuracy star (e.g. 0.95)
}

// MissionDef.starTargets may override speedStarWpm and accuracyStar for that mission.

// ── Keystrokes ───────────────────────────────────────────────────────────────

// elapsedMs is 0-based from Go.
// elapsedMs = performance.now() − raceStartTime − totalPausedMs
// (pausedMs accumulates each time the Escape dialog is open)
interface KeystrokeEvent {
  charIndex: number;
  expected: string;
  actual: string;
  correct: boolean;
  elapsedMs: number;
}

// ── Run storage ──────────────────────────────────────────────────────────────

interface KeyStats {
  key: string;
  attempts: number;
  errors: number;
  totalMs: number;     // sum of inter-keystroke intervals for this key
}

// Stored for free-race and mission runs only.
// Placement drive runs are not stored as RunSummary.
interface RunSummary {
  id: string;
  passageId: string;
  startedAt: number;   // Unix ms
  durationMs: number;
  wpm: number;         // unrounded; display value is Math.round(wpm)
  accuracy: number;    // unrounded fraction; display value is Math.round(accuracy*100)
  nitroBoosts: number;
  keyStats: KeyStats[];
}

// ── Ghost ────────────────────────────────────────────────────────────────────

// One entry per CORRECT keystroke from the best run.
// Progress = charIndex + 1.
// Before first event: progress = 0. After last event: progress = totalChars.
interface GhostEvent {
  charIndex: number;
  elapsedMs: number;   // ms from Go, excluding paused time
}

interface Ghost {
  runId: string;
  passageId: string;
  wpm: number;         // unrounded; used for best-run comparison
  events: GhostEvent[];
}

// ── Nitro state ───────────────────────────────────────────────────────────────

interface NitroState {
  streak: number;        // consecutive error-free words completed
  wordClean: boolean;    // no errors in the current (incomplete) word
  active: boolean;       // nitro boost is currently running
  remainingMs: number;   // ms left on current boost animation
}

// updateNitroStreak(state: NitroState, event: KeystrokeEvent, passage: string): NitroState
// Returns a new NitroState. fired = (active was just set to true this call).
// First key's elapsedMs is measured from Go (elapsedMs in KeystrokeEvent).

type FingerMap = Record<
  | 'left-pinky' | 'left-ring' | 'left-middle' | 'left-index' | 'left-thumb'
  | 'right-thumb' | 'right-index' | 'right-middle' | 'right-ring' | 'right-pinky',
  string[]
>;

// speedStarWpm and accuracyStar are optional overrides; if absent, LevelConfig values are used.
interface StarTargets {
  finish: true;
  accuracyStar?: number;    // override LevelConfig.accuracyStar for this mission
  speedStarWpm?: number;    // override LevelConfig.speedStarWpm for this mission
}

interface MissionDef {
  id: string;
  title: string;
  description: string;
  passageId: string;
  keyGroup: 'home' | 'top' | 'bottom' | 'numbers' | 'punctuation';
  fingerGuide: FingerMap;
  starTargets: StarTargets;
}

// ── Profiles and progress ────────────────────────────────────────────────────

interface PlayerProfile {
  id: string;
  nickname: string;
  createdAt: number;
}

interface PlayerProgress {
  storageVersion: number;
  profileId: string;
  level: number;                              // 1–10
  consecutiveThreeStarStreak: number;         // counts only current-band runs; resets on non-3-star current-band run; resets to 0 on level-up
  summaries: RunSummary[];                    // capped at 50; free-race and mission runs only
  ghosts: Record<string, Ghost>;
  missionStars: Record<string, 0 | 1 | 2 | 3>;
  passageBests: Record<string, {              // not subject to 50-summary cap
    bestWpm: number;                          // raw; updated when new raw WPM is strictly greater
    bestStars: 0 | 1 | 2 | 3;               // updated when new stars are strictly greater
  }>;
  placementComplete: boolean;
}

// ── completeRun ───────────────────────────────────────────────────────────────

// Pure function that owns all post-run state transitions.
// Called by the race screen after FINISHED for free-race and mission runs only.
// Returns updated progress and computed result flags.
interface CompleteRunResult {
  progress: PlayerProgress;   // updated copy (do not mutate input)
  stars: 0 | 1 | 2 | 3;
  newBest: boolean;           // true iff run.wpm > previous passageBests[id].bestWpm AND a previous best existed
  levelUp: boolean;           // true iff level was incremented
  updatedGhost: Ghost | null; // non-null iff ghost was replaced
}

// completeRun(
//   progress: PlayerProgress,
//   run: RunSummary,
//   passage: Passage,
//   levelConfigs: LevelConfig[],
//   keystrokes: KeystrokeEvent[],     // full list; used to build ghost; discarded after
//   missionDef?: MissionDef
// ): CompleteRunResult
//
// Step order inside completeRun:
//   1. evaluateStars (displayed WPM/accuracy)
//   2. newBest check against passageBests
//   3. update passageBests (bestWpm and bestStars where strictly greater)
//   4. append run to summaries; evict oldest if > 50
//   5. updateStreak; shouldLevelUp → if true: level++, streak = 0
//   6. buildGhost / shouldReplaceGhost → update ghosts if faster
//   7. if missionDef and stars > missionStars[id]: update missionStars[id]
//   8. return { progress (new copy), stars, newBest, levelUp, updatedGhost }
```

---

## 4. Countdown and timing

### Countdown sequence
On entering a race the game enters `COUNTDOWN` state. `Countdown.tsx` renders "3 → 2 → 1 → Go" at 1-second intervals.

The `keydown` handler is attached from the moment COUNTDOWN begins. During COUNTDOWN, `Space`, `'`, `/`, and `Backspace` are suppressed via `preventDefault`; all other keystrokes pass through without being scored. `Escape` during COUNTDOWN opens the leave-race dialog (see §5).

`raceStartTime = performance.now()` is set when Go fires. Ghost replay also starts at Go.

Under `prefers-reduced-motion: reduce`: numbers appear without a fade animation but the full 3-second wait elapses.

The countdown is announced via `aria-live="assertive"`.

### Pause and timing formula
When the Escape dialog opens, the race clock and ghost replay are paused. `pauseStart = performance.now()` is recorded. When the dialog is dismissed (resume), `totalPausedMs += performance.now() − pauseStart`.

All timing uses:
```
elapsedMs = performance.now() − raceStartTime − totalPausedMs
```

This formula applies to `KeystrokeEvent.elapsedMs`, `GhostEvent.elapsedMs` during recording, and the ghost interpolation clock during replay. The game loop also passes `elapsedMs` (not raw `now`) to the ghost interpolator.

### Escape dialog focus and keyboard behaviour
When the Escape dialog opens:
- Initial focus is set programmatically to the **"Stay in race"** button.
- Focus is **trapped** within the dialog: Tab and Shift+Tab cycle only between its buttons.
- Pressing **Escape again** while the dialog is open closes it (same as clicking "Stay in race").
- `Space` and `Enter` activate the focused button.
- All game-typing keystrokes (`Space`, `'`, `/`, `Backspace`, printable chars) are suppressed or ignored while the dialog is open (they do not `preventDefault` on typing keys so they can activate buttons normally).

If the player dismisses the dialog during COUNTDOWN, the countdown resets to 3 and a fresh `raceStartTime` will be set at the new Go.

### Timing sources
- `KeystrokeEvent.elapsedMs = performance.now() − raceStartTime − totalPausedMs`.
- RAF `DOMHighResTimeStamp` drives smooth visual interpolation only; never stored in a `KeystrokeEvent` or `GhostEvent`.
- Frame counts are never used for timing or position.

---

## 5. Input handling

Passages are **single-line** — no newlines, no Enter expected.

The `keydown` handler is attached from COUNTDOWN through FINISHED.

| Key | COUNTDOWN | RACING / STALLED | Dialog open |
|---|---|---|---|
| `Space`, `'`, `/` | `preventDefault`, ignore | `preventDefault`, score | `Space` activates dialog button |
| `Backspace` | `preventDefault`, ignore | `preventDefault`, ignore | pass through |
| `Escape` | open leave-race dialog; pause clock | open leave-race dialog; pause clock | — |
| `Enter` | — | — | activates dialog button |
| Printable single-char (no Ctrl/Meta) | ignore | score | ignore |
| `event.repeat === true` | ignore | ignore | ignore |
| Lone modifier / function key / arrow | pass through | pass through | pass through |

**"Score"**: record `KeystrokeEvent`, advance car if correct, stall if wrong.

---

## 6. Race state machine

```
         ┌────────────┐
    ───► │ COUNTDOWN  │  keydown attached; Escape → PAUSED_DIALOG
         └─────┬──────┘  (dismiss during COUNTDOWN → restart countdown from 3)
               │ Go fires; raceStartTime = performance.now()
         ┌─────▼──────┐
    ┌───►│   RACING   │◄──────────────────────────────┐
    │    └──┬──────┬──┘                               │
    │       │      │ Escape                           │ resume
    │  wrong│ ┌────▼──────┐                           │
    │   key │ │   PAUSED  │ ──────────────────────────┘
    │       │ │   _DIALOG │ confirm → exit without save
    │    ┌──▼─┴──────┐
    │    │  STALLED  │  car freezes
    │    └─────┬─────┘
    └──────────┘ correct key
               │ final char correct (RACING or STALLED)
         ┌─────▼──────┐
         │  FINISHED  │  → compute RunSummary → ResultsScreen
         └────────────┘
```

FINISHED is reachable from RACING or STALLED. PAUSED_DIALOG is reachable from COUNTDOWN, RACING, and STALLED; resuming returns to the state that was active before the dialog opened.

**Overlay states (parallel):**
- `NITRO_ACTIVE` — fires after 5 consecutive error-free words; 1.5 s velocity multiplier, visual only.
- `GHOST_RUNNING` — active when the player chose "Race your best" on the pre-race screen.

---

## 7. Pre-race screen

Before the countdown begins, a `PreRaceScreen` is shown for the selected passage. It displays:
- Passage title and first 60 characters as a preview.
- Best WPM and star count for this passage (from stored summaries), or "—" if never played.
- **"Start"** button — begins the countdown.
- **"Race your best"** button — shown only when a `Ghost` exists for this passage; begins the countdown with ghost replay active.

Navigating away from the pre-race screen (back to the passage list) does not start a countdown or create any run record.

---

## 8. Game loop (frame-rate independent)

```
GameLoop.start(callback)
  └─ requestAnimationFrame(tick)
       └─ tick(now: DOMHighResTimeStamp)
            ├─ if paused: skip update, render freeze frame
            ├─ deltaMs = now − lastTime  (capped at 100 ms)
            ├─ elapsedMs = now − raceStartTime − totalPausedMs
            ├─ callback({ deltaMs, elapsedMs })
            │    ├─ car Y   = startY − (charProgress / totalChars) × trackHeight
            │    ├─ ghost Y = interpolate(ghost.events, elapsedMs)
            │    ├─ nitro countdown (deltaMs)
            │    └─ render canvas
            └─ requestAnimationFrame(tick)
```

`GameLoop` accepts an injectable `tickFn` for unit tests.

---

## 9. Ghost recording and replay

### Progress convention
Ghost progress = `charIndex + 1`. Before first event: 0. After last event: `totalChars`. Unit tests cover both boundaries.

### elapsedMs in ghost events
`GhostEvent.elapsedMs` is recorded as `performance.now() − raceStartTime − totalPausedMs` at the moment of each correct keystroke. Paused time is excluded, so ghost replay is faithful to actual typing pace.

### Recording
After the run, `ghost.ts` filters correct-only `KeystrokeEvent`s and builds `GhostEvent[]`. Ghost is saved when `run.wpm > existingGhost.wpm` (unrounded comparison). Full `KeystrokeEvent[]` is then discarded; run stored as `RunSummary`.

Placement drive runs do not update ghosts.

### Replay
Load `Ghost` before the race. Each frame: interpolate `GhostEvent[]` against `elapsedMs` (paused time excluded) → ghost canvas Y.

Ghost car: `globalAlpha = 0.5`, contrasting colour, "(GHOST)" label.

**Ghost far ahead or behind:** both cars always visible simultaneously on fixed-height canvas.

---

## 10. Storage interface and profiles

```ts
interface IStorage {
  listProfiles(): PlayerProfile[];
  createProfile(nickname: string): PlayerProfile;
  deleteProfile(profileId: string): void;  // also deletes progress; UI confirms first
  load(profileId: string): PlayerProgress | null;
  save(progress: PlayerProgress): void;
  clear(profileId: string): void;
}
```

Profile list stored under `typing-race-v1:profiles`. Progress stored under `typing-race-v1:<profileId>`.

`load()` wraps all JSON access in `try/catch`; returns `null` on any error.

`deleteProfile` removes both profile entry and progress atomically. The active profile cannot be deleted (UI enforces this — the delete button is absent from the DOM for the active profile).

---

## 11. Scoring and star/level evaluation

- **WPM (raw)** = (correct characters ÷ 5) ÷ elapsed minutes (unrounded float).
- **WPM (displayed)** = `Math.round(rawWpm)`.
- **Accuracy (raw)** = correct keystrokes ÷ total keystrokes (unrounded fraction).
- **Accuracy (displayed)** = `Math.round(rawAccuracy × 100)` percent.

**Star checks use displayed (rounded) values:**
- Speed star: `displayedWpm >= LevelConfig.speedStarWpm` (or mission override).
- Accuracy star: `displayedAccuracy >= Math.round(threshold × 100)`.

**"New best!" rule:** shown when `run.wpm > passageBests[passageId].bestWpm` (raw comparison). Not shown on first completion of a passage (no previous best exists).

**passageBests:** updated after every free-race and mission run. `bestWpm` replaced when `run.wpm > current.bestWpm`; `bestStars` replaced when `run.stars > current.bestStars`. Not subject to the 50-summary cap. Free-race list and pre-race screen read from this map, not from `summaries`.

**Level-up streak rule (architecture §6):** Only runs on passages in the player's **current level band** increment or reset the streak. Runs on lower-band passages are ignored for streak purposes. `consecutiveThreeStarStreak` is incremented after a 3-star current-band run and reset to 0 after a non-3-star current-band run.

---

## 12. TrackRenderer interface

```ts
interface TrackRenderer {
  render(ctx: CanvasRenderingContext2D, options: TrackRenderOptions): void;
}

interface TrackRenderOptions {
  scrollOffset: number;
  canvasWidth: number;
  canvasHeight: number;
}

const LANE_CENTRE_COLS = 2;
```

`trackHeight` = pixel distance from centre of car at start position to centre of car at finish position. `carY = startY − (charProgress / totalChars) × trackHeight`.

Column layout unchanged from revision 3.

Under `prefers-reduced-motion: reduce`: `scrollOffset` ignored; car jumps to position each frame.

---

## 13. Accessibility

| Concern | Approach |
|---|---|
| Colour as only signal | Correct/incorrect: colour + underline/bold. Stars: icon + text. Ghost: colour + label. Heatmap: colour + ms label. |
| Reduced motion | Countdown instant; track scroll and nitro shake off; car jumps. |
| Font size | Passage ≥ 18 px; finger guide ≥ 14 px. |
| Keyboard-only | All screens Tab/Enter navigable. |
| Contrast | WCAG AA (4.5 : 1); verified Phase 6. |
| Screen reader | Countdown: `aria-live="assertive"`. Errors: `aria-live="polite"` ("Expected «char»"). Results: `aria-live="polite"` on mount; `<dl>`. Passage text: not a live region. |
| Touch-only | Dismissible warning with "Continue anyway". |

---

## 14. Testing strategy

| Layer | Tool | What is tested |
|---|---|---|
| `engine/` | Vitest | Typing checker, stall/unstall, FINISHED from STALLED, WPM/accuracy rounding, ghost interpolation (boundary cases), mission pass/fail, storage migration, pause/resume timing formula |
| `storage/` | Vitest + in-memory `IStorage` | Versioning, migration, run eviction, corrupt-JSON safe load, profile CRUD, deleteProfile removes progress |
| `canvas/` | Vitest + jsdom mock | XML atlas parsing, clipping rect maths |
| React components | Vitest + Testing Library | Countdown keystroke suppression, scoring gating until Go, Escape dialog pause/resume/restart, pre-race screen button visibility, results "Level up!" and "New best!" display, touch-device warning |
| Integration | Manual per phase | Full play-through on Chrome and Edge |

**Key risks:**
1. rAF unavailable in jsdom — `GameLoop` uses injectable tick.
2. Atlas XML silent failure — `SpriteSheet` throws on malformed `<SubTexture>`.
3. Ghost boundary cases — explicit unit tests.
4. `localStorage` quota — cap 50 summaries; eviction tested.
5. Corrupt storage — `load()` returns `null`; never throws.
6. Pause timing accumulated incorrectly across multiple pauses — unit-tested.
7. FINISHED from STALLED — state machine unit-tested.
8. Star/level checks using rounded vs. unrounded values — unit-tested for boundary cases.

---

## 15. Future-compatibility notes

| Future feature | Design provision in v1 |
|---|---|
| Friend rooms (Socket.IO) | `engine/` runs in Node without changes |
| Class races | `Passage` and `RunSummary` have stable IDs |
| Accounts (PostgreSQL) | `IStorage` swap; models serialise to JSON |
| Weekly leagues | `RunSummary.startedAt` on every run |
| More missions | `MissionDef[]` data file, no engine changes |
