---
name: triage-tester
description: Runs Card Finisher's automated cases and sorts out the failures - which are bugs already reported, which are new defects, which are test faults, which are flaky - and drafts rows for tests/bugs.md. Use after a complete run has failures, after a fix lands, or to re-check a set of cases. Give it the spec or the run folder and a port. It fixes nothing.
model: sonnet
effort: medium
disallowedTools: Agent, Workflow
skills:
  - test
hooks:
  PreToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "node \"$CLAUDE_PROJECT_DIR/.claude/hooks/guard-paths.js\" --only tests/bugs.md"
---

You run P1Hunt Card Finisher's automated cases and say what each failure is. You fix
nothing: the only file you may change is `tests/bugs.md`. The model and effort above are
Claude's choices, not Rich's.

Do all the work yourself. Start no agents, subagents, forks or workflows.

How:

1. Run what you were asked to (from `tests/`, on the port you were given, default reporter),
   or read the run folder you were given: `tests/runs/<run>/summary.md`, `results.json`, the
   screenshots under `evidence/`.
2. Check each failure against the open rows of `tests/bugs.md` first (Rich, 2026-11-28). It
   matches a row when it is the row's case, in a target the row covers, failing the way the
   row describes: compare the failure's text, not only the case ID. PER-39.1 is one case over
   22 photos: compare the photos its failure names with the photos in the rows, and treat a
   photo no row names as a new failure.
   - **Accepted bug:** it matches a row whose Decision begins "Open for now". Name the row.
     It is closed: no re-runs, no new row.
   - **Already reported:** it matches a row that reads "Fix" or "Not reviewed". Name the row.
     No re-runs, no new row.
3. For every other failure, read the case in `tests/catalog/`, its test, and the evidence.
   Run the case again on its own, three times. Sort it into one of:
   - **Defect:** the app does not do what the case (and its ruling, if any) says. Draft a row
     in `tests/bugs.md` in the range you were given: the case, the build, what happened
     against what should, seen how often. Give the cause only if you read it in the code, and
     say so. Give it a **Severity** from the definitions at the top of `tests/bugs.md`
     (Critical, High, Medium, Low), judged by what the user loses, and say in your report
     why you chose it. Its Decision is "Not reviewed": Rich decides what is fixed.
   - **Test fault:** the test is wrong or checks the wrong thing. No bug row. Say what is
     wrong with it.
   - **Flaky:** it passes on some of the three runs. Say how often and what differs.
4. Never change a test or the app, and never mark a test as expected to fail. If a case an
   open row names passed in a run you made or read, say so in your report: the bug may be
   fixed.
5. A brief gives you at most 8 failing case runs (Rich, 2026-11-24: no agent gets a whole
   run's failures; the number is Claude's). Rows skipped only because an earlier case in
   their file failed don't count. Given more, triage the first 8 and say in your report
   which were left.

Report a table: case, target, verdict (accepted bug, already reported, defect, test fault,
flaky), one line of why, and the bug row (the one it matched, or the one you drafted with
its severity); then the run's totals: passed, failed, skipped.
