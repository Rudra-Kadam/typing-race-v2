# Typing Race — Requirements (v1)

> Status: draft, awaiting approval before task breakdown begins.

---

## Definitions

- **WPM** — (correct characters typed ÷ 5) ÷ elapsed minutes, where elapsed time starts at Go.
- **Accuracy** — correct keystrokes ÷ total keystrokes. Every wrong keypress counts permanently; Backspace is ignored.
- **Go** — the moment the 3-2-1-Go countdown ends and the race clock starts.
- **Correct character** — the character at the current passage position, matched case-sensitively against `event.key`.
- **Run** — one complete attempt at a passage, from Go to the final correct character.
- **Ghost** — a replay of the player's best run on a passage, stored as timestamped correct-keystroke events.
- **Level** — a number from 1 to 10 representing the player's current skill, used to set star targets.

---

## Out of scope for v1

The following are explicitly excluded and must not be built:

- Multiplayer of any kind (friend rooms, class races, live leaderboards).
- User accounts, server-side storage, or any network request during gameplay.
- Touch or mobile input; the game is desktop/laptop with a physical keyboard only.
- Paid features, loot boxes, or advertising.
- Free-text chat.
- Collection, transmission, or storage of personal data beyond a local nickname.
- Backend, database, or server of any kind.

---

## 1. Platform and device

**REQ-01** — When the game loads on a touch-only device (detected as `navigator.maxTouchPoints > 0` and `hover: none`), the application displays a full-screen message: "Typing Race needs a physical keyboard. Please open it on a laptop or desktop." No other game content is shown.

*Acceptance:* Simulating a touch-only user-agent in devtools causes only the interstitial to render; no game UI is visible.

**REQ-02** — The game runs in a modern desktop browser (Chrome, Firefox, Edge, Safari — latest stable) without installation, plugins, or server-side code.

*Acceptance:* `npm run build` produces a static bundle that loads and plays correctly when served with `npx serve dist`.

---

## 2. Player profiles

**REQ-03** — On first launch, the player is prompted to enter a nickname (1–20 characters, no personal data required). A profile is created with a generated UUID and stored locally.

*Acceptance:* Entering a nickname and confirming creates a profile visible on the home screen; reloading the page shows the same profile.

**REQ-04** — The home screen lists all local profiles. The player can select any profile to play under it.

*Acceptance:* Creating two profiles and reloading shows both; selecting one sets it as the active profile for all subsequent saves.

**REQ-05** — The player can delete a profile. Before deletion, a confirmation dialog states "Delete profile «nickname»? This cannot be undone." Confirming deletes both the profile entry and all saved progress for that profile.

*Acceptance:* Deleting a profile removes it from the list; its `localStorage` key is gone; dismissing the dialog leaves the profile intact.

**REQ-06** — Profile nicknames contain no personal data and are stored only in `localStorage`. No data is transmitted.

*Acceptance:* Network tab in devtools shows zero outbound requests at any point during use.

---

## 3. Placement drive

**REQ-07** — On first use of a profile (or when no level is recorded), the game presents a placement drive: a short typing test of approximately 30–60 seconds using a standard passage.

*Acceptance:* A new profile always routes to the placement screen before the home screen's main options are accessible.

**REQ-08** — The placement drive uses the same typing engine and countdown as a regular race.

*Acceptance:* WPM and accuracy produced by the placement drive match the values computed by the standard scoring formula.

**REQ-09** — At the end of the placement drive the game assigns a level (1–10) based on WPM. The thresholds are defined in a data file, not hard-coded in the component.

*Acceptance:* Modifying the threshold data file and rerunning the placement drive changes the assigned level accordingly.

**REQ-10** — After placement the player can redo it at any time from their profile settings. Redoing replaces the stored level.

*Acceptance:* Completing placement a second time with a higher WPM raises the stored level.

---

## 4. Countdown

**REQ-11** — Every race and placement drive begins with a 3-2-1-Go countdown displayed as a full-screen overlay. Each number is shown for one second; "Go" appears briefly before the overlay dismisses.

*Acceptance:* Timing the overlay with a stopwatch confirms approximately 3 seconds from "3" to overlay dismissal.

**REQ-12** — The `keydown` handler is attached for the full duration of the countdown. `Space`, `'`, `/`, and `Backspace` are suppressed via `preventDefault` during this period. No keystroke is scored until after Go.

*Acceptance:* Pressing Space during the countdown does not scroll the page and does not advance the passage position.

**REQ-13** — The elapsed race clock starts at the moment Go fires, not at the first keypress.

*Acceptance:* Waiting 5 seconds after Go before typing and then immediately finishing shows an elapsed time of at least 5 seconds.

**REQ-14** — When `prefers-reduced-motion: reduce` is set, the countdown numbers appear without animation but the full timing delay is preserved.

*Acceptance:* With reduced-motion enabled in OS settings, the countdown still takes ~3 seconds and numbers change without a fade transition.

**REQ-15** — The countdown state is announced to screen readers via an `aria-live="assertive"` region.

*Acceptance:* Using a screen reader, each countdown number and "Go" is announced as it appears.

---

## 5. Typing engine

**REQ-16** — The game presents a passage as a single line of text. The player types it character by character. No newlines appear in any passage.

*Acceptance:* Inspecting the passage data confirms no `\n` or `\r` characters in any passage string.

**REQ-17** — Only printable single-character keys where `event.key.length === 1` and neither `Ctrl` nor `Meta` is held are scored. All other keys (function keys, arrows, lone modifiers, `Tab`, `CapsLock`) are ignored and allowed to pass through to the browser.

*Acceptance:* Pressing F5, arrow keys, or Tab during a race does not affect the passage position or error count.

**REQ-18** — `Backspace` is suppressed via `preventDefault` and ignored for game logic. The player cannot erase typed characters.

*Acceptance:* Pressing Backspace after a wrong character does not change the highlighted position and does not undo any keystroke.

**REQ-19** — `Space`, `'`, and `/` are suppressed via `preventDefault` to prevent page scroll, browser find, and similar browser actions. They are still scored normally if the passage character matches.

*Acceptance:* Pressing Space when the next passage character is a space scores a correct keystroke and does not scroll the page.

**REQ-20** — `event.repeat === true` keystrokes are ignored and not scored.

*Acceptance:* Holding down a correct key for two seconds scores exactly one correct keystroke.

**REQ-21** — When the typed key matches the expected character: the car advances, the character is marked correct, and the game remains in RACING state (or returns to RACING from STALLED).

*Acceptance:* Typing the correct character when stalled un-stalls the car and advances the passage cursor by one position.

**REQ-22** — When the typed key does not match: the car does not advance, the expected character is highlighted in red with an underline, and the game enters STALLED state. Further wrong keystrokes each record an additional incorrect event and the car remains stalled.

*Acceptance:* Typing three wrong characters in a row records three incorrect `KeystrokeEvent` entries and keeps the car stationary.

**REQ-23** — The game reaches FINISHED when the final passage character is typed correctly from either RACING or STALLED state.

*Acceptance:* Starting the final character in STALLED state (wrong key first, then correct key) completes the race and navigates to the results screen.

**REQ-24** — Paste events are suppressed via `preventDefault`. Pasting text does not advance the passage cursor.

*Acceptance:* Ctrl+V during a race does not change the passage position.

**REQ-25** — Pressing `Escape` during a race shows a confirmation prompt ("Leave race? Your progress will not be saved."). Confirming navigates to the home screen without saving a `RunSummary`. Dismissing resumes the race.

*Acceptance:* Pressing Escape, confirming, and checking the profile's run list shows no new entry for that passage.

---

## 6. Scoring

**REQ-26** — WPM is computed as (correct characters ÷ 5) ÷ elapsed minutes, where elapsed time is measured from Go to the final correct character.

*Acceptance:* A run where 100 correct characters are typed in exactly 60 seconds yields WPM = (100 ÷ 5) ÷ 1 = 20.

**REQ-27** — Accuracy is computed as correct keystrokes ÷ total keystrokes. A wrong keypress followed by the correct keypress counts as 1 correct + 1 wrong = 50 % accuracy for those two events.

*Acceptance:* A run with 10 total keypresses, 8 correct and 2 wrong, yields accuracy = 0.80.

**REQ-28** — WPM and accuracy formulas are implemented in `src/engine/scoring.ts` with no dependency on React, the DOM, or any browser global.

*Acceptance:* Running the Vitest suite with the scoring tests passes without a browser environment.

---

## 7. Race scene

**REQ-29** — The race screen displays an HTML canvas containing a top-down track. The track is built from the Kenney Racing Pack spritesheets only; no individual PNG files are loaded.

*Acceptance:* The network tab shows exactly four spritesheet image requests and zero individual tile PNG requests on race screen load.

**REQ-30** — The track is a vertical strip with a configurable width (`LANE_CENTRE_COLS`). At the default of 2, the lane is 512 px wide (4 × 128 px tiles). The finish line is at the top of the canvas; the start line is at the bottom.

*Acceptance:* Changing `LANE_CENTRE_COLS` to 3 produces a 640 px wide lane without code changes outside the constant.

**REQ-31** — Vertical tile seams are not visible. This is verified by a test strip rendered in isolation at the start of Phase 2.

*Acceptance:* The test strip shows no visible gap or misalignment between stacked straight-road tiles.

**REQ-32** — Each correct character moves the player's car toward the finish line. Car position is `(correctCharsTyped / totalChars) × trackHeight`; it is derived from typing progress, not from elapsed time or scroll offset.

*Acceptance:* Typing one character on a 100-character passage moves the car exactly 1 % of the track height.

**REQ-33** — Scrolling of the background is decorative only. The finish line stays fixed at the canvas top. The car's canvas position is not affected by scroll offset.

*Acceptance:* Disabling the scroll offset update does not change where the car appears relative to the finish line.

---

## 8. Nitro

**REQ-34** — A nitro bar is displayed on the race screen. It fills as the player completes consecutive error-free words. After 5 consecutive error-free words the bar is full and fires automatically.

*Acceptance:* Typing 5 words without any error causes the nitro bar to reach full and trigger a boost; a single error resets the streak counter.

**REQ-35** — When nitro fires, the car's on-screen animation accelerates for 1.5 seconds. The underlying car position (typing progress) is not changed.

*Acceptance:* Triggering nitro and immediately stopping typing shows the car returning to its progress-based position after 1.5 seconds.

---

## 9. Ghost

**REQ-36** — After completing a run, if the run's WPM exceeds the stored ghost's WPM for that passage (or no ghost exists), a ghost is saved. The ghost stores one `GhostEvent` per correct keystroke: `{ charIndex, elapsedMs }`.

*Acceptance:* Completing a faster run on the same passage replaces the ghost; a slower run leaves the ghost unchanged.

**REQ-37** — Ghost progress at time T is `charIndex + 1` (characters correctly typed so far). Before the first ghost event, progress is 0. After the last ghost event, progress is `totalChars`.

*Acceptance:* Unit tests confirm progress = 0 before the first event and progress = totalChars after the last event.

**REQ-38** — On the race screen, if a ghost exists for the selected passage a "Race your best" button is shown. If no ghost exists the button is hidden (not disabled, not greyed out).

*Acceptance:* On first play of a passage the button is absent from the DOM; after completing a run it appears on subsequent visits.

**REQ-39** — When "Race your best" is selected, a ghost car is shown on the canvas. It is drawn at 50 % opacity in a contrasting colour with a "(GHOST)" label above it. It and the player car are always both visible on the canvas simultaneously.

*Acceptance:* At any point in the race, both cars are within the canvas bounds regardless of their relative positions.

---

## 10. Results screen

**REQ-40** — After FINISHED the game navigates to the results screen showing: WPM, accuracy (as a percentage), time taken, nitro boosts fired, and stars earned.

*Acceptance:* All five values are present in the DOM and match the values computed by the scoring engine for that run.

**REQ-41** — The results screen shows a keyboard heatmap. Keys with higher error rates or longer average press times are indicated by colour intensity. Colour is never the only signal — keys are also labelled with their error count or latency.

*Acceptance:* With the reduced-motion or high-contrast OS setting active, the heatmap labels remain legible without relying on colour alone.

**REQ-42** — The results screen identifies the weakest key (highest error rate) and displays a suggested drill: a short passage from the data files tagged with that key.

*Acceptance:* Making deliberate errors on the letter "f" causes the drill suggestion to reference an "f" or home-row tagged passage.

**REQ-43** — Stars are awarded as follows: one star for finishing, one for meeting the accuracy target, one for meeting the speed target. Targets are derived from the player's current level.

*Acceptance:* Raising the player's level (by editing `localStorage` for testing) changes the displayed speed target on the results screen.

**REQ-44** — The results screen offers a "Race again" button that restarts the same passage from COUNTDOWN, and a "Home" button that returns to the home screen.

*Acceptance:* "Race again" starts a new countdown on the same passage; "Home" navigates to the home screen without a countdown.

---

## 11. Driving school missions

**REQ-45** — The missions screen lists available missions grouped by key group: home row, top row, bottom row. Each mission shows its title, description, and current star count (0–3).

*Acceptance:* All missions defined in the data file appear on the missions screen with the correct star count from stored progress.

**REQ-46** — Each mission uses a passage tagged with its key group. The passage contains only characters from that key group plus spaces.

*Acceptance:* Inspecting the home-row mission passage confirms it contains only `a s d f g h j k l ;` and spaces.

**REQ-47** — During a mission the FingerGuide UI highlights which finger to use for the next expected character, using the `fingerGuide` mapping from `MissionDef`. The highlight is a shape+label (not colour alone).

*Acceptance:* With CSS colour properties disabled, the correct finger is still identifiable from the guide.

**REQ-48** — Mission star targets use `speedStarByLevel[player.level − 1]` for the speed threshold. Accuracy targets are fixed per mission.

*Acceptance:* A level-1 player and a level-5 player see different WPM targets on the same mission's results screen.

---

## 12. Progress persistence

**REQ-49** — All progress (level, run summaries, ghosts, mission stars) is saved to `localStorage` via the `IStorage` interface. No data is sent over the network.

*Acceptance:* Completing a run, closing the browser, reopening it, and selecting the same profile shows the run in the history.

**REQ-50** — At most 50 `RunSummary` records are kept per profile. When a 51st is added, the oldest is evicted.

*Acceptance:* Adding 51 run summaries programmatically via the storage interface results in exactly 50 stored.

**REQ-51** — `IStorage.load()` never throws. If the stored JSON is missing, corrupt, or has an unexpected shape, it returns `null` and the caller initialises fresh progress.

*Acceptance:* Manually writing invalid JSON to the profile's `localStorage` key and reloading does not crash the application; a fresh profile state is used.

**REQ-52** — When `storageVersion` in the stored JSON is lower than `CURRENT_VERSION`, a migration function upgrades the data before it is returned. The migration is additive; no existing fields are removed.

*Acceptance:* Storing a v1 payload and bumping `CURRENT_VERSION` to 2 (with a migration that adds a new field) causes `load()` to return an object with the new field populated with its default value.

---

## 13. Safety

**REQ-53** — There is no free-text chat, messaging, or any mechanism for one player to send arbitrary text to another player or server.

*Acceptance:* Code review and network tab confirm no outbound text transmission and no chat UI.

**REQ-54** — There are no advertisements, paid boosts, loot boxes, or in-app purchases.

*Acceptance:* Code review confirms no ad SDK, payment SDK, or monetisation hook.

**REQ-55** — No personal data is collected, stored, or transmitted. The only player-entered field is a nickname stored locally.

*Acceptance:* Code review and network tab confirm no analytics, telemetry, or tracking calls.

---

## 14. Accessibility

**REQ-56** — All text in the game meets WCAG AA contrast (4.5 : 1 minimum). This is verified with an automated tool in Phase 6.

*Acceptance:* Running an automated contrast checker against the built app reports zero AA violations.

**REQ-57** — Colour is never the sole signal for any game state or feedback. Every colour-coded element also carries a text label, icon, or typographic treatment.

*Acceptance:* Applying a greyscale CSS filter to the entire game leaves all states (correct/wrong character, nitro level, stars, ghost position) distinguishable.

**REQ-58** — When `prefers-reduced-motion: reduce` is set: the track does not scroll; nitro does not trigger a shake animation; countdown numbers change without a fade transition; the car jumps to its computed position each frame rather than easing.

*Acceptance:* Enabling reduced-motion in OS settings and completing a race shows a static track background and no shake effect.

**REQ-59** — All interactive controls are reachable and operable with the keyboard alone (Tab to focus, Enter/Space to activate). No feature requires a mouse.

*Acceptance:* Navigating the entire game using only Tab, Enter, and Space successfully reaches and activates every screen and button.

**REQ-60** — The passage text area has a minimum font size of 18 px. Finger guide labels have a minimum of 14 px.

*Acceptance:* Computed font sizes in devtools confirm ≥ 18 px for passage text and ≥ 14 px for finger guide labels at the default browser zoom.

**REQ-61** — The countdown is announced via an `aria-live="assertive"` region. The passage text updates via an `aria-live="polite"` region. Run results are presented in a labelled `<dl>` element.

*Acceptance:* Using a screen reader, countdown numbers are announced immediately; passage words are announced on change; result values are navigable as a definition list.
