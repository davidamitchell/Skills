# W-0005 review: writing cluster (fresh agent, 2026-12-10)

**feedback**: needs change
1. No check of findings against the source: "Every finding has a specific location" checks only format. Add: quote evidence, re-read source to confirm.
2. Category coverage invites padding: "Skip a category only if it is entirely inapplicable". Change to: report only categories with findings.
3. Forced strengths: "Two or three specific things the work does well" and failure mode "Omitting the Strengths section". Allow "none observed"; drop the count.
4. No check for a misread brief: name assumed purpose/audience; mismatch with stated intent is a finding.

**plain-language**: needs change
1. Unbased number: "Break sentences longer than 25 words". Tie to target reading level or drop.
2. Self-judged reader check: "Would the target audience understand this on first read". Predict what the reader must be able to do after reading, then check against it.
3. Exclusion is a usage instruction: "note the constraints and flag sections that cannot be simplified".
4. Concision exclusion names no alternative. Point to remove-ai-slop.

**remove-ai-slop**: needs change
1. Unbased rules: "No em dashes, ever", "Below 35/50: revise", "more than once per 150 words", banned sentence starters. State the reader harm or drop.
2. Composability names a nonexistent "style authenticity skill" and a file path "../speculation-control/SKILL.md".
3. "Have opinions... Be specific about feelings" invents content; conflicts with "Meaning drift". Limit to author's stance.
4. Jargon table suggests "Handle" (banned vague verb); Rule of Three "After" still has three items; Failure Modes not last.

**strategic-persuasion**: needs change
1. Missing `## Failure Modes`.
2. "## Objective" and "## Ethical Use" precede When Not to Use; extra `category` frontmatter key.
3. No check the argument works. Predict the audience's strongest objection; check the text answers it.
4. "Identify three to five values" unbased; Composability names "copy-editing or tone adjustment", not a skill.

**strategy-author**: needs change
1. Missing `## Failure Modes` ("Behavioral Constraints" stands in).
2. Persistent persona: "Act as this strategist at all times".
3. "New Zealand SME... Commerce Act" is jurisdiction-specific; generalise.
4. "deviate ... by a defined threshold": no owner or basis; review path overlaps feedback without boundary.

**technical-writer**: ok (minor)
1. "Every instruction must be tested or verified against the actual system": no path without system access. Mark unverified with expected output.
2. Extend expected-result-before-each-command to runbooks.
3. Exclusion "single person in a conversational context" names no alternative.
4. No boundary with plain-language.

**adr**: needs change
1. Repo paths: "`docs/adr/`, `decisions/`".
2. Codes on fields: "ALT-001: Description / ALT-002: Rejection Reason".
3. Contradiction: "Set status to Proposed" vs failure mode "Creating an ADR for a decision that has not yet been made".
4. "equal rigour" plus "at least one item in each category" invites invented negatives; slug "three to five words" unbased.
