# Lesson: format re-emission is not a repair

**Date:** 2026-12 · **Status:** mitigated as a register rule · **Scope:** repair counters and the results table that reports them

**In short.** Re-emitting a line to satisfy a gate's format is not a repair of the deliverable, and a results table written before the closing attempt cannot describe it. The table cited «2/4 calls, no repair» while the register of the same run marked 3 calls and 1 repair.

## Error

- The results table said «2/4 calls, no repair».
- The register marked 3 calls and 1 repair for the same run.
- The difference was a 15 s re-emission of the mandatory line the gate had demanded. It never touched the deliverable, which had been modified 15 min before.
- The table had been written before the closing attempt, so it could not describe it.

## Root cause

- Two sources, no tie-break: the table counted what the author remembered of the path to the verdict, the register counted events.
- «Repair» had no definition in the counter. A format re-emission landed in it, or beside it, depending on who wrote the line.

## Action

- The results table quotes the register as it stands and explains any difference; it never restates the register from memory.
- The tie-break «ACCEPT without repair» is evaluated over the path to the verdict, not over the artefact's final state.
- Format re-emissions are recorded on their own line, separate from repairs.
- A separate counter for re-emissions stays open: it is not folded into the repair count, and it is not closed by this lesson.

## Status

Mitigated as a register rule.

## Evidence

- The table's «2/4 calls, no repair» against the register's 3 calls and 1 repair.
- The deliverable's timestamp: modified 15 min before the close attempt and untouched by the 15 s re-emission.

## What this does not prove

- That the register is right. The rule gives one source priority; it does not audit that source.
- That the verdict was wrong. The defect is in how repairs are reported, not in the accept decision.
