# Org model

What ROMA's systems mean by person, agent, team, role, permission, position,
body, motion, regulation, repository, project and visibility, how they connect, and which repo holds each today.
Every ROMA repo that stores or shows these uses these names and meanings.
How to code them: the Handbook's
[data-models.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/standards/data-models.md).

## How they connect
```
ROMA (one organization, not modelled in code)
 ├─ Person ── has one Role ── Role grants Permissions
 │    ├─ belongs to Teams (as lead or member)
 │    └─ holds Positions (for a term) ── Position grants Permissions
 ├─ Body ── its members are the holders of its Positions
 │    ├─ may sit under one higher Body (the Board at the top)
 │    └─ Motion ── Votes, one per member ── a passed Motion can
 │         appoint or remove a holder, adopt, amend or repeal a Regulation,
 │         or move a Body
 ├─ Regulation ── numbered rule, every version kept; made by one Body,
 │    binds that Body and every Body below it
 ├─ Agent ── acts for one Person, runs one model
 ├─ Team ── groups People; can own private entries and Projects
 └─ Repository ── tracked by a Project (Dashboard software health)
       └─ Commits, CI runs, changes and reviews
```

## Entities
| Entity | What it is | Must have | Lives in today |
|--------|-----------|-----------|----------------|
| **Person** | A human at ROMA. | System id, display name, active or deactivated, GitHub login (the cross-repo key; Dashboard doesn't store it yet). | Dashboard `users` |
| **Agent** | An AI agent doing work. Never a Person and never shares a Person's permissions by default. | Exact model id, the Person who started it. | AgentEvals results (`--model`, `--run-by`); planned in SourceControl ([BUILD.md](https://github.com/ROMAGroup/SourceControl/blob/main/BUILD.md) §9, §10) |
| **Team** | A group of People. Kind is `team`, `role` (a job group, for example "Artists") or `project`. | Name, kind, members each `lead` or `member`. | Dashboard `teams`, `team_members` |
| **Role** | A named set of Permissions given to a Person. Built in: `admin` (everything), `member`, `viewer`; admins add more. Not the same as a Team of kind `role`. | Key, name, permission list. | Dashboard `roles`; planned in SourceControl (BUILD.md §10) |
| **Permission** | One thing a Role allows, as a key `<area>.<action>`, for example `entries.edit`. Each system owns its own list; keys mean nothing outside it. | Key, label, what it allows. | Dashboard `auth::PERMISSIONS`; planned in SourceControl |
| **Position** | A named seat a Person holds for a term, for example Studio lead, Art director or Board member. Can belong to one Body. A Person's permissions are their Role's plus those of every Position they hold now; a Position only adds, never removes. | Key, name, seats (how many holders at once), granted Permissions, optional Body, optional term length; each holder with start, end and how they got it (a Motion or a direct appointment). | Dashboard `positions`, `position_terms` |
| **Body** | A group that decides together, for example the Board. Its members are the current holders of its Positions: one vote per Person, however many seats they hold. Not a Team: a Team groups work, a Body decides. | Name, kind (`board`, `council`, `committee`), optional higher Body, default voting rule (quorum and threshold), its own rule for Regulations (threshold, two thirds unless the Body sets another). | Dashboard `bodies` |
| **Motion** | A proposal a Body votes on within a window. Kinds: `general` (a recorded decision), `appoint`, `remove`, `adopt`, `amend`, `repeal`, `move` (put a Body under another, or at the top). The Body's rule is copied onto it when voting opens. Votes are open (who voted how is visible) and are `yes`, `no` or `abstain`. | Body, title, text, kind, what it changes, proposer, window, rule, status, result, votes. | Dashboard `motions`, `votes` |
| **Regulation** | One of the studio's own written rules or policies, numbered `R-1`, `R-2`, ... Made by one Body, following that Body's own rule for Regulations, and binding that Body and every Body below it. Changes only through a passed Motion; every version is kept. Technical and product decisions stay in [decisions.md](decisions.md). | Number, title, the Body that made it, in force or repealed; each version with its text, the Motion that adopted it and the date it took effect. | Dashboard `regulations`, `regulation_versions` |
| **Repository** | Where code lives. Today `github.com/ROMAGroup/<Name>`; see [repos.md](repos.md). | Name, owner (see repos.md). | GitHub; later SourceControl |
| **Project** | A piece of software whose health is tracked, linked to one Repository. | Slug, name, repository, visibility, optional owning Team. | Dashboard `projects` |
| **Commit, CI run** | What a Project's checks reported for one commit. | Commit id, check, conclusion, time. | Dashboard `commits`, `runs` |
| **Change, review** | A proposed change and who approved it. GitHub pull requests today. | Author (Person or Agent), reviewers, state. | GitHub; planned in SourceControl (BUILD.md §6) |

## Visibility
One closed set for records people read. Each record type allows the subset
that makes sense for it.

| Value | Who sees it | Used by |
|-------|-------------|---------|
| `public` | Anyone, signed in or not. | Dashboard projects |
| `studio` | Every signed-in Person. | Dashboard entries, projects |
| `team` | Members of the owning Team, plus anyone with a "see every team" permission. | Dashboard entries, projects |

SourceControl's `public` / `private` / `never` file policy is a different
thing: it decides what is encrypted, not who can view a record. Don't map one
onto the other.

## Rules
- Use these names in docs, UI and code. Don't add synonyms such as
  "developer" or "member" for Person. Code may say `user` for a Person who
  can sign in.
- A Person is named across repos by their GitHub login. Emails stay inside
  the system that holds them. (Studio lead, 2026-12-02)
- Dashboard holds the studio's people directory. (Studio lead, 2026-12-02)
- Check Permissions, never Role names, Position keys or Team kinds.
- Votes, results and terms are never deleted or rewritten: a mistake is
  fixed by another Motion. A passed Motion's effect is applied together
  with its result, never half. (Studio lead, 2026-12-12)
- A Person may grant only Permissions their Role has. Permissions held
  through a Position can be used but not passed on, so they end with its
  term. (Decided by an improvement run the studio lead told to decide for
  itself, 2026-12-22. Before, since 2026-12-12, a Position could grant any
  Permission its creator held, a Position's included.)
- A passed Motion may appoint to a Position whatever it grants, except the
  permission to manage people and roles, which only a Position an admin
  made can carry. (Studio lead, 2026-12-12)
- Once a Body has opened a Motion, the Bodies above it change only by a
  passed `move` Motion. A Body may move itself or a Body below it, but not
  out from under a Body above the one voting. A `move` needs the higher of
  the Body's two thresholds (ordinary and Regulations). While it is open,
  the place it leads to, and the Bodies above that, can't be moved
  directly. (Decided the same way, 2026-12-22)
- Any Body may adopt Regulations by its own rule. A Regulation binds the
  Body that made it and every Body below it; where two conflict, the higher
  Body's wins. A Body may amend or repeal its own Regulations and those of
  Bodies below it, never those of a Body above it or beside it. The Board
  makes Regulations for itself, weighing the interests of consumers and
  shareholders. (Studio lead, 2026-12-12)
- Agents get their own permissions, separate from the Person who started them.
- No repo exchanges org data with another today, so there is no
  `INTERFACES.md` entry for it. When a second repo needs it, Dashboard
  writes one, keyed by GitHub login, using these names (rules:
  [working-across-repos.md](working-across-repos.md)).
- Changing a meaning here needs a PR to this file first, then the repos.
