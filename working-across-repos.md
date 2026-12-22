# Working across repos

Rules every agent follows when work touches more than one ROMA repo.
Repo list: [repos.md](repos.md).

## 1. Every repo stands alone
- Each repo builds, tests and runs with no other ROMA repo checked out.
- Never import another repo's source code or reach into its files.
- To test against another repo's output, keep a small sample of that output
  in your own repo (for example `tests/fixtures/`).
- Code lives in the repo; live data, secrets and server details never do.
  Read them from config or environment variables at runtime, and keep only
  fake sample data in the repo.

## 2. Repos talk only through interfaces
An interface is anything one repo produces that another reads: a file format,
a JSON shape, a command-line tool, an HTTP endpoint.
- The repo that produces the data owns the interface and documents it in
  `INTERFACES.md` at its root: what it is, an example, and a version number.
- The repo that reads the data writes down which version it uses.
- Prefer plain files and JSON. No message queues or shared databases until a
  real need shows up.
- Do not write an interface before a second repo actually needs the data.

## 3. Where work goes
- Put a change in the repo that owns the idea. If unsure, check the purposes
  in [repos.md](repos.md).
- Do not copy code between repos. If two repos need the same logic, ask
  the studio lead before creating anything shared.

## 4. When your change affects another repo
1. Stop. Do not quietly edit the other repo to make yours work.
2. If you are changing an interface, keep the old version working and add the
   new one alongside it.
3. Write `Affects: <Repo>` in your pull request description and say what
   changes for them.
4. Open an issue in the affected repo describing what they need to do.
5. Remove the old version only after every reader has moved off it.

A breaking change (old version stops working) needs the owner's approval
before it merges.

## 5. Order
- One pull request per repo. The producing repo goes first, then readers, who
  can already work against the documented interface and a sample file.
- Link the pull requests to each other and give their titles the same label,
  for example `[cross-repo: asset-format]`.

## Open decisions
<!-- TODO(lead) -->
- Who approves breaking changes for each repo: TODO (default: the studio
  lead)
- Whether shared code ever gets its own repo: TODO (default: no)
