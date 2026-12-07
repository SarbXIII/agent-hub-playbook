# Lessons

Generic, field-tested lessons. Each one follows the same discipline: **the error, the mechanism, the fix in the machine, and the evidence** — not just the story.

| Lesson | One-line takeaway |
|---|---|
| [Acceptance tests: what the human measures](acceptance-tests-what-the-human-measures.md) | An acceptance criterion written for machine metrics approved a spoken base with 7 green points that the owner rejected in two sentences: audiovisual work needs a real playback and a criterion that says what is seen and heard. |
| [Agent shell permissions](agent-shell-permissions.md) | Shell patterns match by substring, and an agent allow beats the global deny. Read-only agents must not have the tool. A pattern that matches less than intended reads as a broken tool. |
| [Atomic skill update](atomic-skill-update.md) | A two-rename folder swap is not atomic: check integrity out of band, and recover by restoring rather than merging. |
| [Baseline that cannot fail](baseline-that-cannot-fail.md) | A baseline that never goes red measures nothing: write a skill only after a reproducible failing baseline and a failure that repeats in real work. |
| [Citation checks read link destinations](citation-check-reads-link-destinations.md) | A citation check over tokens and wikilinks cannot see percent-encoded markdown link destinations: 194 of 195 flagged orphans were false positives until the destination is decoded and matched by lowercased basename. |
| [Console labels stay ASCII](console-labels-stay-ascii.md) | Console output is not UTF-8: a tilde in a PowerShell `echo` label printed corrupted while the same run's 12-file commit stayed clean. ASCII in command labels, UTF-8 in artefacts. |
| [Contact sheet geometry](contact-sheet-geometry.md) | Contact sheets are reviewed by content and the geometry lies: declare the exact crop box and the expected canvas, fail on mismatch, and look at every sheet before accepting it. |
| [Context budget](context-budget.md) | Announced skills are a cold-start tax. Measure it, then scope it per agent. |
| [Contract enforces only what it copies](contract-enforces-only-what-it-copies.md) | Whatever the contract leaves out is unprotected: check paths on disk, match the deliverable extension to the write allowlist, carry the format schema, and copy every numeric limit from the brief into the criterion. |
| [Dead client is not a finished task](dead-client-is-not-a-finished-task.md) | A dead client proves nothing about the task: read the session state before declaring it done, and never close on a proxy alone. |
| [Declared totals are recomputed](declared-totals-are-recomputed.md) | A 140-segment script declared 867 words against a real 885: declared totals are recomputed by machine from the final table, and the contract's verification prints the numbers, not the summary. |
| [Evaluating tool recommendations](evaluating-tool-recommendations.md) | A recommendation is evidence that a tool works, never that you need it. Four gates, then a written verdict with a reopening condition. |
| [Exception list without integrity](exception-list-without-integrity.md) | An exception list checked only by a test the normal run skips can grow in silence: pin its count and sha256 in code, and prove that an edit turns the check red. |
| [Excerpt is not the source](excerpt-is-not-the-source.md) | A downloaded excerpt is not the full source: read the description and the last seconds for pointers, then analyse what they name, or state the limit. |
| [False friends in editorial review](false-friends-in-editorial-review.md) | Technical English contaminates Spanish copy with false friends — «cheque» for «chequeo» in three segments, invisible to the spell checker — so editorial review carries an explicit EN→ES sweep and a term-consistency check. |
| [Fixtures encode tuple size](fixtures-encode-tuple-size.md) | Growing a shared tuple passed both criterion commands while the mutation bank failed 2/23 on a seven-agent stub: grep every fixture that encodes the tuple's size or label before editing. |
| [Guard that cannot go red](guard-that-cannot-go-red.md) | A guard that cannot be pointed at a copy or made to fail is decoration: take its target as a parameter and mutate every watched item. |
| [Hub/project boundary](hub-project-boundary.md) | A boundary that lives only in prose is not a boundary. Encode it with a local role, hub-scoped permissions and a dispatch wrapper. |
| [Ignored folder is a single copy](ignored-folder-is-a-single-copy.md) | Ignoring the output folder and its state index together turns a folder deletion into permanent loss: version the text artefacts and ignore only regenerable media. |
| [Lesson that never lands](lesson-that-never-lands.md) | A lesson log with no promotion step is a dead file, and a subagent cannot edit its own role brain: the child reports the lesson, and the parent records and promotes it. |
| [Local estimate is not server truth](local-estimate-is-not-server-truth.md) | A local estimate built on an old limit table is not the server's figure: publish a monthly number only from server rows, and never label a local value as server data. |
| [One writer per field](one-writer-per-field.md) | Several scripts writing the same state field make the report lie: give each field exactly one writer, and make rebuilds unable to lose data. |
| [Phantom message](phantom-message.md) | An assistant can answer a message nobody sent: check the author against the session store before acting on a message that does not fit the thread. |
| [PowerShell quoting does not transfer](powershell-quoting-does-not-transfer.md) | Backslash-escaped quotes are two literal characters in Windows PowerShell 5.1: wrap commands with inner quotes in single quotes, read `$LASTEXITCODE`, and use a temporary script instead of `python -c`. |
| [QA: the settling frame](qa-the-settling-frame.md) | First and last frame look right by construction: motion QA must also look at the settling frame of each beat, where the floating connector was. |
| [Quoted error is not a failure](quoted-error-is-not-a-failure.md) | A string match counts mentions, not events: count shell-tool errors, not quotes, and treat expected denials as a separate case until they have their own rule. |
| [Redirected logs can be UTF-16](redirected-logs-can-be-utf16.md) | Sixth recurrence: a Windows PowerShell 5.1 redirect writes UTF-16 with a BOM that UTF-8 readers fail on. Set the encoding at the write, guard every log, and normalise only files that carry a BOM. |
| [References by id, validated at write](references-by-id-validated-at-write.md) | A typed reference field takes ids, never paths: validate at write or at close, or the failure sleeps until the next cold start. |
| [Regex rewrite needs an output invariant](regex-rewrite-needs-output-invariant.md) | A regex cleanup that does not count its own pattern declares victory over 4 remnants: count the occurrences, abort on leftovers, and pass the test only with 0. |
| [Render determinism is per session](render-determinism-is-per-session.md) | Browser rasterisation is not a stable function: measure determinism with two paired fresh renders in one session, and keep archived hashes as evidence, never as golden files. |
| [Reserved device name is not a folder](reserved-device-name-is-not-a-folder.md) | `NUL`, `CON` and the other Windows device names are reserved in every folder: prefix fixtures and temporary folders, and never use a bare reserved name. |
| [Scope a veto where it was decided](scope-a-veto-where-it-was-decided.md) | A project's veto on a technique is not a capability ban in the shared rules: vetoes live where they were decided, with their reason and scope written down. |
| [Self-imposed restrictions](self-imposed-restrictions.md) | A rule the agent writes for itself is code. Without its mechanics written and tested, it gets read as a broken tool. |
| [Uncovered office is blocked, not done](uncovered-office-is-blocked-not-done.md) | When no agent owns a request, management running it by hand breaks its dispatch rule: mark it blocked with a role proposal — web research had no owner even though the gap was written in the writer's contract. |
| [Verdict that is not persisted](verdict-not-persisted.md) | A verdict the session store does not keep is invisible to the gate: close on a validated reviewer-text file with its hash, never on a verdict rebuilt from memory. |
| [Worker digests](worker-digest.md) | Raw sources stay out of the reasoning context: a worker turns them into a small digest with paths, final state and open questions. |

New lessons are added only if they pass the publication filter: generic, no personal data, tested in real use.
