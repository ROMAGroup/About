# ROMA: context for AI agents

What ROMA is and what matters now. How to work, and every studio-wide limit, is in the
[DevelopmentHandbook](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/AGENTS.md):
start there.

ROMA is an extremely high quality game development studio based in Texas, with
an unpaid team. It builds its own game development system first, only for
ROMA, then games of every size with it. No real game yet; a practice game,
Driftlight, tests the system.

## Current priorities, in order
1. SourceControl
2. Dashboard
3. AgentEvals

Not a priority now: the engine and the Website (studio lead, 2026-12-12). Work
that no priority needs isn't started without the studio lead.

## Standing decisions about how agents work
The studio lead's; the handbook has the rules that follow from them, and
[decisions.md](decisions.md) the reasons for the bigger ones.
- Agents review and merge their own PRs, with a fresh subagent and a recorded
  pass on every PR; no person approves (2026-12-12, 2026-12-21).
- Agents do browser steps in the studio lead's Chrome, and update and deploy
  Rivet, without asking (2026-12-21). That settles who does it: a step that
  needs the studio lead's yes still does, and tests, review and the pipeline's
  own stops stay. Every PR gets Rivet's change passport.
- Agent instructions are fitted to each new model: measured and reworked
  whenever it changes (2026-12-22; handbook's
  [model-upgrade.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/improvement/model-upgrade.md)).

## Where things are
- [repos.md](repos.md): what each repo is for
- [working-across-repos.md](working-across-repos.md): work that touches more
  than one
- [org-model.md](org-model.md): what person, team, role, permission and
  project mean
- [decisions.md](decisions.md): major decisions and their reasons
- [company.md](company.md), [game.md](game.md), [architecture.md](architecture.md):
  the studio, the game, general ideas for how our software is shaped
- [team.md](team.md): who has the final say. Every other page says "the studio
  lead".

Repos are public and hold code and made-up sample data, never live data.
A big decision goes in decisions.md, not in a code comment. Only this file
holds agent instructions here; `CLAUDE.md` and `GEMINI.md` import it.
