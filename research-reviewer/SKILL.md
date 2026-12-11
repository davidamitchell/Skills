---
name: research-reviewer
version: "1.1"
description: Runs the final gate on a research item under review by applying citation-discipline, speculation-control, remove-ai-slop and peer-reviewer once each and giving one OVERALL verdict; use to decide whether an item can be marked completed. Audit-only, never edits the item.
---

# Skill: Research Item Review

## When Not to Use

- When the research item is still in progress — complete the investigation first
- When a quick sanity check is needed rather than a full audit — use `citation-discipline`, `speculation-control`, or `remove-ai-slop` individually
- When the goal is to improve the writing — this skill audits; it does not rewrite

---

## Interaction Protocol

**Operating mode**: Audit-only. Read the item. Report violations. Do not edit, rewrite, or commit anything.

**Before starting**, confirm:
1. Is the item complete? (the sections of the template in `research` §6 are populated, not stubs or "TBD")
2. Which sections require full audit? (the §6 sections require full checks; a Context section has lighter standards; see Scope Notes)

**Output**: A structured violation report. See Output Format.

---

## Inputs and Outputs

**Input**: A research item under review, following the template in `research` §6  
**Output**: A structured audit report with per-skill PASS/FAIL verdicts and specific violations  
**Composability**: Use after `research` §8 Output Finalisation. `research` owns the item template and statuses; this skill is the final gate and the only place `peer-reviewer` runs. Applies `citation-discipline`, `speculation-control`, `remove-ai-slop`, and `peer-reviewer` in sequence.

---

## Scope Notes

Apply these standards consistently across all items:

**§6 sections (`research` §6 Item Template)**: Full audit. All four skills apply at maximum rigour.

**Context section**: Lighter standard.
- `citation-discipline`: flag only hard factual claims (specific statistics, named studies, precise dates) that lack a source. Do not flag framing prose, motivating rationale, or working hypotheses.
- `speculation-control`: flag overconfident assertions presented as settled fact. Allow unlabelled framing assumptions and working hypotheses — the Context section is intentionally a pre-investigation framing device.
- `remove-ai-slop`: apply normally.

**Template structure**: Do not flag required structural elements (section headers, numbered sections, Evidence Map table) as AI slop. These are required by the format.

---

## Step 1 — Citation Discipline

Check the §6 sections (`research` §6 Item Template) for:

- Factual claims with no source, and claims that need a label under the Epistemic Labels table in `speculation-control` but carry none
- Sourced claims where the citation does not directly support what is asserted
- Vague quantifiers ("many", "most", "significant") used without sourcing
- Acronyms or initialisms used without expansion on first occurrence
- Domain terms used without a link to an authoritative definition

Do not flag stubs or "TBD" sections — an incomplete section is not a citation violation.

Judge labels against the set in `speculation-control` (Epistemic Labels).

---

## Step 2 — Speculation Control

Check the §6 sections (`research` §6 Item Template) for:

- Statements that carry no label, or the wrong label, from the set in `speculation-control` (Epistemic Labels)
- `Speculation:` or `Opinion:` where the item's question did not invite them
- Overconfident language ("clearly", "obviously", "undeniably") unsupported by evidence
- Evidentiary gaps filled with invented or assumed detail presented as fact

---

## Step 3 — Remove AI Slop

Check the §6 sections for:

- Formulaic AI writing patterns: predictable transitions ("Furthermore", "Additionally", "It is important to note"), symmetrical paragraphs, explicit meta-structure ("In conclusion")
- Alignment artifacts: safety-prefacing language, over-explained causal links, unnecessary framing sentences
- Lexical monotony: repeated sentence openings, uniform sentence length, excessive hedging density

Apply `remove-ai-slop/SKILL.md` checks in full.

---

## Step 4 — Peer Review

Apply `peer-reviewer` in full and copy its three check results into the report. Do not add checks of your own here; `peer-reviewer` is the only source of these checks.

---

## Output Format

Produce the report in this exact format:

```
REVIEW_TARGET: <item identifier or title>
citation-discipline: PASS | FAIL
  VIOLATION: <specific violation with section reference or quote>
speculation-control: PASS | FAIL
  VIOLATION: <specific violation with section reference or quote>
remove-ai-slop: PASS | FAIL
  VIOLATION: <specific violation with section reference or quote>
peer-reviewer: PASS | FAIL
  logical-coherence-and-evidence-sufficiency: PASS | FAIL
    VIOLATION: <specific violation with section reference or quote>
  alternative-explanations: PASS | FAIL
    VIOLATION: <specific violation with section reference or quote>
  cross-item-integration: PASS | FAIL
    VIOLATION: <specific violation with section reference or quote>
OVERALL: PASS | FAIL
```

Rules:
- Use `PASS` if no violations are found for a skill; use `FAIL` if any violations are found
- Each violation on its own line, indented two spaces, prefixed `VIOLATION: `
- `OVERALL: PASS` only if all four skills passed; otherwise `OVERALL: FAIL`
- If a companion skill cannot be loaded, write `CANNOT_AUDIT` as its result and set `OVERALL: FAIL`; an unaudited item is not a passing item
- If the item is a stub (Key Findings not yet populated), write `ITEM_INCOMPLETE` and do not audit

---

## Failure Modes

- Auditing a stub item instead of reporting `ITEM_INCOMPLETE`
- Editing, rewriting, or committing the item instead of reporting violations
- Skipping a companion skill, or applying it more than once, instead of running each exactly once
- Adding checks of its own to the peer-reviewer step instead of copying its three results
- Flagging required template structure (section headers, numbered sections, Evidence Map table) as AI slop
- Holding the Context section to the full §6 standard, including flagging framing assumptions and working hypotheses
- Reporting a companion skill's result as PASS when it could not be loaded, instead of `CANNOT_AUDIT` with `OVERALL: FAIL`
- Flagging a "TBD" or stub section as a citation violation
