# Lesson: citation checks read link destinations

**Date:** 2026-12 · **Status:** fixed for the observed corpus · **Scope:** orphan and citation checks over markdown notes

**In short.** A citation check that scores only tokens and wikilinks cannot see markdown link destinations with spaces or encoded accents; the destination must be decoded before matching. 196 flagged orphans collapsed to 2 real ones once `urllib.parse.unquote` did the matching.

## Error

- A hygiene check flagged 196 orphan notes; 194 of the 195 flagged in one corpus were false positives: the index did link those notes, but through percent-encoded destinations (`Modulo%2001%20-%20Bienvenida/01.Presentaci%C3%B3n…`).
- The tokenizer split the encoded name, so the note looked uncited.
- The only real orphan in that corpus was a note the index linked without the `.parcial` suffix.

## Root cause

- The citation criterion looked only at tokens and wikilinks, never at markdown link destinations; a name with spaces or accents can never match the token pattern.
- The note registry does not index that notes folder, so a citation from another document is the only exemption path.

## Action

- Decode the destination with `urllib.parse.unquote`, normalise `/` and `\`, take the lowercased basename and add it to the citing document's references.
- Cover with tests: an `%20`/UTF-8-encoded link, its unlinked twin, and a link with unencoded spaces.
- Real orphans are cited from a durable document.

## Status

- Fixed for the observed corpus: after decoding and after citing the 2 real orphans, the check reports 0.

## Evidence

- The check went from 196 flagged to 0.
- The harness passed on a fixture of 11 findings and 3 orphans.
- Both real orphans cited; final run `0 findings`, rc 0.
- Independent review ACCEPT with 3 low-severity findings documented.
- Code diff: 2 files, 38 insertions, 3 deletions.

## What this does not prove

- It proves that a link exists, not that each note is cited meaningfully.
- A decoded basename can collide with another note.
- The fix covers markdown link syntax only, not other link styles.
