# Why the prediction loop lapsed (2026-12-11)

## Adversarial review (fresh agent)
Missed causes: denominator may be wrong (report-triggered turns have no user reaction); lost examples after summarising (day 1 had entries and the loop as topic in context); loop outputs are invisible by design, so skipping costs nothing; every-turn value case weak (about half the entries say "Update: none", tags never compared); the re-read instruction lives inside the file it points to. Evidence weakens "pointer only" (late entries show the format was known) and "crowding" (inferred, not observed); "no signal" explains non-detection, not onset. Cold single-turn tests cannot reproduce summarising or long sessions; the hook forces existence, not usefulness, and adds reminders. First test: audit the day-2 transcript.

## Transcript audit (day 2)
- User-triggered turns: 12. Report- or hook-triggered turns: separate, excluded.
- Predictions written before the reply on a user turn: 0 of 12. Entries that exist: two written after the fact while doing the spike, one about a subagent test (not the user), one after the user asked about it.
- work/predictions.md Models and Rules re-read after the restart: never (only line-range reads to edit it, and a grep to count results).
- Skips are not clustered after skill loads; they span the whole day, including simple turns.
Conclusion: the denominator does not explain the gap. Supported: the loop steps were never reloaded after the restart (pointer plus self-referential re-read), with lost examples/salience as the likely companion cause. Not supported by this audit: crowding.

## Documentation facts (claude-code-guide agent, current docs)
- After compaction, root CLAUDE.md and its @-imports are reloaded from disk; files only referenced by path are not. So AGENTS.md reloads, work/predictions.md does not.
- UserPromptSubmit hooks can add context every turn, including turns Claude starts itself; Stop hooks can block with a reason (stop_hook_active guards loops).
- Plugins can ship skills and hooks together. Plugins added to the claude.ai account (customize, plugins) load in new cloud sessions; user-level local installs do not. Skills enabled on claude.ai load automatically.
- No documented account-level way to apply bare hooks to every cloud session except through a plugin or an environment setup script.
