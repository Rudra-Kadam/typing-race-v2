# Typing Race — Architecture (v1, revision 3)

> Status: approved, pending task breakdown.

---

## 0. Asset inventory

### Spritesheets (the only files loaded at runtime)

| File | Contents |
|---|---|
| `Spritesheets/spritesheet_tiles.png` + `.xml` | All road, terrain, and grass tiles — each **128 × 128 px** |
| `Spritesheets/spritesheet_vehicles.png` + `.xml` | All cars and motorcycles |
| `Spritesheets/spritesheet_objects.png` + `.xml` | Barriers, cones, barrels, tents, trees, tribunes, skidmarks, lights |
| `Spritesheets/spritesheet_characters.png` + `.xml` | Racer/character portraits (UI only) |

No individual PNGs are loaded at runtime.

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

Every tile listed below was viewed and confirmed before inclusion. `road_asphalt70` and `road_asphalt71` were viewed and confirmed in this session; `road_asphalt73`, `74`, and `76` are retired from the plan.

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

v1 targets **desktop and laptop with a physical keyboard**. On touch-only devices (detected via `navigator.maxTouchPoints > 0 && !window.matchMedia('(hover: hover)').matches`) a friendly interstitial message is shown instead of the game: "Typing Race needs a physical keyboard. Please open it on a laptop or desktop."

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
│   │   └── missions.ts              ← MissionDef[] constant
│   ├── storage/
│   │   ├── IStorage.ts              ← interface (see §8)
│   │   └── LocalStorage.ts          ← localStorage implementation
│   ├── canvas/
│   │   ├── TrackRenderer.ts         ← interface + AsphaltTrackRenderer
│   │   ├── SpriteSheet.ts           ← XML-atlas loader, drawSprite()
│   │   ├── CarSprite.ts             ← player/ghost car from atlas
│   │   └── GameLoop.ts              ← rAF wrapper with injectable tick
│   ├── components/
│   │   ├── screens/
│   │   │   ├── HomeScreen.tsx
│   │   │   ├── PlacementScreen.tsx
│   │   │   ├── RaceScreen.tsx
│   │   │   ├── ResultsScreen.tsx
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
  text: string;        // single line, no newlines
  tags: string[];      // e.g. ["home-row", "beginner"]
  wordCount: number;   // cached at build time
}

// ── Keystrokes ───────────────────────────────────────────────────────────────

// elapsedMs is 0-based from Go (performance.now() − raceStartTime).
interface KeystrokeEvent {
  charIndex: number;   // position in passage.text
  expected: string;
  actual: string;
  correct: boolean;
  elapsedMs: number;
}

// ── Run storage ──────────────────────────────────────────────────────────────

// Per-key aggregate; full keystroke arrays are discarded after ghost extraction.
interface KeyStats {
  key: string;         // the expected character
  attempts: number;    // times this key was the target
  errors: number;      // wrong keypresses while this key was target
  totalMs: number;     // sum of inter-keystroke intervals for this key
}

interface RunSummary {
  id: string;          // uuid
  passageId: string;
  startedAt: number;   // Unix ms
  durationMs: number;  // performance.now() delta
  wpm: number;
  accuracy: number;    // correct keystrokes / total keystrokes
  nitroBoosts: number;
  keyStats: KeyStats[];
}

// ── Ghost ────────────────────────────────────────────────────────────────────

// One entry per CORRECT keystroke from the best run.
// Progress = charIndex + 1 (chars correctly typed so far).
// Before the first event: progress = 0.
// After the last event: progress = totalChars (100 %).
interface GhostEvent {
  charIndex: number;   // 0-based index of the character just typed correctly
  elapsedMs: number;   // ms from Go
}

interface Ghost {
  runId: string;
  passageId: string;
  wpm: number;         // cached for fast best-run comparison
  events: GhostEvent[];
}

// ── Missions ─────────────────────────────────────────────────────────────────

// Maps each finger name to the keys it is responsible for.
type FingerMap = Record<
  | 'left-pinky' | 'left-ring' | 'left-middle' | 'left-index' | 'left-thumb'
  | 'right-thumb' | 'right-index' | 'right-middle' | 'right-ring' | 'right-pinky',
  string[]
>;

// Speed target is derived from player level at runtime; stored as a function
// of level in MissionDef and resolved when displaying or evaluating.
interface StarTargets {
  finish: true;                      // always awarded for completing the passage
  accuracyStar: number;              // e.g. 0.95 = 95 %
  speedStarByLevel: number[];        // index = level − 1; WPM threshold per level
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

// No personal data — nickname only.
interface PlayerProfile {
  id: string;          // uuid; used in storage key
  nickname: string;
  createdAt: number;   // Unix ms
}

interface PlayerProgress {
  storageVersion: number;
  profileId: string;
  level: number;       // 1–10
  summaries: RunSummary[];                    // capped at 50; oldest evicted first
  ghosts: Record<string, Ghost>;             // keyed by passageId
  missionStars: Record<string, 0 | 1 | 2 | 3>;
  placementComplete: boolean;
}
```

---

## 4. Countdown and timing

### Countdown sequence
On entering a race the game enters `COUNTDOWN` state. `Countdown.tsx` renders "3 → 2 → 1 → Go" at 1-second intervals.

The `keydown` handler **is attached from the start of COUNTDOWN** so that `preventDefault` suppresses Space, `'`, `/`, and Backspace throughout the overlay. All keystrokes are otherwise ignored for game logic until `Go` fires.

`raceStartTime = performance.now()` is set the moment the Go signal fires.

Ghost replay also starts at Go.

Under `prefers-reduced-motion: reduce`: numbers appear instantly (no fade animation) but the full 3-second wait still elapses, keeping timing consistent.

The countdown is announced via `aria-live="assertive"` for screen readers.

### Timing sources
- `KeystrokeEvent.elapsedMs = performance.now() − raceStartTime`, captured at handler entry.
- `raceStartTime` is set at Go, not at first keypress.
- RAF `DOMHighResTimeStamp` drives smooth visual interpolation only; never stored in a `KeystrokeEvent` or `GhostEvent`.
- Frame counts are never used for timing or position.

---

## 5. Input handling

Passages are **single-line** — no newlines, no Enter expected.

The `keydown` handler is attached for the lifetime of the race screen (from COUNTDOWN through FINISHED). Its behaviour depends on state:

| Key | During COUNTDOWN | During RACING / STALLED |
|---|---|---|
| `Space`, `'`, `/` | `preventDefault`, ignore | `preventDefault`, score |
| `Backspace` | `preventDefault`, ignore | `preventDefault`, ignore |
| `Escape` | — | Prompt confirmation; if confirmed, exit race without saving |
| Printable single-char (`event.key.length === 1`, no Ctrl/Meta) | ignore | score |
| `event.repeat === true` | ignore | ignore |
| Lone modifier (`Shift`, `Control`, `Alt`, `Meta`, `CapsLock`, `Tab`) | ignore (pass through) | ignore (pass through) |
| Anything else | pass through | pass through |

**"Score" means:** record `KeystrokeEvent`, advance car if correct, stall if wrong.

Only keys where `event.key.length === 1` and neither `event.ctrlKey` nor `event.metaKey` is true are scored. This naturally excludes all control characters, function keys, and OS shortcuts.

---

## 6. Race state machine

```
         ┌────────────┐
    ───► │ COUNTDOWN  │  keydown attached; Space/' /Backspace suppressed;
         │            │  game logic not yet active
         └─────┬──────┘
               │ Go fires; raceStartTime = performance.now()
         ┌─────▼──────┐
    ┌───►│   RACING   │
    │    └─────┬──────┘
    │          │ wrong key
    │    ┌─────▼──────┐
    │    │  STALLED   │  car freezes; expected char red + underline
    │    └─────┬──────┘
    │          │ correct key   ←── FINISHED also reachable from STALLED
    └──────────┘
               │ final char typed correctly (from RACING or STALLED)
         ┌─────▼──────┐
         │  FINISHED  │  → compute RunSummary → ResultsScreen
         └────────────┘
```

FINISHED is reached whenever the final character of the passage is typed correctly, regardless of whether the previous state was RACING or STALLED.

**Overlay states (parallel):**
- `NITRO_ACTIVE` — fires after 5 consecutive error-free words; 1.5 s velocity multiplier on car animation. Visual only.
- `GHOST_RUNNING` — active when a `Ghost` exists for this passage and the player chose "Race your best".

---

## 7. Game loop (frame-rate independent)

```
GameLoop.start(callback)
  └─ requestAnimationFrame(tick)
       └─ tick(now: DOMHighResTimeStamp)
            ├─ deltaMs = now − lastTime  (capped at 100 ms)
            ├─ callback({ deltaMs, elapsedMs })
            │    ├─ car Y   = (charProgress / totalChars) × trackHeight
            │    ├─ ghost Y = interpolate(ghost.events, elapsedMs)
            │    ├─ nitro countdown (deltaMs)
            │    └─ render canvas
            └─ requestAnimationFrame(tick)
```

`GameLoop` accepts an injectable `tickFn` for unit tests (no real rAF needed).

---

## 8. Ghost recording and replay

### Progress convention
Ghost progress at any point in time is `charIndex + 1` — the count of characters correctly typed so far.

- Before the first `GhostEvent`: progress = 0.
- After the last `GhostEvent`: progress = `totalChars` (100 %).
- Between two events: linearly interpolate between `(events[i].charIndex + 1)` and `(events[i+1].charIndex + 1)` using `elapsedMs`.

Both boundary cases (progress = 0 and progress = 100 %) are covered by unit tests.

### Recording
After the run, `ghost.ts` filters the full `KeystrokeEvent[]` to correct-only events and builds `GhostEvent[]`. The ghost is saved only if `run.wpm > existingGhost.wpm` (or no ghost exists). The full `KeystrokeEvent[]` is then discarded; the run is stored as a `RunSummary`.

### Replay
Load `Ghost` for this `passageId` before the race. Each frame: interpolate `GhostEvent[]` against `elapsedMs` → ghost `charProgress` → ghost canvas Y.

Ghost car: `globalAlpha = 0.5`, contrasting colour, "(GHOST)" label above sprite.

**Ghost far ahead or behind:** both cars map as `(charProgress / totalChars) × trackHeight` on the same fixed-height canvas and are always visible simultaneously.

### "Race your best" entry point
When a `Ghost` exists for the selected passage a "Race your best" button is shown on the race screen. When no ghost exists the button is hidden (not disabled).

---

## 9. Storage interface and profiles

```ts
interface IStorage {
  // Profile list stored under key `typing-race-v1:profiles`
  listProfiles(): PlayerProfile[];
  createProfile(nickname: string): PlayerProfile;
  // Deletes the profile AND its PlayerProgress. Requires prior confirmation
  // from the caller (UI shows a confirmation dialog before calling this).
  deleteProfile(profileId: string): void;

  // Progress stored under key `typing-race-v1:<profileId>`
  load(profileId: string): PlayerProgress | null;
  save(progress: PlayerProgress): void;
  clear(profileId: string): void;
}
```

### Profile deletion
`deleteProfile` atomically removes both the profile entry from the profile list and the progress stored under `typing-race-v1:<profileId>`. The UI **must** show a confirmation step before calling it ("Delete profile «nickname»? This cannot be undone."). `IStorage` itself does not confirm — that is the UI's responsibility.

### Safe loading
`LocalStorage.load()` wraps JSON parsing and all schema access in a `try/catch`. On any parse error, missing field, or type mismatch it returns `null`; the caller creates a fresh `PlayerProgress`. It never throws to the caller.

### Versioning
`PlayerProgress.storageVersion` is compared to `CURRENT_VERSION` on load. A chain of migration functions upgrades the shape additively. The key prefix does not change between minor versions.

---

## 10. TrackRenderer interface

```ts
interface TrackRenderer {
  render(ctx: CanvasRenderingContext2D, options: TrackRenderOptions): void;
}

interface TrackRenderOptions {
  scrollOffset: number;    // decorative parallax only
  canvasWidth: number;
  canvasHeight: number;
}

const LANE_CENTRE_COLS = 2;
// Total lane width = (1 + LANE_CENTRE_COLS + 1) × 128 = 512 px at default
```

`AsphaltTrackRenderer` column layout:

| Column | Straight tile | Finish-line tile |
|---|---|---|
| Left edge | `road_asphalt75` | `road_asphalt69` |
| Centre × N | `road_asphalt85` | `road_asphalt70` |
| Right edge | `road_asphalt73` | `road_asphalt71` |

Finish line row: canvas Y = 0. Start line row: canvas Y = `canvasHeight − 128`.

Grass: `land_grass04` fills left and right of the lane. Scenery at fixed positions.

**Seamless tiling verification (Phase 2, task 1):** `AsphaltTrackRenderer` renders a full-height test strip in isolation before any game logic is connected. Developer visually confirms no visible seam between stacked straight tiles.

Under `prefers-reduced-motion: reduce`: `scrollOffset` is ignored; scenery stays fixed; car jumps to computed position each frame.

---

## 11. Accessibility

| Concern | Approach |
|---|---|
| Colour as only signal | Correct/incorrect: colour + underline/bold. Stars: icon + text. Ghost: colour + "(GHOST)" label. |
| Reduced motion | Countdown numbers appear instantly; track scroll and nitro shake disabled; car jumps to position. |
| Font size | Passage text ≥ 18 px. Finger guide ≥ 14 px. |
| Keyboard-only | All screens Tab/Enter navigable. No mouse-only targets. |
| Contrast | WCAG AA (4.5 : 1) minimum; verified in Phase 6. |
| Screen reader | Passage in `<p aria-live="polite">`; results in `<dl>`; countdown in `aria-live="assertive"`. |
| Touch-only devices | Friendly interstitial shown instead of game (see §1). |

---

## 12. Testing strategy

| Layer | Tool | What is tested |
|---|---|---|
| `engine/` | Vitest | Typing checker, stall/unstall, FINISHED from STALLED, WPM/accuracy, ghost interpolation (incl. before-first and after-last boundary), mission pass/fail, storage migration |
| `storage/` | Vitest + in-memory `IStorage` | Versioning, migration, run eviction, corrupt-JSON safe load, profile CRUD, deleteProfile removes progress |
| `canvas/` | Vitest + jsdom mock | XML atlas parsing, clipping rect maths |
| React components | Vitest + Testing Library | Countdown keystroke suppression, scoring gating until Go, Escape confirmation, "race your best" visibility, touch-device interstitial |
| Integration | Manual per phase | Full play-through on Chrome |

**Key risks:**
1. rAF unavailable in jsdom — `GameLoop` uses injectable tick.
2. Atlas XML silent failure — `SpriteSheet` throws on malformed `<SubTexture>`.
3. Ghost boundary cases (before first / after last event) — explicit unit tests.
4. `localStorage` quota — cap 50 summaries; eviction tested.
5. Corrupt storage crash — `load()` catches all exceptions, returns `null`.
6. Keys before Go suppressed but not scored — integration-tested.
7. FINISHED reachable from STALLED — state machine unit-tested.

---

## 13. Future-compatibility notes

| Future feature | Design provision in v1 |
|---|---|
| Friend rooms (Socket.IO) | `engine/` runs in Node without changes |
| Class races | `Passage` and `RunSummary` have stable IDs |
| Accounts (PostgreSQL) | `IStorage` swap; models serialise to JSON |
| Weekly leagues | `RunSummary.startedAt` on every run |
| More missions | `MissionDef[]` data file, no engine changes |
