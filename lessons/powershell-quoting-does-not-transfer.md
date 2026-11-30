# Lesson: shell quoting does not transfer to Windows PowerShell 5.1

**Date:** 2026-11 · **Status:** fixed in the observed case; the rule covers Windows PowerShell 5.1 · **Scope:** verification commands run in Windows PowerShell 5.1

**In short.** The quoting conventions of other shells do not hold in Windows PowerShell 5.1, and a verification command copied from them fails when executed. A command written with backslash-escaped quotes splits at the first space, and the shell tries to run a fragment of the path as a program.

## Error

- A verification was written as `cmd /c "... \"path with spaces\python.exe\" ..."`, copying the cmd/bash convention.
- PowerShell 5.1 closes the string at the first quote: the argument splits at the space, and `cmd` tries to execute the path fragment as a program.
- The executor caught it and rewrote the command as `cmd /c '...'` with single quotes.

## Root cause

- PowerShell does not escape quotes with a backslash; `\"` are two literal characters.
- The cmd/bash convention was copied into PowerShell. Double quotes work only when the command carries no inner quotes.

## Action

- If the command carries paths with spaces or inner quotes, **wrap the whole command in PowerShell single quotes** and read `$LASTEXITCODE`.
- Reserve double quotes for commands without inner quotes.
- Avoid `python -c` with quoted code; write a temporary script instead.

## Status

Fixed in the observed case. The rule was tested on Windows PowerShell 5.1 and is carried by the verification template.

## Evidence

- The verification command failed as written.
- The next contract was born with the correct single-quote form.

## What this does not prove

- That the rule covers other shells or future versions. It was tested on Windows PowerShell 5.1.
