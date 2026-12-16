# Would I Lie to You Christmas Game

Use the short introduction PowerPoint first. Then open `index.html` in desktop Chrome or Edge and show it full-screen. The HTML contains all styling and artwork and works without an internet connection.

## Start

1. Keep `index.html` and `game-state.json` in the same folder.
2. Open `index.html` in Chrome on the MacBook, or Chrome/Edge on the work laptop.
3. Open **Host controls** on the left, select **Connect game file**, choose `game-state.json`, and allow read/write access.
4. Select **Set up game**. Enter the agreed starting time bank per team and edit the team names if necessary. No initial allowance has been assumed.
5. Announce the defending team and storyteller. They read their envelope. Select **Start questioning**.

## Play

Only the questioning team's cumulative bank counts down. Each interrogation is capped at four minutes or the balance remaining, whichever is shorter. Pause for interruptions. Select **Captain's verdict** when the team is ready to decide. Have the sitting-out team commit its silent prediction before the captain's official verdict.

Select the questioning captain’s guess with the **True** (green) or **False** (red) radio buttons. Then, when the storyteller reveals, click **Storyteller: TRUE** or **Storyteller: LIE**. A large splash shows the actual answer and the point winner. Matching choices automatically award one point to the questioning team; different choices award one point to the defending team. Click **Continue**, then **Next round**. A guess is required before the reveal buttons become available.

File connection, backups, full-screen mode, undo, score/time corrections, clearing data and host reminders are in the collapsible left **Host controls** panel. All housekeeping feedback, save status, setup forms, manual correction forms and confirmation prompts remain inside that panel. Hide it for a clean shared screen. Entering full-screen mode closes the panel automatically. The captain’s guess, storyteller answer splash and automatic score result remain on the audience screen.

There is no fixed round count. The six-round pattern repeats:

| Round in cycle | Defending | Questioning | Observing |
|---|---|---|---|
| 1 | A | B | C |
| 2 | B | C | A |
| 3 | C | A | B |
| 4 | A | C | B |
| 5 | C | B | A |
| 6 | B | A | C |

Select **End game** to stop the clocks and show final scores. An unfinished round does not earn a point. Tied leaders are shown as joint leaders; no tie-break is silently imposed. Ending on a completed six-round cycle gives every team the same number of defending and questioning turns.

## Saving and recovery

The local JSON file is the authoritative game record. The page saves after host actions and approximately once per second during questioning. Writes are queued. Check the visible Saved / Saving / Save failed indicator.

After a browser restart, reconnect the same JSON file. A previously running clock restores paused at its last saved balance. No time is charged while the browser is closed. Browser permissions may need to be granted again. Any game state not yet written at the instant of a crash can be lost.

**Save backup** downloads a JSON snapshot. To restore it, use **Connect game file** and select that backup instead. **Undo last action** restores a previous host action with the clock paused. **Adjust score / time** permits manual corrections.

**Clear Game Data** resets scores, clocks, rounds and undo history after confirmation. It keeps the chosen starting allowance and team names. Save a backup before clearing if you want to retain the results.

Keep story text, future answers, team rosters and envelope selections outside this page. The app stores team names, scores, time banks, completed rounds, the captain’s recorded guess, the revealed answer and host-action history. Existing game-state files remain compatible.

## Moving to the work laptop

Copy the whole folder. For GitHub, the provided `.gitignore` excludes live `game-state.json` and downloaded backups. Track `game-state.example.json`, then make a copy named `game-state.json` on the destination laptop. This package is not committed or pushed to GitHub automatically.

## Verification

The gameplay logic has automated checks for independent time banks, four-minute caps, paused recovery, scoring, undo, corrections, ending the game and progression beyond 12 rounds. All four guess/reveal combinations, automatic scoring, duplicate-reveal protection, reveal undo and saved verdicts were also checked. UI source checks covered the side-panel toggle and reveal flow using a DOM adapter. Native browser preview was unavailable. Browser file-picker/read-write permission, appearance and full-screen behavior still need a rehearsal in Chrome or Edge on the presentation laptop.

## Christmas TV Studio theme

The show title uses BBC Studios’ published artwork, preserving the original collage lettering: https://calama.bbcstudios.com/api/assets/2eff43fa-abc6-46ac-a76c-3857ad76842d . The festive blue studio background was generated for this Christmas gathering. Both images are embedded in the HTML for offline use. The title, scores and clocks are larger, with a gold highlight on the questioning team. Background decorations stay still during questioning. The reveal animation lasts less than half a second and respects reduced-motion preferences.

Matching introduction slides and six-per-A4 card design samples are maintained separately. They are not part of the public game-data repository.
