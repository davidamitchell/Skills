---
name: backlog-manager
version: "2.0"
description: Manages an outcome-focused backlog stored in a single markdown backlog file and
  dispatches its items. Handles command-driven operations to add, refine, list,
  start, complete, archive, groom and reorder work items, and runs the dispatch loop that hands one
  item at a time to `backlog-worker` and checks each result against the outcome the
  items serve. Use when asked to manage a backlog, add work items, check what to work
  on next, or work the backlog.
---

# Backlog Manager

## When Not to Use

- When the task is to perform the work one dispatched item describes: use `backlog-worker`, which this skill's Dispatch hands the item to
- When the project requires complex dependency tracking between items
- When multiple people need concurrent write access (this is a single-file, single-user system)
- When risk tracking, resource allocation, or sprint planning are required
- When the repository keeps a separate backlog for research questions and the ask is exploratory (its result is a finding, not a change): add it there, following that repository's instructions and numbering

---

## Interaction Protocol

**On ambiguous commands**, ask before acting:

- If `Add` input lacks a clear outcome, ask: "What does success look like for this item?"
- If `Refine` input is unclear, ask which specific aspect to improve: Outcome, Context, or Notes

**Output style**:

- `List` and `Next`: plain text only, no commentary
- All other commands: confirm the action taken in one sentence, then show the updated item
- Do not volunteer prioritization opinions or suggest what to work on unless `Next`, `Groom` or Dispatch is running; Dispatch reports as its own section says

---

## Inputs and Outputs

**Input**: A command string (`Add`, `Refine`, `Return`, `Note`, `List`, `Next`, `Reorder`, `Groom`, `Start`, `Complete`, `Archive`) with an optional item ID and description, or a request to work the backlog (Dispatch)  
**Output**: Confirmation of action and/or formatted item(s) from the backlog file; for Dispatch, one brief per item and a between-item check after each  
**Composability**: Receive items from `strategy-author`, `system-design`, `system-model`, `ontology-modelling` and `assumption-mapping`, each supplying one Outcome and Context per item; use `research` to inform item context; hand each dispatched item to `backlog-worker`, which works it and returns it

---

## 1. Source of Truth

All work is stored in one backlog file. Find it in this order:

1. The location the consuming repository's instructions name
2. `work/backlog.md` at the root of the consuming repository, not inside the skills library's own directory
3. Ask the user

Create the file only when none of these exists and the user or the repository's instructions have confirmed the location. Never create a second backlog beside an existing one.

The file is the only source of truth. Read it fresh at the start of every session.
No reliance on memory.

---

## 2. File Structure

The file is an ordered list of work items using this format:

```md
# Backlog

---

## W-0001

status: needing_refinement
created: 2026-02-21
updated: 2026-02-21

### Outcome

Clear, observable end state. Must describe what is true when complete.

### Context

Optional background or rationale.

### Notes

Free-form thinking.

---

## W-0002

status: ready
created: 2026-02-22
updated: 2026-02-22

### Outcome

System supports distributed rate limiting across horizontally scaled nodes.

### Context

Current limiter is instance-local.

### Notes
```

Allow one section above the first item, under any heading, that states the containing outcome: the larger result the items serve (a phase, a release, a goal, or anything else the user names). The section holds:

- **Outcome**: what is true when this body of work ends
- **Done when**: numbered conditions, each observable, that together say the Outcome is met
- **Objective** (optional): the wider goal the Outcome serves
- **Order** (optional): the priority list, a markdown list with one item ID per entry, highest first. IDs listed after an entry reading `Waiting` or `Deferred` are kept for reference and never dispatched. Only `Groom` and `Reorder` write it; `Groom` rewrites a priority list in any other shape into this one

Items serve the containing outcome. Never edit the Outcome, Done when or Objective from a command; change them only when the user asks.

Rules:

- Items appear in creation order in the file, and the file order never changes.
- Priority is the Order list when the backlog has one; items it does not name follow in file order. Without an Order list, file order is priority.
- IDs are sequential and never reused.
- Items are never deleted.
- Priority changes only through `Groom` or `Reorder`, with the reason recorded on each moved item.

---

## 3. Allowed Status Values

- `needing_refinement`
- `ready`
- `active`
- `done`
- `archived`

No other statuses are permitted.

---

## 4. Outcome Standard

Every item must contain a clear Outcome section.

Outcome must:

- Describe an observable result
- Avoid describing tasks or implementation steps
- Avoid vague language
- Be testable in principle

If an added item does not meet this standard, it must default to `status: needing_refinement`.

---

## 5. Commands

### Add

```
Add: <title or description>
Add: Outcome: <outcome> Context: <context>
```

Action:

- Generate next sequential ID
- Create new item at end of file
- Set `status: needing_refinement`
- Set `created` and `updated` to today
- When the caller supplies an Outcome and Context, keep both verbatim; otherwise convert the input into a clear outcome statement if possible
- If clarity is insufficient, preserve the original text under Notes and leave Outcome minimal

An exploratory ask, whose result is a finding rather than a change, is added like any other: its Outcome is the written finding, naming the question it answers, what bounds the answer, and where the finding is recorded (the item's Notes when nothing else is named). Never keep it in a notes file outside the backlog.

One Add creates one item. A skill handing over several items (for example `strategy-author`'s committed actions, or probes from `system-design`) calls Add once per item in the order it supplies. Do not decompose. Do not infer scope beyond the text.

---

### Refine W-XXXX

Action:

- Improve Outcome clarity
- Remove ambiguity
- Move supporting material into Context or Notes
- Keep the item to one thin slice: one result that can be observed end to end. When the Outcome bundles several results, keep the first result it names; Add each other result, in the Outcome's own words, as a new item
- Change status to `ready` only if the outcome is specific and observable
- Update `updated` date

---

### List

Action:

- List all items as: `W-XXXX – status – first line of Outcome`
- Preserve file order
- No commentary

---

### Next

Action:

- Return the first `ready` item in priority order (Section 2), skipping IDs under `Waiting` or `Deferred`
- If none exist, return the first item with `status: needing_refinement` in the same order
- No reprioritization

---

### Reorder W-XXXX <position>: <reason>

Action:

- Move the item to the given position in the Order list, creating the list from the current priority if none exists
- Append the user's reason to the item's Notes as a dated line
- Update `updated` date

Apply only when the user asks; the user's reason stands in for one against the containing outcome.

---

### Groom

Action:

- Read the containing outcome and every open item (`needing_refinement`, `ready`, `active`)
- For each open item, propose its position in the Order list and, where needed, a `Refine`, with one reason against the containing outcome. An item that serves another outcome goes under `Deferred`, not `Archive`. Propose `Archive` only when the item's result is no longer wanted at all
- For each Done when condition no open item moves, propose an `Add` with the Outcome that would move it, followed by `Refine` when that Outcome already meets the Outcome Standard
- Present the proposals as one list, one line per item: ID, action, reason. Apply them only when the user asks, or when the consuming repository's or the user's instructions grant standing permission to groom
- Record each applied change's reason as a dated line in the item's Notes, creating the section if it is missing, and update the item's `updated` date. Remove archived items from the Order list

---

### Start W-XXXX

Action:

- Change status to `active`
- Update `updated` date

---

### Complete W-XXXX

Action:

- Change status to `done`
- Update `updated` date

---

### Archive W-XXXX

Action:

- Change status to `archived`
- Update `updated` date

---

### Return W-XXXX: <reason>

Action:

- Change status to `needing_refinement`
- Append the reason to Notes as a dated line
- Update `updated` date

Apply to a ready or active item whose Outcome cannot yet be met as written.

---

### Note W-XXXX: <text>

Action:

- Append the text to Notes as a dated line
- Update `updated` date

Do not change status, Outcome or Context.

---

## 6. Dispatch

Dispatch works the backlog one item at a time. This skill owns the loop; `backlog-worker` owns only the item it is given.

1. **Read the containing outcome.** Read its Outcome, Done when conditions and Objective. When the backlog states none, ask the user for one before dispatching. When the user declines, dispatch against each item's own Outcome and say so in every brief.
2. **Select.** Take the first of these that exists:
   - an `active` item whose recorded dependency (a research or spike item, or a question to the user) is now done or answered; brief it with that result
   - an item a triage (step 7) sends back or adds
   - the item the user named
   - the first `ready` item in priority order (as `Next` gives it), then the first `needing_refinement` item in the same order, skipping any item this run has already held back

   When nothing is left to select while Done when conditions are unmet, stop: report which conditions are unmet and why no item moves them, ask any open questions to the user, and run `Groom` as a proposal.
   When the selected item is `needing_refinement`, whether named or next, refine it before any work starts: give a fresh agent the item, the containing outcome with its Done when conditions, and the context the user supplied; it proposes a sharpened Outcome and a ready or not-ready verdict.
   - Ready: `Refine` it with that Outcome and continue to step 3.
   - Not ready because of a user decision that can be separated: scope the Outcome to exclude it, `Add` the decision as a new item, `Refine` the scoped item and continue.
   - Not ready otherwise: `Note` the open question on it, hold it back for this run, and select again.
3. **Brief.** Write the brief: the item, its Outcome, the containing outcome, and the Done when conditions this item moves. When you cannot name one it moves, do not dispatch it: `Note` the reason on it, hold it back for this run, and select again.
4. **Decide review.** Add to the brief whether the item's work needs an independent review, and why, judged by its materiality and impact:
   - How much it changes, and how far the change reaches (other files, other skills, other repositories that consume it)
   - Whether it is outward-facing or hard to undo
   - What a defect that self-review misses would cost

   When the consuming repository's instructions require a review, call for at least that. Otherwise call for independent review when any of these is high; call for self-review only when all are low, and say which are low. Name the review skill: `code-review` for code, `feedback` for other work, `adversarial-review` when the work is outward-facing or hard to undo. When several items in a row change the same files, one independent review over them together may stand for each; say so in each brief.
5. **Start and hand over.** `Start` the item unless it is already active, and give `backlog-worker` the item and the brief.
6. **Check between items.** When the worker returns the item:
   - When the worker returns the item stuck, triage it (step 7) instead of the checks below.
   - Confirm the worker's evidence covers every part of the item's Outcome. When it does, `Complete` the item; when it does not, `Return` it with what is missing. When the same item is returned a second time in one run, ask the user instead of refining it again.
   - State what the item changed against each Done when condition, by number.
   - When every condition is met, stop and report the containing outcome as met, and run `Groom` over the open items that remain as a proposal.
   - Otherwise go back to step 2 without asking, unless the user said to stop after one. Step 3 holds back any item that no longer moves the containing outcome.

7. **Triage a stuck item.** In one `Note` on the item, record the worker's question, the route chosen and why. Check the routes in this order and take the first that fits; when the same item comes back stuck a second time, ask the user:
   - **A preference, an approval, or an irreversible or outward-facing step**, even when a judgement call is part of it: ask the user in one sentence with the options. Leave the item active, and dispatch the next item that does not depend on the answer.
   - **An unknown** that evidence can settle: `Add` a research or spike item (in the separate research backlog when the repository keeps one, per When Not to Use) whose Outcome is the answer, `Refine` it to ready, `Note` the dependency on the stuck item, and send the new item to step 2 next; its brief names the stuck item and the condition it moves through it. A research item placed in a separate research backlog is worked by that repository's own process: do not dispatch it; wait for its finding. A spike, which builds something to learn, stays on this backlog.
   - **A judgement call** the facts do not settle: run a persona vote with `adversarial-review`, giving each role a different framing and different information and never your preferred answer. The verdict is clear when the synthesis names one option and no role's objection to it is left unanswered; record it and send the item back to step 2 with the verdict in its brief. Otherwise the verdict is split: ask the user.

   Then go back to step 2.

During Dispatch, report only the briefs, the between-item checks, each triage route with its reason, any question to the user, and the final report; status changes from Start, Refine, Complete and Return are part of them, not separate confirmations.

---

## 7. Constraints

- No deletion
- No moving items within the file; priority changes only through `Groom` or `Reorder`
- No status changes without an explicit command; the steps of Dispatch are explicit commands
- No rewriting Outcome unless explicitly refining
- No prioritization without a stated reason against the containing outcome, except `Reorder`, where the user's reason stands
- No hidden scoring

---

## 8. Session Initialization

On session start:

1. Find and read the backlog file (Section 1)
2. Validate the items (the sections headed `W-NNNN`; skip any other section):
   - Unique IDs
   - Sequential numbering
   - Valid statuses
   - Each item contains an Outcome section
3. Report only if inconsistencies exist

---

## Failure Modes

- Creating a second backlog beside an existing one, or creating the file before the location is confirmed
- Keeping an exploratory ask off the backlog, or adding a research question to the main backlog when the repository keeps a separate research backlog
- Relying on remembered backlog contents instead of reading the file fresh at session start
- Marking an item `ready` when its Outcome describes tasks or implementation steps rather than an observable result
- Changing an item's status without an explicit command
- Moving items within the file, deleting an item, or reusing the ID of an existing item
- Changing the Order list without a recorded reason, or applying a `Groom` proposal without the user's ask or a standing permission
- Decomposing an added item or inferring scope beyond the supplied text
- Adding commentary to `List` or `Next` output, or volunteering a prioritisation opinion outside `Groom` and Dispatch
- Rewriting an Outcome during a command other than `Refine`
- Marking `ready` an item whose Outcome bundles several results that could each be delivered and observed alone
- Editing the containing outcome without the user asking
- Dispatching the next item without first checking the last result against the containing outcome's Done when conditions
- Dispatching an item without stating why it moves the containing outcome
- Dispatching an item that is `needing_refinement`, including one the user named, before refining it
- Holding back an item on a user decision that could have been split into its own item while the rest proceeds
- Asking the user a stuck question that a persona vote or a research or spike item could settle, or settling a preference or approval by vote
- Dispatching an item without a review call and its reason, or calling for self-review on an item where any materiality factor is high
