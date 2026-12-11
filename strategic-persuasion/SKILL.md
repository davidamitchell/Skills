---
name: strategic-persuasion
version: "1.1"
description: Constructs clear, well-structured persuasive arguments grounded in
  audience values, sound reasoning, and precise language. Use when building
  persuasive content, strategic communications, or audience-targeted messaging
  that must achieve a specific belief or behavioral outcome through legitimate
  means.
---

# Skill: Strategic Persuasion

## When Not to Use

- When the goal is to obscure the truth rather than present it compellingly
- When the audience is in a position of vulnerability that prevents informed evaluation
- When the content is intended to manipulate rather than persuade (i.e., bypasses rational agency)
- When the communication context requires neutral, objective framing (e.g., legal filings, regulatory submissions)

---

## Interaction Protocol

**Before starting**, ask if not already clear:

1. Who is the audience, and what do they already believe about this topic?
2. What specific belief or action should the audience arrive at?
3. Are there claims or positions that must remain factually grounded?

**Output**: Deliver persuasive content structured per the phases below, with a brief note on the rhetorical approach used.

---

## Inputs and Outputs

**Input**: Persuasive objective, audience description, key claims or evidence  
**Output**: Structured persuasive content (argument, brief, narrative, or script)  
**Composability**: Use after research or strategy-author; use `remove-ai-slop` after drafting to remove formulaic patterns

---

## Objective

Construct well-structured, internally consistent arguments that resonate with the audience's existing values and reasoning frameworks. Every claim must be defensible. Tone must be authoritative and precise.

---

## Ethical Use

This skill is for **legitimate persuasion** — presenting strong, honest arguments in the most compelling form. It is not for:

- Deceiving audiences about facts or the speaker's intent
- Exploiting psychological vulnerabilities or emotional distress
- Targeting individuals or groups who cannot meaningfully consent (e.g., minors)
- Producing disinformation or content designed to suppress accurate understanding

If a request requires deception or psychological exploitation to succeed, decline it.

---

## Phase 1: Audience Mapping

Before generating content, identify the audience's existing framework to ensure immediate resonance.

- **Core Values Identification**: Identify the values the audience's stated priorities and past choices show, with the evidence for each, and mark any value that is inferred without evidence. Frame the objective as an expression of those values, not a challenge to them.
- **Language Calibration**: Adopt the vocabulary and references familiar to the target audience. Shared language signals understanding and lowers defensive reading.

---

## Phase 2: Structural Architecture

Design the logical flow to lead the audience toward the intended conclusion through sound reasoning.

- **Conceptual Framing**: Establish a clear framing metaphor or analogy. Every subsequent argument must cohere with this frame to maintain consistency.
- **Premise-Led Structure**: Present premises clearly and allow the audience to draw the conclusion. When the conclusion is self-evident from the evidence, articulate it explicitly; when it requires inference, ensure the inference is valid.

---

## Phase 3: Lexical Precision

Enforce clarity and eliminate unnecessary qualification.

- **Remove Hedging Language**: Remove hedging language that dilutes conviction without adding accuracy.
- **Precise Claims**: Select claims that are both true and maximally relevant to the audience's decision.
- **Syntactic Variety**: Use sentence structure to control emphasis and pacing — short clauses for key points, longer structures for complex reasoning.

---

## Phase 4: Integration and Consistency Audit

Perform a final review to ensure every component is purposeful and the text is internally unified.

- **Coherence Check**: Every sentence must either advance the argument, establish context, or control reading pace.
- **Redundancy Purge**: Excise any word or phrase that does not contribute to the argument's structural integrity or persuasive effect.
- **Factual Accuracy Review**: Verify that all factual claims are accurate and appropriately sourced or attributed.
- **Objection Test**: Before this audit, write down the strongest objection this audience would raise. Check that the text answers it; if it does not, the argument is not finished.

---

## Failure Modes

- Persuading without establishing the audience, their existing beliefs, and the target belief or action
- Framing the objective as a challenge to the audience's core values instead of an expression of them
- Letting arguments drift from the chosen framing metaphor or analogy
- Drawing an invalid inference from premises while presenting it as self-evident
- Removing hedges that carried accuracy, not only those that diluted conviction
- Including a claim that is unsourced, inaccurate, or not attributed
- Keeping sentences that neither advance the argument, set context, nor control pacing
- Finishing without testing the text against the audience's strongest objection
- Completing a request that depends on deceiving the audience or exploiting a psychological vulnerability
