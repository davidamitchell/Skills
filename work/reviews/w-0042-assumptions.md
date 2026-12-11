# W-0042 assumption map: personal plugin layer (2026-12-11)

Artefact: a personal plugin in the owner's private repository that adds the loop hooks, the model location and overlay skills on top of the public skills, in any repository. Decision: build it and move the loop out of the public library. Who uses it: the owner, through Claude cloud sessions from the phone app. Observed so far: the plugin's hooks work locally with a plugin directory (this session); account skills sync into sessions (this session's synced folder); docs (second-hand) say account plugins load in new cloud sessions.
Categories searched: feasibility (platform loading, hooks, repo access, writes), desirability (approval prompts, choosing overlays), viability (token cost per turn, drift upkeep).

| # | Assumption | Category | Evidence | Quadrant |
|---|---|---|---|---|
| 1 | The account can add a plugin from a private repository | Feasibility | none | Test first |
| 2 | An account plugin loads in a new cloud session on any repository | Feasibility | docs, second-hand | Test first |
| 3 | Plugin hooks run in cloud sessions | Feasibility | local only (nearby condition) | Test first |
| 4 | A session in another repository can read the model repository at runtime | Feasibility | none | Test first |
| 5 | That session can push loop updates back without a prompt per session | Feasibility, desirability | none | Test first |
| 6 | With both loaded, the agent picks the personal overlay over the public skill | Feasibility (effect) | none | Test first |
| 7 | Loop writes land only in the private repository, never in the repository being worked on | Error spread | none | Test first |
| 8 | Overlays stay correct as public skills change | Persistence | none; drift predicted | Test if cheap |
| 9 | Per-turn hook context is worth its tokens | Viability | none | Test if cheap |

Ranked test order: 1, 2, 3 (everything rests on them; one test covers all three), 4 and 7 (silent failure and leak risk), 5, 6.

Test 1 (covers 1, 2, 3, 6 partly): a minimal test plugin in the private repository with a marketplace entry. The owner adds it on the account, then opens a new cloud session on a different repository.
- Keeps: the session shows the plugin's session-start marker and lists the `personal:` skill.
- Kills: the account refuses the private repository, or the marker is absent.
- Prediction: unsure whether a private repository is accepted; if it is, hooks and skills load.
- If killed: the plugin goes in a public repository holding only generic code, and the model stays private (the plugin must then carry no personal data).
Test 2 (covers 4, 7): in that session, the marker reports whether the model repository is reachable; the agent then tries to read and write it.
- Keeps: read and a pushed write succeed without the model repository being added by hand. Kills: either fails or needs a manual step.
- Prediction: fails without attaching the repository; attaching needs the owner's approval each session.

## Test 1 results (2026-12-11)
Two new cloud sessions, both started from this session through the session tool (no repository, pre-warmed containers), a few minutes after the owner added the plugin: no session-start marker, no `personal:` skill, and the synced plugins folder empty in both. The model repository was not present (expected without attaching it).
Not yet separable: (a) the account does not sync a plugin from a private repository; (b) sessions started through the session tool or from pre-warmed containers skip account plugin sync; (c) the install did not complete. Next discriminating test: the owner confirms the plugin shows as installed and enabled, then starts a session from the phone app and asks whether it is loaded.

## Test 3 result (2026-12-11)
The owner reported that the first install added the marketplace but not the plugin, then installed the plugin. A third session, again started through the session tool on a pre-warmed container: synced plugins folder still empty, no marker, no `personal:` skill.
What this settles: the account accepts a marketplace from a private repository (assumption 1, partly: the marketplace is accepted; whether its plugin syncs is still open).
Still not separable: (a) tool-started or pre-warmed sessions skip account plugin sync; (b) plugins from a private marketplace do not sync; (c) a propagation delay or the plugin is not enabled. Next discriminating test: the owner starts a session from the phone app. Marker present means (a); absent with the plugin shown as enabled means (b) or (c).

## Test 4 result (2026-12-11)
A session the owner started from the phone app showed the marker and the `personal:` skills; the model repository was not found. This session, on resume, also loaded the plugin. Kept: assumptions 1, 2, 3 (private-repository plugin loads; hooks run in cloud sessions). The three failures were sessions started through the session tool, or the sync lag after install; not separable, and not needed for the decision. Assumption 4 failed as predicted: the model repository is not present without attaching it.
Test 2 now: plugin 0.0.2 tells a session without the model repository to attach it with push access and clone it. Keeps: the attach and a pushed write succeed with at most one approval. Kills: the attach is refused, or it needs approval every session and the owner finds that unacceptable.

## Test 2 result, first run (2026-12-11)
The phone session still ran plugin 0.0.1: the account holds a snapshot of the plugin taken at install and did not pick up the pushed 0.0.2. Attaching the model repository asked the owner to approve. Open: whether the approval is once per session, and whether the session can then push a write. Decision for the owner: is one approval per session acceptable, or must the model be reachable with none.

## Test 2 result, second run (2026-12-11)
Plugin 0.0.2 synced after the owner selected Check for updates on the marketplace. A phone session showed both lines, attached the model repository with push access, cloned it beside the working repository, and pushed a test write to main (since removed). Kept: assumptions 4 and 5 with one attach per session, and 7 for this case (the write landed in the private repository). Open: whether the attach needs the owner's tap every session (the first run reported one; the agent in the second saw none). The run was on this repository, not another; the attach path does not depend on which.
