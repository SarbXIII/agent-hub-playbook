# Lesson: review is not an executor call

**Date:** 2026-12 · **Status:** fixed · **Scope:** accounting guards that count subagent calls

**In short.** A guard counted every subagent invocation read from the session store as a real call. The reviewer is launched by management to verify the delivery, so a legitimate task reported more real calls than registered ones and the guard returned a false FAIL. The second review demanded that the exemption not live in a comment.

## Error

- The accounting guard counted every subagent invocation from the session store as a real call.
- The reviewer's invocation is verification, not execution of the task; counting it inflated the real-calls figure.
- A legitimate task showed more real calls than registered ones and failed the guard.
- The first fix — an exemption written as a code comment — was rejected in the second review as not enforceable.

## Root cause

- The counting rule over-approximates: it counts what the session store contains, not what the contract registered.
- A comment can be read but not checked. An exemption that nothing queries is a note, not a rule.

## Action

- An exemption list with a query: the guard reads the list and exempts the reviewer invocation by rule.
- The base review and the second pass both run the guard, so the exemption is exercised on every close.
- A control case in the self-test: the same task with and without the reviewer invocation — one FAIL and one PASS expected.
- The same exemption is written in the agent manual, in the workflow section, so the rule lives in the contract and not only in the code.

## Status

Fixed.

## Evidence

- The guard's lines that count session-store invocations as real calls.
- The self-test: 44/44.
- The exemption listed in the agent manual's workflow section.

## What this does not prove

- Future roles. A new role that launches subagents for another reason needs its own exemption and its own control case.
