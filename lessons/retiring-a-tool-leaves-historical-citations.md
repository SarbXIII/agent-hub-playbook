# Lesson: retiring a tool leaves historical citations

**Date:** 2026-12 · **Status:** fixed for the observed retirement · **Scope:** citation checks after a tool or script is retired

**In short.** Retiring a tool removes the artefact and leaves its citations behind, and the citation checker does not know they are historical. After one retirement the checker reported 204 citations and 1 broken: a lesson pointing at the path of a retired script, with no marker saying the reference was a record of the past.

## Error

- The citation checker reported 204 citations, 1 broken.
- The broken one lived in a lesson and pointed at the path of a script that had been retired.
- Nothing marked the citation as historical, so it read as a live reference to a missing file.
- The same sweep hit a corner: a local URL was counted as a false path by the path check.

## Root cause

- Retirement removed the artefact and did not sweep the references to it. The break was created by the removal, and discovered later by a different check.
- The checker treats every citation as live. It has no historical state, so a deliberate record of a past tool looks identical to a dangling link.

## Action

- On retirement, sweep the citations that point at the retired artefact and mark the historical ones explicitly.
- Decide in the checker's contract whether the path check ignores URLs: one local URL was counted as a false path in the same sweep. The question is named and left open.

## Status

Fixed for the observed retirement.

## Evidence

- The checker's 204 citations with 1 broken after the retirement.
- The local URL counted as a false path by the path check.

## What this does not prove

- Future retirements. The sweep is a step in the retirement routine; nothing fails when it is skipped.
- That the URL question is decided. It is recorded here as open.
