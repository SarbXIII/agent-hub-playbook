# Lesson: false friends in editorial review

**Date:** 2026-11 · **Status:** fixed in the observed document · **Scope:** Spanish copy drafted from technical English context

**In short.** Technical English contaminates Spanish copy with false friends — «cheque» (the banking noun) for «chequeo» (the check) — and the spell checker accepts the borrowed word without complaint. An explicit EN→ES sweep before delivery catches them; consistency of the chosen term matters as much as the pair itself.

## Error

- A script used «cheque» for «chequeo» in three segments.
- The independent reviewer flagged it as a medium finding with changes required: in Spanish the word reads as something else, and a nearby segment already used «chequeo», so the document was internally inconsistent as well.

## Root cause

- The author moved from draft to final without a false-friends sweep. The technical English context («check» → «cheque») contaminates the Spanish register, and a spell checker does not mark a correctly spelled loan as an error.

## Action

- Before delivery, run an explicit sweep of EN→ES pairs that change meaning («cheque/chequeo», «realizar», «eventualmente», «actualmente»…) and check the internal consistency of the chosen term across the document.
- Editorial review carries a fixed question set that includes false friends next to figures.

## Status

- Fixed in the observed document: three segments corrected to «chequeo» and a final grep with no remnants.

## Evidence

- The reviewer's verdict: changes required, one medium finding.
- Three segments corrected to «chequeo».
- Final grep with no remaining «cheque ».

## What this does not prove

- It does not replace a full style guide; the listed pairs are examples, not a closed list.
- A false friend can be intentional; the sweep flags candidates, it does not decide.
