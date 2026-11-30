# Lesson: a contract enforces only what it copies

**Date:** 2026-11 · **Status:** mitigated as a preflight checklist; the check is a snapshot at contract open · **Scope:** task contracts, their preflight and their acceptance criteria

**In short.** The contract is the only thing that can be enforced. Whatever stays out of it — an unverified path, an unwritable format, a schema outside the scope, a brief limit that was never copied — has no protection at all. Four cases in one batch showed the same shape: the contract said something, the world said another, and nothing compared the two.

## Error

- **Case A (ghost path).** A contract listed in «do not touch» a path that did not exist. The effective protection was none.
- **Case B (unwritable format).** The contract asked for a `.json` deliverable from an agent whose write allowlist covered only `.md`, `.txt` and `.html`. Two writes returned `Permission denied: edit`, and the child stopped there without bypassing the permission.
- **Case C (schema out of scope).** When a scene type was added, the format's schema and its README were not included. The renderer accepted the new scene, but a schema validator would have rejected it: a required field and an enum left without the new type.
- **Case D (limit not copied).** The brief set a maximum number of passes and the contract did not carry it into the criterion. Two of four variants declared 3 and 4 passes against a maximum of 3, in their own notes, and the comparison stopped being blind.

## Root cause

- The preflight validated the 12 fields of the contract, not its compatibility with the world: paths, allowlists, schemas and limits live outside the form.
- The executor treated as guidance whatever was not in the acceptance criterion, and the criterion did not carry the brief's numeric limits.

## Action

Before a contract is opened:

1. **Check on disk** every read path, edit path and do-not-touch path the contract lists.
2. **Contrast the deliverable's extension with the agent's write allowlist** before asking for a format it cannot write.
3. **Include the format's schema and README** whenever a new type is added.
4. **Copy into the acceptance criterion every numeric limit of the brief** (passes, attempts, budget), and check it at close.

## Status

Mitigated as a preflight and closing checklist. The preflight is a snapshot taken when the contract opens.

## Evidence

- The protected path that did not exist.
- Two `Permission denied: edit` results on the unwritable deliverable.
- The schema with a required field and an enum without the new type.
- The variants declaring 3 and 4 passes against a maximum of 3, in their own notes.

## What this does not prove

- That the preflight keeps watching. It is a photo of the moment the contract opens; if the world changes afterwards, the contract does not notice.
- That it replaces the review of the deliverable. It does not.
