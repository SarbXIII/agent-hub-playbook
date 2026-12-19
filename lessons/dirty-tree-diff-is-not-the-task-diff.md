# Lesson: a dirty tree diff is not the task diff

**Date:** 2026-12 · **Status:** mitigated as a contract rule · **Scope:** diffs used as task evidence in a working tree that carries foreign changes

**In short.** With a dirty tree, the diff against HEAD mixes the task's work with everything else that is uncommitted. A diff against a HEAD older than the task's earlier phases produced 32 KB including changes that were never committed and did not belong to the task. The authoritative evidence became a bounded patch of 3 hunks; the full diff stayed as context.

## Error

- The diff against a HEAD from before the task's earlier phases came out at 32 KB and carried uncommitted foreign changes.
- A bounded patch of 3 hunks — the previous version reconstructed for the comparison — was declared the authoritative evidence of what the task changed.
- The full diff was delivered alongside, as context.

## Root cause

- HEAD predates the phases of the task, so the delta it shows is the sum of the task and of every uncommitted change in the tree.
- The contract asked for «the diff» without saying which one, and nothing separated the contract's paths from the foreign ones.

## Action

- When foreign changes sit in the contract's paths, the authoritative evidence is the bounded diff against the previous version captured before editing: only the hunks that belong to the task.
- The full diff is traceability, never proof: it is reported as context and cannot be cited as what the task changed.
- Capture the previous version before the first edit. A version rebuilt from memory is weaker than a snapshot, and the difference must be declared when there is no snapshot.

## Status

Mitigated as a contract rule.

## Evidence

- The 32 KB diff against the older HEAD, with foreign uncommitted changes inside.
- The bounded patch of 3 hunks declared authoritative.

## What this does not prove

- That the reconstructed previous version was identical to the real one. Without a snapshot the bounded diff rests on memory of the earlier text, and this lesson does not close that gap.
- That the foreign changes are harmless. They are out of scope for this task's evidence; their state is somebody else's problem.
