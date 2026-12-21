# Repos

Ten repos (plus `.github` for org settings). Each one is a standalone project with one job.
How agents work across them: [working-across-repos.md](working-across-repos.md).

| Repo | Purpose (short) | Status |
|------|-----------------|--------|
| [About](https://github.com/ROMAGroup/About) | What ROMA is. Source of truth for people and agents. | Started |
| [DevelopmentHandbook](https://github.com/ROMAGroup/DevelopmentHandbook) | How we build: shared coding and design standards. | Standards, templates and the shared repo-standard check |
| [Dashboard](https://github.com/ROMAGroup/Dashboard) | Internal studio app (ours only): people enter data, and everyone sees all of it combined in one view. The repo holds the app and its server code; the live server, its data and its config run elsewhere and are never in the repo. | Working app: web + server, CI and release builds |
| [AgentEvals](https://github.com/ROMAGroup/AgentEvals) | Measures how well AI agents make games; catches regressions. | Working first version, no real results yet |
| [SourceControl](https://github.com/ROMAGroup/SourceControl) | Our own version control system. Proprietary. | First version in Rust, with CI, security audit and red-team tests |
| [Driftlight](https://github.com/ROMAGroup/Driftlight) | ROMA's first game (working title): a 2D dig-and-build fighter with its own small engine, built to production quality so the studio's tools and agents learn from it. Owner: the studio lead. | First playable slice, in a window; not yet playtested by a person |
| [Rivet](https://github.com/ROMAGroup/Rivet) | ROMA's engineering intelligence GitHub App (RivetGA): evidence-backed answers on what a change touches, what to validate and why something failed. Proprietary. | All seven milestones built, in Rust. RivetGA posts a change passport on ROMA's PRs; its host runs milestone 1 until the studio lead runs the next deploy |
| [RivetWebsite](https://github.com/ROMAGroup/RivetWebsite) | The public website for Rivet. Proprietary. | Repo set up; no site yet |
| [JunkMaxxer](https://github.com/ROMAGroup/JunkMaxxer) | `jm`, one Go program that gets the most out of low-spec machines for AI agents that run, build and test code. BSD 3-Clause. | Working tool with tests and proofs; not yet run on real low-spec hardware |
| [Website](https://github.com/ROMAGroup/Website) | TODO(lead): one line on what this site is for. Not a priority now. | Empty |

The engine repo does not exist yet. Driftlight carries its own small engine until then.

## Who owns what
<!-- TODO(lead): name an owner per repo. The owner approves breaking changes
     to that repo's interfaces (see working-across-repos.md). -->
Until owners are set, the studio lead ([team.md](team.md)) owns every repo.

## Linking a repo to About
Each repo has its own short `AGENTS.md` that says what it does and points
here, plus a `CLAUDE.md` containing `@AGENTS.md`:

```markdown
# <Repo name>
<One paragraph: what this repo does.>

Org context: read https://github.com/ROMAGroup/About/blob/main/AGENTS.md first.
Cross-repo rules: https://github.com/ROMAGroup/About/blob/main/working-across-repos.md
```
