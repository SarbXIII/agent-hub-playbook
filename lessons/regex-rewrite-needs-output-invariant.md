# Lesson: a regex rewrite without an output invariant leaves remnants

**Date:** 2026-11 · **Status:** mitigated: the counting script is kept as QA tooling · **Scope:** regex-based code transformations

**In short.** Transforming code with regex without an output invariant leaves remnants behind, and the «no X left» test is not a test at all. A script stripped a variant's pieces by pattern, was declared clean, and left 4 remnants: a constant declared with `var` where the pattern looked for `const`, and a multi-line `else if`. The rerender «without the variant» was not one until the remnants were removed.

## Error

- A script removed the pieces of a variant with regex and was declared clean.
- 4 remnants survived: a constant declared with `var` when the pattern searched for `const`, and a multi-line `else if`.
- The rerender «without the variant» was not without the variant until the remnants were corrected.

## Root cause

- The script never counted the remaining occurrences of its own pattern. The transformation was believed complete by construction.

## Action

- Every script that rewrites code **counts the occurrences of the pattern and aborts if remnants remain**.
- It prints the count, and the test is only passed with 0.
- The script is kept as QA tooling.

## Status

Mitigated: the invariant is part of the script, and the tooling is kept for QA.

## Evidence

- 4 remnants in the first pass.
- Count 0 after the correction.
- Two fresh renders with 0/180 differences after the cleanup.

## What this does not prove

- That counting the pattern detects remnants of another shape. The invariant covers only what the pattern knows how to find.
