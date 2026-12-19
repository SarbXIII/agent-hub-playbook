# Lesson: register the call before launching

**Date:** 2026-12 · **Status:** mitigated by an ordering rule · **Scope:** proposal calls, their registration and the subagent launch

**In short.** The management layer launched the proposal subagent before registering the call, and registering the proposal afterwards failed with «invalid phase: no proposal call». The runtime does not intercept the tool: the register only knows what management declares to it, in the order it declares it.

## Error

- The proposal subagent was launched first; the call registration came after.
- Registering the proposal then failed: «invalid phase: no proposal call».
- Nothing in the runtime orders the steps or blocks the launch when the registration is missing.

## Root cause

- Two steps with a hidden dependency, validated only at the second one. The failure surfaced as far as possible from the mistake.
- The register has no view of launches. It records declarations, so a declaration made out of order corrupts its own phase state.

## Action

Fixed order at proposal time:

1. Open the contract.
2. Register the call.
3. Launch the subagent (proposal phase).
4. Register the proposal.

If a launch happens before the registration, register it immediately and declare the inversion in the delivery. Never relaunch to fix the paperwork.

## Status

Mitigated by an ordering rule.

## Evidence

- The registration error: «invalid phase: no proposal call».

## What this does not prove

- That the register reflects reality. It reflects the declarations made to it; a launch it never hears about leaves no trace there.
- That the order is enforced. It is a rule in the routine, not a gate.
