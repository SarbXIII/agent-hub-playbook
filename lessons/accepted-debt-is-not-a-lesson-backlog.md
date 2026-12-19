# Lesson: accepted debt is not a lesson backlog

**Date:** 2026-12 · **Status:** closed for this batch · **Scope:** warnings that count task mentions in lessons, and what a lesson is for

**In short.** A warning that counts «a task cited in a lesson» measures mentions, not coverage. When the check printed 39 tasks with failures accumulated over 3 weeks, the correct answer was not 39 retroactive lessons: the causes already lived in the dated register, the logs and the decisions. The owner's ruling separated delivered work from accepted debt, and the warning went from 39 to 0.

## Error

- The check printed 39 tasks with a failure, accumulated over 3 weeks.
- Their states were not one thing: 17 implemented (some of them after a repair), 21 blocked, 1 marked as needing a decision.
- The causes were already documented in the dated register, in the logs or in the decisions taken at the time.
- The proposed remedy was one retroactive lesson per task: 39 lessons written after the fact.

## Root cause

- The metric counted mentions of a task inside a lesson. A mention cannot tell a covered cause from an uncovered one, so the number rose with every reference and proved nothing about coverage.
- The list mixed three different states — delivered, blocked, waiting for a decision — which no single backlog of lessons can represent.
- A retroactive lesson written from the register restates the register. Its figures would be reconstructions of what other documents already say.

## Action

The owner's ruling, as recorded:

1. **Archive the 17 implemented tasks as delivered work,** not as unrecorded failures. They had a path to done and their causes are in the register.
2. **Record the 21 blocked tasks as accepted historical debt:** known, dated, owned, with no retroactive lesson.
3. **Triage new cases at block close,** while the failure is fresh and the evidence exists.

## Status

Closed for this batch.

## Evidence

- The ledger's health metric: 39 tasks flagged → 0 after the ruling.
- The register states behind the 39: 17 delivered, 21 accepted debt, 1 needing a decision.

## What this does not prove

- That every cause behind the 39 tasks is covered by a lesson. The ruling closed the metric, not the coverage.
- That mentions are worthless. They are a weak signal; they are not a coverage measure.
- That the blocked 21 will ever be covered. Accepted debt is a decision to carry the risk, and it is named as such.
