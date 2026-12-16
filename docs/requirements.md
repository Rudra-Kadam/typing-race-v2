# Typing Race — Requirements (v1)

> Status: draft, awaiting approval before task breakdown begins.

---

## Definitions

- **WPM** — (correct characters typed ÷ 5) ÷ elapsed minutes, rounded to the nearest whole number. Elapsed time starts at Go.
- **Accuracy** — correct keystrokes ÷ total keystrokes, rounded to the nearest whole-number percentage. Every wrong keypress counts permanently; Backspace is ignored.
- **Go** — the moment the 3-2-1-Go countdown ends and the race clock starts.
- **Correct character** — the character at the current passage position, matched case-sensitively against `event.key`.
- **Run** — one complete attempt at a passage, from Go to the final correct character.
- **Ghost** — a replay of the player's best run on a passage, stored as timestamped correct-keystroke events.
- **Level** — an integer 1–10 representing the player's current skill, used to set star speed targets and to gate passage and mission availability.
- **trackHeight** — the pixel distance between the centre of the car at the start position (canvas bottom) and the centre of the car at the finish position (canvas top). Car canvas Y = `startY − (charProgress / totalChars) × trackHeight`.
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

**REQ-02** — When the game loads on a touch-only device (detected as `navigator.maxTouchPoints > 0` and CSS `hover: none`), the application displays a dismissible warning: "Typing Race works best with a physical keyboard. You may continue anyway, but some features may not work as expected." The warning includes a "Continue anyway" button that dismisses it and shows the full game.

*Acceptance:* Simulating a touch-only device in devtools shows the warning overlay; clicking "Continue anyway" dismisses it and renders the home screen.

**REQ-03** — The game runs in the last two major versions of Chrome, Firefox, Edge, and Safari on desktop, without installation, plugins, or server-side code.

*Acceptance:* `npm run build` produces a static bundle that loads and plays correctly in each of the four listed browsers when served with `npx serve dist`.

**REQ-04** — If any spritesheet image or XML atlas file fails to load at startup, the game shows a full-screen error screen: "Could not load game assets. Please refresh the page." No partially-initialised game state is shown.

*Acceptance:* Blocking one spritesheet request in devtools Network causes only the error screen to render; the game canvas and home screen are not visible.

---

## 2. Player profiles

**REQ-05** — On first launch (no profiles in storage), the player is prompted to create a profile. The UI shows a generated default nickname and a "reroll" button that generates a new one. The player may also type their own nickname. Nicknames are trimmed of leading and trailing whitespace before saving.

*Acceptance:* The creation screen shows a pre-filled nickname; clicking reroll changes it to a different generated value; saving with leading/trailing spaces stores the trimmed version.

**REQ-06** — Nicknames must be 1–20 characters after trimming. The UI prevents saving an empty or whitespace-only nickname.

*Acceptance:* Attempting to save a nickname of only spaces shows an error and does not create a profile.

**REQ-07** — Nicknames are unique across all profiles on the device. If the entered nickname (after trimming) matches an existing profile's nickname (case-insensitively), the UI shows an error and does not save.

*Acceptance:* Creating a profile with nickname "Alex" and then trying to create another with "alex" shows a uniqueness error.

**REQ-08** — At most 40 profiles may exist simultaneously. If 40 already exist, the "Create profile" option is disabled and a message explains the limit.

*Acceptance:* With 40 profiles present, the create button is disabled; deleting one re-enables it.

**REQ-09** — The home screen lists all local profiles. The player selects one to become the active profile for all subsequent saves.

*Acceptance:* Creating two profiles and reloading shows both; selecting one and completing a race saves the run under that profile only.

**REQ-10** — The active profile cannot be deleted. The delete option is hidden (not disabled) while that profile is active. The player must switch to another profile first.

*Acceptance:* The delete button is absent from the DOM for the currently active profile; switching profiles re-renders the list with the button present on the previously active one.

**REQ-11** — Deleting a profile requires a confirmation dialog: "Delete profile «nickname»? This cannot be undone." Confirming deletes both the profile entry and all saved progress for that profile atomically.

*Acceptance:* Deleting a profile removes it from the list; its `localStorage` key is gone; dismissing the dialog leaves the profile intact.

**REQ-12** — Profile nicknames are stored only in `localStorage`. No data is transmitted.

*Acceptance:* The network tab in devtools shows zero outbound requests at any point during profile creation or deletion.

---

## 3. Placement drive

**REQ-13** — On first use of a new profile (`placementComplete === false`), the game routes to the placement drive before showing the home screen's main options.

*Acceptance:* A new profile always lands on the placement screen first; a profile with `placementComplete === true` goes directly to the home screen.

**REQ-14** — The placement drive is a single timed typing test using a standard passage of approximately 30–60 seconds at average speed. It uses the same typing engine, countdown, and scoring as a regular race.

*Acceptance:* WPM and accuracy produced by the placement drive match the values computed by the standard scoring formula for the same keystrokes.

**REQ-15** — At the end of the placement drive, the game assigns a level (1–10) based on WPM. The WPM thresholds are defined in a data file, not hard-coded in a component.

*Acceptance:* Modifying the threshold data file and rerunning the placement drive changes the assigned level accordingly.

**REQ-16** — The player may redo the placement drive at any time from their profile settings. Redoing replaces the stored level regardless of whether the new level is higher or lower.

*Acceptance:* Completing placement with a lower WPM than the previous run lowers the stored level.

---

## 4. Level progression

**REQ-17** — The player's level increases by 1 (up to a maximum of 10) after earning 3 stars on two consecutive runs at the current level, on any passage appropriate for that level.

*Acceptance:* Earning 3 stars on two consecutive runs at level 3 raises the level to 4; earning 3 stars on only one run does not.

**REQ-18** — The consecutive-run streak resets to zero after any run that does not earn 3 stars. The two runs do not need to be on the same passage.

*Acceptance:* Earning 3 stars, then 2 stars, then 3 stars does not trigger a level-up; it requires two back-to-back 3-star runs.

**REQ-19** — The player's level never decreases automatically. Only a placement redo (REQ-16) can lower it.

*Acceptance:* Completing many runs with 0 stars does not change the stored level.

**REQ-20** — Level progression state (the consecutive-3-star streak count) is persisted in `PlayerProgress` and survives a browser reload.

*Acceptance:* Earning one 3-star run, closing the browser, reopening it, earning another 3-star run, and observing a level-up confirms persistence.

---

## 5. Countdown

**REQ-21** — Every race, free race, and placement drive begins with a 3-2-1-Go countdown overlay. Each number is shown for one second; "Go" appears briefly before the overlay dismisses.

*Acceptance:* Timing the overlay with a stopwatch confirms approximately 3 seconds from "3" to overlay dismissal.

**REQ-22** — The `keydown` handler is attached from the moment the countdown begins. During COUNTDOWN, `Space`, `'`, `/`, and `Backspace` are suppressed via `preventDefault`. No keystroke is scored until after Go.

*Acceptance:* Pressing Space during the countdown does not scroll the page and does not advance the passage position.

**REQ-23** — `Escape` pressed during COUNTDOWN shows the same leave-race confirmation as during RACING (REQ-34). Confirming exits without saving.

*Acceptance:* Pressing Escape during the "2" phase shows the confirmation prompt; confirming returns to the home screen.

**REQ-24** — The elapsed race clock starts at the moment Go fires, not at the first keypress.

*Acceptance:* Waiting 5 seconds after Go before typing and then immediately finishing shows an elapsed time of at least 5 seconds.

**REQ-25** — When `prefers-reduced-motion: reduce` is set, countdown numbers appear without a fade animation but the full 3-second timing delay is preserved.

*Acceptance:* With reduced-motion enabled, the countdown still takes ~3 seconds and numbers change without a transition.

**REQ-26** — Each countdown number and "Go" is announced to screen readers via an `aria-live="assertive"` region.

*Acceptance:* Using a screen reader, each value is announced immediately as it appears.

---

## 6. Input handling

**REQ-27** — Only printable single-character keys where `event.key.length === 1`, `event.ctrlKey === false`, and `event.metaKey === false` are scored. All other keys (function keys, arrows, lone modifiers, `Tab`, `CapsLock`) are ignored and allowed to pass through to the browser.

*Acceptance:* Pressing F5, arrow keys, or Tab during a race does not affect the passage position or error count.

**REQ-28** — `event.repeat === true` keystrokes are ignored and not scored.

*Acceptance:* Holding down a correct key for two seconds scores exactly one correct keystroke.

**REQ-29** — `Backspace` is suppressed via `preventDefault` throughout the race screen (COUNTDOWN through FINISHED) and ignored for game logic.

*Acceptance:* Pressing Backspace after a wrong character does not change the passage position and does not undo any keystroke.

**REQ-30** — `Space`, `'`, and `/` are suppressed via `preventDefault` throughout the race screen to prevent browser-default actions (scroll, find bar, etc.). They are still scored normally when the passage character matches.

*Acceptance:* Pressing Space when the next passage character is a space scores a correct keystroke and does not scroll the page.

**REQ-31** — `Paste` events are suppressed via `preventDefault`. Pasting text does not advance the passage cursor.

*Acceptance:* Ctrl+V during a race does not change the passage position.

**REQ-32** — When a scoreable key is received during RACING or STALLED: a `KeystrokeEvent` is recorded with `elapsedMs = performance.now() − raceStartTime`. If the key matches the expected character, the car advances and the state returns to / stays in RACING. If not, the state enters STALLED.

*Acceptance:* Typing the correct character when stalled un-stalls the car and advances the cursor by one position; typing a wrong character when already stalled records a second incorrect event and leaves the car stationary.

**REQ-33** — The input pipeline responds within one frame (~16 ms at 60 fps): a correct keypress is reflected in the car's canvas position in the next rendered frame.

*Acceptance:* Recording a screen capture at 60 fps confirms the car moves no later than the frame immediately following the keypress.

**REQ-34** — Pressing `Escape` during RACING or STALLED (or COUNTDOWN — see REQ-23) shows a confirmation prompt: "Leave race? Your progress will not be saved." Confirming navigates to the home screen without saving a `RunSummary`. Dismissing resumes the race without resetting any state.

*Acceptance:* Pressing Escape, confirming, and checking the run list shows no new entry for that passage; dismissing and completing the race saves normally.

---

## 7. Typing rules

**REQ-35** — The game presents a passage as a single line of text with no newlines. No Enter key is ever required.

*Acceptance:* Inspecting all passages in the data file confirms zero `\n` or `\r` characters.

**REQ-36** — The game reaches FINISHED when the final passage character is typed correctly from either RACING or STALLED state.

*Acceptance:* Entering the last character's position in STALLED (wrong key first, then correct key) completes the race and navigates to the results screen.

---

## 8. Scoring

**REQ-37** — WPM = ⌊ (correct characters ÷ 5) ÷ elapsed minutes + 0.5 ⌋ (rounded to nearest whole number). Elapsed time is from Go to the final correct character.

*Acceptance:* A run with 100 correct characters in 60 seconds yields WPM = 20. A run with 103 correct characters in 60 seconds yields WPM = 21 (103 ÷ 5 = 20.6, rounds to 21).

**REQ-38** — Accuracy = ⌊ (correct keystrokes ÷ total keystrokes) × 100 + 0.5 ⌋ % (rounded to nearest whole-number percentage).

*Acceptance:* 8 correct out of 10 total keystrokes yields 80 %. 85 correct out of 100 yields 85 %.

**REQ-39** — WPM and accuracy are computed in `src/engine/scoring.ts` with no dependency on React, the DOM, or any browser global.

*Acceptance:* The Vitest scoring tests pass in a Node environment with no jsdom.

---

## 9. Passage content rules

**REQ-40** — All passages contain only printable ASCII characters (code points 0x20–0x7E). No Unicode, emoji, or non-QWERTY characters appear in any passage.

*Acceptance:* A build-time validation script confirms every character in every passage is in the range 0x20–0x7E.

**REQ-41** — Every passage is 120–250 characters long (inclusive), single-line, and age-appropriate for students aged 10–16.

*Acceptance:* The validation script confirms length bounds; a manual review sign-off is recorded in `CHANGELOG.md` for the initial passage set.

**REQ-42** — Passages are grouped by level band and content type:
- Levels 1–3: lowercase letters and spaces only; simple common words.
- Levels 4–6: mixed case, commas, full stops, and apostrophes; complete sentences.
- Levels 7–10: include digits and punctuation characters (`,`, `.`, `!`, `?`, `'`, `-`, `;`, `:`).

*Acceptance:* Filtering the passage data by level band and inspecting character sets confirms each band uses only its allowed characters.

**REQ-43** — There are at least 5 passages per level band (1–3, 4–6, 7–10), giving a minimum of 15 passages in v1.

*Acceptance:* Counting passages in the data file per band confirms ≥ 5 each.

**REQ-44** — Each passage is tagged with the keys it exercises (e.g. `["home-row", "level-1"]`). Mission passages are additionally tagged with their key group.

*Acceptance:* Every passage in the data file has a non-empty `tags` array; mission passages have their `keyGroup` tag present.

**REQ-45** — Passage text uses real English words wherever possible. Artificial strings such as "asdf jkl;" are acceptable only for dedicated home-row drill missions, not for free races or placement.

*Acceptance:* All free-race and placement passages consist of recognisable English words; drill passages may use key-group strings and are tagged `"drill"`.

---

## 10. Free race

**REQ-46** — The home screen offers a "Free Race" mode. Selecting it shows a list of passages available at the player's current level. Each passage entry shows its title (first 30 characters of text), best WPM (or "—" if never played), and star count (0–3 stars).

*Acceptance:* A passage never played shows "—" for WPM and 0 stars; after completing it those values update.

**REQ-47** — Selecting a passage from the free-race list starts a race on that passage from COUNTDOWN.

*Acceptance:* Selecting any listed passage starts the countdown immediately.

**REQ-48** — On the free-race passage selection screen, if a ghost exists for a passage, a ghost indicator (e.g. a ghost icon) is shown next to that passage entry. Selecting that passage and then choosing "Race your best" before the countdown starts activates ghost replay.

*Acceptance:* After completing one run on a passage the ghost indicator appears next to it in the list; "Race your best" is accessible before the countdown fires.

---

## 11. Race scene

**REQ-49** — The race screen displays an HTML canvas containing a top-down track. The track is built from the Kenney Racing Pack spritesheets only; no individual PNG files are loaded at runtime.

*Acceptance:* The network tab shows the four spritesheet image requests made at startup and zero individual tile PNG requests.

**REQ-50** — The track is a vertical strip with configurable width (`LANE_CENTRE_COLS`). At the default of 2, the lane is 512 px wide (4 × 128 px tiles). The finish line is at the top of the canvas; the start line is at the bottom.

*Acceptance:* Changing `LANE_CENTRE_COLS` to 3 produces a 640 px wide lane without code changes outside the constant.

**REQ-51** — Vertical tile seams are not visible. This is verified by a test strip rendered in isolation at the start of Phase 2 before any game logic is connected.

*Acceptance:* The test strip shows no visible gap or misalignment between stacked straight-road tiles.

**REQ-52** — The player's car position on the canvas is computed as:
`carY = startY − (correctCharsTyped / totalChars) × trackHeight`
where `trackHeight` is the pixel distance from the car's start position to its finish position. Position is derived from typing progress only, not elapsed time or scroll offset.

*Acceptance:* Typing one character on a 100-character passage moves the car exactly 1 % of `trackHeight`.

**REQ-53** — Track background scrolling is decorative only. Disabling scroll offset does not change the car's position relative to the finish line.

*Acceptance:* Zeroing `scrollOffset` in the renderer leaves car and finish line positions unchanged.

---

## 12. Nitro

**REQ-54** — A nitro bar is displayed on the race screen. After 5 consecutive error-free words the bar fills and fires automatically; a single error resets the streak counter to zero.

*Acceptance:* Typing 5 error-free words triggers a boost; one error on word 4 resets the counter.

**REQ-55** — When nitro fires, the car's on-screen animation accelerates for 1.5 seconds. The underlying car position (typing progress) is not affected.

*Acceptance:* Triggering nitro and immediately stopping typing shows the car returning to its progress-based position after 1.5 seconds.

---

## 13. Ghost

**REQ-56** — After completing a run, if the run's WPM exceeds the stored ghost's WPM for that passage (or no ghost exists), a ghost is saved. The ghost stores one `GhostEvent` per correct keystroke: `{ charIndex, elapsedMs }`. Full keystroke arrays are not persisted.

*Acceptance:* Completing a faster run replaces the ghost; a slower run leaves the ghost unchanged.

**REQ-57** — Ghost progress at time T is `charIndex + 1`. Before the first ghost event, progress = 0. After the last ghost event, progress = `totalChars`.

*Acceptance:* Unit tests confirm progress = 0 before the first event and progress = `totalChars` after the last event.

**REQ-58** — On the race screen and free-race list, "Race your best" / ghost indicator is shown only when a ghost exists for that passage. When no ghost exists it is absent from the DOM entirely (not disabled, not greyed out).

*Acceptance:* On first play of a passage neither the button nor the indicator is in the DOM; after completing one run both appear on subsequent visits.

**REQ-59** — When ghost replay is active, a ghost car is drawn at 50 % opacity in a contrasting colour with a "(GHOST)" label above it. Both the player car and ghost car are always within the canvas bounds simultaneously.

*Acceptance:* At any point in a ghost race, both cars are visible within the canvas.

---

## 14. Results screen

**REQ-60** — After FINISHED, the game navigates to the results screen showing: WPM (whole number), accuracy (whole-number percentage), time taken, nitro boosts fired, and stars earned (0–3).

*Acceptance:* All five values are present in the DOM and match the values computed by the scoring engine for that run.

**REQ-61** — WPM and accuracy on the results screen are displayed as whole numbers.

*Acceptance:* A run with WPM = 20.6 displays "21 WPM"; a run with accuracy = 0.853 displays "85 %".

**REQ-62** — The results screen shows a keyboard heatmap derived from the **current run only**. Keys with at least 3 attempts are shown with colour intensity proportional to their error rate; they are also labelled with their average time to type (in ms). Keys with fewer than 3 attempts are shown in a neutral style with no intensity or label.

*Acceptance:* A key pressed exactly twice shows no intensity and no label regardless of its error rate; a key pressed 3 or more times shows both.

**REQ-63** — Colour intensity on the heatmap is never the sole signal. Each coloured key also displays its average time-to-type label. The heatmap is fully legible when a greyscale CSS filter (`filter: grayscale(1)`) is applied to the page.

*Acceptance:* Applying `filter: grayscale(1)` via devtools leaves all heatmap key labels readable and no key indistinguishable from its neighbours purely by shade.

**REQ-64** — The results screen identifies the weakest key from the current run (the key with the highest error rate among those with ≥ 3 attempts) and displays a suggested drill passage tagged with that key or its key group. If no key has ≥ 3 attempts, no suggestion is shown.

*Acceptance:* Making deliberate errors on "f" with ≥ 3 attempts causes a home-row or "f"-tagged drill passage to be suggested; a run too short to reach 3 attempts on any key shows no suggestion.

**REQ-65** — Stars are awarded: one for finishing, one for meeting the accuracy target, one for meeting the speed target. Speed target = `starTargets.speedStarByLevel[player.level − 1]`.

*Acceptance:* Raising the player's level in `localStorage` and viewing the results screen for the same run shows a higher WPM target.

**REQ-66** — The results screen offers "Race again" (restarts the same passage from COUNTDOWN) and "Home" (returns to the home screen without a countdown).

*Acceptance:* "Race again" starts a new countdown on the same passage; "Home" navigates to the home screen.

---

## 15. Driving school missions

**REQ-67** — The missions screen lists missions grouped by key group (home row, top row, bottom row). Each entry shows its title, description, and current star count (0–3).

*Acceptance:* All missions in the data file appear with correct star counts from stored progress.

**REQ-68** — Missions unlock sequentially within each key group: the first mission is always unlocked; each subsequent mission requires at least 1 star on the previous mission in that group. At level 5 and above, all missions are unlocked regardless of star count.

*Acceptance:* A level-3 player with 0 stars on mission 1 sees mission 2 as locked; earning 1 star on mission 1 unlocks mission 2; a level-5 player sees all missions unlocked from the start.

**REQ-69** — Each mission uses a passage tagged with its key group. Where possible the passage uses real words; drill strings (e.g. "asdf jkl;") are tagged `"drill"` and used only when real-word passages are impractical for that key group.

*Acceptance:* Home-row mission passages that are tagged `"drill"` contain only home-row keys and spaces; home-row passages not tagged `"drill"` consist of recognisable English words.

**REQ-70** — Each mission passage contains only characters from its key group plus spaces.

*Acceptance:* Inspecting the home-row mission passage confirms it contains only `a s d f g h j k l ;` and spaces.

**REQ-71** — During a mission, the FingerGuide UI highlights which finger to use for the next expected character using the `fingerGuide` mapping from `MissionDef`. The highlight uses a shape and label, not colour alone.

*Acceptance:* Disabling all CSS colour properties leaves the highlighted finger still identifiable from its shape and label.

**REQ-72** — Mission speed targets use `speedStarByLevel[player.level − 1]`. Accuracy targets are fixed per mission.

*Acceptance:* A level-1 player and a level-5 player see different WPM targets on the same mission results screen.

---

## 16. Progress persistence

**REQ-73** — All progress (level, streak count, run summaries, ghosts, mission stars) is saved to `localStorage` via the `IStorage` interface. No data is sent over the network.

*Acceptance:* Completing a run, closing the browser, reopening, and selecting the same profile shows the run in history.

**REQ-74** — At most 50 `RunSummary` records are kept per profile. When a 51st is added, the oldest is evicted.

*Acceptance:* Adding 51 run summaries via the storage interface results in exactly 50 stored.

**REQ-75** — `IStorage.load()` never throws. If the stored JSON is missing, corrupt, or has an unexpected shape, it returns `null`; the caller initialises fresh progress.

*Acceptance:* Manually writing invalid JSON to a profile's key and reloading does not crash the app; fresh progress is used.

**REQ-76** — When `storageVersion` in the stored payload is below `CURRENT_VERSION`, a migration function upgrades the shape additively before returning it. No existing field is removed.

*Acceptance:* Storing a v1 payload, bumping `CURRENT_VERSION` to 2 (migration adds a new field with a default), and calling `load()` returns an object with the new field set to its default.

---

## 17. Screen reader support

**REQ-77** — The countdown numbers and "Go" are announced via `aria-live="assertive"`.

*Acceptance:* A screen reader announces each value immediately as it appears.

**REQ-78** — Typing errors are announced via an `aria-live="polite"` region with the message "Expected «char»" (e.g. "Expected f"). The passage text itself is **not** a live region.

*Acceptance:* Typing a wrong key causes the screen reader to announce "Expected f" (or the relevant character) without reading out the entire passage text.

**REQ-79** — The run result (WPM, accuracy, stars) is announced once when the results screen mounts, via `aria-live="polite"`.

*Acceptance:* Navigating to the results screen causes the screen reader to announce the result summary without further user action.

**REQ-80** — Run results are presented in a labelled `<dl>` element.

*Acceptance:* Inspecting the results screen DOM confirms a `<dl>` with `<dt>`/`<dd>` pairs for each result value.

---

## 18. Safety

**REQ-81** — There is no free-text chat, messaging, or any mechanism to send arbitrary text between players or to a server.

*Acceptance:* Code review and network tab confirm no outbound text transmission and no chat UI.

**REQ-82** — There are no advertisements, paid boosts, loot boxes, or in-app purchases.

*Acceptance:* Code review confirms no ad SDK, payment SDK, or monetisation hook.

**REQ-83** — No personal data is collected, stored, or transmitted. The only player-entered field is a nickname stored locally.

*Acceptance:* Code review and network tab confirm no analytics, telemetry, or tracking calls.

---

## 19. Accessibility

**REQ-84** — All text meets WCAG AA contrast (4.5 : 1 minimum), verified with an automated tool in Phase 6.

*Acceptance:* An automated contrast checker against the built app reports zero AA violations.

**REQ-85** — Colour is never the sole signal for any game state or feedback. Every colour-coded element also carries a text label, icon, or typographic treatment.

*Acceptance:* Applying `filter: grayscale(1)` leaves all states (correct/wrong character, nitro level, stars, ghost position, heatmap) distinguishable without colour.

**REQ-86** — When `prefers-reduced-motion: reduce` is set: the track does not scroll; nitro does not trigger a shake; countdown numbers change without a fade transition; the car jumps to its computed position each frame.

*Acceptance:* Enabling reduced-motion and completing a race shows a static background and no shake.

**REQ-87** — All interactive controls are reachable and operable with the keyboard alone (Tab to focus, Enter/Space to activate). No feature requires a mouse.

*Acceptance:* Navigating the entire game with only Tab, Enter, and Space successfully reaches and activates every screen and button.

**REQ-88** — Passage text has a minimum computed font size of 18 px. Finger guide labels have a minimum of 14 px.

*Acceptance:* Devtools computed styles confirm ≥ 18 px for passage text and ≥ 14 px for finger guide labels at default browser zoom.

---

## 20. Network and assets

**REQ-89** — The four Kenney Racing Pack spritesheets (tiles, vehicles, objects, characters) and their XML atlases are loaded from the app's own origin at startup. No third-party CDN or external origin is used for assets.

*Acceptance:* The network tab shows all asset requests going to the same origin as the app; no cross-origin requests appear.

**REQ-90** — After startup asset loading is complete, no network requests are made during gameplay.

*Acceptance:* The network tab shows zero requests while navigating screens, typing in a race, or saving progress.

**REQ-91** — No data is sent to any external server at any time.

*Acceptance:* The network tab shows zero outbound POST, PUT, or fetch requests throughout the entire session.
