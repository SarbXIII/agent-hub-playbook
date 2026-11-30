# Lesson: references go by id, and the validator runs at write

**Date:** 2026-11 · **Status:** mitigated: validation runs at write or at close, not only on a cold start · **Scope:** typed reference fields and their validators

**In short.** A typed reference field admits only ids. If the author copies a path instead, the error does not show until the validator runs — and if the validator only runs at start-up, the failure sleeps through a whole block. Four records wrote paths into an id field, and 7 destinations failed validation at the next cold start, not at write time.

## Error

- Four records wrote paths into a field that required ids.
- The validator returned 7 destinations without a valid id at the start of the next block, not when the records were written.

## Root cause

- The path from the context was copied instead of assigning an id.
- The template already required ids, with paths only in their own field, but nothing checked it at the moment of writing.

## Action

- **References only by id.** Paths go only in the path field.
- **Run the validator at write time** or as a step of the close, not only on a cold start.

## Status

Mitigated: the failure now surfaces at write or at close instead of sleeping until the next cold start.

## Evidence

- 7 destination failures without a valid id across 4 records.
- After the records were fixed with real ids, the validator reports PASS.

## What this does not prove

- That the id points to the right record. The validator checks form, not semantics; choosing the correct record remains the author's job.
