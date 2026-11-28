# Bugs

Open defects that a test run has confirmed, one row each. A row is added when a failure is confirmed as a defect, with its severity, and removed in the commit that fixes it (the commit's message names the bug; Rich, 2026-11-28). The case named is the one that fails while the bug is open: its test carries no mark for the bug, so it fails in every run until the fix, and triage matches the failure to its row here (the `test` skill).

Numbers are never reused (Rich, 2026-11-28). The next unused number is **BUG-309**: the main session hands each writer or tester a range from it, and moves it past every range it hands out (Claude's way of keeping the numbers unique now that fixed rows leave the file).

Evidence for an open bug is kept on the tester's machine under `tests/runs/kept/<ID>/`; it is not committed.

## Severity

Whoever opens a row gives it a severity (Rich, 2026-11-17). The definitions are his:

| Severity | Meaning |
| --- | --- |
| Critical (1) | Prevents the completion of a primary flow, with no reasonable workaround. Also significant data loss, a security vulnerability, or the app being unavailable |
| High (2) | Significantly impacts a primary flow but a workaround exists, or completely prevents the completion of a secondary flow. Materially impacts the user experience |
| Medium (3) | Impacts functionality within a primary or secondary flow but does not prevent the user from completing it. A reasonable workaround exists, or the impact is limited to specific scenarios or conditions |
| Low (4) | Minimal impact on functionality or on completing a flow: cosmetic issues, minor inconsistencies, formatting errors, wording |

Which flows are primary (Claude's reading, confirmed by Rich, 2026-11-17): the **primary flows** are the journeys in `tests/catalog/journeys.md` (finishing a card on the phone: open a photo, straighten it, crop, correct the color, add a logo, then share or download it, from a Safari tab or the home screen icon). Everything else is a **secondary flow**: front and back pairs, corner shots, edits files, resuming a session, the wide-screen layout and its keyboard, developer links.

## Decision

No bug is fixed until Rich has reviewed it (Rich, 2026-11-17). After a run or a phone checklist, all of its new rows are put to him, most severe first, and he says for each: **Fix** (before the release) or **Open for now** (it may ship). An accepted bug that will be fixed later is Open for now, and its Decision may say when ("to be fixed with the detection design"): it never holds up a release (Rich, 2026-11-24). A row not yet reviewed reads **Not reviewed**. The `test` skill has the steps.

## The bugs

| ID | Severity | Case | Found in | What happens | Decision |
| --- | --- | --- | --- | --- | --- |
| BUG-065 | Medium | PER-39.1 (one photo of 22: 02_black_flat_black) | 1.10.0-dev.16, commit e9c5d3f | Detection misses the card in 02_black_flat_black.JPEG in Playwright's Chromium 158 (18.5% against a 0.24% baseline); Chrome 157 finds it. Cause, measured: the card's faint top edge gets 45 votes in the second detection pass, exactly `CONFIG.detect.houghThreshold`, and 44 in Chromium 158, whose canvas downscale rounds 5% of the working copy's values differently by 1. With random ±1 noise the card is found 28 times in 40 on one copy and 14 in 40 on the other: a coin flip, not a browser fault. The 48-line cap (`houghMaxLines`) is a second cliff. Ruling R34: fix before 1.10.0 WebKit misses it too (17.89%). | Open for now (Rich, 2026-11-17 and 2026-11-24): accepted, to be fixed with the detection design after 1.10.0 |
| BUG-240 | Low | PER-39.1 (WebKit only: IMG_9216, 07_dark_flat_black) | 1.10.0-dev.16 | In Playwright's WebKit, detection lands worse than the baselines measured in Chrome on two photos: IMG_9216.JPEG's top pick is 0.83% against a 0.09% baseline, and 07_dark_flat_black.JPEG's best of 3 is 1.37% against 0.93%. The same in every run; Chromium meets both. Likely the same cause as BUG-065 (the working copy is shrunk by the browser, which rounds differently). No ruling yet on baselines for WebKit | Open for now (Rich, 2026-11-17 and 2026-11-24): accepted, to be fixed with the detection design after 1.10.0 |
| BUG-306 | Low | VIEW-04.3 (found in review of BUG-301) | 1.10.0-dev.17, commit 9d84822 | A two-finger tap in which either finger shifts by a pixel counts as a pinch: the view is marked as moved, so on a phone **Fit** shows after what was only a two-finger tap, and Rotate then keeps Crop's spacing. Read from the code by the reviewer, then reproduced by script (VIEW-04.3). A fix needs a number from Rich for how far two fingers may move before it is a pinch (one finger's drag threshold is 4 px): `pinchView` in `js/app/input.js` clears the fitted mark on any movement, with no threshold. | Open for now (Rich, 2026-11-19) |
| BUG-308 | Low | VIEW-09.4 (found in review of BUG-301) | 1.10.0-dev.17, commit 9d84822 | On a computer, a wheel zoom made while the mouse button is held on the photo is undone in part when the drag starts: the photo keeps the wheel's size but jumps back to the place it had when it was pressed. Read from the code by the reviewer, then reproduced by script (VIEW-09.4: the photo moved 102 px where the drag was 60 px): the pan in `onPointerMove` in `js/app/input.js` is rebuilt from the view saved at the press. It was so before 1.10.0. | Open for now (Rich, 2026-11-19) |
