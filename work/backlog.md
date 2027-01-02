# Backlog

---

## Containing outcome

**Outcome** (owner, 2026-12-21: "make sure that those skills are doing what we want them to. In respect to the backlog loops"): the backlog skills run the loop the owner described. Every item serves a stated outcome, `backlog-manager` dispatches items and checks that outcome between them, decides review and what happens when work is stuck, and grooms the order, while `backlog-worker` works one item at a time.

**Done when**:
1. W-0052 to W-0057 are done, each shown by its fresh-agent test.
2. The owner's personal `backlog-worker` overlay no longer contradicts the new roles.

**Order**:

- W-0052
- W-0053
- W-0054
- W-0055
- W-0056
- W-0057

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

status: archived
created: 2026-12-11
updated: 2026-12-12

### Outcome

Moved to the owner's private repository, where the personal plugin lives.

### Context

Plugin work is not tracked in the public skills library.

### Notes

2026-12-12: Moved, with its notes, to the private repository's backlog.

---


## W-0042

status: archived
created: 2026-12-11
updated: 2026-12-12

### Outcome

Moved to the owner's private repository, where the personal plugin lives.

### Context

Plugin work is not tracked in the public skills library.

### Notes

2026-12-12: Moved, with its notes, to the private repository's backlog.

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

## W-0046

status: done
created: 2026-12-12
updated: 2026-12-12

### Outcome

The library has a skill for designing and building a data visualization: it starts from the questions and the reader, types the data (including the several ways one dataset can be read), chooses forms by perceptual evidence, tests whether a pattern is real against a null model, and builds and verifies the chart; it routes correctly against the library's neighbouring skills; and a fresh agent given only the skill and an unfamiliar dataset produces a design that names the questions, reads the data as more than one type, picks forms with a stated reason, and states how the build will be checked.

### Context

Owner request, 2026-12-12: a new skill for data visualization design and implementation, covering what makes a good visualization, the design process (analysis, designing, building) and the practitioner side. Drawn from an exploration of a setlist dataset, where the useful step was reading the data as several data types (sequence corpus, text corpus, network, ecosystem, information source, space-time points), each bringing its field's methods and charts, and where available research covered chart hygiene but not what the data could reveal. Generic, with nothing specific to that dataset.

### Notes

2026-12-12: Done. Evidence: (1) a fresh agent given only the skill and an unfamiliar dataset (library loan records) produced six design entries, each naming the question and the decision it changes, reading the data as space-time points, text corpus, population, network and event sequences, giving each form a reason and a null model, and listing checks with expected results; its friction list (no rule for proceeding without answers, mode per view, no reason fields, no heatmap row, no privacy rule, no pending-check status) was fixed. (2) An independent reviewer checked every source on the web, ran the checklist and a 16-request routing test: Fail on the lineup step (no decoy count or significance rule), plus wrong banking, WCAG and Cleveland-McGill wording and practitioner gaps; all fixed. (3) A second reviewer re-checked the fixes: Pass. Neighbours: research and system-model now redirect here. Not yet shown: use on a real dataset with a real reader.

---

## W-0047

status: done
created: 2026-12-19
updated: 2026-12-19

### Outcome

The backlog skills keep work on the phase outcome: `backlog-manager` lets a backlog state its current phase outcome above the items and, on Refine, splits an Outcome that bundles several results into one thin slice per item; `backlog-worker` names the phase outcome in its start line, plans the thinnest slice that meets the item's Outcome, and before any unplanned step or after two failed attempts at one step checks the work against the phase outcome and sends off-path work to the backlog; `tdd` limits tests to required behaviour at the public interface, each named for the rule or failure it guards. An independent reviewer, given the changed skills and how Dead-Catalogue, Research and Personal-Model lay out their backlogs, finds no conflict with those layouts and no duplication of existing text.

### Context

Owner request, 2026-12-18 and 2026-12-19: use the backlog skills and all relevant skills, keep thin slices, do not over-test, and refocus on the phase outcome so work does not get stuck in a rat hole; then "an update to the backlog skills". Reading the skills on 2026-12-19 found: relevant skills are already named in `backlog-worker` Composability; thin slices appear in no skill (only in Dead-Catalogue's backlog text); `tdd` covers redundant tests and the pyramid but not testing through the public interface or giving each test a reason; no skill holds a phase outcome above items, and `backlog-worker` checks only the item's own Outcome.

### Notes

2026-12-19: Added, refined to ready and started in one pass; the Outcome came from the owner's four rules and the read of the current skills.
2026-12-19: Done. Evidence: an independent reviewer given the Outcome, the diff and the tops of the Dead-Catalogue, Research and Personal-Model backlogs returned Pass with changes: all Outcome clauses met; nine findings (an out-of-scope strategy-author line, a retry rule that fired on the first failure, a duplicated planning line, an unclear split rule, a phase heading Session Initialization could read as an item, a duplicated test-naming line, declarative voice) all fixed. Not yet shown: an agent actually returning to the phase outcome in a real rat hole.

---

## W-0048

status: done
created: 2026-12-19
updated: 2026-12-19

### Outcome

The library has a skill for designing and reviewing a user interface whose every rule cites a measured study or a standard with a measurable criterion, states the condition it was measured under, and carries a check that two people would score the same; it lists the common claims examined and excluded with the reason; it covers touch and phone use without assuming a data or screen-size budget; it routes correctly against `data-visualization` and the other neighbours; and a fresh agent given only the skill and a real phone page reports a pass, fail or not-applicable result with a measurement for each rule.

### Context

Owner request, 2026-12-19: design principles and mobile practice should live in the library, not rely on the account design-skills plugin; "don't guess, do a bit of research into what works and what doesn't. I don't want someone's opinions about best practices or principles. And I don't want things you cannot coherently and consistently apply." Also: "modern mobile devices are not as restricted in size and data". Reading the library on 2026-12-19 found no design-principles or interface skill; touch targets appear only in `data-visualization` Section 6, step 6.

### Notes

2026-12-19: Added, refined to ready and started in one pass; the Outcome came from the owner's conditions and the read of the library.
2026-12-19: Done. Evidence: (1) a fresh agent given only the skill reviewed a real phone page (Dead-Catalogue's home page, rendered with Playwright as an iPhone 13 and at 320 pixels) and returned a measured pass, fail or not-applicable result for all nine rules (two fails found: a 20-pixel-high link, and horizontal scroll at 200 per cent text); its six ambiguities (edge rule wording, inline links, how to set 200 per cent, default background, what a theme is, who runs the reader test) were fixed. (2) An independent reviewer checked every cited study on the web and ran a 12-request routing test: Fail (hidden-navigation numbers, text-size rule contradicting its source, three checks scorable two ways, unexplained choice of 9.6 over 15 mm, jargon); all fixed. (3) A second reviewer re-checked: Pass with changes; the remaining non-blocking point (Rule 9's run count) is now labelled a convention. Not yet shown: use on a real design with a real reader.
2026-12-19: Third review at the owner's request: an evidence auditor read the primary papers (most numbers held; 14 statements went beyond the source, such as reading speed where the study measured fixations, a miscomputed polarity percentage, and a latency rule stated as a total the study never tested), and two reviewers scored every check on the live Repertoire page apart, agreeing on 13 of 14 results. All overstatements were narrowed to what each source measured, and the five wording gaps where the scorers had to choose (what a target is on a canvas, which edges, what counts as the same content as a hover, which graphics need contrast, the slowest device) are now defined. The auditor's claim that the hidden-navigation figures were wrong was checked against the source page and rejected.

---

## W-0049

status: done
created: 2026-12-19
updated: 2026-12-19

### Outcome

`data-visualization` holds the measured evidence for dense charts on a phone: a check that every row or mark gets the minimum size the evidence supports for its encoding, with what to do when it fails; linear over radial layouts and small multiples over animation on phones; touch selection without hover; and exploration latency. Its touch-target numbers come from `interface-design` instead of its own copy, its rules about what readers perceive each name their evidence or are labelled heuristics, and a fresh agent given only the skill and the Dead-Catalogue Repertoire case (436 rows about 1.5 pixels tall on a phone) flags the row size as a failure and names a fix.

### Context

Owner request, 2026-12-19, as W-0048. Evidence case: Dead-Catalogue's Repertoire view first drew 436 rows about 1.5 pixels tall on a phone. The skill's only phone guidance was "design for the smallest target first" and a WCAG touch-target floor.

### Notes

2026-12-19: Added, refined to ready and started in one pass.
2026-12-19: Done. Evidence: (1) a fresh agent given only the skill and the first Repertoire view (code plus "436 songs, phone 390 pixels wide") computed rows of 1.47 pixels, failed the resolution check, and named the fix (default to a filtered view with search, or scroll in its own frame at label height with the axis fixed); it also found hover-only cell values, low-end colour contrast under 3:1, and a sort-order artefact read as a finding. Its gaps (CSS versus device pixels, no minimum for colour-encoded rows) were fixed. (2) The independent review found the chart-height rule had carried desktop pixels to phone pixels and several Section 3 rules rested on opinion unlabelled: fixed by converting through millimetres and labelling heuristics or citing evidence (Correll et al. 2020 for zero baselines). (3) Re-review: Pass with changes, applied. Not yet shown: the reworked Repertoire view passing the check.
2026-12-19: Third review at the owner's request: an evidence auditor read the primary papers (most numbers held; 14 statements went beyond the source, such as reading speed where the study measured fixations, a miscomputed polarity percentage, and a latency rule stated as a total the study never tested), and two reviewers scored every check on the live Repertoire page apart, agreeing on 13 of 14 results. All overstatements were narrowed to what each source measured, and the five wording gaps where the scorers had to choose (what a target is on a canvas, which edges, what counts as the same content as a hover, which graphics need contrast, the slowest device) are now defined. The auditor's claim that the hidden-navigation figures were wrong was checked against the source page and rejected.

---

## W-0050

status: done
created: 2026-12-20
updated: 2026-12-22

### Outcome

`interface-design` has a section of principles from named design canon, apart from its measured rules and labelled as canon, with its own admission test. It holds the owner's three: don't bury the lead, don't let the user lose their place, and don't break the native experience. Each names its canon source and has a check two reviewers working apart score the same. Scored by those checks, the Year in review version B calendar fails the native-experience check (a vertical swipe that starts on it does not scroll the page), and a page whose chart shows no mark on the selected show fails the lose-your-place check.

### Context

Owner, 2026-12-19, after Dead-Catalogue's version B pages were built to every rule in the skill: "Not bad / But we are still missing some core ideas / 1. Don't bury the lead / 2. Don't let the user lose their place / 3. Don't break the native experience (new version of the do t break the back button) scroll for example". Later the same night: "And yes still need principles of good UI design". The evidence case is the Year in review version B calendar: Rule 3's touch-drag-lift takes over page scroll across a 288px region. That is the third idea broken by following a rule.

The skill admits a rule only on measured evidence or a published standard (Section 1). Principles like these usually rest on practitioner judgement, so under that test they would go to Section 3. Refinement has to settle where they belong (the rules, a separate section of principles with their own check, or a change to the admission test) before writing them.

### Notes

- 2026-12-20: Refinement findings (fresh refiner plus a source check). (1) Rule 3 conflicts with WCAG 2.2 2.5.7 Dragging Movements (AA): any drag-operated function needs a single-pointer path without dragging, and Rule 3's check never asks for one; it also never says the drag must leave vertical page scroll alone, which is how the calendar broke scroll. That is a defect in a current rule, fixable under the existing evidence test. (2) Don't let the user lose their place: the selected-show case has standards behind it (1.4.1 Use of Color, 1.4.11 Non-text Contrast, 4.1.2 Name, Role, Value, 2.4.7 Focus Visible, 2.4.11 Focus Not Obscured); keeping scroll position across select and back has a pass or fail check but no measured study. (3) Don't break the native experience: 2.5.1 and 2.5.7 cover gestures; no WCAG criterion covers scroll capture or the back button; studies measure how often back is used (Catledge and Pitkow 1995; Tauscher and Greenberg 1997) but not the harm of breaking it. (4) Don't bury the lead: needs each page's purpose stated first, as the owner said; eye-tracking on desktop web reading (Nielsen Norman Group, scrolling and attention) is the nearest evidence, untested on phones; under the current test it is a reader test, not a rule. Open question for the owner: whether principles that rest on design canon, each with a pass or fail check and labelled by basis, may sit in the skill beside the evidence rules. The Refine (and any split into items) waits on that answer.
- 2026-12-22: Split out: Rule 3's conflict with WCAG 2.2 2.5.7 needs no change to the evidence test, so it is W-0058, worked now. What stays here waits on the owner's pick of where canon-based principles sit; that includes a drag that takes over page scroll, which no standard or study reviewed covers.
- 2026-12-22: Owner chose on the card: a principles section labelled canon, with the measured rules kept evidence-only. Refined: Outcome scoped to the section and the owner's three; further canon principles split to W-0059. The 2026-12-20 fresh refiner's analysis stands as the refinement, its one open question now answered. Started. Brief: dispatched against its own Outcome (the containing outcome covers the backlog-loop work). Review call: independent (`feedback`), because it adds a section, changes the skill's description and admission scope, and Dead-Catalogue applies the skill.
- 2026-12-22: Done. Evidence: Section 3 "Principles from Design Canon" in `interface-design` 1.1, with its admission test and P1 to P3, each with a named source (Australian Government Style Manual 2024 and Schade 2018; Nielsen 1994 heuristics 1 and 4; Nielsen 1999). Two scorers working apart (this run, and the first fresh reviewer, both in a 320-pixel phone browser with touch) scored the live Year in review B page the same: P3(a) fails (a swipe starting on the calendar leaves scroll unchanged; `touch-action: none`), P2 fails (after selecting 1977-02-26 and 1977-05-12 the calendar shows no mark). Reviews: first fresh reviewer Fail (6 Major), all applied; second (different framing, two other page types) Fail (3 Major), all applied; third Fail (2 Major: native two-axis scrollers, fill highlights), both applied as the reviewer wrote them, not re-checked. Narrowed on the way: keeping the reader's scroll place after select, filter or back has no canon source read that states it, so it is listed in Section 4 and goes to W-0059.

---

## W-0051

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

A written comparison, in `work/reviews/w-0051-loop-rules.md`, sets each of the owner's backlog-loop rules against the text of `backlog-manager`, `backlog-worker` and the owner's personal `backlog-worker` overlay, quoting the line that covers it or stating that none does, and for each gap proposes one change and names the layer it belongs in (public skill, personal overlay, or consuming repository). No skill text changes under this item.

### Context

Owner request, 2026-12-21: "make sure that those skills are uh, doing what we want them to. In respect to um, the backlog loops." The rules, as relayed in the same conversation: every ask goes on the backlog first, is refined where needed, then worked with the relevant skills; thin slices; no over-testing; refocus on the phase outcome and the overall objective between every item, not only at pickup; independent review of the work; when stuck, ask the owner or run a persona vote of subagents; groom, review and reorder the backlog as needed. Discovery only: changes come as later items once the owner picks them.

### Notes

2026-12-21: Added, refined to ready and started in one pass; the Outcome is a report against a fixed rule list, observable by reading it.
2026-12-21: Done. Evidence: `work/reviews/w-0051-loop-rules.md` covers all nine rules with quoted lines, a change and a layer per gap; an independent reviewer checked it against the sources (Pass with changes, nine findings, all applied). Gaps found: no between-item refocus, no overall objective or phase done-when, no reorder or groom command, no vote when stuck, a named unrefined item can be worked, single self-reviewed items skip review, and the backlog-first overlay line is on Personal-Model main but not in the loaded plugin. No skill text changed; each proposed change becomes an item once the owner picks it.
2026-12-21: Owner picked rule 6 on a voice call. Changes 6a and 6b are replaced by W-0052, which uses the unit "containing outcome" rather than "phase" and gives the between-item check to `backlog-manager`. W-0052 also takes 6c's done-when conditions. Rules 7 to 9 are still with the owner.

---

## W-0052

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

`backlog-manager` lets a backlog state the containing outcome its items serve, and the conditions that say when that outcome is met. The containing outcome may be a phase, but it does not have to be. The manager dispatches each item. Between items, before it dispatches the next one, it checks the last item's result against the containing outcome and its conditions. It stops and reports when the outcome is met, and it holds back the next item when that item no longer moves the outcome. `backlog-worker` owns only its item, and its start line states why the item exists: the containing outcome and how the item moves it. A fresh agent given only the two changed skills and a sample backlog with a containing outcome and three items runs the between-item check after each item, stops once the conditions are met, and states each item's reason at pickup.

### Context

Owner, 2026-12-21, voice call, on rule 6 of `work/reviews/w-0051-loop-rules.md`: "for any piece of work that we do, it's sitting inside of a larger desired outcome... that whole must be understood by whoever's doing the work". The owner said it is not always a phase, and agreed the check is the manager's accountability. Today the manager only edits the file, and no skill dispatches items or checks between them (`backlog-worker` Step 7 continues to the next item with no check). This item replaces W-0051's changes 6a and 6b, and takes in 6c (done-when conditions). Consumers to check before changing names: Dead-Catalogue's Guiding Policy and phase sections, and Research's and Personal-Model's backlog headers.

### Notes

2026-12-21: Added and refined to ready from the owner's go on rule 6. Not started: the owner is still picking from rules 7 to 9.

2026-12-21: Owner decided rule 7 (W-0051) on the same call: the dispatcher decides whether an item needs independent review. Added as W-0053, a sibling of this item, because it is a separate result.
2026-12-21: Dispatched as the first item toward the containing outcome above. Review call: independent, run once over W-0052 to W-0057 together, because all six change the same two skills.
2026-12-21: Done. Evidence: a fresh agent given only the two changed skills and a backlog with a release outcome, two done-when conditions and three items briefed each item with the condition it moves, ran the between-item check after W-0001 and W-0002, stopped once both conditions were met, and left W-0003 undispatched. Its ten ambiguity findings were fixed where they bear on this item: start is set once by Dispatch, the check no longer selects before it tests, the manager completes an item only after checking the worker's evidence against its Outcome, the stop lists the open items left, and the brief names the done-when conditions it moves.
2026-12-21: Combined independent review over W-0052 to W-0057 (fresh reviewer, the Outcomes, the diff and the Dead-Catalogue, Research and Personal-Model backlogs and instructions): Fail on two blocking findings, both in Dispatch (a held-back item was re-selected forever with no stop at a dead end; a stuck item waiting on research or the user was never picked up again), plus wording left from the old worker and four smaller conflicts. All fixed; a second fresh agent re-checked every finding and traced a full run to its stop with no loop, finding no blocking issue, and its five residual gaps were fixed. The reviewer also found the owner's personal backlog-worker overlay overrides the new roles; that is done-when 2, worked in Personal-Model.

---

## W-0053

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

When `backlog-manager` dispatches an item (W-0052), it records whether that item needs an independent review and why. The decision rests on the item's materiality and impact: how much it changes, how far the change reaches, whether it is outward-facing or hard to undo, and what a missed defect would cost. `backlog-worker` runs the review the dispatch called for and does not override that decision. A fresh agent given only the two changed skills and a sample backlog with one trivial item and one high-impact item calls for review on the high-impact item and not on the trivial one, and it names the reason for each.

### Context

Owner, 2026-12-21, voice call, on rule 7 of `work/reviews/w-0051-loop-rules.md`: "So let's leave that up to the dispatcher or the backlog manager. To to ascertain whether or not an independent review is needed based on materiality. Impact, etc." This replaces W-0051's change for rule 7, which was an overlay line to review every self-reviewed item. Today `backlog-worker` Step 6 makes the decision itself by expected value (lines 48 and 105). The personal overlay's batch-review line (line 11) also decides review inside the worker, so check it against this item when this item is worked. Depends on W-0052 (the manager dispatches).

### Notes

2026-12-21: Added and refined to ready from the owner's decision on rule 7. Not started: the owner is still on rules 8 and 9.

2026-12-21: Owner decided rule 8 (W-0051) on the same call: a stuck worker hands back, and the manager decides what comes next. Added as W-0054.
2026-12-21: Between-item check after W-0052: done-when 1 moved (1 of 6 items done); done-when 2 not yet. Dispatched next; it moves done-when 1. Review call: independent, in the single review over W-0052 to W-0057 (same two files).
2026-12-21: Done. Evidence: a fresh agent given only the changed skills and a backlog with a one-word README fix and a breaking API change with partner migrations called self-review for the first (size, reach and cost all low, each named) and independent, adversarial-level review for the second (all three high), with reasons. Its findings applied: the brief names the review skill, the failure mode matches the "any factor high" rule, batching covers only items that change the same files, the worker hands the item back instead of reviewing when the call no longer fits, and the output-style rule allows Dispatch's briefs. Its readiness and stuck-item findings belong to W-0056 and W-0054.

---

## W-0054

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

When `backlog-worker` is stuck on an item, it stops and hands the item back to `backlog-manager` with the question it could not answer. It does not resolve the question itself. The manager, acting as the product manager for the backlog, decides what comes next and records its choice and reason in the item's Notes. Its options are a persona vote among varied subagents for a judgement call, research or a spike for an unknown, or a question to the user for a preference, approval or irreversible step. A fresh agent given only the two changed skills and a sample backlog with three stuck items (one judgement call, one factual unknown, one preference) routes each one to a different option and gives the reason for each.

### Context

Owner, 2026-12-21, voice call, on rule 8 of `work/reviews/w-0051-loop-rules.md`: "So the workers can be done. We can get the backlog manager to deal with whether or not we should do a persona voting or we need some research or a spike is needed. And if that's the case, think of this like a product manager. Right? The backlog manager is kind of like a product manager." This replaces W-0051's rule 8 changes, which ran the vote inside the worker publicly and let the overlay act on it. Today the worker resolves unknowns itself through a `research` sub-agent and then stops (Step 5, line 98), and the overlay's line 17 sends a second agent when a refiner says not ready. Check both when this item is worked. The persona vote can use `adversarial-review`. Depends on W-0052 (the manager dispatches). The manager's Interaction Protocol forbids prioritisation opinions (line 34), so this item changes its role.

### Notes

2026-12-21: Added and refined to ready from the owner's decision on rule 8. Not started: the owner is still on rule 9.

2026-12-21: Owner said go on the remaining changes from W-0051 (voice call). Added W-0055 (grooming and reordering, rule 9), W-0056 (refine before dispatch, rule 2) and W-0057 (exploratory asks stay on the backlog, change 1c). The done-when format (change 6c) is already part of W-0052. The commit checks (change 1b) are not added: they enforce rule 1, which the owner has held back, and they belong on each repository's own backlog.
2026-12-21: Between-item check after W-0053: done-when 1 moved (2 of 6). Dispatched next; it moves done-when 1. Review call: independent, in the single review over W-0052 to W-0057.
2026-12-21: Done. Evidence: a fresh agent given only the changed skills and three items returned stuck (two designs that both meet the Outcome, an unanswered platform fact, and an irreversible email to 200 external testers) routed them to a persona vote, a new research item, and a question to the user, quoting the line for each. Its findings applied: routes are checked in a fixed order with the user first for anything outward-facing, a new research item is refined to ready and dispatched with its link to the stuck item, a triage can send an active item back without restarting it, a clear verdict is defined, triage routes and user questions are reported, and an item stuck twice goes to the user.

---

## W-0055

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

Grooming is `backlog-manager`'s second job, next to dispatch (W-0052). A `Groom` command reviews every open item against the containing outcome. It adds the items that are missing, refines or archives the ones that no longer fit, and sets a new priority order, recording the reason for each change. Priority is an Order list above the items, separate from creation order: items stay in creation order with their IDs, and dispatch takes the first ready item the Order list names, falling back to file order. The skill states whether grooming may reorder without asking the user. A fresh agent given only the changed skill and a sample backlog where the newest item serves the containing outcome best moves that item up the Order list, leaves the IDs and file order unchanged, and gives its reason.

### Context

Owner, 2026-12-21, voice call: grooming, reviewing and reordering are the manager's job as product manager, next to dispatch. Today `backlog-manager` treats creation order as priority and forbids reordering (lines 110 to 115, Constraints lines 254 and 257, Failure Modes lines 282 and 284). It also forbids prioritisation opinions (line 34) and editing the section above the items from a command (line 107). All of these change with this item. Dead-Catalogue already keeps a groomed Order list in its phase 2 section (branch `claude/project-thread-i2uds1`, lines 62 to 72). That list has grouped, waiting and deferred entries, so the format must say how dispatch treats them. Check it, Research's backlog and Personal-Model's backlog before changing names. Rule 9 of `work/reviews/w-0051-loop-rules.md`.

### Notes

2026-12-21: Added and refined to ready from the owner's go. Not started.
2026-12-21: Between-item check after W-0054: done-when 1 moved (3 of 6). Dispatched next; it moves done-when 1. Review call: independent, in the single review over W-0052 to W-0057.
2026-12-21: Done. Evidence: a fresh agent given only the changed skill and a backlog whose newest item (W-0003) was the only one serving the containing outcome, asked to groom and apply, put W-0003 first in a new Order list, added an item for the done-when condition nothing moved, deferred the two off-outcome items instead of archiving them, recorded a reason on each, and left every ID and the file order unchanged. A first run archived the off-outcome items and never reordered, so Groom now defers items that serve another outcome, allows a position and a Refine together, and says where reasons go; the Order list is a markdown list and groomed items get a new updated date. Grooming and reordering without asking stay off unless the user's or repository's instructions grant it.

---

## W-0056

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

`backlog-manager` never dispatches an item whose status is `needing_refinement`, whether the user named it or it is next in order. It refines the item first, through a fresh agent, and dispatches it only once it is ready, or records why it is not. A fresh agent given only the changed skills, a sample backlog, and a user request naming an item in `needing_refinement` refines that item before any work on it starts.

### Context

Rule 2 of `work/reviews/w-0051-loop-rules.md`. Today `backlog-worker` Step 3 (line 62) takes a named item without checking its status. The worker refines only when no ready item exists (line 64), and the manager's Start command checks no status (lines 201 to 206). Step 4 (line 82) catches an untestable Outcome only if planning fails. Refining is part of grooming (W-0055), and the check belongs to dispatch (W-0052), so this item depends on W-0052.

### Notes

2026-12-21: Added and refined to ready from the owner's go. Not started.
2026-12-21: Between-item check after W-0055: done-when 1 moved (4 of 6). Dispatched next; it moves done-when 1. Review call: independent, in the single review over W-0052 to W-0057.
2026-12-21: Done. Evidence: a fresh agent given only the changed skills, a backlog and "Work W-0002 now" for an item reading "Make search better" (needing_refinement) had the manager refine it through a fresh agent to a testable Outcome before writing the brief, and the worker's Receive step would have returned it unrefined. Its findings applied: the refiner now gets the containing outcome and its done-when conditions (without them it dropped the half-second limit), the worker's description sends named items through the manager, Refine is reported as part of Dispatch, and no designated learnings record is not a mismatch. The worker no longer refines; its refinement path moved to the manager.

---

## W-0057

status: done
created: 2026-12-21
updated: 2026-12-21

### Outcome

`backlog-manager` no longer sends exploratory work off the backlog. An exploratory ask gets an item whose Outcome is the written finding, and when the repository keeps a separate research backlog, the ask goes there. A fresh agent given only the changed skill adds an exploratory ask as an item in a repository with one backlog, and points it to the research backlog in a repository that keeps one.

### Context

Change 1c of `work/reviews/w-0051-loop-rules.md`. Today When Not to Use (line 19) says: "When the work is exploratory and outcomes cannot yet be stated (use a notes file instead until outcomes can be defined)". W-0051 itself is an exploratory item whose Outcome is a written finding. Research keeps its research items in `Research/backlog/` (its `.github/copilot-instructions.md` lines 39 and 49), separate from `BACKLOG.md`.

### Notes

2026-12-21: Added and refined to ready from the owner's go. Not started.
2026-12-21: Between-item check after W-0056: done-when 1 moved (5 of 6). Dispatched next; it moves done-when 1. Review call: independent, in the single review over W-0052 to W-0057.
2026-12-21: Done. Evidence: a fresh agent given only the changed skill added an exploratory "what would Parquet export involve" ask as an item whose Outcome is the written finding in a repository with one backlog, and sent it to the separate research backlog in a repository whose instructions keep one. Its findings applied: "exploratory" is defined as a finding rather than a change, the finding's default record is the item's Notes, the Outcome names what bounds the answer, and a triage research item follows the same routing.

---

## W-0058

status: done
created: 2026-12-22
updated: 2026-12-22

### Outcome

`interface-design` Rule 3 meets WCAG 2.2 success criterion 2.5.7 Dragging Movements: the rule requires every item selectable by drag-and-lift to also be selectable with a single pointer without dragging, and its check fails a dense region that has a drag path but no single-pointer path. Scored against that check, a region selectable only by dragging (such as the Year in review version B calendar) fails Rule 3.

### Context

Split from W-0050 (2026-12-22). Rule 3's check says "a tap alone does not pass" and asks only for a drag path, so a page can pass Rule 3 while failing 2.5.7 (Level AA), which requires any function that uses a dragging movement to be operable by a single pointer without dragging, unless dragging is essential. The skill already applies WCAG 2.2 at Level AA in Rules 4 to 7, so this changes no admission test. Consumers checked: `data-visualization` cites Rules 3 and 4 by number; Dead-Catalogue and Research use the skill through the submodule and quote no Rule 3 wording. Keep the rule number.

Dispatched against this item's own Outcome: the backlog's containing outcome covers the backlog-loop work (W-0052 to W-0057), not this skill.

### Notes

2026-12-22: Started. Brief: Outcome as stated, dispatched against its own Outcome. Review call: independent (`feedback`), because the rule is cited by number from `data-visualization` and applied by Dead-Catalogue's pages; the change is one rule row, low outward reach.
2026-12-22: Done. Evidence: Rule 3 now requires a tap or click path to every item in a drag-and-lift region (controls or a list meeting Rule 1) and its check counts the items that path offers, so a drag-only region fails. Independent `feedback` review (fresh agent, checked 2.5.7 on w3.org): Pass, four minor findings and one suggestion, all applied (check no longer passes by tapping a dense mark; every item counted, not a sample; Rule 1 applies to the list too; the browser-provided exception named; the 10-try test names drag-and-lift). Not in scope: other dragging 2.5.7 covers (sliders, reordering, brushing, panning) has no rule in this skill. Between-item check: the containing outcome does not cover this item, so no done-when condition moves.

---

## W-0059

status: needing_refinement
created: 2026-12-22
updated: 2026-12-28

### Outcome

Principles of good UI design beyond the owner's three enter `interface-design`'s canon principles section through its admission test, each with its named source and a check two reviewers score the same.

### Context

Split from W-0050 (2026-12-22). Owner: "And yes still need principles of good UI design". Candidate canon to test: Nielsen's ten usability heuristics (1994), Norman's design principles (2013), Shneiderman's eight golden rules.

### Notes

- 2026-12-22: Include the half of the owner's "don't let the user lose their place" that W-0050 could not source: select, deselect, filter and back from a linked page keep the reader's scroll position and open sections. Read platform interface guidelines on restoring state and Cooper et al., About Face (2014) first.
- 2026-12-28: Consistency (Nielsen, heuristic 4) is taken by W-0061. Leave it out here.

---

## W-0060

status: done
created: 2026-12-26
updated: 2026-12-26

### Outcome

A reader of `swe` alone, or of `tdd` alone, meets this as a foundational rule: whatever produces output, of any kind, ensures that output is syntactically valid for its format, and the duty binds the producer and whoever writes it. Applied to a producer that can emit invalid output, `swe` rejects the design and `tdd` demands a test that fails on that output. Neither skill exempts any producer or output, and neither asks for more than syntax under this rule.

### Context

Owner request, 2026-12-26. The scope is syntactic validity only: not whether the output is correct or complete. The case that raised it: a site builder emitted links nested inside links, which HTML does not allow, and browsers split each card apart to recover. A link to a page that was never published is outside this item, because the markup around it is still valid.

What the library says today, read in full for `swe`, `tdd` and `code-review` and searched across the rest: `swe` has no rule on the validity of what a component emits. `tdd` covers malformed input, never malformed output. `code-review` asks whether external inputs are validated, not outputs. `remote-client-etiquette` Section 2 has the nearest rule ("Send strictly. Emit valid requests"), for clients of services the team does not own only.

Dispatched against this item's own Outcome: the backlog's containing outcome covers the backlog-loop work (W-0052 to W-0057), not these skills.

### Notes

2026-12-26: Refined by a fresh refiner: ready, no open question. Its hard cases (repairing parsers, nesting, streams, embedded text, passed-through content, no validator, work `tdd` exempts) go in the brief. Started. Brief: dispatched against its own Outcome. Review call: independent (`feedback`), because both skills are foundations that other skills and two consuming repositories (Research, Dead-Catalogue) load, so a defect reaches far.
2026-12-26: Done. Evidence: `swe` 1.3 and `tdd` 1.3 each carry the Output Rule ahead of their numbered or cycle sections; `swe` 6.3 rejects a design that can emit invalid output, and `tdd`'s checklist requires a test per producer that fails on it. Reviews: first fresh reviewer Fail (4 Major, 2 Minor), all applied; it walked six producers through both skills and ran two strict parsers that accept a link inside a link and a stray CSV quote, so the oracle must now be shown to reject each rule it guards. Second fresh reviewer Fail (1 Major, 2 Minor): the stream clause asked for completeness, now limited to syntax. All three applied as the reviewer wrote them, not re-checked. Consumers: Research and Dead-Catalogue load both skills through the submodule and nothing there breaks. Between-item check: the containing outcome does not cover this item, so no done-when condition moves.

---

## W-0061

status: done
created: 2026-12-28
updated: 2026-12-28

### Outcome

A web site that breaks either of two foundations fails a review made with `interface-design`:

1. **The web as designed.**
   - *Meaning first.* The site decides which things it is about. Each has one lasting main address, and the page there says which thing it is. A thing the pages name, count or compare but give no address is reported, unless the site states why.
   - *Then links.* Things that can be linked to are linked to: a name a reader could follow to the thing is not left as plain text. A link's words name what it leads to and nothing else. A page that relies on an outside source links to it. A link elsewhere on the page is no reason to leave a name plain where the reader meets it; a repeat in one passage is the author's judgement.
   - *Links say how things relate.* The words of a link, or its label, say what it leads to and how that relates to this page, with `rel` added where the HTML standard has a value for it.
   - *The right control.* Going to a known thing is a link. Choosing or searching is a form or picker that ends at an address. A button only changes the current view or acts on something. When a control moves the page to another thing, the address, the content and Back follow.
2. **Idioms.** The site does what the web already does, then what the site already does. Controls that do the same job, such as previous and next, use the same element, the same label pattern and the same position on every page, and say in visible words what they do.

It is met when all of these hold:

- Two reviewers working apart, given only the skill and the pages named in Context, built from Dead-Catalogue commit 3014805, both report all six faults listed there.
- The same two reviewers, given those pages with the six faults corrected, report none of the six. Anything else they report is a real fault, and goes on the Dead-Catalogue backlog.
- A reviewer given only `swe` reports fault 1 as a resource that is named but not linked.
- `swe` and `interface-design` together are no longer than before the change (8,888 words by `wc -w`, at d95dbec).

### Context

The library lacks two foundations: using HTML and the web as designed, and idiom and consistency after Krug's *Don't Make Me Think*. The change replaces text; it adds no section.

**The six faults** (Dead-Catalogue 3014805, read in the source, not on the rendered pages):

1. State, month, season and people pages print the first show, last show and busiest year as plain text (`src/grouppages.py`, `facts`). Each show and year has an address.
2. A show page prints its place as plain text among its facts (`src/showpages.py`, `_facts`). The state is linked, but only in a list further down.
3. Previous and next on One show and Year in review are buttons run by a script (`docs/js/show.js`, `docs/js/years.js`), though each show and year has an address.
4. Those buttons show only an arrow, and the links on show pages show only an arrow and a date. The words previous and next are not on any of them; the buttons carry them for screen readers only.
5. Previous and next come in three forms: arrow buttons on One show and Repertoire, arrow buttons of another style on Year in review, and dated links on show pages.
6. A show has two addresses, its show page and One show. The built pages link a show to the first, and Year in review, Runs, Song length, Lineup and Weekdays link it to the second.

**Why Fielding being in `swe` did not prevent this, and the reviews did not catch it:**

- `swe` Section 2 frames resources and links as API design. Its only failure mode for them is an HTTP JSON API without links. It applies to a "claimed REST design", so nobody building a site reaches it. It also lets a design leave links out if that is documented.
- `interface-design` P3(d) tests controls that open another page. A name printed as plain text is not a control, so no check looks at it. A button that redraws the page in place can escape it too.
- P3 cites Nielsen's heuristic 4, consistency and standards, but checks only the standards half. Section 5 runs every check one screen at a time, so nothing compares two pages.
- The Output Rule and Dead-Catalogue's markup check cover syntax only. A page with no links is valid HTML.
- The show pages' own item listed which links to make. The check on it was that those links were there and resolved, so a link nobody listed could not fail.
- The new pages were required to pass the `interface-design` checks, and their review passed after fixes. The record does not show whether P3 was scored. As written, it would not have caught faults 1 and 2.

**What each foundation replaces:**

- **The web as designed:** in `swe` Section 2, make the uniform interface apply to anything served on the web, pages first; fold the properties in the 2.2 table into 2.1 and remove the table. Remove or correct four statements Fielding's texts contradict or do not contain: that HTTP is a transport and an HTTP API without hypertext is an equal choice; that the server drives state transitions (the client does, by choosing among the links and forms it is given); that hypermedia may be left out if documented (then it is not REST, and should not be called that); and "resources are nouns, methods are verbs". In `interface-design`, replace P3(d) with the first foundation.
- **Idioms:** widen P3 from "don't break the native experience" to following the web's idioms and then the site's own. Keep its scroll, back and zoom checks, and add one check that compares pages. No fourth principle.

**What would catch it next time:**

- *Things:* list what the pages name, count or compare, and the main address of each. Open each address and see that it says which thing it is.
- *Links:* look through the finished pages for those things named outside a link. A plain text search misses abbreviations ("NY" for New York) and text drawn by a script, so the list needs each form a thing is written in.
- *Controls:* list every control on the site by the job it does, then compare the entries for each job.

A skill is text and enforces nothing. Enforcement is a check in each consuming repository's build, as its own item there.

**Sources read:**

- Berners-Lee: [Axioms](https://www.w3.org/DesignIssues/Axioms.html) (anything significant should have a URI; without one you cannot refer to it), [Linked Data](https://www.w3.org/DesignIssues/LinkedData.html) (name things with URIs, return something useful, link to others, and use judgement on which links to make), [Cool URIs don't change](https://www.w3.org/Provider/Style/URI) (lasting addresses), [Principles of Design](https://www.w3.org/DesignIssues/Principles.html) (least powerful language), [Links and Law](https://www.w3.org/DesignIssues/LinkLaw.html) (a normal link is a reference and the words around it carry the meaning, a later view than the typed links of the [1989 proposal](https://www.w3.org/History/1989/proposal.html)).
- Fielding: thesis [5.2.1.1](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) (what a resource is), [6.1 and 6.2.1](https://ics.uci.edu/~fielding/pubs/dissertation/evaluation.htm) (a web application is a network of pages moved through by selecting links; the author must make an identifier identify what is meant), [REST APIs must be hypertext-driven](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) (the client moves by selecting choices present in the page; links and forms are distinct controls; standard relation names), [It is okay to use POST](https://roy.gbiv.com/untangled/2009/it-is-okay-to-use-post) (every important resource has a URI).
- Neither man's texts cover idiom within a site; that rests on the sources below.
- HTML standard: [elements and attributes](https://html.spec.whatwg.org/multipage/dom.html) must be used only for their intended meaning; [a link](https://html.spec.whatwg.org/multipage/links.html) is a connection between two resources, and `rel` has `prev` and `next` for a sequence.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) 3.2.4 Consistent Identification (AA): components with the same function are identified consistently across a set of pages. As a published standard it can back a rule in Section 2 instead of canon.
- Nielsen (1994), [heuristic 4](https://www.nngroup.com/articles/ten-usability-heuristics/): be consistent within the product and with industry conventions.
- Krug (2014), *Don't Make Me Think, Revisited*, in part: the publisher's [excerpt](https://www.peachpit.com/articles/article.aspx?p=2209309) (a user should never have to wonder whether something is clickable) and [sample pages](https://www.ciscopress.com/content/images/9780321965516/samplepages/0321965515.pdf) (contents, chapter 4, index; links should clearly identify their target). The pages on conventions (29 to 33) and navigation (from 54) are not in the free samples and were not read. Do not cite Krug for consistency until they are.

### Notes

- 2026-12-28: Added and refined; no skill changed. Held at needing_refinement while the two foundations are checked: do not dispatch before then.
- 2026-12-28: Kept as one item: both foundations change the same principle and are shown by one review of one site.
- 2026-12-28: Independent review of the draft: not ready, eight findings. Applied: the corrected pages no longer have to be free of every other fault, a control that redraws in place is covered, mentions cover abbreviations and script-drawn text, ambiguous phrases replaced, the account of the reviews corrected, and the 2.2 table is folded in before it is removed. Not applied: moving the sources out, because the item rests on the primary texts and a reader needs them to check it. Not re-checked since.
- 2026-12-28: Cases the build must settle: a name on its own page (no link to itself); a name inside a row that is already one link (HTML forbids a link inside a link); a thing with no address yet, such as a venue (the consuming site decides what gets one).
- 2026-12-28: Reviewed against Berners-Lee's and Fielding's texts, because the first foundation rests on them. Two agents reviewed the item apart, each from one man's primary texts only (13 and 8 texts); these are readings of the writing, not the men's views. The passages relied on were checked against the texts. Both found: things and addresses come before links; "a button is for everything else" was wrong; and swapping a scripted button for a link is no fix if the page does not follow the address (Year in review would not). All applied. Settled between them: Berners-Lee puts a link's meaning in its words and Fielding in standard relation names, so the rule asks for both; Berners-Lee wants outside links generally, kept here to sources so that reviewers can agree. 
- 2026-12-28: Replaces the case above on things with no address: the default is that a thing the pages name, count or compare gets one, and a site that puts it off says why.
- 2026-12-28: Refined to ready. Started. Brief: dispatched against its own Outcome (the containing outcome covers the backlog-loop work). Review call: independent (`feedback`), because two consuming repositories (Research, Dead-Catalogue) load both skills and `swe` is a foundation other skills use. Dead-Catalogue's own items fixed faults 1 to 5 after commit 3014805, so the corrected pages for the second test start from its later version, with fault 6 corrected in a throwaway copy.
- 2026-12-28: Two changes during the build. (1) An earlier wording required a link on every mention. Removed: the rule is that things that can be linked to are linked to, with no count, because repeats are the author's judgement. (2) A rule that a page must not be empty until a script runs is out of the Outcome, the faults and the skill text. It is a design choice for each site: Dead-Catalogue has made it (the build writes the content into the page), and it is not a general rule here.
- 2026-12-28: First run on the site at 3014805. The reviewer given only `swe` reported fault 1. Of two reviewers given `interface-design`, both reported faults 3, 4 and 5; one reported all of fault 1 and the other only its busiest year; one reported fault 6; neither reported fault 2. Cause: the wording let a link further down the page excuse a plain name, and did not say that the link's own words must name a second view. Both reworded, and Back now applies to moving to another thing, with settings left to check (b). Retested with fresh reviewers.
- 2026-12-28: Retest on the site at 3014805: two fresh reviewers, given only `interface-design`, each reported all six faults. First run on the corrected pages failed: the throwaway copy still sent One show's previous, next and On this date links to a show's second address, and still placed previous and next differently between pages, and both reviewers reported it. With those corrected, the same two reported none of the six.
- 2026-12-28: Independent review (`feedback`) of the finished change: Fail, two major, five minor, one suggestion. Applied, except: the cost of code on demand (scripts are out of this item) and "one main address" not being Fielding's term (the reviewer left it optional). Recheck: Pass, two minor, both applied in its own words. The two page reviewers then rescored against that last wording without browsing again: no change to the six on either version.
- 2026-12-28: Done. Evidence: the two page tests above; the reviewer given only `swe` reported fault 1; the two files are 8,888 words together. Known limit: the skill does not say which kinds of thing a site is about, or when two choosers do the same job, so reviewers still differ on findings beyond the six. Consumers: Research and Dead-Catalogue pin the commit before this one, and neither refers to the sections that moved. Between-item check: the containing outcome does not cover this item.
- 2026-12-28: Still open on Dead-Catalogue, for its own backlog: fault 6 in the site's real source, venues with no address, names left plain on Lineup, Year in review and Song length, sources named without a link, a search on Repertoire that leaves no address, and Back after choosing a show, year or song.

---

## W-0062

status: done
created: 2027-01-02
updated: 2027-01-02

### Outcome

An agent given only a skill from this library can model or review what exists in a domain and how it relates, and a person working with it learns the design principles from the steps themselves.

It is met when all of these hold:

- A fresh agent given only the skill and the review case in Context reports all eight faults planted in it, each with the principle it breaks.
- A fresh agent given only the skill and the modelling case in Context models being a tribute act as a relation between two bands, keeps a tune played once in the model, and raises the open decision as one question whose plain yes and plain no each mean one thing.
- Each principle that decides something in those two outputs is explained in plain words, tied to the case in hand, the first time it is used.
- The skill passes the `skill-author` checklist and an independent review, and `system-design`, `swe` and the new skill each say where the boundary between them lies.

### Context

The library has no skill for this. `system-design` Step 2 lists entities and what makes two records the same, as a step in dividing a system among owners. `swe` designs software once the domain is understood. Neither says how to decide what exists.

**What modelling the live-music domain in Dead-Catalogue showed** (its `docs/ontology.md` and `research/W-0181` to `W-0184`):

- A rule for when two things are the same one was used as a test for whether a thing exists, and things that occur once fell out.
- Two kinds of band turned out to be relations: one between two bands, one between a person and a band.
- A count of shared members was tried as a criterion and failed. What the band was formed for decided it.
- A broad concept that fitted everything ruled nothing out.
- Each fix to one rule put it in conflict with another, which showed only when every case was run again.
- Choosing the word before the concept, and measuring ideas against the data already held, both cost rework.
- A decision put as two questions got an answer that fitted both with opposite meanings.

**Public skills read, none of which fits:** [claude-ontology-skill](https://github.com/01clauding/claude-ontology-skill) produces TypeScript types. [ontology-skill](https://github.com/mepuka/ontology-skill) is a set of skills tied to OWL, the BFO upper ontology and a file layout; its conceptualizer has role-against-type checks and no step for writing identity rules. [open-ontologies](https://raw.githubusercontent.com/fabio-rovai/open-ontologies/main/skills/ontology-engineering/SKILL.md) covers tooling.

**Sources:**

- Guarino and Welty, [An Overview of OntoClean](https://pubs.dbs.uni-leipzig.de/dc/files/GuarinoWeltyOntoCleanv3.pdf): essence and rigidity, identity (kept apart from membership), unity, dependence, and the limits they put on "is a kind of". Read through extracts, because the file could not be downloaded whole.
- Noy and McGuinness, [Ontology Development 101](https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html): questions the ontology must answer, no one correct model, iteration, a class against a property value.
- Gruber, [Toward Principles for the Design of Ontologies](https://tomgruber.org/writing/onto-design.pdf): clarity, coherence, extendibility, minimal encoding bias, minimal commitment.
- Guarino, Sales and Guizzardi, [Reification and Truthmaking Patterns](https://doi.org/10.1007/978-3-030-00847-5_13), and W3C, [Defining N-ary Relations](https://www.w3.org/TR/swbp-n-aryRelations/): when a relation should be treated as a thing.

**Review case** (a draft for a hospital, with eight planted faults): 1, Patient is a kind of thing with Person beneath it. 2, a Treatment exists only when two sessions follow the same plan. 3, Frequent Visitor is a kind of person, with four visits a year as the test. 4, Referring Doctor is a kind of doctor. 5, a Care Team is the list of people on it, and is also said to survive changes of staff. 6, a Case is "anything to do with a patient's care". 7, a Ward is defined by the columns of the bed table. 8, a Visit needs a doctor, "except for blood tests".

**Modelling case**: bands, people, tunes and concerts in a town. One band exists to play another's music, one tune was played once, people join and leave bands, one person plays in two. Left open on purpose: whether a band that changes its name and every member is the same band.

### Notes

- 2027-01-02: Added and refined to ready; started. One slice: one new skill with its library records. Brief: dispatched against its own Outcome, because the containing outcome covers the backlog-loop work. Review call: independent (`feedback`), because Research and Dead-Catalogue load this library, and a wrong principle would spread into every model made with it.
- 2027-01-02: Built as `ontology-modelling`. First test, two fresh agents given only the skill and one case each: the reviewer reported all eight planted faults, each with its principle; the modeller met every part of the second test. Both explained each principle on the case in hand.
- 2027-01-02: Independent review (`feedback`): Fail, three major, six minor. The worked example filed an identity point under unity; two sections placed a role differently; the description drew plain lookups away from `research`. All nine fixed, with four changes from the test agents' notes. Recheck by the same reviewer: Pass, with one suggestion on the meaning of "open", applied in its wording and not rechecked.
- 2027-01-02: Both tests repeated with fresh agents on the fixed text. All eight faults reported again. The tribute act is a relation, the tune played once stays, and the open decision is one question with a clear yes and no. Done.
- 2027-01-02: Known limits: no agent was run without the skill for comparison, so the tests show that the skill works and not how much it adds. The test cases were written by the skill's author. OntoClean was read through extracts only. Consumers: Research and Dead-Catalogue pin an earlier commit and get this at their next update. Between-item check: the containing outcome does not cover this item.

---

## W-0063

status: active
created: 2027-01-02
updated: 2027-01-02

### Outcome

A pull request whose commits or title carry an AI session link or AI credit line fails a check, and those lines are taken out of its description. A push to main carrying one shows a failed run.

### Context

AI tools add session links and AI credit lines to commits and pull request text by default, so each repository needs the refusal enforced, not only written down. The check itself is the reusable workflow in the Research repository (W-0101 there).

### Notes
