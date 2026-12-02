# Repos

| Repo | Purpose | Status | Owner |
|------|---------|--------|-------|
| [About](https://github.com/ROMAGroup/About) | Org context for people and agents (this repo) | Started | TODO |
| [DevelopmentHandbook](https://github.com/ROMAGroup/DevelopmentHandbook) | Shared design and development standards | Agent files and handbook skeleton in review ([PR #1](https://github.com/ROMAGroup/DevelopmentHandbook/pull/1)) | TODO |
| [Dashboard](https://github.com/ROMAGroup/Dashboard) | Central hub for org visibility and management | Empty | TODO |
| [AgentEvals](https://github.com/ROMAGroup/AgentEvals) | Benchmarks for how well AI agents make video games, and regression checks | Working first version: harness for Claude Code, Codex CLI and Gemini CLI, three Rust evals; no real results yet | TODO |
| [DevelopmentPlatform](https://github.com/ROMAGroup/DevelopmentPlatform) | TODO: no description yet | Empty | TODO |
| [SourceControl](https://github.com/ROMAGroup/SourceControl) | Custom version control system (proprietary, all rights reserved) | License set, no code yet | TODO |
| [Website](https://github.com/ROMAGroup/Website) | TODO(Pranav): what is this site for? | Empty | TODO |

The game engine and game repos do not exist yet.

## Linking other repos to this one
Each repo should have its own short `AGENTS.md` that says what that repo does
and points here, plus a `CLAUDE.md` containing `@AGENTS.md`:

```markdown
# <Repo name>
<One paragraph: what this repo does.>

Org context: read https://github.com/ROMAGroup/About/blob/main/AGENTS.md first.
```
