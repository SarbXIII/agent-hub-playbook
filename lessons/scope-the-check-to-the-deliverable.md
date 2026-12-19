# Lesson: scope the check to the deliverable

**Date:** 2026-12 · **Status:** mitigated as a rule · **Scope:** project-wide checks inside a task that forbids touching part of the project

**In short.** A check measured against the whole project collides with the project's own history and with the task's do-not-touch list. The contract demanded a global hygiene PASS and forbade touching the temporary folder, which already held 449 findings aged 33-35 days; the root and the notes returned 0. The debt was not the task's, and the criterion made the task uncloseable.

## Error

- The acceptance criterion demanded hygiene PASS over the whole project.
- The same contract forbade touching the temporary folder, where 449 findings from 33-35 days of earlier work already lived.
- Root and notes returned 0 findings: the deliverable's own areas were clean.

## Root cause

- The check's scope was the project's, not the task's. A task cannot fix history it is forbidden to touch, so the criterion could never be satisfied.
- No baseline separated «findings that existed before» from «findings this task introduced».

## Action

- Bound the verification to the deliverable and its areas — root, depth and notes — with the exact paths in the criterion.
- Or declare a dated baseline and exclude the untouched folder, with the exclusion visible in the contract.
- The pruning of the old debt goes in a separate task with its own OK, so this task can close without it.

## Status

Mitigated as a rule. The baseline, when used, must be dated.

## Evidence

- 449 findings in the temporary folder, aged 33-35 days.
- 0 findings at root and in notes.

## What this does not prove

- That the debt is harmless. It is out of scope, not resolved.
- That an undated baseline works. A baseline without a date cannot be told apart from a moving target.
