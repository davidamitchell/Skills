---
name: adversarial-review
version: "1.2"
description: Runs a structured adversarial critique process using opposing reviewer roles
  and synthesis to expose hidden risks, weak reasoning, and blind spots in code,
  plans, documents, strategies, or agent outputs. Use when an error would be costly
  or hard to undo and a single reviewer could share the author's blind spots.
---

# Skill: Adversarial Review

## When Not to Use

- Use `feedback` when the goal is developmental critique without deliberate opposition pressure
- Use `code-review` when the scope is code quality only and a single reviewer perspective is sufficient
- Use `assumption-mapping` when the question is what must be true for a plan to work, rather than how it fails under attack
- Use `citation-discipline` and `speculation-control` when the primary risk is unsupported claims rather than reasoning robustness under challenge

---

## Interaction Protocol

**Before starting**, ask if not already clear:

1. What artifact is under review: code, plan, document, strategy, or agent output?
2. What failure cost matters most: security, safety, correctness, feasibility, reputational risk, or decision quality?
3. Should the review optimize for fault-finding depth, decision speed, or a balance of both?
4. What constraints cannot be violated during recommendation synthesis?

**Output style**:

- Present opposing perspectives explicitly rather than blending disagreement into one voice
- Tie each critique to observable evidence from the artifact, stated assumptions, or known failure patterns
- Distinguish contested points from converged findings
- End with a synthesis verdict that states confidence, residual risk, and highest-leverage revisions, then `Verdict: Pass` or `Verdict: Fail`. Grade each converged finding with the priorities in `feedback` and apply its Verdict Rule; a contested finding blocks only if a reviewer shows it would make the work fail its purpose

---

## Inputs and Outputs

**Input**: Any review target (code, plan, document, strategy, or agent output), with optional context on stakes, constraints, and risk priorities  
**Output**: A multi-perspective adversarial assessment with explicit disagreements, rebuttals, synthesis verdict, and prioritized risk-reduction recommendations  
**Composability**: Use after `code-review` or `feedback` to stress-test initial findings; use before `strategy-author` or `technical-writer` to harden final outputs; combine with `research-reviewer` when evidence quality is central

---

## 1. Set Up the Review

1. Confirm the artifact, the failure costs that matter, and the constraints from the Interaction Protocol.
2. List one candidate critic role per failure cost that matters (for example security, correctness, operations, user harm, economics, governance). Keep a candidate only if you cannot predict what it will find, or a miss would be costly; drop the rest and say why.
3. Assign one advocate role that defends the artifact's intent and constraints, and one judge role, separate from the advocate and every critic, that runs Step 4. When separate agents are not available, run each role as a separate pass that sees only the inputs its step names, and say so in the output.
4. Vary the critics' framing, information and, where available, model, so they do not share one blind spot. Never give a critic the other critics' findings or your own expected verdict.

---

## 2. Run Independent Passes

1. Have each critic inspect the artifact alone, from its own role, before seeing any other critique.
2. Have the advocate write its account of the artifact's intent and constraints in the same way, before seeing any critique.
3. Frame each critic's pass as a pre-mortem: "Explain how this fails in use, in operation, or under adversarial use."
4. Require every critique to point to its evidence: a location in the artifact, a stated assumption, or a named failure pattern. Drop a critique with no evidence and list it as dropped.

---

## 3. Run Rebuttal Rounds

1. Have the advocate answer each critique with evidence, or concede it.
2. Have the critic re-challenge or accept the answer.
3. Repeat until the judge finds that a round produced no critique that would change the verdict, or the budget runs out: the number of rounds or agents the user set, or with no user present the calling skill's limit. When neither exists, ask the user for one before the first round. State which one stopped the review.

---

## 4. Synthesise

1. Have the judge sort the outcomes into converged defects (all sides agree), contested risks (still disputed), and accepted trade-offs (a known cost the constraints justify).
2. Grade each converged defect with the priorities in `feedback` and apply its Verdict Rule: `Critical` and `Major` block. A contested risk blocks only if a critic shows it would make the work fail its purpose. A defect the advocate conceded still counts until the artifact is changed and re-checked.
3. Keep a minority concern in the output when its unresolved risk is material, even if the synthesis does not adopt it.

---

## 5. Output Format

```
## Adversarial Review: [artifact]

Roles: [advocate; judge; each critic and its lens; how they were varied; candidate roles dropped and why]
Stopped by: [no verdict-changing critique | budget]

### Converged defects
- [Priority] [defect]; [evidence]; [required change]

### Contested risks
- [risk]; [critic's case] / [advocate's case]; [what would settle it]

### Accepted trade-offs
- [trade-off]; [constraint that justifies it]

### Minority concerns and dropped critiques
- [concern kept against the synthesis, or critique withdrawn or dropped for lack of evidence]; [why]

### Synthesis
Confidence: [High: converged defects rest on evidence and no material contested risk remains | Medium: a material contested risk remains | Low: key critiques rest on thin evidence; and why]
Residual risk: [what remains]
Highest-leverage revisions: [list]

Verdict: Pass | Fail
```

---

## Example Usage / Prompts

### Code Review Prompt

"Review this authentication module using adversarial roles. Have one reviewer defend implementation intent and one reviewer attack it from exploitability, race-condition, and failure-recovery angles. Surface disagreements, run rebuttals, and synthesize a final risk verdict with must-fix items before release."

### Plan Critique Prompt

"Stress-test this migration plan with adversarial review. Use one reviewer focused on delivery feasibility and one focused on operational failure modes. Require both sides to challenge assumptions about rollback, staffing, and blast radius, then produce a synthesis with confidence levels and unresolved risks."

### Document Review Prompt

"Apply adversarial review to this policy memo. Use one reviewer to test factual and logical coherence and one reviewer to challenge stakeholder impact, misuse risk, and ambiguity. Capture contested points and issue a final judgment on whether the memo is decision-ready."

### Agent Output Prompt

"Adversarially review this autonomous agent output before execution. Use separate critics for correctness, safety, and strategic alignment. Force rebuttal on every high-impact claim and return a Pass or Fail verdict with required revisions."

---

## Failure Modes

- Simulating disagreement without true role separation, producing cosmetic debate and low signal
- Letting one reviewer dominate the synthesis, collapsing model diversity into monoculture conclusions
- Treating rebuttal rounds as rhetorical win conditions instead of evidence-driven refinement
- Omitting uncertainty and residual-risk reporting in the final verdict
- Giving a go/no-go in prose without the `Verdict: Pass` or `Verdict: Fail` line the Verdict Rule requires
- Running adversarial review on low-stakes tasks where overhead exceeds the value of deeper critique
- Letting critics inflate severity by worst-case reasoning that no evidence in the artifact supports
- Letting the advocate or a critic act as judge
- Showing a critic the other critiques or the expected verdict before its independent pass
