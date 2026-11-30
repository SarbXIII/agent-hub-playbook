# Lesson: a veto belongs where it was decided, not in the shared rules

**Date:** 2026-11 · **Status:** mitigated: the rule was removed from the shared instructions, and the project keeps its veto · **Scope:** shared operating rules and project-scoped vetoes

**In short.** A project's veto over a technique does not become a capability ban in the shared rules; capability and deliverable are different planes. A project banned image generation through an API after observing drift in its results, the shared instructions turned it into a general prohibition, and over time it was cited as an exception against an unrelated illustration skill. The owner called it noise: the veto was the project's.

## Error

- A project vetoed generating images through an API after observing drift in its results.
- The shared instructions turned the veto into a general ban on generating images through an API.
- Over time the ban was cited as an exception against an unrelated illustration skill, and the owner called it noise.

## Root cause

- A scoped incident became a generic prohibition, and the text did not keep the reason. Without the reason, any visual tool seemed to clash with the rule.

## Action

- **Project vetoes live in the project.** Generic capabilities — skills, agents, media generation — are shared tools and inherit no veto from a deliverable.
- **Every rule that is removed or inherited keeps its reason and its scope written down.**

## Status

Mitigated: the prohibition disappeared from the shared instructions in a one-line diff, and the project keeps its own veto.

## Evidence

- The rule gone from the shared instructions in a one-line diff.
- The project's veto intact.
- Two consistency checks reporting PASS after the change.

## What this does not prove

- That a mechanical guard prevents a veto from being globalised again. There is none; the lesson depends on the reason staying written down.
