# W-0037 design: minimal contrarian lens (fresh agent, 2026-12-11)

Two new skills plus trims.
1. problem-framing (Cynefin + assumption mapping + systems thinking): classify domain (Clear: act and exit in one line), trace symptom to loops and delays and predict each intervention per loop, rank assumptions relatively (no numeric scores), test high-consequence low-evidence ones with falsifying observations. Classification is a prediction; if analysis does not converge, reclassify as complex. Boundaries: research-question scopes evidence questions, this decides whether research is the method; adversarial-review attacks finished work.
2. structural-design (generalised SOLID + information modelling and flows): entities, owners, flows across boundaries; SRP actor of change, OCP (act delegates detail to regulations), LSP substitutable roles, ISP narrowest interface, DIP policy names outcomes not implementers; predict which parts change together; a real change touching two parts falsifies the boundary. swe keeps code material and narrows its description.
3. Trims: strategy-author "Context alignment" hands off to problem-framing; swe §5.1 references it.
Rejected: standalone Cynefin (a label with nothing next), standalone systems thinking (name-drop vocabulary), SOLID merged into swe (loads REST/GoF for org work).
Strongest objection: problem-framing's trigger matches almost any task; ceremony or under-triggered. Rests on untested Clear-domain exit. Loop mapping inside framing may under-serve pure dynamics questions.
