# Changelog

All notable changes to this project will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added
- `ontology-modelling/SKILL.md` (W-0062): works out what exists in a domain and how it relates, or reviews an existing ontology; asks identity (kept apart from membership), essence, unity and dependence of each concept, places it as a thing, a relation or an attribute of either, writes rules with cases in, out and hard, reruns every case after each change, and puts one question at a time to the people who decide; teaches each principle on the person's own case, with a worked example
- `interface-design/SKILL.md` (W-0048): designs or reviews an interface using only rules that rest on a measured study or a standard with a measurable criterion, each stating the condition it was measured under and a check two reviewers would score the same; nine rules (touch target hit area, edge targets, drag-and-lift selection for dense items, no hover-only content, reflow at 320 pixels, body text size, contrast, light-background default, exploratory response under 500 ms); a table of common claims examined and excluded with the reason (three-click rule, dyslexia fonts, hidden navigation, thumb-zone maps, broad menus)
- `data-visualization/SKILL.md` (W-0046): designs, builds or critiques a visualization; starts from the reader's questions (nested model), reads one dataset as each kind of data it can be (sequences, text corpus, network, population, information source, space-time points, observer against reference) with each reading's methods and forms, picks forms by expressiveness and effectiveness, tests patterns against a null model with lineups and held-out checks, separates the build pipeline into testable stages, and verifies with data, encoding, algebraic, access, rendering and fresh-reader checks
- `system-design/SKILL.md`: judges the Cynefin domain first (starts in disorder; complex problems are probed, not designed), models entities and systems of record, divides by actor of change, applies the other SOLID principles outside code only with a stated mapping and limit, and predicts which parts each change touches; tested on a live case and a routing test
- `system-model/SKILL.md`: models stocks, flows, loops with polarity, delays and information flows behind a recurring or counter-intuitive outcome; ranks leverage points by depth; predicts delayed and second-order effects with a refuting observation; tested on a live case and a routing test
- `assumption-mapping/SKILL.md`: extracts the assumptions an artefact depends on (present, effective, persistent; how far its errors spread), places them by importance against evidence (only observed behaviour counts), and designs tests with success criteria fixed in advance and thresholds derived from the decision; tested twice by fresh agents on a live design
- `remote-client-etiquette/SKILL.md` — new skill for client behaviour toward services the author does not own; authority order (server signals, own floor, bounded backoff), the robustness principle applied fail-safe, RFC 9110/6585/9309 rules, bounded retries, offline test cases, and an outbound-call review checklist; removes the need to re-derive polite-fetching rules in each repository
- `adversarial-review/SKILL.md` — new skill for structured adversarial critique using opposing reviewer roles, debate/rebuttal loops, and synthesis verdicts to expose hidden risks across code, plans, documents, strategies, and agent outputs
- `backlog-worker/SKILL.md` — new skill for autonomous execution of backlog items; selects the next ready item, decomposes it into atomic actions, executes each action using the appropriate sub-skill (swe, tdd, research, code-review, technical-writer, feedback), reviews the output, records learnings as append-only entries, and advances the item to done; includes an ambiguity gate that returns vague items to needing_refinement rather than executing them, and a blocker protocol that stops and records rather than fabricating progress

### Changed
- `system-design`, `swe`, `backlog-manager` (W-0062): each names `ontology-modelling` where the work meets it; no rule changed
- `swe` 1.4, `interface-design` 1.2 (W-0061): web pages are designed as the web was. `swe` Section 2 applies Fielding's uniform interface to pages as well as APIs (list the things, give each an address, link to them), folds the properties table into the constraints, and drops the advice that hypermedia can be left out of a REST design if documented. `interface-design` Principle 3 becomes "follow the web's idioms, then the site's own", with checks across pages for things and their addresses, links, and controls that do the same job. Text that repeated other rules is removed, so the two together are no longer than before. `code-review` 1.4 points to `interface-design` for code that produces pages
- `swe` 1.3, `tdd` 1.3 (W-0060): both gain the Output Rule as a foundation: whatever produces output, of any kind, ensures it is syntactically valid, and the duty falls on the producer and on whoever writes it. `swe` says how to design for it and rejects a design that can emit invalid output; `tdd` requires a test per producer that fails on invalid output, judged by the format's own rules
- `interface-design/SKILL.md` 1.1 (W-0050): a section of principles from named design canon, labelled canon and kept apart from the measured rules, with its own admission test (named source, a check two reviewers score the same, no conflict with a rule); holds don't bury the lead (a purpose sentence per page, stated on the first screen), don't let the user lose their place (a selection marked in every view that shows it; keeping the scroll place is listed as excluded until a canon source that states it is read) and don't break the native experience (page scroll, back, pinch zoom and links keep working); the Interaction Protocol asks what each page is for; Rule 3's drag starts so the page still scrolls, and `data-visualization` says the same where it cites Rule 3
- `interface-design/SKILL.md` 1.1 (W-0058): Rule 3 also requires every item in a drag-and-lift region to be selectable by tap or click without dragging, as WCAG 2.2 2.5.7 Dragging Movements (AA) requires, and its check fails a region with no such path
- `backlog-manager` 2.0, `backlog-worker` 3.0 (W-0052 to W-0057): the manager becomes the backlog's product manager. A backlog states a containing outcome (a phase or any larger result) with done-when conditions; Dispatch hands one item at a time to the worker with a brief naming the condition it moves and a review call judged by materiality and impact, checks each returned result against the conditions, and stops when they are met. A stuck worker returns the item and the manager routes it to the user, a research or spike item, or a persona vote through `adversarial-review`. `Groom` and `Reorder` keep priority in an Order list apart from creation order. An item needing refinement is refined before dispatch, named or not. Exploratory asks stay on the backlog as finding items, or go to a separate research backlog. The worker no longer selects, refines, asks the user, or picks the next item
- `data-visualization/SKILL.md` 1.1 (W-0049): a resolution check for dense views on a phone (minimum row height by encoding, from measured estimation error, and what to do when it fails); linear over radial layouts and small multiples over animation on phones, from crowdsourced phone studies; drag-and-lift inspection instead of hover; a 500 ms limit on exploratory interactions; touch-target numbers now come from `interface-design`; the rainbow, small-multiples and forking-paths rules name their measured evidence, and the overview-first order is labelled a heuristic
- `backlog-manager` 1.3, `backlog-worker` 2.2, `tdd` 1.2 (W-0047): a backlog may state its current phase outcome above the items; Refine keeps each item to one thin slice; the worker names the phase outcome at start, plans the thinnest slice, and checks any unplanned step or third attempt against the phase outcome, sending off-path work to the backlog; `tdd` tests required behaviour through the public interface only, each test named for the rule or failure it guards
- `research/SKILL.md` 1.4 and `system-model/SKILL.md` 1.1 (W-0046): When Not to Use sends visual exploration and chart work to `data-visualization`
- Research cluster (W-0030 to W-0034): `research-reviewer` flags missing labels by the `speculation-control` table, not a fixed label on every claim; `peer-reviewer` takes related completed items as input and requires a named, sourced alternative; `citation-discipline` defines inline, footnote and endnote, adds a common-knowledge exemption, treats internal documents as primary for their own organisation, and generalises its process-not-source and scope examples; `inline-citation` allows the target format's link syntax, adds a two-author rule, and its example claim matches its source; `speculation-control` scans by class with words as examples and its creative-work exclusion says what to do
- `research/SKILL.md` (W-0028): each atomic question starts with a stated expected answer and refuter, and misses are recorded with their cause; `limits_reached` is defined; the consistency loop stops on a pass with no new contradiction; lenses are chosen by relevance and skipped ones named; no reference to a published site
- `research-question/SKILL.md` (W-0029): the rewrite pattern no longer forces a "best" judgement; Motivated asks which answer would change the decision
- `skill-author/SKILL.md` (W-0027): the checklist covers operational sections and Failure Modes, adds a trigger check (requests that should and should not land on the skill, read from descriptions alone) and the README and CHANGELOG records; auditing an existing skill is defined as Steps 1, 3 and 4 on that file
- `adversarial-review/SKILL.md` 1.2 (W-0026, W-0044): essay sections replaced by five imperative steps (set up, independent passes, rebuttal rounds, synthesis, output format); critics are spent by expected value and kept independent; the uncited "D3" research claim and the unsupported outcomes section are removed
- `remote-client-etiquette/SKILL.md` (W-0025): robots.txt applies to crawling, not documented APIs; reset values are read as seconds unless specified or impossible; slowing down means pacing the remaining quota to the reset
- `swe/SKILL.md` (W-0023): principle checks scale with scope and irreversibility; done needs a named observation and confirmer, else "merged, unconfirmed"
- `tdd/SKILL.md` (W-0024): suite speed tied to running after every change; "partner" is the user; timing claims without basis removed
- `adr/SKILL.md` (W-0021): one code per alternative; no example repository paths; a `Proposed` ADR is distinguished from an open question
- `code-review/SKILL.md` (W-0022): language-neutral catch-clause wording; every dimension is checked but depth follows risk; dependency safety is checked against the ecosystem's advisory database
- `technical-writer/SKILL.md` (W-0020): instructions that cannot be run are marked unverified with their expected output; runbook commands state their expected output first; the conversational exclusion says what to do instead
- `strategic-persuasion/SKILL.md` (W-0018): Objection Test, the text must answer the audience's strongest objection
- `strategy-author/SKILL.md` (W-0019): no standing persona; the small-business and financial-services adaptations name the kinds of law instead of New Zealand statutes; unscheduled review triggers use a tolerance set at commitment; writing critique goes to `feedback`
- `remove-ai-slop/SKILL.md` (W-0017): the em dash ban states the reader harm it prevents; the Wh- starter ban narrows to rhetorical questions answered at once and cleft openers, so ordinary "When X, do Y" sentences pass; the jargon table no longer suggests the banned verb "handle"; the Rule of Three example no longer ends on three items
- `plain-language/SKILL.md` (W-0016): the readability check tests the reader's task, written down before rewriting, instead of a self-judged "would they understand"; the concision exclusion names `remove-ai-slop`; verbatim legal text is left unchanged
- `feedback/SKILL.md` (W-0015): states the purpose and audience it judges against, and a gap between work and stated purpose is a finding; every finding is confirmed by re-reading its source; only categories with findings are reported; "none observed" is a valid Strengths entry
- Numbers (W-0014): every count or threshold states its basis or gives way to the rule that produces it. Cited: GOV.UK's 25-word sentence limit (`plain-language`), RFC 9309 robots.txt caching and Google SRE ch. 21 retry defaults (`remote-client-etiquette`), APA 7 for `et al.` (`inline-citation`), Myers for equivalence classes (`tdd`). Replaced by rules: `remove-ai-slop` scoring and rhythm counts, `strategic-persuasion` value count, `feedback` strengths count, `adr` alternatives, consequences and slug length, `research-question` decomposability, `strategy-author` review cadence, `swe` canonical model threshold (from the translator arithmetic), `tdd` coverage checklist, `adversarial-review` rebuttal rounds, skill-author and AGENTS.md exclusion count
- Strategy to backlog (W-0013): `strategy-author` gains Hand Off to the Backlog (one item per committed action, Outcome from its milestone, Context naming the strategy and diagnosis element, milestone order, no duplicates) and a matching failure mode; `backlog-manager` Add keeps a supplied Outcome and Context verbatim, creates one item per call in the order given, and still does not decompose. No new skill or command
- Structure (W-0012): `backlog-manager`, `peer-reviewer`, `research`, `research-question`, `research-reviewer`, `strategic-persuasion`, `strategy-author` and `tdd` gain a Failure Modes section drawn from their own rules; Failure Modes is last and unnumbered in every skill; `theoretical_foundations` moves from frontmatter into the body of `remote-client-etiquette`, `strategy-author` and `swe`, and `category` is dropped from `strategic-persuasion`; `strategic-persuasion` opens with When Not to Use; `adversarial-review` states its trigger; README index is alphabetical
- `skill-author/SKILL.md` 1.1, AGENTS.md, README checklist: a description names the task and its trigger, with no sentence count (W-0012)
- Cross-references (W-0011): every named skill exists and every decision record points to `adr`. `remove-ai-slop` 2.2 replaces the nonexistent "Style authenticity skill" with real skills; `strategic-persuasion` 1.1 names `remove-ai-slop`; `research` 1.3 names `research-question` and drops a repository path; `code-review` 1.3 and `swe` 1.2 send decisions to `adr` instead of `strategy-author`, `code-review` names `adversarial-review`, `swe` names `tdd`; `technical-writer` 1.1 links design decisions to `adr` and redirects simplification to `plain-language`; `remote-client-etiquette` 1.2 records load decisions with `adr`; `feedback` 1.2 redirects high-stakes critique to `adversarial-review`. `strategy-author` 1.1 redirects software design to `swe`, organisation design to `system-design`, documentation to `technical-writer` and persuasion to `strategic-persuasion`; `technical-writer` redirects single decisions to `adr`; `feedback` redirects research-item checks to `research-reviewer`. Reciprocity is required only for pairs that could be picked for the same request or that gate each other
- `remote-client-etiquette/SKILL.md` 1.1: description triggers on assessing a service; Assessing a Service separates signals (pacing) from documented quotas and limits (planning, and the floor where no signal is sent); checklist and failure mode to match; `swe` requires the client design to name both (W-0043)
- `citation-discipline/SKILL.md`: citation placement defers to the chosen style (`inline-citation` when it applies); end of sentence is the default only when no style is chosen (W-0010)
- `feedback/SKILL.md` 1.1: Verdict Rule (a finding blocks when the work would fail its purpose, mislead, or behave incorrectly) and a `Verdict: Pass | Fail` line; `code-review` 1.2 and `adversarial-review` 1.1 apply it with their severity names; `backlog-worker` defines a passing review by it (W-0009)
- `speculation-control/SKILL.md` 1.1: one Epistemic Labels table for the library (`[fact]`, `[inference]`, `[assumption]`, `Hypothesis:`, `Speculation:`, `Opinion:`) with triggers; labelled inference, assumption and hypothesis need no request; defines request, the framing-section exemption, and confidence ratings as separate from labels (W-0008)
- `citation-discipline/SKILL.md` 1.1, `research`, `research-reviewer`: point to that table instead of ruling on labels themselves (W-0008)
- `remove-ai-slop/SKILL.md` 2.1: voice advice on opinions and feelings applies only where they are invited (W-0008)
- `research/SKILL.md` 1.2: owns the research-item template and statuses (§6); §8 points to each companion checklist instead of copying it and no longer runs peer review (W-0007)
- `research-reviewer/SKILL.md` 1.1: distinct description as the final gate; the only place `peer-reviewer` runs; a companion skill that cannot load gives `CANNOT_AUDIT` and `OVERALL: FAIL` instead of a pass (W-0007)
- `peer-reviewer/SKILL.md` 1.1: distinct description as the logic-only check; reads the template from `research` (W-0007)
- `backlog-manager/SKILL.md` 1.2: adds `Return` (back to needing_refinement with a dated reason) and `Note` (append a dated line to Notes), so every change `backlog-worker` asks for has a command (W-0006)
- `backlog-worker/SKILL.md` 2.1: uses `Return` and `Note`; the learnings entry has fixed fields in order: Prediction, Actual, Cause, Change (W-0006)
- `AGENTS.md`: removed the prediction-loop section and the session-start hook that loaded a private model; that layer now lives in a separate private plugin, and this library works without it
- `swe`: description and When Not to Use narrowed to software, pointing non-software design to `system-design`
- `strategy-author`, `swe`, `assumption-mapping`: point to `system-model`
- `strategy-author`, `swe`, `adversarial-review`, `feedback`: point to `assumption-mapping` for assumption extraction and testing
- `backlog-manager/SKILL.md` 1.1: no absolute path; finds the backlog at the location the consuming repository names, else `work/backlog.md` at its root, else asks; creates a file only when the location is confirmed
- `backlog-worker/SKILL.md` 2.0: predicts before each step and names which model was wrong on a gap; spends fresh agents (refiners, reviewers) by expected value instead of always; checks each sub-skill when its step begins; splits a separable user decision into a new item instead of stopping; sets the item active after planning; records only prediction gaps that changed the plan or cost a retry
- `swe/SKILL.md`, `tdd/SKILL.md`, `code-review/SKILL.md`: added cross-references to `remote-client-etiquette` (pointer, composability, and failure mode only, to keep the rules in one place)
- `code-review/SKILL.md`: added explicit exception hierarchy check to section 1.1 — for every `except` clause, verify the caught type against the library's published exception hierarchy; `except Exception` requires explicit written justification
- `backlog-manager/SKILL.md`: added When Not to Use condition redirecting execution tasks to `backlog-worker`; updated Composability to reference `backlog-worker` as the execution counterpart
- `swe/SKILL.md`: updated Composability to reference `backlog-worker` as the execution companion to `backlog-manager`

### Added
- `.github/copilot-instructions.md` — Copilot custom instructions covering repo conventions, the implementation-agnostic constraint, the four-step skill authoring process (via `skill-author`), and the required supporting file updates (README, CHANGELOG, related-skill audit) for new and edited skills
- `skill-author/SKILL.md` — new skill for authoring SKILL.md files; covers a pre-draft related-skill scan (duplication, overlap, composition, and description-ambiguity checks), the required SKILL.md structure, a quality checklist, and a post-draft audit of related skills for cross-references; ensures every new skill is library-aware before it is committed
- `inline-citation/SKILL.md` — new skill for the APA-inspired inline linked citation format for web content; covers the `<a href="URL">Author (Year)</a>` canonical form, placement rules, author naming, year handling (including `n.d.`), multiple-citation separation, link requirements, optional reference list, edge-case table, anti-patterns, and a mandatory pre-output checklist
- `tdd/SKILL.md` — test-driven development skill enforcing Red-Green-Refactor discipline, testing pyramid balance (unit / integration / system), systematic test design principles from Meyer's testing research (oracles, partition testing, test independence, mutation sensitivity, non-redundancy), and a verification checklist
- `adr/SKILL.md` — skill for creating and maintaining Architecture Decision Records; captures context, decision, consequences, and alternatives in a standardised format with front matter, coded bullet identifiers, quality checklist, and failure modes
- `peer-reviewer/SKILL.md` — audit-only peer review skill for completed research items; checks logical coherence (Executive Summary conclusions supported by evidence), alternative explanations (competing hypotheses addressed or excluded), and cross-item integration (confidence levels calibrated to evidence; cross-references to related items where material)
- `research-question/SKILL.md` — pre-flight skill for validating and scoping a research question before investigation begins
- `research-reviewer/SKILL.md` — audit-only review skill for completed research items; checks citation discipline, speculation control, and writing quality
- `README.md`: added implementation-agnostic constraint to skill quality checklist and contributing section

### Changed

- `citation-discipline/SKILL.md`: updated Interaction Protocol question 1 to point to `inline-citation` for web content requiring hyperlinked `Author (Year)` anchors; updated Composability note to reference `inline-citation` as the format-specific companion for web content
- `research-reviewer/SKILL.md`: added Step 4 — Peer Review, applying `peer-reviewer/SKILL.md` checks
- `research-reviewer/SKILL.md`: updated output format to include per-check sub-results (logical-coherence-and-evidence-sufficiency, alternative-explanations, cross-item-integration) under `peer-reviewer:`
- `research-reviewer/SKILL.md`: confidence calibration criteria now explicit (High/Medium/Low) in Step 4 summary; updated composability note, scope note, `OVERALL` rule, and description to reflect all four skills
- `research/SKILL.md`: added §8.4 Peer-review pre-output check; confidence calibration criteria reference the Confidence Calibration table with explicit High/Medium/Low criteria; Section 8 preamble updated to reference all four pre-output checks
- `README.md`: added `peer-reviewer` to the skills index table and repository structure tree; updated `research-reviewer` description

- `citation-discipline/SKILL.md`: added Mandatory Pre-Output Checklist (acronym scan, citation URL/DOI check, web-search-synthesis prohibition, primary-source requirement, scope-match check, epistemic label audit); added Epistemic Label Boundary definition for `[fact]` vs `[inference]`; added two new failure modes: "Citing a scoped or secondary source for a claim about a different scope" and "Listing a citation by name or description only, without a URL or DOI".
- `speculation-control/SKILL.md`: added Mandatory Pre-Output Scan (evaluative/comparative terms scan and causal claims scan); added two new failure modes: "Evaluative or comparative judgment presented as a conclusion without a label" and "Causal claim stated as established fact without a primary source asserting the causal relationship".
- `remove-ai-slop/SKILL.md`: added Mandatory Pre-Commit Scan with five specific checks (enumeration-and-convergence, symmetrical contrast, near-verbatim repetition, over-explained causality, repeated sentence-opening pattern); added each pattern as an explicit failure mode entry.
- `research/SKILL.md`: added Section 8 Output Finalisation requiring citation-discipline pre-output checklist, speculation-control pre-output scan, and remove-ai-slop pre-commit scan to be run and passed before output is marked complete.
- `strategy-author/SKILL.md`: added Research-to-Diagnosis Translation process (critical constraint extraction, candidate ranking by centrality/tractability/irreversibility, symptom/cause separation, specificity test, evidence anchoring); added Contextual Adaptation section covering government/public sector, NZ SME, and regulated financial services; added required time horizon statement to Metrics and Milestones; added structured trade-offs table format (alternative → rejection reason → re-evaluation signal); added Diagnostic Precision Tests section (falsifiability test and constraint test); added Review Triggers section (time-based and event-based); added "Never diagnose a symptom as the core constraint" to Behavioral Constraints
### Added

- `feedback/SKILL.md` — structured critique of written work, arguments, decisions, or plans; findings grouped by category (Structure, Argument/Logic, Clarity, Accuracy, Completeness, Style) with priority classification and summary format
- `plain-language/SKILL.md` — plain-language rewriting skill; rewrites complex or technical text for non-expert audiences without losing accuracy or completeness; includes audience calibration, vocabulary substitution, sentence/paragraph restructuring, and accuracy safeguards
- `code-review/SKILL.md` — systematic multi-dimensional code review skill covering correctness, security, performance, maintainability, and style
- `swe/SKILL.md` — software engineering skill grounded in SOLID, Fielding's REST constraints, Gang of Four patterns, and Enterprise Integration Patterns
- `technical-writer/SKILL.md` — technical documentation writing skill covering READMEs, API references, guides, runbooks, and architecture documents
- `backlog-manager/SKILL.md` — command-driven outcome-focused backlog management skill
- `citation-discipline/SKILL.md` — claim–source binding and citation placement discipline skill
- `speculation-control/SKILL.md` — epistemic discipline and non-factual content labeling skill

### Changed

- `README.md`: added `feedback` and `plain-language` to the skills index table
- `README.md`: added `swe` to the skills index table and repository structure tree
- `README.md`: added `code-review` and `technical-writer` to the skills index table
- `README.md`: updated repository structure tree to include all new skill directories
- `README.md`: added `BehiSecc/awesome-claude-skills` and `obra/superpowers` to Related Resources following a scan of popular skills repositories
- `README.md`: added Related Resources section linking to agentskills.io, anthropics/skills, and two awesome-claude-skills lists
- `README.md`: expanded "Creating a new skill" section with a skill quality checklist covering frontmatter, required sections, instruction quality, and verification
- All SKILL.md files: added `version: "1.0"` frontmatter field for consistency
- All SKILL.md files: added `## When Not to Use` section to each skill for operational clarity
- All SKILL.md files: added `## Interaction Protocol` section defining clarifying questions and output style
- All SKILL.md files: added `## Inputs and Outputs` section defining composable interfaces
- `remove-ai-slop/SKILL.md`: replaced non-standard frontmatter with canonical `name` and `description` fields; reframed purpose from AI-detection evasion to writing quality improvement; removed adversarial framing and watermark-circumvention section; set version to `1.0`
- `strategic-persuasion/SKILL.md`: reframed manipulative language to ethical persuasion framing; added `## Ethical Use` section defining boundaries; set version to `1.0`

## [1.0.0] - 2026-02-20

### Changed

- Documentation rewritten to be vendor-agnostic; no longer assumes Claude Code
- README primary usage is now: paste SKILL.md content into any AI assistant's context
- Native tool install section now lists multiple vendors (Claude Code, OpenAI Codex CLI) side by side
- PRD, PROGRESS, and ADR updated to reflect open-standard framing

### Added

- Canonical `skills/` directory structure following the Agent Skills open standard
- `skills/research/SKILL.md` — evidence-driven recursive research skill
- `skills/strategy-author/SKILL.md` — Rumelt/Porter high-rigour strategy skill
- `skills/remove-ai-slop/SKILL.md` — AI signal suppression and humanization skill
- `skills/strategic-persuasion/SKILL.md` — cognitive rhetoric and persuasion skill
- `README.md` with skills index, generic usage instructions, native tool install table, and repo structure
- `PRD.md` with project requirements, goals, and success criteria
- `PROGRESS.md` append-only build journal
- `decisions/0001-adopt-skill-md-standard.md` architecture decision record

### Removed

- Flat `research-skill.md` (converted to `skills/research/SKILL.md`)
- Flat `strategy-author-skill.md` (converted to `skills/strategy-author/SKILL.md`)
- Flat `remove-ai-slop.md` (converted to `skills/remove-ai-slop/SKILL.md`)
- Flat `strategic-persuasion-skill.md` (converted to `skills/strategic-persuasion/SKILL.md`)

[Unreleased]: https://github.com/davidamitchell/Skills/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/davidamitchell/Skills/releases/tag/v1.0.0
