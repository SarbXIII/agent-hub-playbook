# Lesson: a guard reads the real schema

**Date:** 2026-12 · **Status:** mitigated · **Scope:** guards written against a live database, and the fixtures that stand in for it

**In short.** A guard that reads the real database is written against the real schema — verified with a SELECT and persisted counts, not with a CLI digest. A first review asserted from a digest that the key was `tool`; the persisted SELECT showed more than 14,000 parts with `name` and 0 with `tool`. The dual reader stayed on as compatibility, not as the design.

## Error

- The review asserted the key was `tool`, on the authority of a CLI digest.
- The persisted SELECT over the real store returned more than 14,000 parts keyed `name` and 0 keyed `tool`.
- The fixture used timestamps 1000/2000/3000, earlier than the block start they were meant to sit in.
- A helper in the fixture nested a list where a flat one was expected.

## Root cause

- A digest summarises; it does not enumerate. The digest's vocabulary was read as the schema, and nothing re-checked it against the data.
- The fixture encoded shapes remembered from the code instead of the documented form, so it passed while exercising the wrong thing.

## Action

- Before writing the guard, run a SELECT against the real store and persist the counts. The guard is written against the columns those counts name.
- The fixture uses the documented form only: real key names, timestamps inside the block they belong to, and the list shape the helper documents.
- A dual reader that accepts both keys is compatibility code with its own test. It is not a substitute for knowing the schema.

## Status

Mitigated.

## Evidence

- Persisted SELECT: more than 14,000 parts with `name`, 0 with `tool`.
- The fixture's timestamps 1000/2000/3000, earlier than the block start.
- The helper's nested list.

## What this does not prove

- That the schema will not change. A guard written against today's counts is a snapshot of today.
- That the dual reader is complete. It covers the two observed keys and nothing beyond them.
