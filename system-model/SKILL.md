---
name: system-model
version: "1.1"
description: Builds a falsifiable model of the stocks, flows, feedback loops, delays and information flows that produce a recurring or counter-intuitive outcome, and predicts what an intervention will do, including its delayed and second-order effects; use when a problem keeps coming back after fixes, when asked why something keeps happening or what an intervention will do in a system with feedback or delays, or when an outcome comes from interactions rather than one cause; not for a single bug, a plan review or strategy drafting.
---

# Skill: System Model

## When Not to Use

- When the outcome has one traceable cause (a failing line, a missing permission, a wrong value): fix it directly; use `tdd` for code
- When the question is what a plan depends on rather than what produces an outcome: use `assumption-mapping`
- When the task is to divide a software system into modules, services or interfaces: use `swe`
- When the task is to choose a strategy from a diagnosis already agreed: use `strategy-author`; this skill can supply that diagnosis
- When the task is to show what a dataset contains rather than model what produces an outcome: use `data-visualization`; its views can supply the observed pattern over time that Step 1 starts from
- When no outcome has been observed yet and nothing is being changed: there is nothing to explain or predict

---

## Interaction Protocol

**Before starting**, answer from the request and the evidence; ask the user only what remains:

1. What outcome keeps happening, or surprised someone, and over what period?
2. What has already been tried, and what happened after each attempt, including later?
3. What intervention is proposed, if any?

**Output style**:

- Name every stock, flow and loop with a noun a participant would recognise, not a modelling term
- Mark each link in the model as observed (seen directly in data or records), reported (someone's account) or inferred (reasoned, not seen)
- Record each protocol question left unanswered as an unknown link
- Present the model, then the ranked leverage points, then the predictions, then the unknown links; no narrative between them

---

## Inputs and Outputs

**Input**: An observed outcome, the history of attempts to change it, available evidence, and optionally a proposed intervention  
**Output**: A model (boundary, stocks, flows, loops with polarity, delays, information flows), leverage points ranked by depth, predictions the model makes, and the unknown links that would change it  
**Composability**: Use `research-question` and `research` to settle unknown links; feed the model's diagnosis to `strategy-author`; send the assumptions behind an intervention to `assumption-mapping`; pass a model to `system-design` when the fix is a change of structure; turn interventions and checks into items with `backlog-manager` for `backlog-worker`

---

## 1. Set the Boundary

1. Start from the outcome as a pattern over time ("each fix holds for about a week, then the failure returns"), not as a single event. When the history holds only one rise or fall, say so: the check in Step 3 is then weak, and the model's predictions carry more of the test.
2. Include every element that both affects the outcome and is affected by it. Leave out elements that only push in from outside; list them as external drivers.
3. State why the boundary sits where it does. A boundary drawn to exclude the people modelling the system is the most common way to miss the loop that matters.

---

## 2. Map Stocks and Flows

1. Name each stock: something that accumulates and persists between moments (a backlog, trust, staff, debt, a cache, a rule set, what an agent holds in context). Where it cannot be counted directly, name a proxy that could be.
2. Name the flows that fill and drain each stock, and what sets each flow's rate.
3. Name the information flows: who holds which fact, who needs it to act, when it reaches them, and which copy is authoritative. Record any fact that a decision depends on but that never reaches the decider, or reaches them late or stale.

---

## 3. Trace Loops and Delays

1. Trace each loop from a stock, through the flows and decisions it influences, back to the same stock.
2. State each loop's polarity: reinforcing (a change grows itself) or balancing (a change triggers a correction toward a goal). For every balancing loop, name its goal and who or what sets it.
3. Mark each delay between an action and its effect, and say what happens while the delay runs. Delays in balancing loops produce overshoot and oscillation; fixes judged before the delay ends are judged wrongly.
4. Check that the loops reproduce the observed pattern over time. If they do not, the model is wrong; return to Step 2 before going further.

---

## 4. Rank Leverage Points

List the places where an intervention could change the outcome and rank them by depth, shallowest first:

1. Numbers and parameters (rates, budgets, thresholds)
2. Buffers and stock sizes
3. Physical structure of stocks and flows
4. Lengths of delays
5. Strength of balancing loops
6. Gain of reinforcing loops
7. Structure of information flows (who sees what, when)
8. Rules (incentives, permissions, constraints)
9. Power to change or add to the structure
10. Goals of the system
11. The mindset the goals come from

Deeper points change more and meet more resistance. Most proposed fixes sit at the shallowest levels; say so when that is the case. An intervention can act at more than one level; list it at each. Choose among points by expected effect on the pattern against cost and reversibility, and state that trade rather than defaulting to the deepest.

---

## 5. Predict

For the current system and for each proposed intervention:

1. State the behaviour the model predicts over time, including the effect while each delay runs.
2. State the second-order effects: which other loop responds, and whether actors inside the system push back against the change (policy resistance).
3. State one observation that would refute the model if it did not appear.
4. List the unknown links: inferred links whose reversal would change a prediction. Settle each by the cheapest route: a small controlled test when the link can be switched on and off, `research-question` when it is a factual question, or `assumption-mapping` when it is a belief an intervention rests on.

When an observation contradicts a prediction, revise the model at the link it implicates; do not reinterpret the observation to fit.

---

## Failure Modes

- Modelling a one-off event instead of a pattern over time, so no loop can be found
- Drawing the boundary to exclude the people or rules that cause the outcome, then blaming external drivers
- Naming a loop without its polarity, or a balancing loop without the goal it seeks
- Omitting delays, then judging a fix as failed or successful before its effect could appear
- Recording only material flows and missing an information flow that never reaches the decider
- Listing leverage points without ranking them, so a parameter tweak is presented as a structural fix
- Presenting an inferred link as observed
- Predicting an intervention's direct effect only, with no second-order effect or resistance named
- Keeping a model after its predicted pattern failed to appear
