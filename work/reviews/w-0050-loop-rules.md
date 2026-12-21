# W-0050: backlog skills against the owner's loop rules

Read on 2026-12-21. Line numbers are at Skills `f1c8c45` (`backlog-worker` 2.2, `backlog-manager` 1.3). The overlay is the owner's personal `backlog-worker` layer: Personal-Model main (plugin 0.1.25) and the copy sessions actually load (0.1.24).

Layers, by the owner's layering rule: the public skill holds what any user of the library needs and works alone; the personal overlay holds this owner's preferences and standing permissions; the consuming repository holds its own phase outcome, objective and checks.

## Summary

| Rule | Status |
|---|---|
| 1. Every ask goes on the backlog first | Overlay has it on main, but sessions load a copy without it; enforced only in Dead-Catalogue, and not yet merged there |
| 2. Refined where needed | Gap: a named item that needs refinement is worked as is |
| 3. Worked with the relevant skills | Covered |
| 4. Thin slices | Covered (W-0047); not yet seen in use |
| 5. No over-testing | Covered (W-0047) |
| 6. Refocus on phase outcome and overall objective between every item | Gap: no between-item check, no objective anywhere, no phase done-when |
| 7. Independent review | Partly: a single self-reviewed item can ship unreviewed |
| 8. When stuck, ask or run a persona vote | Gap: no vote; the worker stops |
| 9. Groom, review and reorder | Gap: the manager forbids reordering and has no groom command |

## 1. Every ask goes on the backlog first

Covered by: Skills `AGENTS.md` line 5 ("Work that is not on the backlog goes on it first"); overlay line 14 on Personal-Model main, added in `e327534`.

Gaps:

- **1a. The overlay line is not live.** The overlay loaded in this session is 0.1.24 and has no backlog-first line; main is 0.1.25. Change: no text change; the owner runs "Check for updates" on the personal plugin so the 0.1.25 overlay loads. Layer: personal overlay (shipping it).
- **1b. Nothing enforces it** in Skills or Personal-Model. Only Dead-Catalogue has one: W-0096 is done on its PR 11 (`.github/workflows/backlog-check.yml`, every commit names an item), not yet on its main. Change: the same commit check in each repository. Layer: consuming repository. Conflict: Skills `AGENTS.md` says "Do not add dependencies, build tools, linters"; a workflow file needs the owner's exception.
- **1c. `backlog-manager` excludes exploratory work.** When Not to Use, line 19: "When the work is exploratory and outcomes cannot yet be stated (use a notes file instead...)". That sends discovery off the backlog. Change: replace the exclusion: an exploratory ask gets an item whose Outcome is the written finding (as W-0050 does), and where the repository keeps a separate research backlog (Research's `Research/backlog/`, its `.github/copilot-instructions.md` lines 39 and 49), the ask goes there. Layer: public.

## 2. Refined where needed

Covered by: `backlog-manager` Refine (lines 168-177); `backlog-worker` Step 3, "No ready item" (line 64).

Gap: Step 3 line 62 takes "the item named by the user" without checking its status. The refinement path runs only when no ready item exists, and Start (manager lines 201-206) checks no status either. Step 4 line 82 is a partial net: when no checklist with observable predictions can be written, the item goes to a fresh agent and may be Returned. So an untestable Outcome is caught only if planning fails, not by a status check. The 0.1.25 overlay line 14 says "refine it if its Outcome is not testable", which is not live (1a). Change: Step 3 refines the selected item, through the fresh-agent path, whenever its status is `needing_refinement`, named or not. Layer: public.

## 3. Worked with the relevant skills

Covered by: Composability (line 40); Step 4 gives each checklist step its sub-skill (line 79); Step 2 checks each is available (line 54). No gap.

## 4. Thin slices

Covered by: Step 4 line 74 ("Plan the thinnest slice that meets the Outcome end to end"); Refine line 175 (one result per item). No gap in text. W-0047's own note: "Not yet shown: an agent actually returning to the phase outcome in a real rat hole."

## 5. No over-testing

Covered by: `tdd` lines 28, 229, 231-233 (required behaviour through the public interface; each test names the rule it guards). No gap.

## 6. Refocus on the phase outcome and the overall objective between every item

What the skills do now:

- At pickup: Step 3 line 62 reads the phase outcome; the start line names it (line 30).
- During an item: Step 5 line 96 restates the item Outcome and phase outcome only "Before any step not on the checklist ... and after two failed attempts at one step".
- Between items: Step 7 line 124, "Work the next item only if the user said to continue." No check of the closed item's result against the phase outcome, and none of whether the next item still serves it. The overlay's continue line (line 12) removes the stop and adds no check, so in this owner's sessions items run back to back with no refocus.

Gaps:

- **6a. No between-item check.** Change: a step in Step 7, before the next item: state what the closed item changed against the phase outcome's done-when conditions and the overall objective; when the phase is done, stop and report; otherwise confirm the next item in order still moves the phase outcome, and when it does not, propose a reorder (9). Layer: public. The overlay's continue line then runs through this check without change.
- **6b. No overall objective.** Neither skill names one. `backlog-manager` line 107 names only "the current phase outcome" for the section above the items, and the worker reads only that (line 62). Dead-Catalogue's Guiding Policy has a Diagnostic and Policy the worker never reads. Change: line 107 allows the section to state the overall objective and the phase outcome; Step 3 and the new 6a step read both. Layer: public.
- **6c. No phase done-when.** The skills do not ask the phase outcome to say when the phase ends. Dead-Catalogue phase 1 has 11 conditions; phase 2 (branch `claude/project-thread-i2uds1`, lines 55-72, not yet on main) has an Outcome and a Refocus line but no conditions that end it. Change: line 107 asks for done-when conditions; Dead-Catalogue phase 2 gets them from the owner. Layer: public for the format, consuming repository for the content.
- **6d. Skills has nothing to refocus on.** `work/backlog.md` here has no phase outcome or objective section, so even with 6a a worker in this repository reads nothing. Change: the owner states one. Layer: consuming repository; the manager allows only the owner to set it (line 107).

## 7. Independent review

Covered by: Step 6 (lines 102-108); overlay line 11 batches one reviewer over several self-reviewed items.

Gap: Step 6 lets the worker skip a reviewer when it predicts the answer (line 48, 105), and the overlay's batch rule applies only "When several small items are self-reviewed". One self-reviewed item, or the last one of a session, reaches a PR with no independent review. Change: overlay, every self-reviewed item gets an independent reviewer, alone or in a batch, before it is reported done. Layer: overlay. The public expected-value rule stays, because it is right for a library user who has not asked for review of everything.

## 8. When stuck, ask or run a persona vote

What the skills do now: Step 5 line 98 resolves unknowns from the repository, research or a `research` sub-agent, then "Stop at the first blocker"; Interaction Protocol line 32, "Report a blocker in one sentence and stop". The overlay's line 17 sends a second varied agent only when a refiner says not ready on a design question. No skill runs a vote; `adversarial-review` (opposing roles and a synthesis) is the closest and the worker names it only for irreversible or outward-facing items (line 40, 105).

Gap: on a judgement call (not a missing fact), the worker stops. Change, in two layers. Public: Step 5, when the blocker is a judgement rather than a missing fact, run `adversarial-review` with varied roles and put its synthesis to the user with the question, so the stop carries a recommendation; this leaves lines 12 and 26 (decisions only the user can give) as they are. Overlay: act on a clear verdict without asking and record it with `Note`; ask the owner only on a split verdict, a preference, an approval or an irreversible step; vary the roles' framing, information and model per the Independence rule. Acting on the agent's own vote is this owner's autonomy preference, so it does not go in the public skill.

## 9. Groom, review and reorder

What the skills do now: `backlog-manager` lines 110-115, "Items appear in creation order. Order represents priority. ... Items are never silently reordered"; Constraints lines 254 and 257, "No reordering", "No autonomous prioritization". There is no command to reorder or groom, so priority is fixed at creation: every new ask lands last and even the owner cannot move it through the skill. Next (line 195) returns the first ready item in file order.

Dead-Catalogue works around this with an "Order (groomed 2026-12-21)" list inside the phase section (branch `claude/project-thread-i2uds1`, lines 62-72). `Next` ignores that list.

Gaps and changes:

- **9a.** Separate priority from creation order: items stay in creation order; an Order list above the items sets priority; `Next` returns the first `ready` item the list names as a bare ID outside any waiting or deferred group, then falls back to file order. Dead-Catalogue's list today groups IDs and has "Waiting on the owner" and "Deferred" groups, so it needs that rule stated, or a flatter list. Layer: public.
- **9b.** Add a `Groom` command: check each open item against the phase outcome and objective, and propose Refine, Archive or a new Order; apply only on the user's ask. Add a `Reorder` command that writes the Order list on the user's ask. These contradict lines that must change with them: line 107 ("Never edit it from a command", so the Order list needs its own place or an exception), line 34 (no prioritisation opinions unless `Next`), Constraints lines 254 and 257, and Failure Modes lines 282 and 284. Layer: public.
- **9c.** Whether the worker may reorder or groom without asking (from the 6a check) is the owner's call. If yes, that standing permission goes in the overlay. Layer: overlay.

## Coordinator's earlier read, checked

- Step 5 line 96, Step 7 no phase re-check, no overall objective, the between-items refocus only in Dead-Catalogue phase 2 line 57, phase 2 without done-when: all confirmed. Phase 2 is on branch `claude/project-thread-i2uds1`, not on Dead-Catalogue main.
- "The overlay adds only 'continue to the next item without asking'": wrong. The overlay has ten lines (learnings record, independence, owner asks, batch review, continue, report action, backlog-first, load the manager, consumer check before public changes, refiner disagreements).

## Independent review

A fresh reviewer given the Outcome, this report and the sources returned Pass with changes: two Dead-Catalogue line references, the rule 2 gap overstated (Step 4 line 82 missed), 9a silent on grouped and deferred entries, 9b not naming the manager lines it contradicts, 1c not checking Research's separate research backlog, 8 putting an autonomy preference in the public layer, 1a's layer, 6b overreading line 107, and Dead-Catalogue's check being done rather than in progress. All nine are applied above.
