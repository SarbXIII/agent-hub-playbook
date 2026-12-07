# Lesson: fixtures encode tuple size

**Date:** 2026-12 · **Status:** fixed for the observed edit · **Scope:** shared tuples copied into test fixtures

**In short.** Growing a shared tuple leaves red the fixtures that copy its size and its labels; grep every reference before editing. Adding an eighth agent passed both criterion commands — 87 PASS and the self-test at 167/167 — while the mutation bank failed 2/23 because its stub and the assembly cards still carried seven agents.

## Error

- An eighth agent was added to a shared tuple across two files.
- The two criterion commands passed (87 PASS; self-test 167/167), but the mutation bank ended FAIL 2/23.
- Its stub and the assembly cards still had seven agents, and one expected label still read «siete oficios».

## Root cause

- Only what the contract asked for was checked. The fixture is a reduced copy of the registry and also encodes the tuple's size and its label; nobody grepped those references before editing.

## Action

- Before growing or renaming a shared tuple or label, search for every reference and any fixture that assumes the size or the text (grep the label and the tuple's field names).
- Whatever falls outside the task's scope is reported in `RISKS` and opened as a follow-up task before closing.

## Status

- Fixed for the observed edit.

## Evidence

- The mutation bank in FAIL 2/23 right after the edit.
- The fixture lines carrying seven agents and the «siete oficios» label.
- After updating them, the same bank finished 23/23.

## What this does not prove

- A text grep catches textual assumptions, not counts computed at runtime.
- The fixture still needs its own reason to exist.
