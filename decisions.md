# Decisions

Each big decision gets an entry: what, why, and when to revisit it.
Newest first.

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
