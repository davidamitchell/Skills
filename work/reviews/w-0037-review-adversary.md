# W-0037 design review: adversary (fresh agent, 2026-12-11)

1. Router makes the chain mandatory: Complicated runs framing, system-model, solid-design, then swe/adr; agents call most things Complicated; the co-invocation refuter is circular because the router causes co-invocation.
2. problem-framing trigger fires on everything ("arrives unframed"); duplicates AGENTS.md alignment, research-question, strategy-author diagnosis; domain misjudgement only visible in hindsight.
3. Predictions with no grader: backlog-worker already writes and grades predictions; skill-level ones become boilerplate. solid-design falsifier needs change history absent at design time.
4. solid-design overreach: LSP/OCP on orgs or laws invites fake rigour; only SRP, ISP, DIP transfer; collides with swe.
5. system-model fuses two tools with different outputs (loops vs who holds which fact); no handoff format, so each skill re-models.
6. assumption-mapping is strongest; overlaps swe §5.1, strategy-author and research risk sections, which should point to it.
Missing: stopping rule, handoff format, test against real backlog items before shipping.
Bet: two skills. assumption-mapping standalone; system-design (parts, flows, loops, boundary, then SRP/ISP/DIP) opening with a three-line Cynefin gate (Complex: probe, run assumption-mapping). No framing skill; skills output tests, backlog-worker owns predicting and grading. Draft both against two past backlog items first.
