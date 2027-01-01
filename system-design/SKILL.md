---
name: system-design
version: "1.0"
description: Divides a non-software system (organisation, process, service, policy or legislation) into parts, owners, contracts and information, or audits an existing division, after first judging whether the problem is ordered enough to design; use when asked who should own what, how to restructure, or why a structure keeps needing changes in many places; for code use swe, and for recurring outcomes driven by feedback or delays use system-model.
---

# Skill: System Design

## When Not to Use

- When the system is software (modules, services, APIs, schemas): use `swe`; it holds the code-specific forms of these principles. Stay here when the question is who owns which repository, tool or process, not how code is divided
- When the question is why an outcome keeps recurring rather than how to divide the system: use `system-model` first; its model is this skill's input
- When the question is what a concept means, whether two things are the same or how a domain's things relate, with nothing being divided among owners: use `ontology-modelling`; its result can supply Step 2
- When the question is what a design depends on: use `assumption-mapping`
- When the task is choosing direction and trade-offs rather than structure: use `strategy-author`
- When the problem judges as complex or chaotic in Step 1: do not design; follow the route Step 1 gives

---

## Interaction Protocol

**Before starting**, answer from the request and the evidence; ask the user only what remains:

1. What system is being divided or audited, and what decision does the design feed?
2. Who requests changes to it, and what changes have happened or are expected?
3. Who uses each part, and what does each user need from it?

**Output style**:

- Name parts, owners and contracts in the system's own vocabulary
- For every principle applied outside code, state the mapping used (what plays the role of module, interface, caller) and where it stops holding
- Present the domain judgement, then the entity model, then the division, then the change scenarios; keep prose to the mapping and limit each principle needs

---

## Inputs and Outputs

**Input**: A system to divide or audit, its actors and users, its change history or expected changes, and a `system-model` output if one exists  
**Output**: A domain judgement with evidence; an entity model; parts each with the one actor it answers to, its contract and its dependencies; a change-scenario table predicting which parts each change touches  
**Composability**: Take a model from `system-model`, and the entities and relationships for Step 2 from `ontology-modelling`; send the design's assumptions to `assumption-mapping`; record chosen boundaries with `adr`; hand software parts to `swe`; turn probes and changes into items with `backlog-manager`

---

## 1. Judge the Domain

Start in disorder: no domain is assigned yet. Name the domain you are inclined toward and why, because the usual failure is defaulting to the domain that suits the person deciding.

Judge with the people who hold the context, against the decision at hand, and record evidence for and against. When they are unavailable, mark the judgement provisional and list it for them to confirm. When parts of the problem differ, judge each part separately and route each by its own row:

| Domain | Signs | Response | Route |
|---|---|---|---|
| Clear | Cause and effect obvious to anyone involved; established practice exists | Sense, categorise, respond | Apply the practice; no design needed. Watch for complacency: clear systems fall into chaos when conditions shift unnoticed |
| Complicated | Cause and effect knowable by analysis or expertise; several good answers | Sense, analyse, respond | Settle knowable unknowns the design rests on with `research-question` or `assumption-mapping`, then continue to Step 2 |
| Complex | Cause and effect visible only in hindsight; experts disagree; behaviour emerges | Probe, sense, respond | Do not design the whole. Run several safe-to-fail probes in parallel, including ones that contradict each other; set before starting what result amplifies a probe, what dampens it, and when to stop. Send probes to `backlog-manager` and their assumptions to `assumption-mapping` |
| Chaotic | No discernible cause and effect; harm is happening now | Act, sense, respond | Stabilise first; judge again once stable |

In the complex domain, distrust any single expert's confident design. Treat the judgement as a prediction: when the design's predictions fail in Step 5, judge the domain again before revising the design.

---

## 2. Model the Entities

1. List the entities the system deals in (people, cases, permits, accounts, obligations) and what makes two records the same entity.
2. State each relationship and its cardinality (one permit per site; many sites per operator).
3. For each fact, name its system of record and every copy. A fact with two writable sources has no owner: choose one as the system of record and make the other a read-only copy or remove it.
4. Separate information flow (who learns a fact) from control flow (who decides). A part that decides on facts it does not receive is a design defect.

---

## 3. Divide by Actor of Change

Assign every responsibility to a part so that each part answers to one actor: one source of requests to change it. An actor is a role, not a person; one person holding several roles counts as several actors. List the actors that have requested or will request changes to each part; more than one means the part should split, unless the actors always change it together.

---

## 4. Apply the Remaining Principles

Apply each principle only where its mapping holds, and state the mapping:

| Principle | Mapping outside code | Example | Stops holding when |
|---|---|---|---|
| Extend by addition | Stable core rules; variation added as new parts | An act sets principles; schedules or regulations add cases | Variation cannot be predicted; forcing a core-and-extension split then freezes the wrong core |
| Substitutable occupants | Anything filling a role honours the role's contract | A contractor on call meets the same response obligations as staff | The role has no written contract to honour |
| Narrow interfaces | Each user gets only what it needs | A small business files a short return, not the full corporate one | Splitting the interface costs its users more than the excess |
| Depend on contracts | Parts depend on outcomes or standards, not named implementers | A rule requires an accredited test, not a named laboratory | No contract can be stated without naming the implementer |

Treat these as heuristics about change, not laws. An analogy that needs explaining away is a sign the principle does not apply here; drop it rather than force it.

---

## 5. Predict Change

1. List the changes that have happened and those expected (new case types, new regulation, a team leaving, growth).
2. For each, predict which parts it touches. A sound division keeps each change inside one part or one contract.
3. Where history exists, check the prediction against it: a past change that touched several parts falsifies the boundary between them.
4. Where it does not, record the predictions so later changes can test them.

---

## Failure Modes

- Designing a whole structure for a problem whose cause and effect only shows in hindsight, instead of probing
- Assigning the domain that suits the designer's expertise without evidence for and against
- Applying a principle by analogy with no stated mapping ("this statute violates interface segregation")
- Splitting a part because two people touch it, when they are the same actor of change
- Leaving a fact with two writable sources and no stated system of record
- Placing a decision where the facts it needs never arrive
- Presenting a division without predicting which parts each expected change touches
- Using this skill for code instead of `swe`
