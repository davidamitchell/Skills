# W-0037 design review: routing test (fresh agent, descriptions only, 2026-12-11)

12 requests. Collisions: swe vs solid-design (split a 3,000-line service; design a REST API); assumption-mapping vs adversarial-review vs feedback ("review our Kafka migration plan before sign-off"); solid-design vs system-model (redesign a seven-sign-off approval chain); problem-framing vs system-model (recurring Monday timeout; "things feel slow").
No fit: drafting a policy document; incident analysis/postmortem (system-model covers only dynamics).
Rewrites: solid-design restricted to non-software systems, code goes to swe; swe narrowed to software with pointer back; assumption-mapping "use when asked what must be true, not general critique (feedback) or risk-hunting (adversarial-review)"; adversarial-review "stress-test or attack, not check premises"; problem-framing "when the problem or goal itself is unclear; run before system-model or any solution skill"; system-model "once a problem is framed; recurring or counter-intuitive outcome".
Main finding: solid-design is the most collision-prone because its scope includes code.
