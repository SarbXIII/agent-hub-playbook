# Lesson: gates ship their template

**Date:** 2026-12 · **Status:** mitigated as a rule; the opener's warning is pending · **Scope:** response templates enforced by gates, and the contracts that must carry them

**In short.** A gate enforces the exact response template it was given. When the contract paraphrases instead of copying, correct work is rejected on format and the repair budget is spent on layout: one executor delivered correct code and was rejected 2 times for a reason shared across several tools — 4 undeclared IDs — burning 2 repairs and 4 calls.

## Error

- An executor delivered correct code; the gate rejected it 2 times for one reason shared by several tools: 4 IDs were not declared.
- The repairs bought no content: 2 repairs and 4 calls went to presentation.
- In a second task, the report grouped «two networking tools (no network)» and «three generation/automation tools (not applicable)», and one git tool ended up inside the shell note instead of its own entry. A 6th call was authorised to fix the grouping.

## Root cause

- The contract described the response format in its own words, so the executor produced a reasonable variant and the gate demanded the exact one. Nothing carried the template.
- One reason covering several tools hides which entry is missing; grouping by category produces reports the gate cannot parse.

## Action

- The contract copies the capabilities line verbatim: `usadas <id> (<motivo>), … · descartadas <herramienta> (<motivo>), …` — one entry per contract ID and one per harness tool, each with its own reason.
- The same line is repeated in production prompts, not only in the proposal phase.
- The contract opener must warn when the line is missing. Until that warning exists, its absence is checked by hand at open time.

## Status

Mitigated as a rule. The opener's warning is pending.

## Evidence

- The 2 rejections with the same format reason and the 4 undeclared IDs.
- The counter: 2 repairs and 4 calls spent on format.
- The second task's grouped report and the 6th authorised call.

## What this does not prove

- That the gate's template is well designed. This lesson only makes the contract carry it.
- That the warning will fire. The opener change is not implemented; the manual check can be skipped like any other.
