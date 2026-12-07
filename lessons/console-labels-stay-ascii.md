# Lesson: console labels stay ASCII

**Date:** 2026-11 · **Status:** output-only, mitigated by convention; the console encoding is not pinned · **Scope:** command labels printed to a Windows console and pasted into reports

**In short.** Console output is not UTF-8: an accented character typed into a PowerShell command label is corrupted by the active code page, while the command and its artefacts stay correct. Same family as the redirected-log encoding problem, but in the console, not in a file. The rule is ASCII in command labels, UTF-8 in artefacts.

## Error

- During a publication run, an executor wrote a tilde-bearing character into a PowerShell `echo` label.
- The console showed the label with a broken character.
- Nothing else was touched: the same run's commit (12 files, 349 insertions, 1 deletion) does not include the label. The executor classified the failure as output-only.

## Root cause

- Windows PowerShell 5.1 interprets command text with the active code page (OEM/cp850), not UTF-8; the accented character is corrupted when printed.
- The command and every artefact it produced were correct; only the printed label was not.

## Action

- In command labels that will be read or pasted into a report, use ASCII only.
- If accented text is needed, write it into a UTF-8 file and read it back, or set `[Console]::OutputEncoding = [Text.Encoding]::UTF8` before printing.
- Do not use an accented `echo` label as evidence.
- This is not a ban on non-ASCII text: ASCII in command labels, UTF-8 in artefacts.

## Status

- Not reproduced by management; the executor classified it as output-only.
- Mitigated by the ASCII rule for labels; the console encoding is not pinned, so the symptom can recur.

## Evidence

- The corrupted label in the run's log.
- The same run's commit: 12 files, 349 insertions, 1 deletion, none of which touch the label — no impact on data, commit or files.

## What this does not prove

- The exact code page depends on the host and the locale; this is not a universal encoding rule.
- It does not cover terminals that already output UTF-8.
