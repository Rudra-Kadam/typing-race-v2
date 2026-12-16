# Typing Race — Requirements (v1)

> Status: approved.

---

## Definitions

- **WPM (raw)** — (correct characters typed ÷ 5) ÷ elapsed minutes (unrounded float). Elapsed time starts at Go and excludes paused time.
- **WPM (displayed)** — `Math.round(rawWpm)`, shown as a whole number everywhere in the UI.
- **Accuracy (raw)** — correct keystrokes ÷ total keystrokes (unrounded fraction 0–1).
- **Accuracy (displayed)** — `Math.round(rawAccuracy × 100)`, shown as a whole-number percentage.
- **Go** — the moment the 3-2-1-Go countdown ends and the race clock starts.
- **Correct character** — the character at the current passage position, matched case-sensitively against `event.key`.
- **Run** — one complete attempt at a passage, from Go to the final correct character.
- **Ghost** — a replay of the player's best run on a passage, stored as timestamped correct-keystroke events.
- **Level** — an integer 1–10 representing the player's current skill, used to set passage availability, star targets, and mission unlock rules.
- **trackHeight** — the pixel distance from the centre of the car at the start position (canvas bottom) to the centre of the car at the finish position (canvas top). `carY = startY − (charProgress / totalChars) × trackHeight`.
- **Definition of done (per task)** — all Vitest tests pass; ESLint and the TypeScript compiler report zero errors; `npm run build` succeeds; README, `docs/architecture.md`, and `CHANGELOG.md` are updated to reflect the change.

---

## Out of scope for v1

The following are explicitly excluded and must not be built:

- Multiplayer of any kind (friend rooms, class races, live leaderboards).
- User accounts, server-side storage, or any network request during or after gameplay.
- Touch or mobile input; v1 is desktop/laptop with a physical keyboard only.
- Paid features, loot boxes, or advertising.
- Free-text chat.
- Collection, transmission, or storage of personal data beyond a local nickname.
- Backend, database, or server of any kind.
- Sound or music.
- Languages other than English; keyboard layouts other than QWERTY.

---

## 1. Platform and device

**REQ-01** — v1 targets English-language QWERTY keyboard users on desktop or laptop. The game is not designed for touch devices, non-QWERTY layouts, or non-Latin scripts.

*Acceptance:* Documentation and UI copy state the QWERTY/desktop requirement clearly.

**REQ-02** — When the game loads on a touch-only device (detected as `navigator.maxTouchPoints > 0` and CSS `hover: none`), the application displays a dismissible warning overlay: "Typing Race works best with a physical keyboard. You may continue anyway, but some features may not work as expected." The overlay includes a "Continue anyway" button that dismisses it and shows the full game.

*Acceptance:* Simulating a touch-only device in devtools shows the warning overlay; clicking "Continue anyway" dismisses it and renders the home screen.

**REQ-03** — The game is verified to run correctly in the last two major versions of Chrome, Edge, and Firefox on desktop. Safari on desktop is a best-effort target.

*Acceptance:* The Phase 6 test checklist records a manual smoke-test pass on Chrome, Edge, and Firefox; Safari results are noted separately.

**REQ-04** — If any spritesheet image or XML atlas file fails to load at startup, the game shows a full-screen error screen: "Could not load game assets. Please refresh the page." No partially-initialised game state is shown.

*Acceptance:* Blocking one spritesheet request in devtools Network causes only the error screen to render; the game canvas and home screen are not visible.

---

## 2. Player profiles

**REQ-05** — On first launch (no profiles in storage), the player is prompted to create a profile. The UI shows a generated default nickname and a "reroll" button that generates a new one. The player may also type their own nickname. Nicknames are trimmed of leading and trailing whitespace before saving.

*Acceptance:* The creation screen shows a pre-filled nickname; clicking reroll changes it to a different generated value; saving with leading/trailing spaces stores the trimmed version.

**REQ-06** — Nicknames must be 1–20 characters after trimming. The UI prevents saving an empty or whitespace-only nickname.

*Acceptance:* Attempting to save a nickname of only spaces shows an error and does not create a profile.

**REQ-07** — Nicknames are unique across all profiles on the device. If the entered nickname (after trimming) matches an existing profile's nickname case-insensitively, the UI shows an error and does not save.

*Acceptance:* Creating a profile with nickname "Alex" and then trying to create another with "alex" shows a uniqueness error.

**REQ-08** — At most 40 profiles may exist simultaneously. If 40 already exist, the "Create profile" option is disabled and a message explains the limit.

*Acceptance:* With 40 profiles present, the create button is disabled; deleting one re-enables it.

**REQ-09** — The home screen lists all local profiles. The player selects one to become the active profile for all subsequent saves.

*Acceptance:* Creating two profiles and reloading shows both; selecting one and completing a race saves the run under that profile only.

**REQ-10** — The active profile cannot be deleted. The delete option is absent from the DOM (not disabled) while that profile is active. The player must switch to another profile first via the profile settings screen.

*Acceptance:* The delete button is absent from the DOM for the currently active profile; switching profiles re-renders the list with the button present on the previously active one.

**REQ-11** — Deleting a profile requires a confirmation dialog: "Delete profile «nickname»? This cannot be undone." Confirming deletes both the profile entry and all saved progress for that profile atomically.

*Acceptance:* Deleting a profile removes it from the list and its `localStorage` key is gone; dismissing the dialog leaves the profile intact.

**REQ-12** — Profile nicknames are stored only in `localStorage`. No data is transmitted.

*Acceptance:* The network tab in devtools shows zero outbound requests at any point during profile creation or deletion.

---

## 3. Profile settings screen

**REQ-13** — A profile settings screen is accessible from the home screen. It provides:
  - Switch profile — returns to the profile selection list.
  - Redo placement — starts a new placement drive that replaces the current level regardless of the result.
  - Delete a different profile — shows the list of non-active profiles, each with a delete button that triggers the confirmation dialog (REQ-11).

*Acceptance:* All three actions are reachable from the profile settings screen via keyboard alone; each produces the documented effect.

**REQ-14** — "Delete a different profile" on the settings screen shows only non-active profiles. The active profile does not appear in this list.

*Acceptance:* With three profiles and one active, the delete list shows exactly two entries.

---

## 4. Placement drive

**REQ-15** — On first use of a new profile (`placementComplete === false`), the game routes to the placement drive before showing the home screen's main options.

*Acceptance:* A new profile always lands on the placement screen first; a profile with `placementComplete === true` goes directly to the home screen.

**REQ-16** — The placement drive is a single timed typing test using a standard passage of approximately 30–60 seconds at average speed. It uses the same typing engine, countdown, and scoring formulas as a regular race.

*Acceptance:* WPM and accuracy produced by the placement drive match the values computed by the standard scoring formula for the same keystrokes.

**REQ-17** — At the end of the placement drive, the game assigns a level (1–10) based on the displayed (rounded) WPM, using the `placementWpmThreshold` values from `data/levels.ts`. The thresholds are defined in that data file, not hard-coded in a component.

*Acceptance:* Modifying `data/levels.ts` and rerunning the placement drive changes the assigned level accordingly.

**REQ-18** — The placement drive sets the player's level only. It does not award stars, does not save a `RunSummary`, does not update ghosts, and does not contribute to the consecutive-3-star streak.

*Acceptance:* Completing a placement drive and inspecting `localStorage` shows no new `RunSummary` and no ghost for the placement passage; the streak count is unchanged.

**REQ-19** — The player may redo the placement drive at any time from the profile settings screen. Redoing replaces the stored level regardless of whether the new level is higher or lower.

*Acceptance:* Completing placement with a lower WPM than the previous run lowers the stored level.

---

## 5. Level progression

**REQ-20** — The player's level increases by 1 (up to a maximum of 10) after earning 3 stars on two consecutive free-race or mission runs **on passages in the player's current level band**. Runs on lower-band passages neither add to nor reset the streak. Placement drive runs do not count.

*Acceptance:* A level-4 player (band 4–6) earning 3 stars on two consecutive band-4–6 passages levels up to 5. Completing a band-1–3 passage between those two runs does not break or extend the streak. Earning 3 stars on only one current-band run does not trigger a level-up.

**REQ-21** — The consecutive-3-star streak resets to zero after any free-race or mission run on a **current-level-band** passage that does not earn 3 stars. Runs on lower-band passages are ignored for streak purposes. The two qualifying runs do not need to be on the same passage.

*Acceptance:* Earning 3 stars on a current-band passage, then 2 stars on a current-band passage, resets the streak to 0; completing a lower-band passage in between does not affect the streak in either direction.

**REQ-22** — The player's level never decreases automatically. Only a placement redo (REQ-19) can lower it.

*Acceptance:* Completing many runs with 0 stars does not change the stored level.

**REQ-23** — The streak count is persisted in `PlayerProgress` and survives a browser reload.

*Acceptance:* Earning one 3-star run, closing the browser, reopening it, earning another 3-star run triggers a level-up.

**REQ-24** — Star and level-up checks use displayed (rounded) WPM and accuracy. Ghost replacement uses unrounded (raw) WPM.

*Acceptance:* A run with raw WPM 20.4 (displayed 20) is evaluated against speed targets using 20; ghost replacement compares 20.4 against the stored ghost's raw WPM.

---

## 6. Countdown

**REQ-25** — Every race, free race, and placement drive begins with a 3-2-1-Go countdown overlay. Each number is shown for one second; "Go" appears briefly before the overlay dismisses.

*Acceptance:* Timing the overlay with a stopwatch confirms approximately 3 seconds from "3" to overlay dismissal.

**REQ-26** — The `keydown` handler is attached from the moment the countdown begins. During COUNTDOWN, `Space`, `'`, `/`, and `Backspace` are suppressed via `preventDefault`. No keystroke is scored until after Go.

*Acceptance:* Pressing Space during the countdown does not scroll the page and does not advance the passage position.

**REQ-27** — `Escape` pressed during COUNTDOWN opens the leave-race confirmation dialog and pauses the countdown clock. If the player dismisses the dialog (chooses to stay), the countdown restarts from 3.

*Acceptance:* Pressing Escape at "2", dismissing the dialog, confirms the countdown restarts at "3" (not resumes at "2").

**REQ-28** — The elapsed race clock starts at the moment Go fires, not at the first keypress.

*Acceptance:* Waiting 5 seconds after Go before typing and then immediately finishing shows an elapsed time of at least 5 seconds.

**REQ-29** — When `prefers-reduced-motion: reduce` is set, countdown numbers appear without a fade animation but the full 3-second timing delay is preserved.

*Acceptance:* With reduced-motion enabled, the countdown still takes ~3 seconds and numbers change without a transition.

**REQ-30** — Each countdown number and "Go" is announced via `aria-live="assertive"`.

*Acceptance:* Using a screen reader, each value is announced immediately as it appears.

---

## 7. Pause and resume

**REQ-31** — Opening the Escape confirmation dialog pauses the race clock and ghost replay. While the dialog is open, all typing keystrokes are ignored and not scored; `Space` and `Enter` activate the dialog buttons only.

*Acceptance:* Typing correct characters while the dialog is open does not advance the passage position or change `elapsedMs`.

**REQ-32** — Elapsed time excludes all paused periods: `elapsedMs = performance.now() − raceStartTime − totalPausedMs`. This formula applies to `KeystrokeEvent.elapsedMs`, `GhostEvent.elapsedMs`, and the ghost interpolation clock.

*Acceptance:* Pausing for 10 seconds mid-race and then finishing produces a `durationMs` that excludes the 10-second pause; WPM is not penalised by the pause.

**REQ-33** — Dismissing the dialog during RACING or STALLED resumes from the exact state that was active before the dialog opened (car position unchanged, passage position unchanged, streak unchanged).

*Acceptance:* Stalling on a character, pausing, resuming, and typing the correct character un-stalls the car at the same position.

**REQ-33a** — When the Escape confirmation dialog opens, initial focus is placed on the "Stay in race" (dismiss) button. Focus is trapped within the dialog while it is open — Tab and Shift+Tab cycle only between the dialog's buttons. Pressing Escape again while the dialog is open dismisses it without confirming the exit.

*Acceptance:* Opening the dialog and pressing Tab repeatedly cycles focus only between "Stay in race" and "Leave race"; pressing Escape while the dialog is open closes it and resumes the race.

---

## 8. Input handling

**REQ-34** — Only printable single-character keys where `event.key.length === 1`, `event.ctrlKey === false`, and `event.metaKey === false` are scored. All other keys (function keys, arrows, lone modifiers, `Tab`, `CapsLock`) are ignored and allowed to pass through to the browser.

*Acceptance:* Pressing F5, arrow keys, or Tab during a race does not affect the passage position or error count.

**REQ-35** — `event.repeat === true` keystrokes are ignored and not scored.

*Acceptance:* Holding down a correct key for two seconds scores exactly one correct keystroke.

**REQ-36** — `Backspace` is suppressed via `preventDefault` throughout the race screen (COUNTDOWN through FINISHED), except while a confirmation dialog is open, and ignored for game logic.

*Acceptance:* Pressing Backspace after a wrong character (no dialog open) does not change the passage position and does not undo any keystroke.

**REQ-37** — `Space`, `'`, and `/` are suppressed via `preventDefault` throughout the race screen, except while a confirmation dialog is open. They are still scored normally when the passage character matches.

*Acceptance:* Pressing Space when the next passage character is a space (no dialog open) scores a correct keystroke and does not scroll the page.

**REQ-38** — `Paste` events are suppressed via `preventDefault`. Pasting text does not advance the passage cursor.

*Acceptance:* Ctrl+V during a race does not change the passage position.

**REQ-39** — When a scoreable key is received during RACING or STALLED: a `KeystrokeEvent` is recorded with `elapsedMs = performance.now() − raceStartTime − totalPausedMs`. If the key matches the expected character, the car advances and the state returns to / stays in RACING. If not, the state enters STALLED.

*Acceptance:* Typing the correct character when stalled un-stalls the car and advances the cursor by one position; a wrong character when already stalled records a second incorrect event and leaves the car stationary.

**REQ-40** — The input pipeline responds within one frame (~16 ms at 60 fps): a correct keypress is reflected in the car's canvas position in the next rendered frame.

*Acceptance:* Recording a screen capture at 60 fps confirms the car moves no later than the frame immediately following the keypress.

**REQ-41** — Pressing `Escape` during RACING or STALLED (or COUNTDOWN — see REQ-27) shows a confirmation prompt: "Leave race? Your progress will not be saved." Confirming navigates to the home screen without saving a `RunSummary`. Dismissing resumes from the exact previous state.

*Acceptance:* Pressing Escape, confirming, and checking the run list shows no new entry for that passage; dismissing and completing the race saves normally.

---

## 9. Typing rules

**REQ-42** — The game presents a passage as a single line of text with no newlines. No Enter key is ever required.

*Acceptance:* Inspecting all passages in the data file confirms zero `\n` or `\r` characters.

**REQ-43** — The game reaches FINISHED when the final passage character is typed correctly from either RACING or STALLED state.

*Acceptance:* Entering the last character's position in STALLED (wrong key first, then correct key) completes the race and navigates to the results screen.

---

## 10. Scoring

**REQ-44** — WPM (raw) = (correct characters ÷ 5) ÷ elapsed minutes (unrounded). WPM (displayed) = `Math.round(rawWpm)`.

*Acceptance:* 100 correct characters in 60 seconds → raw WPM = 20.0, displayed 20. 103 correct characters in 60 seconds → raw WPM = 20.6, displayed 21.

**REQ-45** — Accuracy (raw) = correct keystrokes ÷ total keystrokes (unrounded). Accuracy (displayed) = `Math.round(rawAccuracy × 100)` percent.

*Acceptance:* 8 correct out of 10 → raw 0.8, displayed 80 %. 85 correct out of 100 → raw 0.85, displayed 85 %.

**REQ-46** — WPM and accuracy formulas are implemented in `src/engine/scoring.ts` with no dependency on React, the DOM, or any browser global.

*Acceptance:* The Vitest scoring tests pass in a Node environment with no jsdom.

---

## 11. Passage content rules

**REQ-47** — All passages contain only printable ASCII characters (code points 0x20–0x7E). No Unicode, emoji, or non-QWERTY characters appear in any passage.

*Acceptance:* A build-time validation script confirms every character in every passage is in the range 0x20–0x7E.

**REQ-48** — Every passage has a `title` field (a short display name, distinct from its `text`) used in passage list UIs.

*Acceptance:* Inspecting the passage data file confirms every entry has a non-empty `title` string.

**REQ-49** — Every passage is 120–250 characters long (inclusive), single-line, and age-appropriate for students aged 10–16.

*Acceptance:* The validation script confirms length bounds; a manual review sign-off is recorded in `CHANGELOG.md` for the initial passage set.

**REQ-50** — Passages are grouped by level band and content type:
- Levels 1–3: lowercase letters and spaces only; simple common words.
- Levels 4–6: mixed case, commas, full stops, and apostrophes; complete sentences.
- Levels 7–10: include digits and punctuation characters (`,`, `.`, `!`, `?`, `'`, `-`, `;`, `:`).

*Acceptance:* Filtering passages by level band and inspecting character sets confirms each band uses only its allowed characters.

**REQ-51** — There are at least 5 passages per level band (1–3, 4–6, 7–10), giving a minimum of 15 passages in v1.

*Acceptance:* Counting passages in the data file per band confirms ≥ 5 each.

**REQ-52** — The passage set collectively contains at least one passage tagged for each letter a–z (26 tags total), so every letter of the alphabet has drill coverage.

*Acceptance:* A build-time check confirms that for every letter a–z at least one passage's `tags` array contains that letter.

**REQ-53** — Each passage is tagged with the keys it exercises (e.g. `["level-1", "a", "s", "d"]`). Mission passages are additionally tagged with their key group.

*Acceptance:* Every passage has a non-empty `tags` array; mission passages include their `keyGroup` tag.

**REQ-54** — Passage text uses real English words wherever possible. Artificial strings such as "asdf jkl;" are acceptable only for dedicated key-group drill missions, tagged `"drill"`, and must not appear in free-race or placement passages.

*Acceptance:* All free-race and placement passages consist of recognisable English words; drill passages may use key-group strings and are tagged `"drill"`.

---

## 12. Level configuration data

**REQ-55** — `src/data/levels.ts` exports a `LevelConfig[]` with one entry per level (1–10). Each entry defines: `placementWpmThreshold` (minimum WPM to reach this level from placement), `speedStarWpm` (WPM threshold for the speed star), and `accuracyStar` (accuracy fraction for the accuracy star).

*Acceptance:* The file exports exactly 10 `LevelConfig` entries; importing it in a Vitest test with no browser environment succeeds.

**REQ-56** — A `MissionDef` may override `speedStarWpm` and `accuracyStar` for its specific mission by setting those fields in `starTargets`. When not overridden, the values from `LevelConfig` for the player's current level are used.

*Acceptance:* A mission with an explicit `starTargets.speedStarWpm` uses that value regardless of the player's level; a mission without it uses the level-derived value.

---

## 13. Pre-race screen

**REQ-57** — After the player selects a passage (from the free-race list or missions screen), a pre-race screen is shown before the countdown begins. It displays:
- The passage title.
- The first 60 characters of passage text as a preview.
- Best WPM for this passage (displayed, rounded) from `passageBests`, or "—" if never played.
- Best star count from `passageBests`, or 0 stars if never played.
- A **"Start"** button that begins the countdown.

*Acceptance:* Selecting a passage shows the pre-race screen; "Start" begins the 3-2-1-Go countdown; the displayed WPM and stars match the values in `passageBests`.

**REQ-58** — The pre-race screen shows a **"Race your best"** button if and only if a ghost exists for the selected passage. Pressing it begins the countdown with ghost replay active. If no ghost exists the button is absent from the DOM.

*Acceptance:* On first play of a passage the "Race your best" button is absent; after completing one run it appears on subsequent visits to the pre-race screen.

**REQ-59** — Navigating back from the pre-race screen (via a "Back" button or Escape) returns to the passage list without starting a countdown or creating any run record.

*Acceptance:* Pressing Escape or "Back" on the pre-race screen returns to the free-race or missions list; no run is recorded.

---

## 14. Free race

**REQ-60** — The home screen offers a "Free Race" mode. Selecting it shows a list of passages available at the player's current level band and all lower level bands.

*Acceptance:* A level-5 player (band 4–6) sees passages from bands 1–3 and 4–6; band 7–10 passages are not shown. A level-7 player sees all three bands. A level-1 player sees only band 1–3 passages.

**REQ-61** — Each entry in the free-race list shows: the passage title, best WPM (displayed, rounded from `passageBests`) or "—", and best star count (0–3 from `passageBests`).

*Acceptance:* A passage never played shows "—" for WPM and 0 stars; after completing it, `passageBests` is updated and those values reflect the new best immediately on returning to the list.

**REQ-62** — Each entry shows a ghost indicator when a ghost exists for that passage.

*Acceptance:* After completing one run on a passage, its list entry shows the ghost indicator.

---

## 15. Race scene

**REQ-63** — The race screen displays an HTML canvas containing a top-down track. The track is built from the Kenney Racing Pack spritesheets only; no individual PNG files are loaded at runtime.

*Acceptance:* The network tab shows the four spritesheet image requests made at startup and zero individual tile PNG requests.

**REQ-64** — The track is a vertical strip with configurable width (`LANE_CENTRE_COLS`). At the default of 2, the lane is 512 px wide (4 × 128 px tiles). The finish line is at the top of the canvas; the start line is at the bottom.

*Acceptance:* Changing `LANE_CENTRE_COLS` to 3 produces a 640 px wide lane without code changes outside the constant.

**REQ-65** — Vertical tile seams are not visible. This is verified by a test strip rendered in isolation at the start of Phase 2 before any game logic is connected.

*Acceptance:* The test strip shows no visible gap or misalignment between stacked straight-road tiles.

**REQ-66** — The player's car position on the canvas is computed as:
`carY = startY − (correctCharsTyped / totalChars) × trackHeight`
where `trackHeight` is the pixel distance from the car's start position to its finish position. Position is derived from typing progress only, not elapsed time or scroll offset.

*Acceptance:* Typing one character on a 100-character passage moves the car exactly 1 % of `trackHeight`.

**REQ-67** — Track background scrolling is decorative only. Disabling scroll offset does not change the car's position relative to the finish line.

*Acceptance:* Zeroing `scrollOffset` in the renderer leaves car and finish line positions unchanged.

---

## 16. Nitro

**REQ-68** — A nitro bar is displayed on the race screen. After 5 consecutive error-free words the bar fills and fires automatically; a single error resets the streak counter to zero.

*Acceptance:* Typing 5 error-free words triggers a boost; one error on word 4 resets the counter.

**REQ-69** — When nitro fires, the car's on-screen animation accelerates for 1.5 seconds. The underlying car position (typing progress) is not affected.

*Acceptance:* Triggering nitro and immediately stopping typing shows the car returning to its progress-based position after 1.5 seconds.

---

## 17. Ghost

**REQ-70** — After completing a free-race or mission run, if the run's raw WPM exceeds the stored ghost's raw WPM for that passage (or no ghost exists), a ghost is saved. The ghost stores one `GhostEvent` per correct keystroke: `{ charIndex, elapsedMs }`. Full keystroke arrays are not persisted. Placement drive runs do not update ghosts.

*Acceptance:* Completing a faster run replaces the ghost; a slower run leaves the ghost unchanged; a placement drive completion does not create or replace a ghost.

**REQ-71** — Ghost progress at time T is `charIndex + 1`. Before the first ghost event, progress = 0. After the last ghost event, progress = `totalChars`.

*Acceptance:* Unit tests confirm progress = 0 before the first event and progress = `totalChars` after the last event.

**REQ-72** — Ghost `elapsedMs` values exclude paused time, so ghost replay reflects actual typing pace rather than wall-clock time.

*Acceptance:* Pausing for 10 seconds during the ghost-recording run and replaying it shows the ghost car moving at the same pace as during the original run, without a 10-second gap.

**REQ-73** — When ghost replay is active, a ghost car is drawn at 50 % opacity in a contrasting colour with a "(GHOST)" label above it. Both the player car and ghost car are always within the canvas bounds simultaneously.

*Acceptance:* At any point in a ghost race, both cars are visible within the canvas.

---

## 18. Results screen

**REQ-74** — After FINISHED, the game navigates to the results screen showing: WPM (displayed, whole number), accuracy (displayed, whole-number percentage), time taken, nitro boosts fired, and stars earned (0–3).

*Acceptance:* All five values are present in the DOM and match the values computed by the scoring engine for that run.

**REQ-75** — If the completed run's raw WPM is strictly greater than the previous best raw WPM stored in `passageBests` for that passage, the results screen shows a "New best!" indicator (text label plus icon). "New best!" is not shown on a passage's first completion (there is no previous best to beat).

*Acceptance:* On first completion of a passage, "New best!" is absent. On a second completion with higher raw WPM than the first, "New best!" is shown. On a second completion with equal or lower raw WPM, it is absent.

**REQ-76** — If the completed run triggers a level-up, the results screen shows a "Level up!" indicator (text label plus icon) and announces it in the `aria-live="polite"` region.

*Acceptance:* Triggering a level-up causes "Level up!" to appear on the results screen and be announced by a screen reader.

**REQ-77** — "New best!" and "Level up!" are always conveyed by both a text label and an icon — never by icon or colour alone.

*Acceptance:* Applying `filter: grayscale(1)` and hiding all `<img>` and `<svg>` elements still leaves "New best!" and "Level up!" readable as text.

**REQ-78** — The results screen shows a keyboard heatmap derived from the **current run only**. Keys with at least 3 attempts are shown with colour intensity proportional to their error rate; they are also labelled with their average time to type (in ms). Keys with fewer than 3 attempts are shown in a neutral style with no intensity or label.

*Acceptance:* A key pressed exactly twice shows no intensity and no label regardless of its error rate; a key pressed 3 or more times shows both.

**REQ-79** — Colour intensity on the heatmap is never the sole signal. Each coloured key also displays its average time-to-type label. The heatmap is fully legible when `filter: grayscale(1)` is applied.

*Acceptance:* Applying `filter: grayscale(1)` via devtools leaves all heatmap key labels readable and no key indistinguishable from its neighbours purely by shade.

**REQ-80** — The results screen identifies the weakest key from the current run (highest error rate among keys with ≥ 3 attempts) and displays a suggested drill passage tagged with that key or its key group. If no key has ≥ 3 attempts, no suggestion is shown.

*Acceptance:* Making deliberate errors on "f" with ≥ 3 attempts suggests a home-row or "f"-tagged passage; a run too short to reach 3 attempts on any key shows no suggestion.

**REQ-81** — Stars are awarded: one for finishing, one for meeting the accuracy target, one for meeting the speed target. Checks use displayed (rounded) values. Targets are taken from `LevelConfig[player.level − 1]`, with any `MissionDef.starTargets` overrides applied for mission runs.

*Acceptance:* Raising the player's level in `localStorage` and viewing the results screen for the same run shows a higher WPM target.

**REQ-82** — The result (WPM, accuracy, stars, "Level up!", "New best!" if applicable) is announced once when the results screen mounts via `aria-live="polite"`.

*Acceptance:* Navigating to the results screen causes the screen reader to announce the result summary without further user action.

**REQ-83** — The results screen offers "Race again" (restarts the same passage from COUNTDOWN) and "Home" (returns to the home screen without a countdown).

*Acceptance:* "Race again" starts a new countdown on the same passage; "Home" navigates to the home screen.

---

## 19. Driving school missions

**REQ-84** — The missions screen lists missions grouped by key group (home row, top row, bottom row). Each entry shows its title, description, and current star count (0–3).

*Acceptance:* All missions in the data file appear with correct star counts from stored progress.

**REQ-85** — Missions unlock sequentially within each key group: the first mission in each group is always unlocked; each subsequent mission requires at least 1 star on the previous mission in that group. At level 5 and above, all missions are unlocked regardless of star count.

*Acceptance:* A level-3 player with 0 stars on mission 1 sees mission 2 as locked; earning 1 star on mission 1 unlocks mission 2; a level-5 player sees all missions unlocked.

**REQ-86** — Each mission uses a passage tagged with its key group. Where possible the passage uses real English words. Passages that use artificial key-group strings (e.g. "asdf jkl;") are tagged `"drill"`.

*Acceptance:* Home-row passages tagged `"drill"` contain only home-row keys and spaces; home-row passages not tagged `"drill"` consist of recognisable English words.

**REQ-87** — Each mission passage contains only characters from its key group plus spaces.

*Acceptance:* Inspecting the home-row mission passage confirms it contains only `a s d f g h j k l ;` and spaces.

**REQ-88** — During a mission, the FingerGuide UI highlights which finger to use for the next expected character using the `fingerGuide` mapping from `MissionDef`. The highlight uses a shape and label, not colour alone.

*Acceptance:* Disabling all CSS colour properties leaves the highlighted finger still identifiable from its shape and label.

**REQ-89** — Mission speed targets use the `speedStarWpm` override from `MissionDef.starTargets` if present; otherwise `LevelConfig[player.level − 1].speedStarWpm`. Accuracy targets follow the same override logic.

*Acceptance:* A level-1 player and a level-5 player see different WPM targets on a mission that does not override `speedStarWpm`; they see the same target on a mission that does.

---

## 20. Progress persistence

**REQ-90** — All progress (level, streak count, run summaries, ghosts, mission stars, passage bests) is saved to `localStorage` via the `IStorage` interface. No data is sent over the network.

*Acceptance:* Completing a run, closing the browser, reopening, and selecting the same profile shows the run in history and the passage's best WPM and stars on the free-race list and progress screen.

**REQ-90a** — `PlayerProgress` stores a `passageBests: Record<passageId, { bestWpm: number; bestStars: 0 | 1 | 2 | 3 }>` map. After every free-race or mission run this map is updated: `bestWpm` is replaced when the new run's raw WPM is strictly greater; `bestStars` is replaced when the new run's stars are strictly greater. The map is not subject to the 50-summary cap.

*Acceptance:* Completing 51 runs on the same passage does not evict the entry from `passageBests`; `bestWpm` and `bestStars` always reflect the best values seen across all runs on that passage.

**REQ-91** — At most 50 `RunSummary` records are kept per profile. When a 51st is added, the oldest is evicted.

*Acceptance:* Adding 51 run summaries via the storage interface results in exactly 50 stored.

**REQ-92** — `IStorage.load()` never throws. If the stored JSON is missing, corrupt, or has an unexpected shape, it returns `null`; the caller initialises fresh progress.

*Acceptance:* Manually writing invalid JSON to a profile's key and reloading does not crash the app; fresh progress is used.

**REQ-93** — When `storageVersion` in the stored payload is below `CURRENT_VERSION`, a migration function upgrades the shape additively before returning it. No existing field is removed.

*Acceptance:* Storing a v1 payload, bumping `CURRENT_VERSION` to 2 (migration adds a new field with a default), and calling `load()` returns an object with the new field set to its default.

---

## 20b. Progress screen

**REQ-90b** — A "Progress" screen is accessible from the home screen. It shows:
- The player's current level and consecutive-3-star streak count.
- The last 10 completed free-race and mission runs in reverse chronological order. Each row shows: date (locale short format), passage title, WPM (displayed), accuracy (displayed), and stars (0–3).
- A "Back" button that returns to the home screen.

*Acceptance:* Completing three runs and opening the progress screen shows those three runs (most recent first) with correct date, title, WPM, accuracy, and star values. After 11 runs, only the 10 most recent are shown.

**REQ-90c** — The progress screen is reachable from the home screen via keyboard alone and all content is navigable with Tab.

*Acceptance:* Tabbing from the home screen reaches the "Progress" link; inside the progress screen, Tab moves through each row's focusable elements.

---

## 21. Screen reader support

**REQ-94** — The countdown numbers and "Go" are announced via `aria-live="assertive"`.

*Acceptance:* A screen reader announces each value immediately as it appears.

**REQ-95** — Typing errors are announced via `aria-live="polite"` with the message "Expected «char»" (e.g. "Expected f"). The passage text itself is **not** a live region.

*Acceptance:* Typing a wrong key causes the screen reader to announce "Expected f" (or the relevant character) without reading out the entire passage text.

**REQ-96** — The run result (WPM, accuracy, stars, and any "Level up!" or "New best!" indicator) is announced once when the results screen mounts via `aria-live="polite"`.

*Acceptance:* Navigating to the results screen causes the screen reader to announce the result summary without further user action.

**REQ-97** — Run results are presented in a labelled `<dl>` element.

*Acceptance:* Inspecting the results screen DOM confirms a `<dl>` with `<dt>`/`<dd>` pairs for each result value.

---

## 22. Safety

**REQ-98** — There is no free-text chat, messaging, or any mechanism to send arbitrary text between players or to a server.

*Acceptance:* Code review and network tab confirm no outbound text transmission and no chat UI.

**REQ-99** — There are no advertisements, paid boosts, loot boxes, or in-app purchases.

*Acceptance:* Code review confirms no ad SDK, payment SDK, or monetisation hook.

**REQ-100** — No personal data is collected, stored, or transmitted. The only player-entered field is a nickname stored locally.

*Acceptance:* Code review and network tab confirm no analytics, telemetry, or tracking calls.

---

## 23. Accessibility

**REQ-101** — All text meets WCAG AA contrast (4.5 : 1 minimum), verified with an automated tool in Phase 6.

*Acceptance:* An automated contrast checker against the built app reports zero AA violations.

**REQ-102** — Colour is never the sole signal for any game state or feedback. Every colour-coded element also carries a text label, icon, or typographic treatment.

*Acceptance:* Applying `filter: grayscale(1)` leaves all states (correct/wrong character, nitro level, stars, ghost position, heatmap, "Level up!", "New best!") distinguishable without colour.

**REQ-103** — When `prefers-reduced-motion: reduce` is set: the track does not scroll; nitro does not trigger a shake; countdown numbers change without a fade transition; the car jumps to its computed position each frame.

*Acceptance:* Enabling reduced-motion and completing a race shows a static background and no shake.

**REQ-104** — All interactive controls are reachable and operable with the keyboard alone (Tab to focus, Enter/Space to activate). No feature requires a mouse.

*Acceptance:* Navigating the entire game with only Tab, Enter, and Space successfully reaches and activates every screen and button.

**REQ-105** — Passage text has a minimum computed font size of 18 px. Finger guide labels have a minimum of 14 px.

*Acceptance:* Devtools computed styles confirm ≥ 18 px for passage text and ≥ 14 px for finger guide labels at default browser zoom.

---

## 24. Network and assets

**REQ-106** — The four Kenney Racing Pack spritesheets and their XML atlases are loaded from the app's own origin at startup. No request is made to any other origin at any time.

*Acceptance:* The network tab shows all asset requests going to the same origin as the app; no cross-origin requests appear at any point during the session.

**REQ-107** — After startup asset loading is complete, no network requests are made during gameplay.

*Acceptance:* The network tab shows zero requests while navigating screens, typing in a race, or saving progress.

**REQ-108** — No request carrying player data (nicknames, run results, progress) is made to any origin, including the app's own.

*Acceptance:* The network tab shows no request with a non-empty body after the initial asset load. All persistence goes through `localStorage` only; no fetch, XHR, or beacon call is made after startup.
