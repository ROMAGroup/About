# Decisions

Each big decision gets an entry: what, why, and when to revisit it.
Newest first.

## Agent instructions are refitted at every model upgrade
- Date: 2026-12-22
- What: whenever ROMA's agents move to another model, an agent measures them
  on the current instructions, reworks those for the new model, measures again
  and records it. A standing part of the system: the tool is AgentEvals'
  `harness tuneup`, the process the handbook's improvement/model-upgrade.md.
  The studio lead's decisions survive a rework; dropping one is proposed.
- Why: the studio lead: instructions that "previously helped" an older model
  are "now limiting" a stronger one. Measured the first time, agents read 29
  pages before starting any task.
- Alternatives considered: rewrite by hand when somebody complains (nobody
  notices slow start-ups); keep everything (it only ever grows).
- Revisit when: measurements stop showing any difference between versions.

## The coding agent reviews and merges its own PRs
- Date: 2026-12-21
- What: the session that wrote a PR runs its review, with a subagent that
  starts fresh and tries to break it, records the verdict and squash-merges.
  Before, a separate session had to pass it. Every PR still needs a recorded
  pass on its head and green checks; the record says which kind of review it
  was, and an author can't clear another session's changes-requested without
  changing the code. Rule: the handbook's standards/review-before-merge.md.
- Why: the studio lead asked for it: "make it where the coding agent itself
  can run the reviews and merges and squash merges and PRs and all".
- Alternatives considered: keep the separate session (more independent, but
  every PR waits for one to start); drop the review (it sent 7 of the 8
  Rivet PRs from #28 to #35 back over real defects).
- Revisit when: defects found after merge rise for same-session reviews.

## SourceControl keeps Flutter with a higher memory budget
- Date: 2026-12-19
- What: the studio lead chose "Keep Flutter", with an idle memory budget
  of about 280 MB instead of scui's 64 MB. The agents also raised the idle
  thread budget from 4 to 70, because an empty Flutter app already uses 27
  threads; that part was not the studio lead's decision. First frame, idle
  CPU and speed keep scui's numbers. Details: SourceControl's
  docs/ui/engine.md.
- Why: the Flutter screen used 239 to 261 MB and 64 to 65 threads on the
  studio lead's PC (2026-12-18, release build), and an empty Flutter app alone
  idles at 263 MB in a cloud test (2026-12-19), so no trimming of the app
  reaches 64 MB. This is the "revisit" case of the 2026-12-18 stack entry.
- Alternatives considered: go back to scui (33 MB idle, but text shaping,
  accessibility and agent hooks still to build); measure an empty Flutter
  app on the PC first.
- Revisit when: Flutter's idle memory passes 280 MB, or a weak machine the
  studio wants to support can't run it.

## Small PRs wait for review too
- Date: 2026-12-18. Who reviews: replaced 2026-12-21 (entry above).
- What: every PR, any size, merges only after an independent AI reviewer
  passes its head (the `review-gate` check). Before, PRs under 300 changed
  lines self-merged. An AgentEvals PR that only adds review records is the
  review itself and needs none. Rule: the handbook's
  standards/review-before-merge.md.
- Why: small PRs merged before their review finished, and one shipped a
  regression (Driftlight #21); a changes-requested verdict could not stop
  them. The studio lead's answer: "Wait for review".
- Alternatives considered: keep small PRs self-merging (the case above).
- Revisit when: the review queue keeps small PRs waiting more than a day.

## Languages and UI stack: Rust first, no Python in core tools, Flutter for SourceControl's UI
- Date: 2026-12-18
- What (studio lead): AgentEvals moves fully from Python to Rust, so it
  starts and runs as close to instantly as possible. SourceControl and
  Dashboard ban Python. Dashboard's UI stays TypeScript. SourceControl's UI
  is Dart, compiled ahead of time, with Flutter; it replaces the scui plan
  below, whose code stays in the repo but gets no new work. Both UIs must
  be watchable, simulatable, operable, runnable, readable and parseable by
  bots and AI agents. How: the handbook's standards; the order of work:
  its improvement/stack-plan.md.
- Why: speed for tools run thousands of times a day (the Python harness
  takes about 81 ms just to start; Rust takes about 1 ms), one fast compiled
  language across the core tools, and screens agents can use as fully as
  people.
- Alternatives considered: keep the Python harness; keep scui, ROMA's own
  Rust UI engine (no accessibility tree or text input yet).
- Revisit when: a port cannot match the Python harness's results, or
  Flutter cannot meet scui's speed and memory budgets on weak machines
  (memory revisited 2026-12-19, entry above).

## SourceControl's UI: our own engine, scui, CPU first and GPU when needed
- Date: 2026-12-17. Replaced 2026-12-18 by Flutter (entry above); kept for
  the record.
- What: SourceControl's screens use scui, ROMA's own UI engine in
  SourceControl's `ui/`, not GPUI. It draws on the CPU by default, redraws
  only what changed, and moves to the GPU only on a machine with a real GPU
  and enough memory when frames get slow. Details and budgets:
  SourceControl's docs/ui/engine.md.
- Why: the studio lead asked for a UI that works better than GPUI and does
  not lean on the GPU, so weaker and low-memory computers run it well.
  Reading GPUI's code showed it redraws every frame, has no CPU path on
  Linux and never frees its glyph memory. On the same screen in the cloud
  (no GPU), the prototype opened in 58 ms against 183 ms, idled at 33 MB
  against 154 MB, 1 thread against 32 and no wakeups against 66 a second,
  and scrolled at 1.8 ms of CPU per frame against 15.3 ms.
- Alternatives considered: GPUI as is (measured above: heavy when idle,
  no CPU path on Linux). No other toolkit was measured.
- Revisit when: real-GPU, Windows and macOS numbers are measured, or if
  accessibility and complex text input (which GPUI already has) cost more
  to build than they save.

## Large PRs wait for an independent AI review before merge
- Date: 2026-12-12
- What: a PR of 300+ changed lines merges only after an independent AI
  reviewer session passes its head commit (the `review-gate` check in every
  repo). Smaller PRs self-merge as before. All review is by AI agents; no
  human review or GitHub approval is required.
- Why: independent review of 28 merged agent PRs found a defect in 15; at
  300+ lines 12 of 17, under 300 lines 3 of 11. CI green caught almost none.
- Alternatives considered: review every PR (slower, and small PRs did far
  better); keep self-merge for all (half of large PRs land broken).
- Revisit when: 50 more PRs are reviewed, or the gate keeps PRs waiting
  more than a day.

## First game: Driftlight, a practice game with its own small engine
- Date: 2026-12-12
- What: start ROMA's first game repo now, before the system is finished.
  A 2D, skill-based fighting game on an arena of blocks players dig and
  build mid-fight (working title Driftlight). It uses its own small 2D
  engine in its repo, no third-party game engine. Original design, names
  and art.
- Why: the tooling was far ahead of any game, and nothing real exercised
  it. This game is built to production quality so agents and the tools
  (handbook, AgentEvals, Dashboard, SourceControl) learn and improve before
  the real game. Its first CI run already found that Dashboard's
  report-action never worked. 2D keeps the engine small; ROMA's real engine
  comes later, built with SourceControl.
- Alternatives considered: wait for the engine and system (no real test of
  the tools); Bevy, Godot or another engine (against the custom-engine
  decision below); macroquad behind a thin layer (still not our own).
- Revisit when: the first playable slice has been playtested, or the real
  engine repo starts.

## Studio governance in Dashboard: positions, bodies, motions, regulations
- Date: 2026-12-12
- What: Dashboard gets Positions (seats held for a term that add
  permissions), Bodies such as the Board (members are seat holders),
  Motions with open votes, and versioned Regulations that change only by a
  passed Motion. Meanings in [org-model.md](org-model.md). Defaults the
  studio lead accepted: the studio lead fills a new Board's first seats
  directly, then seats change only by Motion; quorum is half the members;
  ordinary Motions pass by a simple majority of votes cast, Regulations
  and removals need two thirds; the studio lead breaks ties on the Board
  and has no veto; one vote per Person; Regulations are visible to the
  whole studio, Motions too unless marked for the Body only; terms are
  optional per Position and flagged 14 days before they end.
- Added 2026-12-12 (studio lead): any Body may adopt Regulations by its
  own rule (default two thirds) to bind itself and the Bodies below it;
  Bodies form a hierarchy under the Board, and a higher Body's Regulation
  wins over a lower one's. The Board's own Regulations weigh consumer and
  shareholder interests.
- Why: the studio needs a written, auditable way to fill seats and make
  rules, and access should follow the seat, not the person.
- Alternatives considered: more roles (no terms, no history, no votes);
  decisions in documents outside Dashboard (no link to who may do what).
- Revisit when: the first Board has used it for a few Motions, or a rule
  above blocks a real decision.

## Build the game development system before the games
- Date: 2026-12-12 (recorded)
- Why: to make extremely high quality games, up to the largest size, ROMA
  needs its own tools to develop the engine, run the studio and then make
  the games. See [company.md](company.md).
- Alternatives considered: start a game on existing tools and build the
  system as needs appear.
- Revisit when: TODO(lead)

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
- Why: waiting on the studio lead to confirm each merge stalled the work. Agents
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
- Why (studio lead, 2026-12-12: "read its AGENTS.md"): built for AI agents first,
  with many agents and people working in one repository at once; public
  repositories can hold private work, encrypted before it leaves the machine;
  every change records the person, agent and model; business controls and
  test-integrity checks agents cannot bypass; and game-sized data (huge
  files, at least 1 TB per repository). Details: SourceControl's
  [README](https://github.com/ROMAGroup/SourceControl/blob/main/README.md)
  and [BUILD.md](https://github.com/ROMAGroup/SourceControl/blob/main/BUILD.md).
- Alternatives considered: Git, Perforce, Plastic/Unity VCS
- Revisit when: TODO

## Build a custom engine instead of Unity or Unreal
- Date: TODO
- Why: ROMA wants the best engine there is. Unity, Unreal 5 and Godot are
  too limiting for that; we want a revolutionary engine. (Studio lead, 2026-12-12)
- Alternatives considered: Unity, Unreal, Godot
- Revisit when: TODO

## Decision rules
<!-- TODO(lead): how decisions get made. Example:
- Reversible decisions: the owner decides, no meeting.
- Hard-to-reverse decisions: written here first, approved by <who>. -->
- TODO
