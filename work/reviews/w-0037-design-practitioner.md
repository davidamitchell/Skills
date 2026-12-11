# W-0037 design: practitioner lens (fresh agent, sonnet, 2026-12-11)

Four new skills:
1. problem-triage (Cynefin): classify messy problem by domain, route to one method, state a prediction that would show the domain was misjudged. Never solves. Clear: tdd/swe; Complicated: system-modeling then research; Complex: assumption-mapping then safe-to-fail probes; Chaotic: stabilise then re-triage; Confused: split.
2. assumption-mapping: assumptions rated by load and evidence, each with cheapest falsifying test and predicted result. Does not critique (adversarial-review) or research. swe §5.1 and strategy-author "Risks and Assumptions" defer to it.
3. system-modeling (systems thinking + information modelling merged: a feedback loop is an information flow returning to a decision point): stocks, flows, loops, delays, information flows (who holds which fact, who needs it, authoritative source), leverage points, predicted behaviour after intervention. Describes and predicts; does not prescribe.
4. design-principles (generalised SOLID): domain-neutral principles shown across code, org, law; swe §1 keeps code idioms and points here.

Handoffs: triage -> model and/or assumptions -> design-principles -> swe/strategy-author/adr; backlog-manager gets probes; adversarial-review attacks maps before reliance; every output ends in a prediction; misses return to triage.

Strongest objection: Cynefin labels subjective; generalised SOLID risks vacuous metaphor; four skills risk ritual. Fallback: two skills (triage+assumptions, model+principles).
