# Lesson: the writer cannot run shell checks

**Date:** 2026-12 · **Status:** mitigated · **Scope:** the writer's shell permissions, and briefs that mix writing with verification

**In short.** The writer's shell accepts pure `python *` and `py *` command lines and nothing else. `Get-Item`, a variable assignment and a pipeline into `Select-Object` each returned `Permission denied: shell` inside the same window (16:04-16:09). The brief mixed writing with shell verification, so its checks could not run.

## Error

- `Get-Item` → `Permission denied: shell`.
- A variable assignment and a pipeline into `Select-Object` → the same denial.
- The denials covered the window 16:04-16:09 and the brief's verification section.
- The hygiene checks ended at 0: not run.

## Root cause

- The writer's allowlist matches command lines, and only the pure `python *` and `py *` forms match. Everything else is rejected before execution.
- A brief that asks the writer for shell verification asks for a capability the writer does not hold. The mismatch is in the brief, not in the tool.

## Action

- Shell checks belong to whoever contracts: they run them, or the brief does not ask for them.
- The writer delivers text and, when a check cannot run, reports `CHECKS: NOT_RUN` with the reason — never a silent substitution or a claimed run.

## Status

Mitigated.

## Evidence

- The denials at 16:04-16:09 on the three command forms.
- The hygiene checks at 0.

## What this does not prove

- That a wider shell would be safe. This lesson records what the writer may run, not what it should be allowed to run.
