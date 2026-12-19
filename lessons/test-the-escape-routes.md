# Lesson: test the escape routes

**Date:** 2026-12 · **Status:** fixed for the gates observed · **Scope:** gate tests — happy path and escape routes

**In short.** Gates are tested through their escape routes, not along the happy path alone. A first production pass returned 207/207 and 53/53 with a base ACCEPT; a second, deliberately delicate pass produced 3 medium findings, each one a way around the gate.

## Error

- First production pass: 207/207 and 53/53, base ACCEPT.
- Second pass, written to be delicate: 3 medium findings.
- A rejected proposal was accepted whenever no other proposal arrived.
- A double source duplicated the block, and a valid proposal of 11+ lines then exceeded the 20-line maximum against the wrong body.
- The session-proposal link was nested inside the ACCEPT scope, so the exempt-close path never checked it.

## Root cause

- The tests exercised the documented path only. Every condition a gate checks can be satisfied in more than one way, and the alternatives were untested.
- The exemption close skipped a check by construction: the link sat in the very scope the exemption skipped.

## Action

- One test per escape route, listed adversarially before the gate is written.
- Minimal fixes for the three: cut by persisted sequence on receive and on reject; a single body per message (`partes.get(mid) or texto`) so a double source cannot duplicate the block; the link outside the ACCEPT scope, so every close path checks it.
- The suite grew 53 → 58 and the second round returned ACCEPT.

## Status

Fixed for the gates observed.

## Evidence

- The first pass: 207/207 and 53/53 with a base ACCEPT.
- The 3 medium findings of the second pass.
- The suite at 53 → 58, and the second-round ACCEPT.

## What this does not prove

- That the gates are safe. Every new gate needs its own adversarial list; the suite covers the routes this review found, and only those.
