# Lesson: an acceptance test written for the machine approves what the human rejects

**Date:** 2026-11 · **Status:** mitigated as a contract rule; the two gates are human steps, not automated checks · **Scope:** acceptance criteria for audio and video artefacts

**In short.** An acceptance criterion written for what the machine measures can approve a piece the human rejects. A spoken-word base closed with 7 green points — subtitles, transcription, inserts, playback, save, verification — and the owner rejected it in two sentences: generic synthetic voice, and a black screen. The piece was valid for measuring pauses and fillers, and bad as a video. «Valid for metrics» had been read as «presentable».

## Error

- A spoken-word base closed with 7 green points: subtitles, transcription, inserts, playback, save, verification.
- The owner rejected it in two sentences: generic synthetic voice, and a black screen.
- The piece was valid for measuring pauses and fillers, and bad as a video.

## Root cause

- The contract was written for the artefact the machine checks (metrics, fixtures), not for the artefact the human consumes. «Valid for metrics» was confused with «presentable».
- The contract did not repeat the environment rule (shell and encoding), and the executor broke it twice.

## Action

Every audiovisual task carries two gates before ACCEPT:

1. **Real playback of the artefact** by the owner or management, not just frames and hashes.
2. **A criterion that says what is seen and what is heard**, not only what is measured.

The contract also carries one line of environment rules (shell and encoding). If the artefact is a fixture, it is called a fixture and never presented as a piece.

## Status

Mitigated as a rule written into the task flow. The gates are performed by a person; no automated check enforces them.

## Evidence

- The rejection in two sentences: generic synthetic voice, and a black screen.
- Mean luminance of the video about 31/255 — a nearly black screen.
- The contract without the environment-rules line.

## What this does not prove

- That a real playback replaces quality judgment. The threshold of «presentable» remains the owner's.
