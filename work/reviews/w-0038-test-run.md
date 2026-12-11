# W-0038 test: fresh agent applied assumption-mapping v1.0 draft to W-0036 (2026-12-11)

Found, matching the hand map: loop justifies its cost (V1); push to another repo's main (F1).
Found, not in the hand map: unflushed writes lost on reclaim (F2), symlinks vs copies (F4), user-level instructions alongside a repo's own (F3), frequency of non-Skills repo use (D3), name collisions (F7).
Missed from the hand map: loaded rules actually change behaviour; rules still hold late in long sessions; a bad rule spreads to every repo before anyone catches it. Pattern: it mapped whether mechanisms exist, not whether they have their effect, keep it, or how far their errors spread. (The stable/mutable contradiction was not in the artefact given.)
Test plan used unbased thresholds (5 turns, 30 entries, 14 days, at least 3).
Friction: second-hand evidence grade; evidence from nearby conditions; total ranking wasted by quadrants; no guidance for slow tests; no fallback when backlog unwritable; category tie-break; no place for protocol answers; multi-item artefact scope.

## Retest after fixes (fresh agent, sonnet)
Found: rules change behaviour and keep doing so under conflicting repo instructions; bad state updates detected before reaching every repo; push without approval; setup-script failure blocking every session; new: private-repo content leaking into a public state repo. Flagged its own invented threshold as forbidden by the skill.
Friction fixed: emit all three mechanism assumptions; stopping rule for extraction; ranking when failure kinds differ; threshold when the decision level is unknown.
