---
name: assumption-mapping
version: "1.0"
description: Extracts the beliefs a plan, design, policy or strategy depends on, places each by importance against evidence, and turns the important unevidenced ones into tests with success criteria set in advance; use when asked what must be true before committing to an artefact, not for general critique or stress-testing.
---

# Skill: Assumption Mapping

## When Not to Use

- When the request is to critique the quality of finished work (clarity, structure, correctness): use `feedback`
- When the request is to attack an artefact through opposing roles and find failure scenarios: use `adversarial-review`
- When the question is already a single factual question to investigate: use `research-question`, then `research`
- When the decision is cheap to reverse and will be observed soon after it is made: make it and observe; mapping costs more than being wrong
- When the task is labelling claims in prose as fact or speculation: use `speculation-control`

---

## Interaction Protocol

**Before starting**, answer from the artefact and its context; ask the user only what remains:

1. What artefact is being mapped, and what decision does it feed (commit, fund, ship, enact)?
2. Who must want, accept or use the outcome, and who carries it out?
3. What has already been observed, as opposed to believed? Ask for the source of each observation.

**Output style**:

- Write each assumption as a checkable statement about the world ("Team leads will approve requests within a day"), never as a topic ("approval speed")
- Name the source of every piece of evidence; write "none" where there is none
- Open with the Interaction Protocol answers and the categories searched, then the map, then the test plan; no narrative between them

---

## Inputs and Outputs

**Input**: A plan, design, policy, strategy or other artefact that commits resources, plus whatever observations exist about it  
**Output**: An assumption map (each assumption with category, importance rank, evidence and quadrant) and a test plan for the important unevidenced assumptions, each test with a success criterion and predicted result fixed before it runs  
**Composability**: `strategy-author` and `swe` hand their assumptions here before commitment; tests that cannot run now go to `backlog-manager` as items for `backlog-worker`; factual unknowns go to `research-question`; `system-model` and `system-design` send here the beliefs an intervention or design rests on; use `adversarial-review` afterwards when the cost of a wrong commitment is high

---

## 1. Extract Assumptions

1. Walk every step, claim and dependency in the artefact and ask: what must be true for this to work?
2. Cover three categories, because extraction left unprompted collects only the last:
   - **Desirability**: the people affected want it, accept it, or will change behaviour as the artefact expects
   - **Viability**: it sustains itself: the money, time, attention or political support it needs keeps flowing
   - **Feasibility**: it can be built or carried out with the capabilities, tools and environment available
3. Include assumptions about the environment and tools the work runs in, not only about people.
4. For every mechanism the artefact relies on, write all three assumptions and place each, not one: it is present, it has the intended effect, and it keeps that effect over time and scale. Extraction that stops at "it is present" misses the assumptions most likely to fail.
5. Ask what happens when the artefact itself is wrong: how the error is detected, and how far it spreads before it is. Write the answer as assumptions.
6. Split compound statements until each assumption can be wrong on its own. When evidence exists only for nearby conditions, split the assumption into the observed condition and the target condition.
7. Treat the categories as search prompts, not a classification; an assumption that fits two categories goes in either.
8. State a category as empty only after searching it, and say what was searched.
9. Stop extracting when a further pass over the artefact adds no assumption that would land in the important quadrant.

---

## 2. Place Each Assumption

Place each assumption on two axes, judged relative to the other assumptions; do not assign numeric scores.

**Importance**: how much of the artefact fails if the assumption is false. An assumption is important when its failure forces a different plan, not a tweak.

**Evidence**: what has been observed about it. Grade by source:

| Source | Counts as |
|---|---|
| Observed behaviour of the people or systems involved | Evidence |
| Stated preferences, opinions, interviews, surveys | Weak evidence; say so |
| Reasoning, analogy, expert belief, prior experience elsewhere, or the agent's own judgement | No evidence |

Mark an assumption "unknown" when only the third row supports it, however plausible it sounds. Evidence reported inside the artefact keeps the grade of its original source; name it as second-hand.

Sort into four quadrants and state the quadrant for each assumption:

| | Unknown | Evidenced |
|---|---|---|
| **Important** | Test first | Monitor for change |
| **Less important** | Test if cheap | Ignore |

Rank only within the important and unknown quadrant, by how much of the plan each one carries; that order sets the test order. Between assumptions of similar reach, rank one that fails silently above one that fails visibly, because it is caught later.

---

## 3. Design Tests

For every assumption in the important and unknown quadrant:

1. Write the cheapest test that produces observed behaviour, not opinion, about that assumption.
2. Fix the success criterion before the test runs: the observation that keeps the assumption, and the one that kills it. A criterion written after the result is not a test. Derive any threshold in the criterion from the decision: the level at which the plan would change. A threshold with no such basis is not a criterion; when the decision level is unknown, mark the threshold provisional and put the decision level to the artefact's owner as a question.
3. State the predicted result and the plan change if the assumption dies.
4. Prefer the test that answers soonest at the lowest cost; move to costlier tests only when a cheap one cannot produce behaviour-level evidence.
5. When no test can answer before the commitment is due, name the earliest signal that would show the assumption failing, commit provisionally, and set when the signal is checked.
6. When a test cannot run in this session, add it to the backlog through `backlog-manager` with its criterion and prediction; when the backlog cannot be written, list it in the output as a test to add.

---

## 4. Update the Map

When a test result arrives:

1. Compare it with the predicted result and the success criterion.
2. Move the assumption's evidence grade and quadrant.
3. If an important assumption died, return the artefact to its author with the assumption named; do not patch the artefact silently.
4. Record which assumptions were wrong and why the mapping missed or misranked them; that record improves the next extraction.

---

## Failure Modes

- Mapping only that each mechanism exists, never that it works or keeps working, or how far an error in the artefact spreads before it is caught
- Writing a test threshold ("at least 3", "within 14 days") with no link to the level at which the decision changes
- Writing assumptions as topics ("scalability", "user adoption") that no observation can contradict
- Listing only feasibility assumptions because desirability and viability were never searched
- Counting the agent's own reasoning or an expert's opinion as evidence and placing the assumption in an evidenced quadrant
- Collapsing the two axes into one risk score, which hides an important assumption with weak evidence behind a mid-range number
- Writing the success criterion after seeing the test result
- Choosing a test that gathers opinions (a survey asking "would you use this?") when a behaviour-level test was affordable
- Mapping every assumption at the same depth instead of spending effort on the important and unknown quadrant
- Patching the artefact to fit a failed assumption without telling the artefact's owner
