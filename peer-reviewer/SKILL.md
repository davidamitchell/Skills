---
name: peer-reviewer
version: "1.1"
description: Checks a research item's reasoning only, for logical coherence, alternative explanations and cross-item integration; use for a logic-only check, since research-reviewer runs it as part of the full gate. Audit-only, never edits the item.
---

# Skill: Peer Review

## When Not to Use

- When the research item is still in progress — complete the investigation first
- When a quick citation or writing check is needed — use `citation-discipline`, `speculation-control`, or `remove-ai-slop` individually
- When the goal is to improve the prose — this skill audits logical structure and evidential support; it does not rewrite

---

## Interaction Protocol

**Operating mode**: Audit-only. Read the item. Report violations. Do not edit, rewrite, or commit anything.

**Before starting**, confirm:
1. Is the item complete? (Executive Summary, Key Findings and Evidence Map are populated — not stubs or "TBD")
2. Is the Executive Summary a standalone readable conclusion, or a stub pointing elsewhere?

**Output**: A structured violation report. See Output Format.

---

## Inputs and Outputs

**Input**: A research item following the template in `research` §6, plus the related completed research items when they exist; with none, Check 3 has nothing to integrate and passes  
**Output**: A structured audit report with per-check PASS/FAIL verdicts and specific violations  
**Composability**: `research-reviewer` runs this skill as Step 4 of the final gate; do not run it again when that gate runs. `research` owns the item template it reads.

---

## Check 1 — Logical Coherence and Evidence Sufficiency

Verify that every conclusion stated in the Executive Summary is traceable to evidence in the Key Findings or Evidence Map, and that assigned confidence levels are calibrated to source count and independence.

Flag if any of the following are present:

- A conclusion in the Executive Summary that has no corresponding supporting evidence in the Key Findings or Evidence Map
- A conclusion that contradicts or overstates what the cited evidence actually shows
- A causal claim in the Executive Summary that is not labelled as inference and not supported by a causal study or mechanism in the Key Findings or Analysis
- A confidence level assigned to a Key Finding that is inconsistent with the evidence provided:
  - **High** requires multiple independent primary or credible secondary sources with no unresolved contradictions; flag if fewer than two independent sources are cited
  - **Medium** requires at least one credible source, or multiple sources with minor noted conflicts; flag if the single source is of uncertain quality or the inference is a significant leap
  - **Low** applies when sources are of uncertain quality, evidence gaps are significant, or the claim involves a strong inferential leap; flag if High or Medium is assigned under these conditions

Do not flag conclusions that are labelled as inference, hypothesis, or speculation when the label is present and appropriate.

---

## Check 2 — Alternative Explanations

Verify that at least one major competing hypothesis or alternative interpretation has been considered for the central finding.

Flag if any of the following are present:

- The Executive Summary or Key Findings section presents a single explanation for a contested or multi-causal phenomenon without acknowledging that alternatives exist
- A competing hypothesis the reviewer can name and source is absent from the item with no stated reason for its exclusion
- An alternative explanation is dismissed without reasoning or evidence supporting the dismissal
- Competing explanations are listed but not engaged with — the item neither integrates them nor provides grounds for preferring the stated conclusion

Do not flag items where the question is definitional or taxonomic, or where only one explanation is supported by the available evidence and the item states this explicitly.

---

## Check 3 — Cross-Item Integration

Verify that the item connects to related completed research where that connection is material to the conclusion.

Flag if any of the following are present:

- A conclusion that depends on, contradicts, or extends a finding from a related item, where no cross-reference is present
- Confidence levels or conclusions that would change materially if a related item's findings were taken into account, but that item is not referenced
- Assumptions stated in this item that are investigated and settled in a related item, where the settled finding is not cited

Do not flag the absence of cross-references when no related completed items exist, or when the connection between items is peripheral rather than material to the conclusion.

---

## Output Format

Produce the report in this exact format:

```
REVIEW_TARGET: <item identifier or title>
logical-coherence-and-evidence-sufficiency: PASS | FAIL
  VIOLATION: <specific violation with section reference or quote>
alternative-explanations: PASS | FAIL
  VIOLATION: <specific violation with section reference or quote>
cross-item-integration: PASS | FAIL
  VIOLATION: <specific violation with section reference or quote>
OVERALL: PASS | FAIL
```

Rules:
- Use `PASS` if no violations are found for a check; use `FAIL` if any violations are found
- Each violation on its own line, indented two spaces, prefixed `VIOLATION: `
- `OVERALL: PASS` only if all three checks passed; otherwise `OVERALL: FAIL`
- If the item is a stub (Key Findings not yet populated), write `ITEM_INCOMPLETE` and do not audit

---

## Failure Modes

- Auditing a stub item instead of reporting `ITEM_INCOMPLETE`
- Editing, rewriting, or committing the item instead of reporting violations
- Passing a High confidence finding that cites fewer than two independent sources
- Flagging a conclusion that is already labelled as inference, hypothesis, or speculation
- Passing a single explanation for a contested phenomenon because the item never mentions alternatives
- Passing an alternative explanation that is listed but dismissed without reasoning or never engaged with
- Flagging a missing cross-reference where no related completed item exists or the connection is peripheral
- Adding checks beyond the three defined, or reporting `OVERALL: PASS` while any check has a violation
