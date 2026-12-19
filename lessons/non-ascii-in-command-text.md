# Lesson: non-ASCII in command text

**Date:** 2026-12 · **Status:** mitigated by a workaround · **Scope:** non-ASCII characters inside shell command text, and temporary workspaces

**In short.** The shell scanner rejects U+2014 inside the command structure with `invalid-structure`, and the agent shell does not accept the system temporary directory as its workspace (`Permission denied: shell`). Both were walls around a legitimate deliverable: an HTML artefact whose content needed the em dash. The workaround keeps the command ASCII and moves the character into the file.

## Error

- A command whose text contained U+2014 was rejected by the shell scanner with `invalid-structure`.
- A command targeting the system temporary directory was rejected with `Permission denied: shell`.
- The deliverable was HTML; the em dash was content, not syntax.

## Root cause

- The scanner validates the command structure and refuses the character in that position. The character is legal in the artefact and illegal in the command text, and the two were mixed.
- The shell's workspace is the working directory. The system temporary directory lies outside it.

## Action (workaround)

1. **Write the artefact with an ASCII placeholder** where the character belongs.
2. **Substitute the character in the content,** not in the command: `[char]0x2014` with `File.WriteAllText`.
3. **Verification scripts go in the workspace,** not in the system temporary directory.
4. **Command text stays ASCII.** Artefacts are UTF-8 and may carry any character.

## Status

Mitigated by a workaround.

## Evidence

- The scanner's `invalid-structure` on the command containing U+2014.
- `Permission denied: shell` for the system temporary directory.

## What this does not prove

- The exact set of rejected characters. U+2014 is the observed rejection; the rest of the non-ASCII range has not been mapped.
- That the scanner's rule is wrong. The workaround works with it, not around it.
