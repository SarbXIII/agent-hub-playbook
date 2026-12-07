# Lesson: an uncovered office is blocked, not done

**Date:** 2026-12 · **Status:** the role was added after the fact; its live test is still open · **Scope:** dispatching requests to owning agents in a multi-agent team

**In short.** When a request has no owning agent, management running it by hand breaks its own dispatch rule. The correct outcome is blocked, with a role proposal. The team was designed around production crafts — code, design, marketing, business, writing, review — and web research never got an owner, even though the gap was written down in the writer's contract.

## Error

- A request came in to run a web search and no agent covered it.
- The code-reading agent produces code maps, and its network permission allowed fetching a known URL but not searching; the writing agent declares it does not browse and returns research requests.
- Management ran the search in its own session, skipping the rule its own manual sets: uncovered craft → blocked, with a proposal to add the role.

## Root cause

- The team was designed around production crafts; web research never received an owner.
- The gap was declared in writing in the writer's contract and still never filled; the team's exploration naming suggested a coverage that did not exist.

## Action

- Map every request to an owning agent. If none exists, mark it blocked with a concrete proposal — role, read-only permissions, output with sources and dates — and do not run the work.
- Creating the role touches the agent definition, management's subagent allowlist, and the verifier and registry lists; those changes are engineering work with their own contract.
- Test the new role in a fresh session before declaring the craft covered.

## Status

- The role was created and registered after the failure; the live test was still open when this lesson closed.

## Evidence

- The manual line that fixes "uncovered craft → blocked".
- The code-reading agent's definition, limited to code maps and URL fetch without search.
- The writing agent's "does not browse" clause.
- The search executed by management in its own session.

## What this does not prove

- A role on paper is not a tested role; the live test is still pending.
- Nothing here says the new agent's output is good.
