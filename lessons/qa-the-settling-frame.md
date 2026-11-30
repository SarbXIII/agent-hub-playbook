# Lesson: motion QA must look at the settling frame, not only at the ends

**Date:** 2026-11 · **Status:** mitigated as a checklist step · **Scope:** visual QA of animated beats

**In short.** Looking at the first and the last frame of an animation is not looking at the animation. The ends look right by construction; the defect lives in the settling frame. A visual QA approved the extremes of every beat while, in the settling frame of one beat, a piece's connector floated in mid-air.

## Error

- The visual QA approved the first and last frame of each beat.
- In the settling frame of one beat, a piece's connector was left floating in mid-air.

## Root cause

- The extremes look right by construction: the initial and final states are defined. The intermediate or settling state was never captured.

## Action

- In every motion QA, the **settling frame of each beat** is also looked at, not only its first frame.
- It stays as a step of the video checklist.

## Status

Mitigated as a checklist step: the settling frame is now part of every motion QA.

## Evidence

- The settling frame with the floating connector.
- The frame reviewed after the fix.

## What this does not prove

- That a correct settling frame guarantees the whole interpolation. It covers the point where the defect stopped.
