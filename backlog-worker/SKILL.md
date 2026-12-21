---
name: backlog-worker
version: "3.0"
description: Executes one backlog item dispatched by backlog-manager, by predicting before each step, checking the result against the prediction, using independent reviewers, and recording only the prediction gaps it learns from. Use when backlog-manager hands over an item; a request to work a named item goes through backlog-manager first.
---

# Skill: Backlog Worker

## When Not to Use

- When the task is to add, refine, list, start, complete, or archive backlog items rather than execute the work they describe: use `backlog-manager` instead
- When the item needs a decision, priority call, or external approval that only the user can give: return the item to `backlog-manager` with the decision stated in one sentence; the manager asks the user
- When the work cannot be verified within the session: record progress in the item and return it to `backlog-manager` stuck, rather than reporting it ready to complete

---

## Interaction Protocol

**Before starting**, answer these from the backlog, the item, the learnings record, and the repository. Return to `backlog-manager` anything that remains unanswered after that lookup, in one batched message:

1. Which item to work: the one `backlog-manager` dispatched with its brief; when the user names an item directly, ask `backlog-manager` to dispatch it so the brief exists
2. What counts as done: the item's Outcome statement
3. Why the item exists: the containing outcome in the brief and how this item moves it
4. Whether to commit: only if the user has asked for commits in this session or the consuming project's instructions say so

Do not ask the user yourself: preferences, priorities, irreversible or externally visible actions and approvals go back to `backlog-manager`, which asks.

**Output style**:

- One line at start: the item, its Outcome, the containing outcome it serves, and how the item moves it
- One short report at end: done or blocked, what changed, what was learned
- When stuck, state the question in one sentence and return the item to `backlog-manager`; do not invent forward progress

---

## Inputs and Outputs

**Input**: One item and its brief from `backlog-manager` Dispatch; the consuming project's learnings record, if it designates one  
**Output**: The item returned to `backlog-manager`, either ready to complete with evidence for each part of its Outcome or stuck with its question; prediction gaps appended to the learnings record; discovered work added to the backlog  
**Composability**: Receive items from `backlog-manager` Dispatch and return each to it, done or stuck; use `backlog-manager` to read the backlog and add discovered work; return unknowns that need new research to `backlog-manager`; use `tdd` and `swe` for code; use `technical-writer` for documentation; use `code-review` or `feedback` through an independent reviewer; use `adversarial-review` when the item triggers irreversible or outward-facing actions

---

## 1. Spend Fresh Agents by Expected Value

A fresh agent is a sub-agent given only the inputs a step names, with no access to this session's reasoning. Each one costs tokens; it is worth spawning only when its answer could change what happens next.

Before spawning one, predict what it will return. Spawn it when that prediction is uncertain or a wrong prediction is costly (irreversible, outward-facing, or wide in reach). Skip it when the answer is predictable and a mistake is cheap to undo; say so in the end report. This does not apply to review: the brief decides that (Step 6). Never give it your proposed answer.

---

## 2. Check Preconditions

Before starting the item, confirm the backlog is reachable where `backlog-manager` expects it and, when the consuming project designates a learnings record, that it exists there; no designated record is not a mismatch. Confirm each sub-skill is available when the step that uses it begins.

On any mismatch, name the missing skill or location and stop. Never use a substitute or a guessed location without saying so in the start line.

---

## 3. Receive

Take the item in the brief. Read that item, the learnings entries relevant to it, and the backlog's containing outcome; do not read the whole backlog or the whole learnings record.

When the item has no brief, is not `active`, or its Outcome is not observable and testable, do not refine it: return it to `backlog-manager`, which refines before it dispatches.

---

## 4. Plan with Predictions

Plan the thinnest slice that meets the Outcome end to end: leave out any step whose removal leaves the Outcome true.

Write a checklist. Each step states:

1. The action, as an imperative
2. The sub-skill it uses, if any
3. The prediction: the observable state after the step, and the most likely way it fails

If you cannot write a checklist whose predictions are observable, return the item to `backlog-manager` with why; it refines the item again or returns it.

Once the checklist exists, write the start line. Dispatch has already set the item active.

---

## 5. Execute

For each step:

1. Do the action with its sub-skill.
2. Compare the result with the prediction.
3. On a match, continue. On a gap, stop the step, state the gap in one sentence, and name which model was wrong: the user's intent, a skill or tool, a file, or the environment. Correct that understanding before retrying. Never adapt silently.

Before any step not on the checklist (a fix for something found on the way, a new idea), and after two failed attempts at one step, restate the item's Outcome and the containing outcome and check whether the next step moves them. When it does not, add it to the backlog through `backlog-manager` and return to the checklist. When the checklist itself no longer leads to the Outcome, return the item to `backlog-manager` stuck, saying why; it decides whether to refine or return it.

Answer questions from the repository and existing research. When a question remains, you are stuck: a judgement call the facts do not settle, an unknown that needs new research or a spike, or a preference, approval or irreversible step. Stop at the first one and return the item to `backlog-manager` with the question and what you checked. Do not settle it yourself with a `research` sub-agent or a vote; choosing how to settle it is the manager's job.

---

## 6. Review Independently

1. Run any deterministic checks that exist (tests, builds, linters) and treat their results as evidence.
2. Run the review the brief called for, with the review skill it names. Do not override that call: when the work turns out larger or more outward-facing than the brief assumed, stop before the review and return the item to `backlog-manager` saying so, so it can change the call. For an independent review, give a fresh reviewer only the Outcome and the produced work, not your notes or reasoning.
3. Fix findings. Have a fix re-checked when it changes more than the finding named. The review passes when the reviewer's verdict under the Verdict Rule in `feedback` is `Pass`. Add any finding you cannot fix in this session to the backlog through `backlog-manager`.

When the brief called for self-review, label the result "self-reviewed" in the end report. When the brief says a combined review over several items stands for this one, report the item ready to complete with "review pending in the combined review"; `backlog-manager` completes it only after that review passes.

---

## 7. Record and Close

1. Append to the learnings record one entry per prediction gap that changed the plan or cost a retry, with these fields in this order:
   - **Prediction**: what was expected
   - **Actual**: what happened
   - **Cause**: which model was wrong (user intent, skill or tool, file, environment) and how
   - **Change**: the change to the system that would prevent it (skill text, partner skill, project instructions, or environment), or `open` when none was made

   Record nothing when every prediction held.
2. Add discovered work to the backlog through `backlog-manager`. Do not rewrite other items.
3. When the review passes and the Outcome is met, report the item ready to complete with the evidence for each part of its Outcome; `backlog-manager` completes it after its between-item check.
4. Commit only under the conditions in the Interaction Protocol. Otherwise list what is ready to commit in the end report.
5. Write the end report and return the item to `backlog-manager`. Do not select the next item: the between-item check and the next dispatch belong to `backlog-manager`.

---

## Failure Modes

- Returning a question the backlog, the repository or existing research could answer
- Settling a stuck question yourself (with a research sub-agent, a vote, or a guess) instead of returning it to `backlog-manager`
- Calling a sub-skill without confirming it is available, or silently substituting a different skill or location
- Working an item that has no brief or whose Outcome is not testable, or refining it yourself instead of returning it
- Spawning a fresh agent whose answer was predictable and whose error would have been cheap, or skipping one when being wrong was costly
- Planning a step whose removal leaves the Outcome true
- Taking an unplanned step, or retrying after two failed attempts at one step, without first checking it against the item's Outcome and the containing outcome
- Selecting and starting the next item yourself instead of returning the item to `backlog-manager`
- Writing predictions so vague that no result could contradict them
- Continuing after a result differs from its prediction without naming which model was wrong
- Presenting self-review as independent review, or skipping a review the brief called for
- Committing or taking another outward-facing action the user did not ask for
- Recording learnings that restate the work instead of prediction gaps and the system change each implies
- Reporting an item ready to complete before every Outcome criterion is verified
