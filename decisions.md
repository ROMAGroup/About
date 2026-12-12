# Decisions

Each big decision gets an entry: what, why, and when to revisit it.
Newest first.

## Speed budgets for checks and agent instructions
- Date: 2026-12-12
- Why: checks, CI and agent docs only ever grow, and each addition slows
  every later task. Measured today, nothing is slow (PR CI takes about a
  minute at most), so the limits lock that in: a CI job over 5 minutes, a
  run over 10, or an `AGENTS.md` over 10,000 bytes fails the PR that
  caused it. Slow checks move after merge instead of being dropped. Rules
  in the handbook's
  [speed.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/standards/speed.md).
- Alternatives considered: fail when a job is slower than its last run
  (too noisy: the same job varies 2x on shared runners, so this only
  warns); no limits until something is slow (by then it is many small
  causes, and nobody's PR to fix).
- Revisit when: a budget blocks work that cannot be made faster or moved
  after merge, or CI moves to our own runners.

## Agents self-merge their own PRs in every repo
- Date: 2026-12-12
- Why: waiting on Pranav to confirm each merge stalled the work. Agents
  self-review against `main`, squash-merge once CI is green and delete the
  branch, with no human review. Rule in [AGENTS.md](AGENTS.md); it replaces
  "merge only when asked" in the handbook and in each repo.
- Alternatives considered: keep human approval for every merge; self-merge
  in About only.
- Revisit when: a self-merged change causes a problem, or more people join.

## Delete the DevelopmentPlatform repo
- Date: 2026-12-11
- Why: it was empty and had no job of its own. The dev environment, build
  state and parallel agents are SourceControl's (BUILD.md sections 1, 5, 7);
  build health is Dashboard's; agent quality is AgentEvals'.
- Alternatives considered: archive it; reuse it as the engine repo.
- Revisit when: a need appears that no existing repo covers.

## Build our own version control (SourceControl)
- Date: TODO
- Why: TODO(Pranav)
- Alternatives considered: Git, Perforce, Plastic/Unity VCS
- Revisit when: TODO

## Build a custom engine instead of Unity or Unreal
- Date: TODO
- Why: TODO(Pranav)
- Alternatives considered: Unity, Unreal, Godot
- Revisit when: TODO

## Decision rules
<!-- TODO(Pranav): how decisions get made. Example:
- Reversible decisions: the owner decides, no meeting.
- Hard-to-reverse decisions: written here first, approved by <who>. -->
- TODO
