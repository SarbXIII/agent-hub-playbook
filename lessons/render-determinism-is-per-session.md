# Lesson: render determinism is per session, not per archive

**Date:** 2026-11 · **Status:** mitigated as a rule: determinism is measured with two paired fresh renders · **Scope:** browser-rendered frames and their hash comparisons

**In short.** Browser rasterisation is not a stable function. Determinism is measured with two paired fresh renders in one session, never against archived frames. Two renders of one scene differed in 93 px where a stroke painted over a fill, and a rerender produced 180/180 PNGs different from the archived hashes at PSNR 28-30 dB — visually equal, byte-wise foreign.

## Error

- **Case A.** Two renders of the same scene differed in 93 px: a piece's arm was painted over its body. The double capture did not fix it. Reordering the layout — arms after the body and outside its silhouette — gave 180/180 identical sha256.
- **Case B.** A rerender with the current browser gave 180/180 PNGs different from the archived ones (PSNR 28-30 dB, visually equal). The archived hashes do not serve as a check for a rerender.

## Root cause

- **Case A:** the rasterisation of a stroke over a fill depends on the paint history, not only on the clock. Two runs with the same timing rasterise differently when shapes overlap out of order.
- **Case B:** rasterisation is not stable across versions or sessions. The archived frame is a historical artefact, not a reproducible function.

## Action

- The determinism check **renders twice on the same machine and session and compares hashes**.
- Scenes avoid strokes overlapping fills out of order: arms after the body, outside its silhouette.
- Archived hashes are kept as evidence of their session, **never as golden files**.
- The rule is documented in the renderer's README.

## Status

Mitigated as a rule: the paired fresh render is the check, and the archive is evidence only.

## Evidence

- f0000 with 93 different pixels, and 180/180 identical after the reordering.
- 0/180 differences between two fresh renders.
- PSNR 28-30 dB against the archived frames.

## What this does not prove

- That stability within a session survives a browser update.
- That a high PSNR proves byte-for-byte equality. It does not.
