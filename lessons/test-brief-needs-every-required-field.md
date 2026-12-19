# Lesson: a test brief needs every required field

**Date:** 2026-12 · **Status:** fixed and covered · **Scope:** test fixtures for dispatch briefs

**In short.** A temporary test brief without `acceptance` killed the dispatch with exit 1, uncaught, instead of the documented exit 3 for an invalid brief. The red test was proving that an invalid brief is invalid, not that the validation behaves as documented.

## Error

- The fixture brief lacked the `acceptance` field.
- The dispatch died with exit 1, uncaught, instead of the documented exit 3.
- The test could not tell «the validator rejected it» from «the code crashed»: both are non-zero.

## Root cause

- A required field missing from a fixture makes the fixture itself invalid, so what runs is the producer's failure, not the behaviour under test.
- The assertion targeted «anything non-zero» instead of the exit code the contract documents.

## Action

- Every fixture carries all required fields: name, project, prompt, agent, acceptance, type, complexity and budget.
- Assert on the documented code — the exit the contract names — never on mere failure.

## Status

Fixed and covered.

## Evidence

- The exit 1 from the fixture without `acceptance`, against the documented exit 3.
- The fixture completed with every required field, asserting on the documented code.

## What this does not prove

- Other failure modes. This covers the missing-field path; the remaining exit codes need their own cases.
