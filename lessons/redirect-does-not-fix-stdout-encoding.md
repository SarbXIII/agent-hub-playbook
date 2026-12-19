# Lesson: a redirect does not fix stdout encoding

**Date:** 2026-12 · **Status:** mitigated · **Scope:** stdout redirected to a file, and the guards that read the result · **Complements:** [redirected-logs-can-be-utf16.md](redirected-logs-can-be-utf16.md)

**In short.** `cmd /c "… > path"` decides where the bytes go, not what encoding they are in: the bytes are whatever the child program writes. Three outputs in that form were rejected by the evidence guard with `invalid continuation byte` because Python inherits the console code page (cp850), and a diff written with `git diff > path` from PowerShell came out double-encoded.

## Error

- Three evidence outputs written with `cmd /c "… > path"` were rejected: `invalid continuation byte`.
- The child was Python, which inherits the console code page (cp850) for stdout and writes those bytes into the redirected file.
- A diff produced with `git diff > path` from PowerShell came out double-encoded: the shell's own writer wrapped bytes that were already encoded.

## Root cause

- A redirect selects a destination. The writer decides the encoding, and here the writer was the child program.
- Python falls back to the console code page when stdout is redirected, so accented text leaves as cp850 bytes and fails a UTF-8 read downstream.
- Encoding twice — program output plus shell writer — corrupts instead of repairing.

## Action

- Fix the encoding at the command: `set PYTHONUTF8=1&& python … > path`, or `PYTHONIOENCODING=utf-8` in the child's environment.
- Or write from a script with `open(..., encoding='utf-8')`: the script owns both the bytes and the path.
- Diffs are produced by script (`difflib`), not by a shell redirect.
- When the evidence guard flags the error, regenerate the evidence. The guard is not adjusted to accept it.

## Status

Mitigated.

## Evidence

- The three outputs rejected with `invalid continuation byte`.
- The console code page (cp850) inherited by the child.
- The double-encoded diff from `git diff > path`.

## What this does not prove

- That every producer is covered. Python and git were observed; other tools may encode redirected output differently.
- That cp850 is universal. It is the observed console code page of that environment.
- That the guards are now immune. They detect the corrupt evidence; they do not prevent it.
