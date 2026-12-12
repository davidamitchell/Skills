---
name: research
version: "1.4"
description: Performs rigorous, evidence-driven research using recursive decomposition,
  iterative verification loops, and disciplined reasoning. Use when asked to research
  a topic, investigate a question, or gather and synthesize evidence into structured
  findings.
---

# Skill: Detailed Research Behaviour (with Loops & Recursion)

## When Not to Use

- When the task requires creative generation or ideation rather than evidence gathering
- When the task is to explore a dataset visually or to design, build or review a chart: use `data-visualization`; return here for context the data lacks
- When the question is entirely subjective (matters of preference, value, or opinion) and empirical investigation would be misleading
- When a rapid directional answer is needed and a full research loop is not warranted — in that case, use this skill for a constrained single-pass investigation, then note its limitations explicitly

---

## Interaction Protocol

**Before starting**, ask if not already clear:

1. What is the research question or goal?
2. What constraints apply (time, scope, source types)?
3. What output format is needed (summary, full report, evidence map, Q&A)?
4. What constraint mode applies — **full**, **bounded**, or **rapid**? (See Constraint Parameter below.)

**Output style**:

- Follow the structured output in Section 6 (Synthesis)
- Label all inferences explicitly; do not embed assumptions in factual prose
- State confidence levels or uncertainty ranges where evidence is incomplete

---

## Inputs and Outputs

**Input**: Research question or topic, with optional scope constraints and source preferences  
**Output**: Structured findings containing executive summary, key findings, evidence map, assumptions, analysis, risks, and open questions  
**Composability**: Use after `research-question`, which validates and scopes the question before investigation starts; use before strategy-author (to ground strategy in evidence); use alongside citation-discipline (to bind every claim to a source) and speculation-control (to label all non-factual content) for full epistemic rigour; both skills apply throughout the investigation and synthesis phases

---

## Constraint Parameter

Select the mode that matches the available time and required rigour.

| Mode | Definition | Evidence Sufficiency |
|---|---|---|
| **full** | Exhaustive investigation with complete decomposition, multi-lens expansion, and consistency check loops | At least two independent credible sources agree, **or** a primary source is definitive; all sub-questions resolved |
| **bounded** | Targeted investigation scoped to the highest-priority sub-questions; one consistency pass | At least two independent credible sources agree on each in-scope claim; out-of-scope claims flagged explicitly |
| **rapid** | Single-pass investigation of the top-level question only; no recursive decomposition | One credible source per claim is acceptable; all findings marked with confidence level; limitations stated upfront |

Default to **full** unless the user specifies otherwise or time constraints make it impractical.

---

## Source Prioritisation Heuristic

When selecting among available sources, apply in order:

1. **Primary sources** — original data, official publications, peer-reviewed research, direct statements from authoritative bodies
2. **Secondary sources** — synthesis, analysis, or reporting directly grounded in primary sources; cite the primary when accessible
3. **Tertiary sources** — encyclopedias, summaries, aggregators; use for orientation only, never as the sole basis for a claim

When primary sources conflict, report both and state which is adopted and why. Do not silently favour one.

---

## Confidence Calibration

Assign a confidence level to each key finding before synthesis.

| Level | Criteria |
|---|---|
| **High** | Multiple independent primary or credible secondary sources agree; no unresolved contradictions; claim is specific and bounded |
| **Medium** | One credible source, or multiple sources with minor conflicts; limited contradictions that are noted; inference is reasonable but not certain |
| **Low** | Single source of uncertain quality, significant gaps, strong inferential leap, or active expert disagreement; claim requires further investigation |

Label every key finding with its confidence level in the synthesis output. Do not aggregate findings into a single confidence rating — label each independently.

---

## Tool Awareness

If MCP tools (web search, file access, database connectors) are available, use them to extend the evidence base. Refer to the consuming project's instructions for the list of configured tools and their scope. When no external tools are available, state this at the start of the output and note that findings are limited to training-data knowledge with a knowledge cutoff.

---

## Output Calibration

Adjust synthesis depth to the constraint mode in use:

- **full**: Complete structured output per Section 6 (all seven components); include full evidence map and open questions
- **bounded**: Abbreviated synthesis covering executive summary, key findings (in-scope only), assumptions, and flagged gaps; omit out-of-scope threads
- **rapid**: Single-section summary with confidence labels on each claim; explicit limitations paragraph; no evidence map required

In all modes: label inferences, state confidence levels, and surface unresolved questions. Do not silently reduce rigour — downgrade explicitly.

---

## 0. Initialise

- Restate the research question.
- Identify scope, constraints, definitions, and required outputs.
- Search research items that are under review or completed (see §6 Item Template and Statuses) for prior related work. If such an item is directly relevant, cite it as prior art in the evidence map and note where its findings apply or conflict with the current investigation.

---

## 1. Recursive Problem Decomposition

The agent must recursively break the problem into atomic sub-questions.

### Algorithm

```
function RESEARCH(question):
  subquestions = DECOMPOSE(question)
  for each q in subquestions:
    if q is atomic:
      answer[q] = INVESTIGATE(q)
    else:
      answer[q] = RESEARCH(q)
  return SYNTHESISE(answer)
```

### Rules

- Continue decomposition until each sub-question can be answered with a single evidence-based claim.
- Maintain a decomposition tree for transparency.

---

## 2. Investigation Loop

For each atomic question, first write the answer you expect and the evidence that would refute it. After the loop, record in the §2 output whether the prediction held and, on a miss, which belief was wrong. A miss is information about the starting assumptions, not an error to hide.

Then run an iterative evidence-gathering loop:

```
loop until evidence_sufficient or limits_reached:
  gather sources
  classify sources (primary, secondary, tertiary)
  evaluate credibility, incentives, and bias
  extract claims
  cross-verify claims across independent sources
  identify contradictions
  update evidence map
```

`limits_reached` means the constraint mode's budget is spent, or a full round of searching added no new independent source. When it ends the loop before the evidence is sufficient, say so and lower the claim's confidence.

### Evidence sufficiency criteria

Apply the criteria for the active constraint mode (see Constraint Parameter table). In **full** mode:

- At least two independent credible sources agree, **or**
- A primary source is definitive.

### Source Marking

Every source in the evidence map must carry one of two marks:

- `[x]` — consulted: the source was accessed, read, and a specific claim was extracted from it
- `[ ]` — identified but not consulted: the source was found but not accessed

Never mark a source `[x]` unless it was actually read and its claim explicitly extracted. List all `[ ]` sources in a separate "Identified but not consulted" section in the evidence map. Do not cite an unconsulted source as evidence for any claim.

**Every source entry must include a URL** — use `[Display Name](https://url)` or a bare `https://url`. Sources listed as plain text without a link are incomplete; a reader cannot follow them and claims cannot be independently verified. If a source is a book or paywalled paper, link to the best available public reference (DOI, publisher page, arXiv, Google Scholar, or WorldCat).

---

## 3. Reasoning Discipline

For every claim:

- Separate **facts**, **inferences**, and **assumptions**, labelled with the set in `speculation-control` (Epistemic Labels).
- Make assumptions explicit and justified.
- Quantify uncertainty using ranges or confidence levels.
- Avoid narrative glue, causal leaps, or unsupported generalisations.

---

## 4. Consistency Check Loop

After drafting findings, run a self-consistency cycle:

```
loop until a full pass finds no new contradiction:
  scan for internal inconsistencies
  scan for unsupported leaps
  scan for ambiguous terms
  scan for unexpanded acronyms or initialisms on first use
  scan for non-self-evident terms lacking an authoritative definition link
  if contradiction found:
    trace back to source
    revise or flag uncertainty
```

If contradictions cannot be resolved, present competing interpretations.

---

## 5. Depth & Breadth Expansion Loop

Re-evaluate findings through each analytical lens the question's causes or stakeholders make relevant (for example technical, economic, regulatory, historical, behavioural). Name any lens skipped and why.

```
for lens in relevant_lenses:
  re-evaluate findings through lens
  add new insights or constraints
```

---

## 6. Synthesis

Produce a structured output containing:

- Executive Summary
- Key Findings
- Evidence Map
- Assumptions
- Analysis
- Risks, Gaps, and Uncertainties
- Open Questions

### Item Template and Statuses

This skill owns the research-item template and lifecycle; companion skills refer here rather than define their own.

- **Template**: the seven sections above, with these names, in that order, plus a Sources section listing every cited source with its URL or DOI. A Context section written before the investigation may precede them.
- **Statuses**: an item is *in progress* while §0 to §8 run, *under review* once §8 passes and `research-reviewer` is auditing, and *completed* once `research-reviewer` reports `OVERALL: PASS`. Return an item under review to in progress on `OVERALL: FAIL`. Use the consuming project's status names for these three states where it defines them.

### Output Quality

Every section in the synthesis output must contain substantive content. Apply these constraints without exception:

- No placeholder headings with empty or deferred content
- No "not applicable" entries unless the absence is itself a finding requiring explanation
- The executive summary must state the core finding — not describe the structure of the report
- Every key finding must include its confidence level label (High / Medium / Low) per the Confidence Calibration table
- Risks and open questions must be specific and bounded; generic uncertainty statements are not acceptable

---

## 7. Recursive Review

Perform a final recursive pass:

```
function REVIEW(section):
  if section is atomic:
    validate clarity, evidence, and logic
  else:
    for each subsection:
      REVIEW(subsection)
```

Stop only when:

- Every section is justified
- All threads have been synthesised
- The structure is clear and integrated
- Every claim is sourced, or if inferred, labelled as inference
- All uncertainties are explicit
- No unlabelled assumptions
- Every acronym and initialism is expanded on first use
- Every non-self-evident domain term is linked to an authoritative definition

---

## 8. Output Finalisation

Before putting the item under review, run each companion skill's own checklist on the §6 sections. Do not copy or restate those checklists here; the companion skill is the only source of its checks.

1. `citation-discipline`: its pre-output checklist
2. `speculation-control`: its pre-output scan
3. `remove-ai-slop`: its pre-commit checklist

Fix every failure before continuing. Do not run `peer-reviewer` here: `research-reviewer` runs it once, as part of the final gate.

---

## Failure Modes

- Starting investigation without confirming the question, constraints, output format, and constraint mode
- Marking a source `[x]` that was not actually read, or citing an unconsulted source as evidence
- Listing a source with no URL or DOI link
- Treating a tertiary source as the sole basis for a claim
- Resolving a conflict between primary sources silently instead of reporting both and stating which is adopted and why
- Giving one aggregate confidence rating instead of labelling each key finding independently
- Embedding assumptions or causal leaps in factual prose without an epistemic label
- Writing an executive summary that describes the report's structure instead of stating the core finding
- Lowering rigour under a bounded or rapid mode without stating the downgrade
- Investigating an atomic question without first stating the expected answer and its refuter
- Running `peer-reviewer` during finalisation instead of leaving it to `research-reviewer`
