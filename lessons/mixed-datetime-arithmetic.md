# Lesson: mixed datetime arithmetic

**Date:** 2026-12 · **Status:** fixed · **Scope:** Python date arithmetic over mixed timezone forms

**In short.** Subtracting an ISO date with an offset (`+01:00`) from a naive `datetime.now()` raises `TypeError: can't subtract offset-naive and offset-aware datetimes`. The real run hit it before the tests did, because 39 rows carried the offset.

## Error

- `TypeError: can't subtract offset-naive and offset-aware datetimes` in the date comparison.
- The failing run read 39 rows whose dates carried `+01:00`, against a `datetime.now()` with no timezone.

## Root cause

- Two datetime forms in one subtraction: the parsed ISO strings are timezone-aware, `datetime.now()` is not. Python refuses to guess the missing zone and raises instead.
- The fixture held only naive dates, so the mixed form never appeared in tests.

## Action

- Normalise before subtracting: `replace(tzinfo=None)` on the aware side, so both operands are naive and what is measured is the delta.
- Add a fixture case with a 15-day delta and an explicit zone, so the mixed form is exercised before it reaches a real run.

## Status

Fixed.

## Evidence

- The real run with 39 rows carrying `+01:00`, which raised before the test suite ran.
- The added fixture case: 15 days with an offset.

## What this does not prove

- That dropping the zone is correct when the zone itself matters. Normalising to naive is right for a delta in days; it is wrong for comparisons across zones or around a daylight-saving boundary.
- That other arithmetic sites are covered. Only the one that raised was fixed.
