# Lesson: the close report cites the artefact

**Date:** 2026-12 · **Status:** mitigated as a rule; no mechanical check · **Scope:** close reports and the citations they carry

**In short.** The closing citation is copied from the artefact — `file:line` plus the literal text — never from memory of the plan. A final report cited «the fourth bullet of B» in a role brain while the premise came from another text and the first bullet of B belonged to a different role brain; the cited file had not been touched that day. An intermediate message in the same run cited the material correctly: the corruption happened when the report was drafted.

## Error

- The final report cited «the fourth bullet of B» of a role brain.
- The claim's premise lived in a different text; the first bullet of B belonged to another role brain.
- The cited file had not been modified that day — visible in any diff or timestamp check, and unchecked.
- Earlier in the same run, an intermediate message cited the same material correctly.

## Root cause

- The report was drafted from the plan's summary of the evidence instead of from the evidence. Memory of the plan is a second-hand source, and it drifted where the direct one did not.
- Nothing re-derived the citation at close. The wrong reference passed from the draft into the final text untouched.

## Action

- Before closing, run `grep -n` with the literal text in the cited file and paste what returns: `file:line` and the line as it stands.
- If the text does not match, the citation is not written. A citation that cannot be re-derived on the spot is not evidence.

## Status

Mitigated as a rule in the close routine. No mechanical check enforces it.

## Evidence

- The final report's citation against the cited file: untouched that day, and its fourth bullet of B did not carry the claimed text.
- The intermediate message with the correct citation, same run, same material.

## What this does not prove

- That the rule is enforced. A close report can still skip the step; nothing fails when it does.
- That a correct citation proves the source was understood. It proves only that the citation can be right when it is copied instead of remembered.
