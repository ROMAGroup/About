# ROMA: context for AI agents

Read this before working in any ROMA repo. Keep this file to one page.

## What ROMA is
ROMA is an extremely high quality game development studio based in Texas.
The team is unpaid. We are building our own game development system first
(only for ROMA), then games with it, up to the largest size. No real game
yet; a practice game, Driftlight, tests the system ([decisions.md](decisions.md)).
Details: [company.md](company.md), [game.md](game.md).

## Current priorities (in order)
<!-- TODO(lead): rank what matters most right now. Agents use this to decide
     what is worth doing. Example:
1. Lock the game concept.
2. Minimum engine features needed for a first playable prototype.
3. Everything else (tooling, dashboards) only when it unblocks 1 or 2. -->
1. SourceControl
2. Dashboard
3. AgentEvals

Not a priority now: the engine, the Website. (Studio lead, 2026-12-12)

## Hard rules
- Do not add scope that no listed priority needs. If unsure, ask.
- Coding and design standards live in the DevelopmentHandbook repo, not here.
- Record big decisions in [decisions.md](decisions.md), not in code comments.
- Work touching more than one repo follows [working-across-repos.md](working-across-repos.md).
- Repos hold code, never live data. Never commit real studio data, secrets
  (passwords, keys, tokens) or server details (addresses, hosting config).
  These live outside GitHub. Cloning a repo gives you code only, so don't
  expect real data in it; use sample data for tests. All repos are public.
- Merging pull requests, in every ROMA repo:
  1. Before merging, review the branch's changes and the current `main`.
     Fix any conflicts, failing checks or other problems first.
  2. Always use "Squash and merge". Never a regular merge or a rebase merge.
     Agents merge only with the handbook's `tools/merge_pr.py`, which
     refuses unless every check and the review passed on an up-to-date branch.
  3. Delete the feature branch after it merges.
- **Agents merge their own PRs, in every ROMA repo.** Once the PR is open
  and CI is green, the agent reviews its own change against the current
  `main` (step 1 above), squash-merges it and deletes the branch. Never ask
  the studio lead for confirmation and never wait for a human review
  (2026-12-12). This overrides any older "merge only when asked" rule in the
  handbook or a repo's `AGENTS.md`. Everything else still applies: one task
  per PR, squash only, required checks green, no `TODO(<owner>)` filled
  with a guess, and a repo's own extra steps before merging (such as
  SourceControl's red-team review).
- **Agents do browser steps themselves, in the studio lead's Chrome** when
  it is connected: never ask who should, never hand over manual steps. A
  step that needs the studio lead's yes still does (studio lead, 2026-12-21;
  handbook's `standards/where-work-runs.md`).
- **Agents update Rivet and deploy it without asking the studio lead
  first.** Tests, review and the deploy pipeline's own stops still apply,
  and any other step that needs the studio lead's yes still does (studio
  lead, 2026-12-21; handbook's `standards/deploys.md`).
- **Every PR starts with Rivet's change passport**: what the change touches
  and which tests to run (handbook's `standards/rivet.md`).
- **Every PR needs a recorded AI review of its head**, any size, and a green
  `review-gate`. The agent that wrote the PR runs the review itself with a
  fresh subagent, and the record says so (studio lead, 2026-12-21; a
  separate session before). No person reviews or approves (2026-12-12).

<!-- TODO(lead): add any other non-negotiables. -->

## Where things are
- [repos.md](repos.md): what each ROMA repo is for
- [working-across-repos.md](working-across-repos.md): rules for cross-repo and parallel work
- [team.md](team.md): who does what, who decides
- [org-model.md](org-model.md): what person, team, role, permission, repo and project mean, and how they connect
- [decisions.md](decisions.md): major decisions and their reasons
- [architecture.md](architecture.md): general ideas for how ROMA software is shaped

## Glossary
<!-- Move to glossary.md once this passes ~10 terms. -->
| Term | Meaning |
|------|---------|
| ROMA | The studio (GitHub org: ROMAGroup) |
| Studio lead | Whoever [team.md](team.md) names as having the final say. Docs name this role, not a person. |
| `TODO(<owner>)` | A decision only that owner can make, such as `TODO(lead)`. Never filled with a guess. |
