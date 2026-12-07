# Lesson: declared totals are recomputed

**Date:** 2026-11 · **Status:** fixed in the observed delivery · **Scope:** deliverables with a segment table and declared totals

**In short.** Totals declared in a deliverable's summary are recomputed by machine from the final artefact, never transcribed from the draft. A 140-segment script declared 867 words against a real 885; with 140 rows a manual recount is not verifiable and drifts, so the contract's verification is the source of the numbers, not the summary.

## Error

- A 140-segment script declared 867 words in its summary; the real count over the final table was 885.
- The pause and duration totals were also written from the draft instead of computed from the final text.
- The executor detected and corrected it in the same round.

## Root cause

- The summary was drafted from the draft and updated by hand as the table changed; with 140 rows the manual count is not verifiable and drifts.
- The contract asked for the formula and the totals, but the executor had no shell and transcribed the numbers instead of recomputing them over the file.

## Action

- In any deliverable with a segment table and declared totals, recompute the totals by machine from the final table before delivery; never copy them from the draft.
- Without shell access, recompute by code over the file and declare the method in the delivery's `CHECKS` block; management repeats the count with the contract's command.
- The contract's verification is the source of the numbers, not the summary.

## Status

- Fixed in the observed delivery; the rule is carried by the delivery contract.

## Evidence

- 140 segments, 885 words, 39.35 s of pauses, 414.4 s total duration.
- Management's recount printed `segments=140 words=885 pauses=39.35 duration=414.4`.

## What this does not prove

- Recomputing proves the arithmetic, not that the table is complete or that it is the right artefact.
