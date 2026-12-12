# ROMA: context for AI agents

Read this before working in any ROMA repo. Keep this file to one page.

## What ROMA is
ROMA is a small indie video game studio based in Texas. The team is unpaid and
the game is at the idea stage. We are building our own game engine.
Details: [company.md](company.md), [game.md](game.md).

## Current priorities (in order)
<!-- TODO(Pranav): rank what matters most right now. Agents use this to decide
     what is worth doing. Example:
1. Lock the game concept.
2. Minimum engine features needed for a first playable prototype.
3. Everything else (tooling, dashboards) only when it unblocks 1 or 2. -->
1. TODO
2. TODO
3. TODO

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
  3. Delete the feature branch after it merges.
- **In this repo (About) only, agents merge their own PRs.** Once the PR is
  open and CI is green, the agent reviews its own change against the current
  `main` (step 1 above), squash-merges it and deletes the branch. Do not ask
  Pranav for confirmation and do not wait for a human review. This overrides
  the handbook's "merge only when asked" for About only (Pranav, 2026-12-12).
  Why: About is short org docs that change often, and waiting on a person
  for each edit stalled the work. Everything else still applies: one task
  per PR, squash only, required checks green, no `TODO(Pranav)` filled with
  a guess. Other ROMA repos keep their own merge rules.
<!-- TODO(Pranav): add any other non-negotiables. -->

## Where things are
- [repos.md](repos.md): what each ROMA repo is for
- [working-across-repos.md](working-across-repos.md): rules for cross-repo and parallel work
- [team.md](team.md): who does what, who decides
- [org-model.md](org-model.md): what person, team, role, permission, repo and project mean, and how they connect
- [decisions.md](decisions.md): major decisions and their reasons

## Glossary
<!-- Move to glossary.md once this passes ~10 terms. -->
| Term | Meaning |
|------|---------|
| ROMA | The studio (GitHub org: ROMAGroup) |
| TODO | TODO |
