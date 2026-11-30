# Lesson: a contact sheet is reviewed by content, not by geometry

**Date:** 2026-11 · **Status:** mitigated as a rule for contact-sheet scripts · **Scope:** contact-sheet builders and the review of their output

**In short.** Contact sheets get reviewed by content and not by geometry, and two helpers produced badly sized canvases that the eye does not catch. A square-crop helper filled a 360×140 strip with a black band; a grid filter produced 1926×1086 instead of 1920×1080. Both were caught by looking at the PNG or comparing sizes, never by running the script.

## Error

- Case A: a square-crop helper was used on a 360×140 strip; it padded the rest with black, and the band was visible in the output. It was detected by looking at the PNG, not by running the script.
- Case B: `tile=4x4:padding=2` produced a 1926×1086 PNG instead of the expected 1920×1080. Invisible to the eye, and taken as good.

## Root cause

- The crop is defined by a single `size` instead of an exact box, and the script does not check that the box fits the source.
- ffmpeg adds the padding to the grid, and nothing compares the final canvas with the expected size.

## Action

- Every contact-sheet script declares the exact crop box and the expected canvas (width and height), and **fails when they do not match**.
- The padding is counted in the calculation, or a filter that does not change the size is used.
- Every sheet is looked at before it is taken as good.

## Status

Mitigated as a rule: the box and the canvas are declared and checked at run time, and every sheet gets a look before acceptance.

## Evidence

- The PNG with a black band next to the 280×150 PNG without a band.
- The 1926×1086 PNG against the expected 1920×1080.

## What this does not prove

- That the size assertion validates the content. A correctly sized sheet can still be unreadable.
