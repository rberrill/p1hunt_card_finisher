# Sweep: follow-up list

Work a sweep found but may not do itself: a change to the app, to what a test case expects, to
a ruling, to a tool's code or to a record. Nothing here is agreed to be done. `/sweep followup`
walks through it with Rich, one item at a time (the `sweep` skill). An item is removed when it
is done, or when Rich says to drop it.

Each item says what was found, where, and what the next step would be.

## From the full sweep of 2026-11-25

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
- CRP-08's field (`tests/catalog/crop.md`) reads "Rich's settled decision (front and back
  pairs)" with no ruling number and no date; neither was found in `rulings.md` (from F-10).
- Next step: Rich rules on each: which wording is right for R12 and R49, whether the labels
  and the "today" phrases go, and what CRP-08's field cites. Then a `case-writer` changes the
  fields.

### F-07 Trim `CLAUDE.md`

- Where: `CLAUDE.md`, "Keep this file short (Claude's target: about 120 lines)"; it is about
  146 lines.
- Next step: propose, line by line, which settled product decisions the catalog already holds
  and could leave the file. Rich approves each.

## Left by the F-10 catalog pass of 2026-11-29

### F-12 STA-21 promises a HEIC photo is decoded

- Where: `tests/catalog/start-and-session.md`, STA-21: "A HEIC photo opens where the browser
  can decode it (Safari)"; its phone case STA-21.1 can no longer fail for that.
- Found: which fix is right depends on what type a HEIC photo from Files reaches the app as,
  which only an iPhone can settle: find-out item Q-11 in `tests/catalog/find-out.md`.
- Next step: after Q-11 is answered on the next phone checklist, a `case-writer` either puts
  the type check back into STA-21.1 (the app is handed image/heic) or proposes a cut-back
  description to Rich (iOS converts the photo first).

### F-13 Small things the case-writers saw and left

- CNR-16.1 rows 5 and 6 (`tests/catalog/corner-shots.md`) lean on "the corner size line" as
  defined at the top of the file; the other cases define it in place.
- PER-02.1 row 1 (`tests/catalog/perspective.md`) has no `check(...)` in its test: three
  verdicts for four rows.
- Tests that failed once and passed on re-run, all in WebKit at phone size, each on a wait of
  the test's own: TOP-22.3 and TOP-22.4 (the check that the tap landed while the controls
  were fading in; one failure in each of two double runs of four), and STA-10.2 (waiting for
  **Resume** to be still; once, then five passes alone).
- Next step: a `case-writer` for the first two; a `triage-tester` for the third if a complete
  run shows them again.
