# Lesson: sentinel values are exact

**Date:** 2026-12 · **Status:** mitigated · **Scope:** sentinel values in structured replies, and the parsers that read them

**In short.** `PREGUNTAS: ninguna (aviso: …)` is not «no questions». A sentinel is matched by exact equality, and the warning appended to it made the parser read a list of real questions: the approval step then waited for owner answers that did not exist.

## Error

- A proposal reply ended its `PREGUNTAS` field with the sentinel plus a warning in parentheses.
- The parser requires exact equality with the sentinel; anything else is treated as real questions, one per line.
- The approval step asked the owner for answers to questions that had never been asked.

## Root cause

- The field carries two meanings — the sentinel and free text — and only one of them parses. The writer used the free text; the parser only had the sentinel.
- Warnings were parked in the field that happened to be last instead of in the fields designed for them.

## Action

- `PREGUNTAS` carries exactly the sentinel or real questions, one per line. Nothing else, not even a note.
- Warnings go in `ENFOQUE` or `RIESGOS`, the fields that exist for them.
- The prompt that requests the format repeats the sentinel literally, so the executor copies it instead of composing it.

## Status

Mitigated.

## Evidence

- The parsed reply: sentinel text plus warning, rejected as not equal to the sentinel.
- The approval step waiting for owner answers to questions nobody had asked.

## What this does not prove

- That every sentinel in every format behaves the same. This one matched by exact equality and was observed; the rule is written for all of them but only this one has been tested.
