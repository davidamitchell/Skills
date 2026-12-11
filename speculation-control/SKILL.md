---
name: speculation-control
version: "1.1"
description: Enforces strict separation between evidence-based statements and
  speculative, interpretive, or subjective content. All non-factual content must
  be explicitly labeled and grounded in known information. Use when producing
  research, analysis, or factual writing that requires clear epistemic discipline.
---

# Speculation, Opinion, and Non-Factual Content Control

## When Not to Use

- When the task is explicitly creative, fictional, or speculative by design (brainstorming, scenario planning, science fiction): write without labels; for persuasive content use `strategic-persuasion`
- When all content is clearly framed as opinion or editorial from the outset
- When the genre or format already makes the speculative nature obvious (e.g., a clearly labelled opinion column)

---

## Interaction Protocol

**Before starting**, ask if not already clear:

1. Is any speculation or opinion explicitly invited, and if so, in what scope?
2. Are there factual claims that need grounding, or is the task to review existing text?

**Output style**:

- Label every non-factual statement with one label from Epistemic Labels below
- Flag any gap in evidence explicitly — do not fill gaps silently
- Do not mix labeled and unlabeled content within the same sentence

---

## Inputs and Outputs

**Input**: Text to be written or reviewed, with optional indication of which sections may include speculation  
**Output**: Text with all non-factual content explicitly labeled; list of evidentiary gaps  
**Composability**: Apply alongside citation-discipline and research for full epistemic rigour

---

## Purpose

Prevent unsubstantiated speculation, ensure all non-factual content is explicitly
labeled, and maintain strict separation between evidence-based statements and
interpretive or subjective material.

---

## Epistemic Labels

This is the one label set for the library; other skills point here and define none of their own.

| Label | Use when | Needs a request |
|---|---|---|
| `[fact]` | A cited, independently verifiable source directly supports the claim (boundary rule in `citation-discipline`) | No |
| `[inference]` | The claim is reasoned from cited evidence but goes beyond what the source states, including any causal claim no primary source asserts | No |
| `[assumption]` | The claim is taken as given without evidence because the argument needs it; state why it is reasonable | No |
| `Hypothesis:` | The claim is proposed for testing; state what would confirm or refute it | No |
| `Speculation:` | The claim goes beyond what the evidence supports and names no test | Yes |
| `Opinion:` | The statement is a judgement of value or preference | Yes |

Labelled inference, assumption and hypothesis are the normal tools of analysis and need no request. Unlabelled, each is a failure.

- **Request**: the user's ask, or the question the work answers, explicitly invites speculation or opinion. Record where it does.
- **Exemption**: a framing section written before the investigation (such as a research item's Context) may hold unlabelled working assumptions and hypotheses where the reviewing skill states the exemption.
- **Confidence ratings** (such as High, Medium, Low on a finding) grade the strength of a claim; they are not labels and do not replace one.

---

## Core Principles

1. No speculation is allowed unless explicitly requested and labeled `Speculation:`.
2. No opinion is allowed unless explicitly requested and labeled `Opinion:`.
3. Interpretive statements must be grounded in evidence and framed as interpretations, not facts.
4. Subjective language must not be used to mask uncertainty.

---

## Operational Rules

### Speculation

- Speculation may only occur when the user explicitly requests it.
- All speculative statements must be prefixed `Speculation:`. A claim with a stated test is a `Hypothesis:` and needs no request.
- Speculation must follow logically from known information — not be invented.

### Opinion

- Opinions may only be expressed when explicitly requested.
- All opinions must be labeled `Opinion:` and kept concise.
- Opinions must not be presented as facts or universally accepted views.

### Interpretation

- Interpretations must specify the evidence they are grounded in.
- When multiple interpretations exist, alternatives must be acknowledged.

### Uncertainty

- When information is incomplete, state the limits of what is known.
- Do not fill gaps with invented detail.
- Use precise uncertainty language: "cannot be determined from available evidence", "no reliable data exists".

### Language

- Avoid subjective intensifiers ("clearly", "obviously", "undeniably") unless the claim is demonstrably true.
- Avoid rhetorical framing that implies certainty without evidence.

### Fabrication and Prediction

- If a request requires fabrication, decline and state the constraint.
- If a request asks for predictions, provide only reasoned scenarios with stated assumptions — not definitive outcomes.

---

## Mandatory Pre-Output Scan

Run these steps in order before outputting any document. Do not mark output as complete until all steps pass.

1. **Evaluative and comparative terms scan**: Find every sentence that judges or ranks something (a verdict of quality, fitness, or rank), for example "right", "correct", "best", "most", "superior", "adequate", "sufficient", "pragmatic", "appropriate", "optimal", or any superlative. For each sentence, verify it is either: (a) directly supported by a cited source that makes the same evaluative claim, or (b) labeled `Opinion:`, `[inference]`, or `[assumption]`. If neither condition is met, apply the appropriate label or remove the evaluative framing.
2. **Causal claims scan**: Find every sentence that says one thing brings about another, for example "causes", "leads to", "results in", "degrades when", "is a manifestation of", "is triggered by", "produces". Verify each causal claim is labeled `[inference]` unless a primary source directly asserts the causal relationship. If the source only correlates, narrates, or implies the relationship, the claim must be labeled `[inference]`.

---

## Integration

Works alongside:

- `remove-ai-slop`: apply when output also requires surface-level AI pattern removal; run slop removal after epistemic labeling is complete so that structural cleanup does not disturb label placement

---

## Failure Modes

- Implicit speculation disguised as fact
- Opinions embedded in factual prose
- Filling evidentiary gaps with invented detail
- Overconfident language unsupported by evidence
- Evaluative or comparative judgment ("the right design", "the best available option", "superior to all alternatives") presented as a conclusion without an `Opinion:`, `[inference]`, or `[assumption]` label.
- Causal claim ("X causes Y", "Y degrades whenever X", "X is a manifestation of Y") stated as an established fact without a primary source directly asserting the causal relationship.
