# CV Game QA checklist

**Scope:** English and Polish builds of CV Game.  
**Environment:** Google Chrome on Windows, local HTML files, 3 December 2026.  
**Method:** Browser-scripted smoke checks using local copies of the release files, with no change to the original game logic. Browser compatibility, physical touch devices and live GitHub Pages deployment are listed separately as follow-ups.

| ID | Check | Expected result | EN | PL |
| --- | --- | --- | --- | --- |
| QA-01 | Press W from the starting position. | The character moves up. | Pass | Pass |
| QA-02 | Click the Profile board from the starting area. | The character walks to the board, the matching panel opens, and the counter shows 1 / 8. | Pass | Pass |
| QA-03 | Close the panel, then press E near the same board. | The same panel opens and the counter stays at 1 / 8. | Pass | Pass |
| QA-04 | Open the remaining boards through the game's board-opening function. | Each unique board counts once and the counter reaches 8 / 8. | Pass | Pass |
| QA-05 | Select Read the full CV / Czytaj całe CV. | All eight sections open without requiring the player to walk to a board. | Pass | Pass |
| QA-06 | Inspect contact links and search the original HTML. | LinkedIn is available. The previously used phone number and email address are absent. | Pass | Pass |
| QA-07 | Press E from the starting area, away from a board. | The approach-a-board hint stays visible long enough to read. | Retest needed | Retest needed |

QA-07 showed a discrepancy in a scripted local check. The user reported that it works in their environment. The published build requires a manual check before this is classified as a defect.

## Follow-up checks

- [ ] Open both published game links from the repository README and verify that the browser loads the game.
- [ ] Complete an eight-board run using movement and interaction controls.
- [ ] Verify touch controls and board taps on a physical Android or iOS device.
- [ ] Check keyboard focus, dialog dismissal with Escape and focus after closing the CV.
- [ ] Check the layout and text in Firefox and Safari.
