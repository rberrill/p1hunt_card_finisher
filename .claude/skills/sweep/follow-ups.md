# Sweep: follow-up list

Work a sweep found but may not do itself: a change to the app, to what a test case expects, to
a ruling, to a tool's code or to a record. Nothing here is agreed to be done. `/sweep followup`
walks through it with Rich, one item at a time (the `sweep` skill). An item is removed when it
is done, or when Rich says to drop it.

Each item says what was found, where, and what the next step would be.

## From the full sweep of 2026-11-25

### F-02 FLOW-01.3 expects a "dev" version

- Where: `tests/catalog/journeys.md`, FLOW-01.3 row 2: "a version that contains "dev""; also
  the examples "such as 1.10.0-dev.16" in `tests/catalog/export.md` (EXP-34's case).
- Found: the released build reads "Card Finisher 1.10.0", and no next `-dev` version is started
  after a release, so this main-flow row fails on the next phone checklist.
- Next step: a `case-writer` changes the row to expect the version given with the build.
  Before the next checklist is generated.

### F-11 Ruling fields that disagree with their own entries

Found by the reviewer of F-04 (2026-11-29). The `Ruling:` field is now where a decision lives,
and these fields were copied from `rulings.md` with its drift.

- R12, "One combined warning, up to three short lines (WORDING)", where MSG-38's description
  says "a file with three problems shows four lines": `tests/catalog/edits-files.md` (four
  fields), `messages.md` (three) and `security.md` (three).
- R49, "an export or corner-shots save that fails because the logo's image isn't loaded",
  where MSG-94's description names only Download, Share and Copy: `front-and-back.md` (one
  field) and `messages.md` (three).
- The labels "(AS-IS)" and "(WORDING)" inside fields (`front-and-back.md`, `messages.md` and
  the ten R12 fields): their meanings are given only in the closed `rulings.md`.
- Status wording the two removed sentences did not cover: "as it does today" in
  `keyboard.md` (the line "Ruling R41"), and "which keeps what the app does today" in
  `links-and-developer.md` (R29) and `storage-and-settings.md` (R5, R22).
- Next step: Rich rules on each: which wording is right for R12 and R49, and whether the
  labels and the "today" phrases go. Then a `case-writer` changes the fields.

### F-07 Trim `CLAUDE.md`

- Where: `CLAUDE.md`, "Keep this file short (Claude's target: about 120 lines)"; it is about
  146 lines.
- Next step: propose, line by line, which settled product decisions the catalog already holds
  and could leave the file. Rich approves each.

### F-08 The six old color settings

- Where: `js/config.js`, "The six values above it (bg to muted) are the old layout's and go
  when its last rule does."; `tests/catalog/layout.md` (LAY-11), "code to tidy in the fix pass".
- Found: the fix pass is over and the values are still there. Only `panel2` is used nowhere.
  `css/app.css` uses `--bg` and `--text` (the page) and `--panel` and `--line` (the wide
  screen's panel); `js/app/view.js` uses `CONFIG.theme.muted` (the message drawn on the photo's
  canvas).
- Next step: a change to the app, so it needs Rich's go-ahead: remove what is unused, and
  correct the two notes.

### F-10 Catalog work for a case-writer

Three kinds. A `case-writer` does each, then a `reviewer` reads it.

Wording that breaks the catalog's own standard, with no verdict changed:

- the sheet's close button is "the **×**" in `rotate.md`, `storage-and-settings.md`,
  `upscale-question.md` and `corner-shots.md`, and **Close** in `top-bar-and-navigation.md`
  and `photo-view.md`;
- **Open** against **Open photo** (`overlay.md`, `levels.md`, `rotate.md`, `crop.md`,
  `layout.md`), and **Fit** against **Fit to screen** (`levels.md`, LEV-16.3);
- TOP-03.3 and TOP-37.1 put Redo "at the right end of the top bar" on a wide screen;
- PAIR-07.1: Next handle is "under the nudge pad" (it is beside it);
- two actions in one row: ROT-23.1 row 5, LEV-16.7 row 5;
- "lit" used for two things in `rotate.md`; "a phone, in its own browser" on automated cases
  in `levels.md`; "the test site" for the UAT site in `storage-and-settings.md` (STO-08.1) and
  `journeys.md` (FLOW-02.1, which also has no Build line);
- Check fields that don't match their cases' marks: ROT-02, ROT-09, ROT-20, LEV-17;
- LAY-05's Ruling field comes before Risk; CRP-08's Ruling field has no number; CNR-12.1 to
  CNR-12.4 lean on a named action defined at the top of the file;
- LAY-06 cites LAY-03 for "36 px", which LAY-03 doesn't hold; EXP-20's Layout line and its
  case note disagree about what a tap on Corner shots does with another sheet open;
- PER-27.4 and PER-27.5 still hedge on whether a step change turns Preview off;
- "grey" and "labelled" against "US spelling" (the README's own term is "greyed out").

Entries that promise more than their cases prove:

- STA-21: "A HEIC photo opens where the browser can decode it (Safari)"; its phone case can no
  longer fail;
- ROT-06 to ROT-08: Rich's ruling that "3.5.2" is saved as 3.5 is not in the entries and no
  case types it;
- QCD-08: the first half of its description "can't be brought about today".

The same check written in two places. Rich agreed (2026-11-29) which copy is retired; a
duplicate that is its entry's only case stays. Retired, with the case that stays and what it
takes in from the retired one:

- MSG-09.2 (STA-08.1 stays); MSG-57.1 (PER-02.1, which takes in the amber warning icon);
  MSG-72.1 (EXP-06.3, the amber warning mark); MSG-72.2 (EXP-06.4, its last row: on the front,
  the note names no side); MSG-82.2 (PAIR-37.3);
- EXP-13.2 (PAIR-33.1); EXP-16.2 (PAIR-08.4, the switch back to **Back** still reads
  **Share**); PAIR-01.2 (EXP-18.2); STA-07.3 (EXP-23.1); STA-07.4 (PAIR-41.1, **Unpair** shows
  after Resume);
- UPS-03.3 (KEY-14.1); UPS-09.3 (STO-04.4); TOP-13.2 (LEV-18.1); TOP-13.5 (LEV-18.2);
  TOP-13.7 (OVL-14.3); EXP-14.2 (EXP-18.1); LEV-14.2 (LEV-14.5); LAY-15.3 (LAY-15.2).
