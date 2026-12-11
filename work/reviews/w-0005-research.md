# W-0005 review: research cluster (fresh agent, 2026-12-10)

**research**: needs change
1. Repo-specific references: "Refer to the project's AGENTS.md § MCP Configuration", "Search `completed` and `reviewing` research items", "the published site cannot render them".
2. No prediction before investigating: per sub-question, state expected answer and refuter; record misses and causes.
3. Loops lack stopping points: "loop until no contradictions remain", `limits_reached` undefined, fixed lens list.
4. §8 duplicates companion checks and has drifted (8.2 vs speculation-control word lists); §8.4 self-runs peer review.

**research-question**: needs change
1. Missing `## Failure Modes`.
2. Rewrite template forces judgement: "What is the [best / most appropriate / correct] [X]".
3. "at least two atomic sub-questions" fails atomic questions; unbased number.
4. No prediction step: Motivated test should state which answer changes the decision.

**research-reviewer**: needs change
1. "SKILL_FILE_MISSING ... treat it as PASS" hides an environment fault.
2. Requires `[fact]`/`[inference]`/`[assumption]` on every claim; citation-discipline and research do not.
3. Peer review can run three times (research §8.4, this Step 4, peer-reviewer).
4. Missing `## Failure Modes`; assumes one repo's item template.

**peer-reviewer**: needs change
1. Missing `## Failure Modes`.
2. Same trigger as research-reviewer.
3. Check 3 needs "related completed research", not in Input.
4. "commonly discussed in the domain" assumes field knowledge; require naming and sourcing the alternative.

**citation-discipline**: needs change
1. Description promises "without disrupting prose flow"; body gives nothing actionable.
2. Asks inline/footnote/endnote but defines none.
3. No common-knowledge exemption; bans "internal document" even as primary source.
4. Case patches: "web search synthesis", "Enterprise Server documentation cited for ... github.com".

**inline-citation**: needs change (minor)
1. Canonical form is raw HTML; allow target format's link syntax.
2. No two-author rule.
3. "Correct" example cites a causal claim as fact.
4. Core n/a.

**speculation-control**: needs change
1. "Speculation may only occur when the user explicitly requests it" conflicts with research's required inference.
2. Two label sets with no rule for which.
3. Fixed word list scan; define the class, keep words as examples.
4. When Not to Use names no alternative.
