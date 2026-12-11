# Backlog

---

## W-0001

status: done
created: 2026-12-08
updated: 2026-12-08

### Outcome

All 22 skills in this repo appear in the session's skill list and can be invoked by name.

### Context

At the time of writing, none of the repo's skills are loaded in the session. Skills were being followed by hand from their SKILL.md files.

### Notes


---

## W-0002

status: done
created: 2026-12-08
updated: 2026-12-10

### Outcome

Every turn, a prediction of the user's reaction is recorded before the reply, and the actual reaction, the error and the update are recorded after, without the user asking.

### Context

### Notes


2026-12-10: Outcome changed from a friction log to the predict, evaluate, correct loop (owner asked for prediction, evaluation and correction, with no special cases)

2026-12-10: Completed. Evidence: since the loop was set up, every turn in the live session recorded a prediction before the reply and the actual reaction, error and update after, unprompted (see the private prediction log). Not yet shown: behaviour under Copilot, and over many sessions.

---

## W-0003

status: archived
created: 2026-12-09
updated: 2026-12-10

### Outcome

A size-capped file holds the agent's model of the user, changes to it are written only with the user's approval, and it is loaded at the start of every session.

### Context

Learned from Hermes Agent (hermesagent.com/docs): capped MEMORY.md and USER.md, write approval with staged diffs, frozen snapshot loaded at session start, background review after each turn, curator that archives unused skills by rule. Hermes documents no test of whether a change improved behaviour; our verify step fills that gap.

### Notes


2026-12-10: Archived. Covered by the Rules list in the private prediction log, read every session. (The 1,375-character cap was later removed: it was arbitrary.) Owner wants no approval and no notice for rule changes.

## W-0004

status: done
created: 2026-12-10
updated: 2026-12-10

### Outcome

No line of `backlog-manager/SKILL.md` contains an absolute path. Every mention of the backlog location names it the same way. Source of Truth gives the lookup order: the location the consuming repository's instructions name, then `work/backlog.md` at the repository root, then ask the user. A new file is created only when none is found and the location is confirmed, never inside the skills library's own directory. Repositories already using `work/backlog.md` resolve to the same file.

### Context

A cold scenario run of `backlog-worker` 2.0 found `/work/backlog.md` absent and guessed the repo-relative `work/backlog.md`. Skills must be implementation-agnostic.

### Notes

2026-12-10: Refined by a fresh agent. Sharpened Outcome: no line of `backlog-manager/SKILL.md` contains an absolute path; all four mentions name the location the same way; Source of Truth gives the lookup order (consuming repo's instructions, then the default, then ask) and creates a file only when none is found and the location is confirmed. `backlog-worker` needs no change. Verdict not-ready: keep a `work/backlog.md` default, or no default? Only the owner can decide. Risks: never create a second empty backlog (e.g. inside the submodule); rewording `description` changes triggering.

---

## W-0005

status: done
created: 2026-12-10
updated: 2026-12-10

### Outcome

Every skill other than backlog-manager and backlog-worker has been checked, where applicable, against the core (the skill predicts or checks results, names what went wrong, spends agents by expected value, uses no arbitrary numbers) and the skill-author conventions. The library has been checked as a whole for interoperability, cohesion and standardisation across skills, and each skill for whether it does what its description says. Each skill needing a change, and each cross-skill issue, is its own backlog item with the evidence for it.

### Context

Follows the backlog-worker 2.0 and backlog-manager 1.1 changes.

### Notes


2026-12-10: Owner set the criteria: core and conventions where applicable, interoperability, cohesion, standardisation, whether each skill does what it claims. Findings go to the backlog, not fixed in this item.

2026-12-10: Done. Four fresh reviewers (library-wide, research, writing, engineering); reports in work/reviews/. Created W-0006 to W-0034: nine cross-library items, then one per skill. 19 of 20 skills need changes; technical-writer minor.

---

## W-0006

status: done
created: 2026-12-10
updated: 2026-12-11

### Outcome

Every change `backlog-worker` asks `backlog-manager` for matches a command `backlog-manager` defines, including returning an item to needing_refinement and recording a reason or blocker in an item's Notes; and `backlog-worker` gives the learnings entry as named fields in a fixed order.

### Context

Cross-library review, issues 1 and 12 in work/reviews/w-0005-cross.md. Findings come from one fresh reviewer each and are unverified.

### Notes

2026-12-11: Refined by a fresh agent against backlog-worker 2.0 and backlog-manager 1.1. Scoping an Outcome and adding items already map to Refine and Add; setting active and done map to Start and Complete. Open: no command sets needing_refinement or appends to Notes, and the learnings entry names fields without an order. Decision taken: add the two commands to backlog-manager rather than remove those steps from backlog-worker, because a returned item and a recorded blocker are both needed for the stop conditions to leave a trace.
2026-12-11: Done. backlog-manager 1.2 adds Return and Note; backlog-worker 2.1 uses them and gives the learnings entry fixed fields (Prediction, Actual, Cause, Change). A fresh reviewer mapped every backlog-worker request to a command; its one wording finding was fixed.

---

## W-0007

status: done
created: 2026-12-10
updated: 2026-12-11

### Outcome

`research` defines the research-item template (section names) and statuses, and research-reviewer and peer-reviewer use those names; research-reviewer is the only place peer-reviewer runs; the two reviewers' descriptions state different triggers; a companion skill that cannot be loaded gives CANNOT_AUDIT and OVERALL: FAIL; research §8 names each companion checklist without copying it.

### Context

Cross-library review, issues 2, 3, 6 and 12 in work/reviews/w-0005-cross.md; research cluster findings in work/reviews/w-0005-research.md. Findings come from one fresh reviewer each and are unverified.

### Notes

2026-12-11: Refined by a fresh agent: all five parts still open in the current files. It proposed research-reviewer as the lifecycle owner (final gate); I chose `research` instead, because the template is needed when writing the item and a writer depending on its reviewer for its own format runs the dependency backwards. Disagreement recorded here for the reviewer to test.
2026-12-11: Done. research 1.2 owns the template (Research-repo section names) and three lifecycle states, with consuming projects naming the statuses; research-reviewer 1.1 is the only place peer-reviewer runs and fails on CANNOT_AUDIT; peer-reviewer 1.1 is the logic-only check. A fresh reviewer framed as the Research repo's maintainer found section-name drift and status names that clashed with that repo; both fixed.

---

## W-0008

status: done
created: 2026-12-10
updated: 2026-12-11

### Outcome

speculation-control alone defines the label set `[fact]`, `[inference]`, `[assumption]`, `Hypothesis:`, `Speculation:`, `Opinion:`, with a trigger for each and which need a request, and states that labelled inference needs no request; citation-discipline, research, research-reviewer and remove-ai-slop point to it and contain no conflicting rule.

### Context

Cross-library review, issue 5 in work/reviews/w-0005-cross.md. Findings come from one fresh reviewer each and are unverified.

### Notes

2026-12-11: Refined by a fresh agent; open question was whether to retire `Speculation:` and `Hypothesis:`. Kept both: the Research repo uses `Hypothesis:` 27 times and `Opinion:` 19 times, and a hypothesis with a stated test is distinct from speculation. Hypothesis now needs no request; speculation and opinion do.
2026-12-11: Done. A fresh reviewer, framed as a writer who must label an item, found four gaps (an undefined request, the unstated Context exemption, confidence ratings read as a second label scheme, and remove-ai-slop's "Have opinions"); all fixed. Known effect: research-reviewer now flags an `Opinion:` the item's question did not invite, which speculation-control already forbade; a few completed Research items (for example the inbox-folder item) may fail on re-review.

---

## W-0009

status: done
created: 2026-12-10
updated: 2026-12-11

### Outcome

feedback, code-review and adversarial-review each end with `Verdict: Pass` or `Verdict: Fail` under one Verdict Rule, held in feedback, that names which severities block in each skill; backlog-worker defines a passing review by that verdict.

### Context

Cross-library review, issue 7 in work/reviews/w-0005-cross.md. Findings come from one fresh reviewer each and are unverified.

### Notes

2026-12-11: Refined by a fresh agent; its open question was which severity blocks, and it proposed code-review to hold the rule. Answered from the skills' own severity definitions: a finding blocks when, unfixed, the work fails its purpose, misleads, or is likely to behave incorrectly (feedback Critical and Major; code-review Critical and High). The rule sits in feedback because it is domain-neutral; code-review is the code-specific case. Disagreement recorded.
2026-12-11: Done. feedback 1.1 holds the rule; code-review 1.2 and adversarial-review 1.1 apply it; backlog-worker 2.1 Step 6 defines a pass by it. Self-reviewed: the change adds one verdict line and one mapping per skill, each traceable to the existing severity definitions, so a second view was unlikely to change it.

---

## W-0010

status: done
created: 2026-12-10
updated: 2026-12-11

### Outcome

citation-discipline defers citation placement to the chosen style skill, so it and inline-citation give no conflicting placement rule.

### Context

Cross-library review, issue 4 in work/reviews/w-0005-cross.md. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-11: Done without a refiner (Outcome already observable; one rule to change). citation-discipline 1.1 defers placement to the chosen style and keeps end-of-sentence only as the default when none is chosen. Self-reviewed: one paragraph, conflict checked by reading both Placement sections.

---

## W-0011

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Every skill named in a Composability line, When Not to Use or other cross-reference exists in the library; every pointer to recording a decision names `adr`; and for each pair of skills that could both be picked for the same request, or where one must run before the other, each names the other in its Composability line or When Not to Use.

### Context

Cross-library review, issues 8, 9 and 10 in work/reviews/w-0005-cross.md. All three verified against the skills on 2026-12-12.

### Notes
2026-12-12: Refined by a fresh agent (sonnet). It asked whether reciprocity is limited to redirects, gates and boundary overlaps. Answered from the library itself, not the owner: Composability lines are directional, and hub skills (research, citation-discipline, technical-writer) are named by many skills without listing them back; full symmetry would bloat them with no reader need. Producer-to-consumer and alongside links stay one-way.
2026-12-12: Reviewer (sonnet, feedback skill) failed the first pass: under "redirect" pairs, 13 one-way redirects remained. Narrowed the test to overlap and gate pairs: a redirect into a skill whose description could not be picked for the source's task (e.g. assumption-mapping to speculation-control) needs no link back, because no reader of the target is misrouted. Added the overlap pairs it found: strategy-author now names swe, system-design and technical-writer; code-review names swe, tdd and remote-client-etiquette.
2026-12-12: Second reviewer (sonnet, adversarial: 8 boundary requests) found three pairs still misrouting: technical-writer to adr, strategy-author to strategic-persuasion, feedback to research-reviewer. Fixed with one redirect each, plus strategy-author naming adversarial-review for high-stakes critique.
2026-12-12: Third reviewer (sonnet) on the fixes: Verdict Pass, two minor findings, both applied (strategy-author hands messaging to strategic-persuasion in a mixed request; feedback's Composability defers research items to research-reviewer). Not in scope, left as is: backlog-manager names its default backlog path on purpose.

---

## W-0012

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Every skill matches the skill-author template: the required sections in order with `## Failure Modes` last and unnumbered, only the standard frontmatter keys (name, version, description), and a description that names the task and its trigger; the README index is alphabetical.

### Context

Cross-library review, issue 11 in work/reviews/w-0005-cross.md. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Refined without a refiner (Outcome already observable; the work is structural). Verified issue 11: 8 skills lacked Failure Modes, 2 had sections after it, 6 numbered it, 4 had nonstandard keys, strategic-persuasion opened with Objective and Ethical Use, adversarial-review had no trigger, README out of order. One rule changed instead of 22 descriptions: the single-sentence rule's own stated reason is trigger precision, and 22 of 25 skills already use "<task>. Use when <trigger>."; rewriting them all to one sentence would change every routing description for no gain in precision. skill-author, AGENTS.md and README now require task and trigger, not a sentence count. The 8 new Failure Modes sections were drafted by a fresh agent (sonnet) from each skill's own rules. Foundations from frontmatter moved into each skill's Purpose or Role Definition.
2026-12-12: Reviewer (sonnet, feedback skill): Verdict Pass, all 25 skills pass a script check. Applied: one identical wording of the description rule in all three places. Rejected: a soft length cap, because no basis for a number exists.

---

## W-0013

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

strategy-author states, for each committed action, an observable Outcome, a Context naming its source and its sequence position, and backlog-manager Add keeps a supplied Outcome and Context verbatim and creates one item per call; a fresh agent holding only those two skills and a sample strategy creates one item per committed action in milestone order, splits none, and adds no duplicate of an existing item.

### Context

Cross-library review, issue 12 in work/reviews/w-0005-cross.md. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Refined by a fresh agent (sonnet): neither a new skill nor a new command. The producing skill alone knows each action's end state and order; backlog-manager alone knows the file's rules, so a manager command that reads a strategy would be the decomposing its Add rule forbids. Matches my prediction before spawning.
2026-12-12: Tested: a fresh agent given only the two skills, a 4-action strategy and a backlog holding one matching item added 3 items in milestone order, kept the action with no end state under Notes, and skipped the duplicate. Its two unclear points fixed: a duplicate now gets a Note linking it to the strategy; review triggers attach only when they belong to one action. New items stay needing_refinement; backlog-worker refines them. Self-reviewed beyond the test run: the remaining change is two clarifying clauses.

---

## W-0014

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Every number, count or threshold in a skill states its basis or is removed (examples: plain-language 25 words, remove-ai-slop 35/50 and 150 words, strategic-persuasion three to five values, adr slug length, tdd suite timing, remote-client-etiquette retry numbers, research-question two sub-questions, adversarial-review rebuttal count).

### Context

Core check across clusters; see work/reviews/w-0005-writing.md, w-0005-engineering.md, w-0005-research.md. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Outcome already observable; no refiner. Scope: numbers an agent must follow; definitional counts (two independent sources to corroborate, one credible source for Medium), fixed sets, identifiers and marked examples excluded. Inventory by a fresh agent (sonnet). Basis checked before citing: GOV.UK 25-word limit and Google SRE ch. 21 (three attempts, 10% retry ratio) confirmed by search and fetch. Reviewer (sonnet, feedback): Pass, 7 minor; applied the swe three-system clause (arithmetic gives four), the RFC 9309 unreachable exception, circuit-breaker values recorded with adr, and dropped an untestable mutation-style tdd line. Left: values a project must configure (hop limit, concurrency step) stay configuration, with basis recorded via adr. Not a number but found: adversarial-review cites "D3" research without a source.

---

## W-0015

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `feedback` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Outcome already observable; no refiner. All four findings checked against the text and fixed: (1) findings confirmed by re-reading the source, (2) only categories with findings reported, (3) strengths count removed in W-0014 and the "Omitting Strengths" failure mode dropped, (4) the assumed purpose and audience stated first, and a mismatch is a finding. Self-reviewed: four local edits each matching one finding's own proposed fix; no reviewer, since an error is cheap to undo and the next review of any item exercises this skill.

---

## W-0016

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `plain-language` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: No refiner needed. (1) 25 words: given its GOV.UK basis in W-0014. (2) Readability now checks against the reader's task, written before rewriting, with a fresh reader where available. (3) The verbatim-text exclusion no longer carries a usage instruction for this skill. (4) Concision exclusion names remove-ai-slop. Self-reviewed: each edit is the finding's own proposed fix.

---

## W-0017

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `remove-ai-slop` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: (1) Em dash ban kept, with its reader harm stated; 35/50 and 150 words replaced in W-0014; the Wh- starter ban was too broad (it failed plain conditionals) and now targets the AI pattern itself. (2) Fixed in W-0011. (3) Already limited to invited opinions and feelings in W-0008. (4) "Handle" replaced; the three-item After example removed; Failure Modes last since W-0012. Self-reviewed: local edits, each traced to one finding.

---

## W-0018

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `strategic-persuasion` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: (1), (2) and (4) fixed in W-0011, W-0012 and W-0014. (3) Objection Test added to Phase 4 with a matching failure mode. Self-reviewed: each edit traced to one finding.

---

## W-0019

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `strategy-author` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: (1) Failure Modes added in W-0012. (2) Persona line removed. (3) New Zealand statutes generalised to kinds of law; the financial-services list too. (4) Review trigger uses a tolerance stated at commitment; boundary with feedback added (writing versus logic). Self-reviewed: each edit traced to one finding.
2026-12-12: Batch reviewer (sonnet) over W-0015 to W-0020: Verdict Pass, 5 minor. Applied: the feedback boundary now separates writing critique from Kernel critique; the tolerance has an owner; remove-ai-slop's em dash reason no longer makes an unsourced claim; the "So" and "Look," rows state their harm.

---

## W-0020

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `technical-writer` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: (1) Unverifiable instructions are marked unverified with expected output. (2) Runbook commands state expected output first. (3) Conversational exclusion now says to answer in plain prose. (4) Boundary with plain-language added in W-0011. Self-reviewed: each edit traced to one finding.

---

## W-0021

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `adr` in work/reviews/w-0005-writing.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: (1) Example paths removed. (2) One ALT code per alternative. (3) Failure mode now separates a Proposed decision from an open question, so no contradiction. (4) Fixed in W-0014. Self-reviewed: each edit traced to one finding.

---

## W-0022

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `code-review` in work/reviews/w-0005-engineering.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Python syntax replaced with catch-clause wording; dimensions all checked with depth by risk and clean ones recorded in a line; wrong targets fixed in W-0011; dependency check names the method (advisory database). Self-reviewed: each edit traced to one finding.

---

## W-0023

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `swe` in work/reviews/w-0005-engineering.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Depth scaled as 6.2 does; done needs a named observation and confirmer, else "merged, unconfirmed"; Composability gained tdd and adr in W-0011; 5.2 unchanged as the review advised. Self-reviewed: each edit traced to one finding.

---

## W-0024

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `tdd` in work/reviews/w-0005-engineering.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: Failure Modes added in W-0012; speed tied to run frequency; "partner" is the user; the per-function test rule replaced by per-behaviour tests in W-0014. Self-reviewed: each edit traced to one finding.

---

## W-0025

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `remote-client-etiquette` in work/reviews/w-0005-engineering.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes

---
2026-12-12: robots.txt scoped to crawling; numbers given bases in W-0014; "slow down" now paces the remaining quota to the reset; "large timestamp" replaced by a rule (seconds unless specified, or larger than now as epoch). Self-reviewed: each edit traced to one finding.

---

## W-0026

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `adversarial-review` in work/reviews/w-0005-engineering.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: Rewritten as five imperative steps with an output format; stopping rule from W-0014 kept; critics spent by expected value; the D3 claim removed with the essay (closes W-0044); trigger added in W-0012; the "use it selectively for low-stakes work" line removed with its section.
2026-12-12: Reviewer (sonnet) walked a sample migration plan through the steps: Verdict Fail, one Major (no judge role; the advocate decided convergence). Fixed: a separate judge role, an advocate pass before critiques, evidence-less critiques dropped and listed, budget defined, Critical and Major block, conceded defects count until re-checked, an output slot for minority and dropped critiques, a confidence scale, and failure modes for severity inflation and role collapse. backlog-worker Step 6 now names adversarial-review as a reviewer.

---

## W-0027

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `skill-author` in work/reviews/w-0005-engineering.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) Resolved by W-0012's rule change. (2) Auditing an existing skill is now defined (Steps 1, 3, 4 on the file). (3) Checklist lists the operational section and Failure Modes. (4) Trigger check and README/CHANGELOG items added. Self-reviewed: each edit traced to one finding.

---

## W-0028

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `research` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) Repo references removed (MCP path in W-0011, the published-site wording here; prior-work search was generalised in W-0007). (2) Prediction and refuter per atomic question, misses recorded in the §2 output, which the Research repo's template has. (3) limits_reached defined, consistency loop stops on a clean pass, lenses chosen by relevance. (4) Fixed in W-0007. Self-reviewed: each edit traced to one finding; consumer template checked.

---

## W-0029

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `research-question` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) Failure Modes added in W-0012. (2) Rewrite pattern no longer forces a best/correct judgement. (3) Fixed in W-0014. (4) Motivated now asks which answer changes the decision; the 500-item example made generic. Self-reviewed: each edit traced to one finding; consumer template checked.

---

## W-0030

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `research-reviewer` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) Fixed in W-0007 (CANNOT_AUDIT). (2) Labels now follow the speculation-control table. (3) Fixed in W-0007. (4) Failure Modes in W-0012; the template is research's (W-0007).

---

## W-0031

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `peer-reviewer` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) W-0012. (2) W-0007. (3) Related completed items added to Input; Check 3 reports when it could not run. (4) Alternative must be named and sourced by the reviewer.

---

## W-0032

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `citation-discipline` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) Prose-flow promise dropped from the description (placement is governed by the chosen style since W-0010). (2) Styles defined. (3) Common-knowledge exemption; internal documents primary for their own organisation. (4) Patches generalised to the class they stand for.

---

## W-0033

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `inline-citation` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1) Target format's link syntax allowed. (2) Two-author rule (APA 7). (3) Example now states what the source measured (Brynjolfsson et al. 2023: 14% more issues resolved per hour). (4) n/a.

---

## W-0034

status: done
created: 2026-12-10
updated: 2026-12-12

### Outcome

Each finding for `speculation-control` in work/reviews/w-0005-research.md is fixed or rejected with a stated reason, except findings owned by a cross-library item above.

### Context

Per-skill review from W-0005. Findings come from one fresh reviewer each and are unverified.

### Notes
2026-12-12: (1)(2) Fixed in W-0008. (3) Scans defined by class with words as examples. (4) Creative-work exclusion says to write without labels, persuasion to strategic-persuasion.
2026-12-12: Batch reviewer (sonnet) over W-0021 to W-0034, including the Research repo as consumer: Verdict Fail, two Major. Fixed: the inline-citation example now uses et al. for a three-author paper (it broke the skill's own rule); peer-reviewer's Check 3 passes with no related items instead of an undefined status that would break the Research report format. Minor fixed: citation-discipline numbering, the common-knowledge exemption reconciled with Principle 1 and the [fact] audit, the remaining edition example; adversarial-review asks for a budget when none is set, lists dropped roles, and defines confidence levels. Consumer divergences for the Research repo (its template still promotes "best X"; its review prompt treats a missing skill as PASS) belong to that repository.

---

## W-0035

status: done
created: 2026-12-11
updated: 2026-12-11

### Outcome

A spike answers, with evidence from this cloud environment: (1) whether skills and instructions placed in the user-level Claude directory load in a cloud session; (2) whether a setup script can fetch this repo (public or private); (3) whether skills uploaded to the claude.ai account load in cloud sessions; (4) whether a session working in another repo can push prediction-loop updates back to this repo. The answers and a recommended approach are written in the item's Notes. No environment or account settings are changed.

### Context

Side quest: instructions, skills and the prediction loop should travel with Claude into any GitHub repo opened from the iOS app, not stay in one repo. Only Claude's self-improvement matters; Copilot keeps working as it does. Cloud containers start empty each session, and the loop writes as well as reads.

### Notes

2026-12-11: Spike results, from this cloud session.

1. User-level directory loads: yes, tested. A CLAUDE.md and a skill placed in the user-level Claude directory were both seen by a fresh `claude -p` run from an empty directory. Both were removed after the test.
2. Setup script can fetch this repo: yes. The repo is public, and an unauthenticated `git ls-remote` succeeded. Caveat: the default branch is `main`, and this session's work (AGENTS.md loop, predictions, backlog-worker 2.0) is only on `claude/zealous-curie-31rico` until merged.
3. Account skills: a claude.ai account's enabled skills are synced into each cloud session at start (a synced skills directory with a manifest). Today it holds only Anthropic's 14 skills. Untested: whether a skill the user uploads to their account appears there too. That needs the user to upload one.
4. Writing back from another repo: documented but untested. A session can attach this repo with push access mid-session (`add_repo`), then commit and push loop updates. Not tried from a session in another repo.

Recommended approach: the Default environment's setup script clones this repo, links each skill into the user-level skills directory, and writes a user-level CLAUDE.md holding the portable core (alignment first, the prediction loop, backlog through backlog-worker). The repo-specific conventions stay in this repo's AGENTS.md. Loop writes go to the cloned copy and are flushed by attaching this repo with push access. Copilot is unaffected.

---

## W-0036

status: done
created: 2026-12-11
updated: 2026-12-12

### Outcome

A cloud session opened from the iOS app on any of the user's GitHub repos loads this library's skills and the portable core instructions, and can flush prediction-loop updates back to this repo.

### Context

From the W-0035 spike. Depends on merging this branch to `main` (the setup script clones the default branch), splitting the portable core out of AGENTS.md, and a Default-environment setup script, which the user approves.

### Notes

Open: test whether a skill uploaded to the claude.ai account syncs into cloud sessions; if it does, that may replace part of the setup script.
2026-12-12: Answered from this cloud session and the W-0041/W-0042 record, no settings changed. (1) The user-level skills directory here holds only the platform's own skill, while account plugins sync to the user-level plugins directory and load (this session's personal plugin, its hooks and its overlay skill all ran). (2) Not tested: no setup script exists and none is needed, see the recommendation. (3) Yes, as a plugin: the account's personal plugin loads in cloud sessions, including project threads. (4) Yes: a project thread has every configured repository, and this session pushed model and log updates to the private model repository's main. Recommendation: keep the plugin route from W-0042 (personal layer in the private repository, loaded by the account) and no setup script; the public library stays a plain skills library.

---

## W-0037

status: done
created: 2026-12-11
updated: 2026-12-11

### Outcome

The library has skills for analysis, design and problem solving that apply named quality tools: assumption mapping, the Cynefin framework, SOLID principles generalised beyond code (system, organisation and legislation design), information modelling and flows, and systems thinking.

### Context

Owner, 2026-12-11: the library lacks skills for analysis, design and problem solving with quality tools. `swe` already covers SOLID for code; the generalised form may extend it or stand alone. Needs the skill-author related-skill scan before deciding how many skills.

### Notes

2026-12-11: Design stage. Three fresh designers (information flows, practitioner, minimal contrarian); reports in work/reviews/w-0037-design-*.md. Converged independently: generalised SOLID as its own skill with swe §1 pointing to it (3 of 3); Cynefin only inside a framing step, never standalone (3 of 3); every output ends in a falsifiable prediction (3 of 3); systems thinking and information modelling in one skill (2 of 3). Split: assumption mapping standalone (2 of 3) or inside framing (1 of 3). Shared risk: trigger overlap turning the skills into ceremony. Awaiting owner agreement on the design before drafting.

2026-12-11: Design reviewed by three fresh agents (adversary, method fidelity, routing test); reports in work/reviews/w-0037-review-*.md. Revised to three skills, no framing skill and no mandatory chain: assumption-mapping; system-model (loops and information flows); system-design (Cynefin gate, generalised SOLID with stated mappings, entity modelling). Test drafts against W-0035/W-0036 before shipping.

2026-12-11: Done. Owner agreed the three-skill design. Drafting split into W-0038 to W-0040.

---

## W-0038

status: done
created: 2026-12-11
updated: 2026-12-11

### Outcome

An `assumption-mapping` skill exists and passes the skill-author checklist. It applies Bland's method faithfully (importance against evidence, desirability/viability/feasibility coverage, success criteria set before each test, only observed behaviour counts as evidence). Run on W-0036 by a fresh agent, it surfaces the critical weak-evidence assumptions found by hand on 2026-12-11. `strategy-author` and `swe` §5.1 point to it.

### Context

Design agreed in W-0037; reviews in work/reviews/w-0037-*.md.

### Notes

2026-12-11: Done. Drafted through skill-author; checklist passed. First fresh-agent run on W-0036 missed effect, persistence and error-spread assumptions; skill fixed; second run (different model) found them, plus a private-content leak risk. Test notes in work/reviews/w-0038-test-run.md. strategy-author, swe, adversarial-review and feedback now point to it; README and CHANGELOG updated.

---

## W-0039

status: done
created: 2026-12-11
updated: 2026-12-11

### Outcome

A `system-model` skill exists and passes the skill-author checklist: stocks, flows, loop polarity, delays, information flows, leverage points ranked by depth, a justified boundary and second-order effects; it fires on recurring or counter-intuitive outcomes and does not collide with neighbouring skills in a routing test.

### Context

Design agreed in W-0037; reviews in work/reviews/w-0037-*.md.

### Notes

2026-12-11: Done. Drafted through skill-author; checklist passed. Routing test (10 requests) and a live case (the loop lapse) by fresh agents; description widened and seven friction points fixed. Notes in work/reviews/w-0039-test-run.md. strategy-author, swe and assumption-mapping point to it; README and CHANGELOG updated.

---

## W-0040

status: done
created: 2026-12-11
updated: 2026-12-11

### Outcome

A `system-design` skill exists and passes the skill-author checklist: a Cynefin check first (starts in disorder; complex problems are probed, not designed), generalised SOLID with a stated mapping and limit per principle, and entity modelling (identity, cardinality, system of record). `swe` keeps code design and points to it; a routing test shows no collision with `swe`.

### Context

Design agreed in W-0037; reviews in work/reviews/w-0037-*.md.

### Notes

2026-12-11: Done. Drafted through skill-author; checklist passed. Routing test and a live case (the layering setup) by fresh agents; swe narrowed to software; eight friction points fixed. Notes in work/reviews/w-0040-test-run.md. W-0037's three skills are complete.

---

## W-0041

status: active
created: 2026-12-11
updated: 2026-12-12

### Outcome

The prediction loop runs before the reply on every user-triggered turn across restarts, summarising and long sessions, shown by a transcript audit of a later session with no lapse.

### Context

Day-2 audit: 0 of 12 user turns had a prediction before the reply. Cause supported by evidence: the loop's steps live in a file that is not reloaded after a restart or compaction, and the instruction to re-read it lives inside that file. Likely companion cause: lost examples and salience. Diagnosis and sources in work/reviews/loop-lapse.md. Account plugins load in cloud sessions, so a fix packaged as a plugin would also travel (W-0036).

### Notes

2026-12-11: Fix 1 done: loop steps moved into AGENTS.md; Models and Rules split into work/models.md and @-imported, so both reload after restarts and compaction; the private prediction log is now the log only. Checked: a fresh session in this repo quoted a model line and a loop step without reading files. Plugin drafted and tested locally (work/reviews/loop-plugin-draft.md); its home is undecided because this repo's conventions allow only markdown. Done only after a later session's transcript audit shows no lapse.

2026-12-11: The model, rules, prediction log and session notes moved to the owner's private personal-model repository; they are loaded at session start and after summarising by a SessionStart hook in this repo's Claude settings (an import from outside the repo did not load). Checked: a fresh session quoted a model line from the hook output.

2026-12-11: system-model's test run predicts that inlining removes the drop at restart but decay returns in long skill-heavy sessions, and that a hook check alone produces perfunctory predictions. The audit for this item should look for both.
2026-12-11: Audit of a project-thread session (plugin 0.1.1 then 0.1.2): the loop lapsed on 2 of 6 replies. Cause: the plugin's prompt hook skipped every project-thread message, because threads wrap a person's message in `<wake>`; no reminder appeared and the stop check never armed. Fixed in plugin 0.1.3 (private repository, PR open). The audit for done must include a project-thread session.
2026-12-12: Project-thread session on plugin 0.1.12 to 0.1.14: every user-written turn got a graded entry and a new prediction before the reply (4 of 4 so far); coordinator relays were correctly not treated as user turns. Self-observed, so it does not count as the independent audit Done requires.
2026-12-12: Two lapses on plugin 0.1.12, the version the account had loaded (0.1.13 to 0.1.15 were on main but not live, since the marketplace had not been updated). (1) The project chat did not run the loop all session: its project-memory prediction file stayed empty, and it reported that its instructions told it to skip the loop. Cause not yet traced. (2) A normal chat outside any project was sent to project memory that does not exist there, refused to file predictions in its own memory, and logged them to a scratch file against no model. The fix for (2) is 0.1.15 (see W-0042). The audit for done must cover the project chat and a normal chat, on a version confirmed live.
2026-12-12: The owner called the repeat a sign the fix is not working: two lapses after instruction-only fixes. Plugin 0.1.16 enforces the loop with hooks instead. A reply to a person's message is refused until the turn has a new entry, in the model repository's log or appended to the project's private memory; plain-text replies are blocked once at turn end. Two refusals let the reply out and report a lapse; two lapsed turns in a row pause enforcement so a session cannot be trapped. A normal chat without the repository is not enforced. Tested with synthetic hook inputs only; whether the reply-tool hooks fire on MCP tools in project sessions is documented but not yet seen live. Done needs a live audit on 0.1.16.

---


## W-0042

status: active
created: 2026-12-11
updated: 2026-12-12

### Outcome

A personal plugin in the owner's private repository loads in every cloud session the owner opens, whichever repository it is in, and adds the personal layer on top of the public skills: the prediction-loop hooks, the model location, and overlay versions of skills (for example `personal:backlog-worker`) that extend the public skill instead of copying it. The public skills keep working without the plugin.

### Context

Split from the loop and personal-data side quest. The public method names the model location abstractly; the plugin supplies the private location. Critical unknowns to map with `assumption-mapping` first: whether an account can add a plugin from a private repository, and whether plugin hooks run in cloud sessions. A tested plugin draft is in work/reviews/loop-plugin-draft.md.

### Notes

2026-12-11: Assumption map in work/reviews/w-0042-assumptions.md. Test plugin built in the private repository (marketplace plus a plugin with a session-start marker and a `personal:probe` skill); validated and loaded locally. Waiting on the owner to add it to the account and open a new cloud session on another repository (Test 1 and 2).

2026-12-11: Test 1 failed in two tool-started sessions: plugin not synced. Cause not yet separable (private repo, tool-started sessions, or incomplete install); next test needs the owner to confirm the install and start a session from the app. See the assumption map.

2026-12-11: system-design's test run on this setup recommends moving the loop steps and the session-start hook out of the public library into the plugin (removing two writable sources) and keeping the plugin and the model repo separate. Predicts drift between public skills and personal variants.
2026-12-11: Test 3 after the owner installed the plugin: still not synced in a tool-started session. The marketplace from the private repository was accepted. Next: owner starts a session from the phone app (see the assumption map).
2026-12-11: Test 4 from the phone app: the plugin loads (hooks and skills). The model repository is not present; plugin 0.0.2 asks the session to attach it (Test 2).
2026-12-11: Test 2 passed: after a manual marketplace update, a phone session attached the model repository and pushed a write. Next: build the real plugin (loop hooks, model attach, overlays) and remove the loop from the public library.
2026-12-11: Plugin 0.1.0 built in the private repository: session start loads the loop and the model (or asks to attach the model repository), each user turn gets a loop reminder, and a turn ends blocked once if no new entry was added; overlay `personal:backlog-worker`. Loop section and session-start hook removed from this repository. Independent review found: hooks that block every turn if the scripts do not sync (now guarded to exit 0), non-user turns forcing entries (prefix list widened), a file-touch counting as an entry (now counts entries), and the overlay unlikely to be picked (session start now names overlays). Hook cases pass locally. Open: whether the sync carries the script files, and whether the overlay is picked; checked in the next phone session.
2026-12-11: 0.1.0 live: all files sync, overlay listed, but auto mode refused the attach the hook asked for (a user-asked attach passes). Owner accepted one confirmation per session; 0.1.1 asks for it. This session, resumed on 0.1.0, ran the loop hooks. Remaining for done: a session where the owner confirms once and the loop runs; the overlay picked when working a backlog item.
2026-12-11: In a project-thread session the overlay `personal:backlog-worker` was picked to work a backlog item (the thread was told to use it), and the model repository was already attached by the project, so no confirmation was needed. Loop hooks did not fire there; see W-0041.
2026-12-11: Owner: which skills change and how often should be found by use, not declared ("tension, friction, resolution"). Plugin 0.1.4 lets a prediction gap land in a skill (overlay directly, public skill by pull request), types each landing, and prints a tally at session start. The three-rate guess is held as a conjecture in the private model.
2026-12-12: Overlay personal:backlog-worker picked and followed for W-0011 to W-0036 in a project thread; two lessons landed in it (standing instruction to continue; batch review of self-reviewed items) and shipped as 0.1.13 and 0.1.14. Remaining for done: a fresh session confirms 0.1.14 loaded after the marketplace update.
2026-12-12: Design gap found: the plugin assumed every session without a repository is a project chat. A normal chat outside a project got project-memory instructions it could not use. 0.1.15 has the session choose from its memory folders: project memory with the model, project memory without it, or neither (ask once to attach the model repository with push access; if declined, do not run the loop). It also bars prediction files outside the model repository and model content in account or shared memory. Remaining for done: after a marketplace update, a normal chat shows 0.1.15 and asks once.

---


## W-0043

status: done
created: 2026-12-11
updated: 2026-12-11

### Outcome

An agent assessing or building against an external service paces by the server's run-time signals and uses documented limits and quotas only for planning and as a floor where no signal is sent: remote-client-etiquette states this, its description triggers on assessing a service, and swe requires the client design to name both.

### Context

Owner report, 2026-12-11: when assessing a new API, an agent searched documentation for "the rate limit" and listed "per-second rate" as an open gap, although remote-client-etiquette already said to obey server signals. The owner's suggested changes were to swe, research and code-review.

### Notes

2026-12-11: First pass edited etiquette, swe, research and code-review as suggested. The owner asked to validate the claim and the placement. Checked: (1) the claim "the limit is not a number to look up" overstates; a fresh agent with web search and my own reading agree that signals set pacing, but documented quotas decide feasibility (a daily cap is learned only by exhausting it), some services send weak or no signals (GitHub secondary limits: Retry-After only if present, else wait a minute; ban risk), and some answer with 403 or a challenge instead of 429. (2) The etiquette's own Interaction Protocol asked "does it publish limits", which invited the lookup. (3) The miss was routing: the etiquette's description named writing, designing and reviewing code, not assessing a service, so discovery never loaded it. Placement: the fix belongs in the etiquette (rule and description trigger). A research-skill line would be a special case in a general skill, and a code-review line would restate the etiquette checklist, so both were removed; swe keeps one line because the design must name its limit sources.

## W-0044

status: done
created: 2026-12-12
updated: 2026-12-12

### Outcome

Every claim about research in adversarial-review names its source or is removed, starting with the "D3" multi-agent debate claim in its Overview.

### Context

Found during W-0014.

### Notes
2026-12-12: Closed by W-0026: the Overview that held the uncited D3 claim was removed when the skill was rewritten as steps.

---

## W-0045

status: needing_refinement
created: 2026-12-12
updated: 2026-12-12

### Outcome

A documented answer to whether the personal plugin needs to know which harness or agent it runs under, with a decision: either it behaves differently per harness (and which differences), or it does not need to. Every harness the owner works in is covered, each with what the plugin can observe there (repositories, memory folders, hooks, reply tools) and what that means for the loop and the model.

### Context

Discovery item, raised by the owner. Every plugin failure on 2026-12-12 came from an assumption about the harness: every repo-less session was treated as a project chat, the project chat was told to skip the loop, and enforcement depends on which reply tools and memory tools exist. Harnesses seen so far: a project's chat, project threads, a normal claude.ai chat outside a project, cloud coding sessions, and GitHub Copilot agents working Dead-Catalogue (which do not load the plugin). Related: W-0041 (loop reliability), W-0042 (plugin).

### Notes

---
