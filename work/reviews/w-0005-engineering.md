# W-0005 review: engineering cluster (fresh agent, 2026-12-10)

**code-review**: needs change
- Python syntax in a language-agnostic skill: "`except` ... `except Exception`". Use "catch clause", "catch-all".
- Fixed coverage: "Apply all dimensions in sequence. Do not skip a dimension". Spend depth by purpose and risk; record clean dimensions in one line.
- Wrong targets: "use before strategy-author (to translate findings into architectural decisions)"; "use a separate authoring pass first" names no skill. Point to swe, adr, tdd.
- "Are dependencies at known-safe versions?" gives no method.

**swe**: needs change
- "Apply all five principles to every design": scale depth to size and reversibility (as 6.2 does).
- "done when its intended effect is confirmed in production": agent stalls. Name observable outcome and confirmer; else "merged, unconfirmed".
- Composability lacks tdd and adr, which 5.1 and 6.2 need.
- 5.2 states predictions well; no change.

**tdd**: needs change
- Missing `## Failure Modes`.
- Unbased numbers: "the full suite must run in seconds", "less than a minute". Tie to run frequency.
- "confirm with your partner": undefined role.
- "Every new function or method has at least one test" contradicts naming tests for behaviour.

**remote-client-etiquette**: needs change
- "Fetch robots.txt per host and obey it" applies to API calls too; scope to crawling.
- Unbased numbers: "about 3 to 5", "a tenth of requests", "five minutes".
- "Slow down before the limit is hit": no amount or timing.
- "large timestamp" undefined.

**adversarial-review**: needs change
- Mostly essay, not imperatives; no step sequence or output format.
- Undecided stopping ("Some implementations use fixed rounds; others..."); "at least one rebuttal loop" fixed count. Stop when a round adds no new finding; spend reviewers by expected value.
- Uncited claim: "Research on... D3... shows".
- Description lacks "Use when"; "Use it selectively for low-stakes work" reads as an instruction to use it.

**skill-author**: needs change
- Description is two sentences, breaking its own single-sentence rule.
- Description promises auditing an existing skill; body covers only creation.
- Checklist "Sections (all must be present)" lists three; omits Failure Modes and operational sections.
- No practical trigger check: predict prompts that should and should not trigger, check against neighbours; add README/CHANGELOG to checklist.
