# Team Features

Features for a team that works in parallel across branches, releases and repos. Each section links to the README for the full reference.

## Shared knowledge

One reviewed git repo holds the team's product knowledge (how a flow works, a contract, a trap, a decision and its reason). Agents read all of it and propose changes; people review.

- `dashcrew knowledge init <dir>` makes the repo; `knowledge: { repo: <url> }` in the profile links a project; each member runs `dashcrew knowledge pull`.
- `sync` links `.ai/knowledge` to the local clone and registers the `dashcrew-knowledge` MCP server (search, read, code-pointer check).
- The guard lets agents write only into `inbox/`. `learn` turns lessons into proposals; `dashcrew knowledge review` merges them.
- `dashcrew knowledge doctor` finds code pointers that no longer exist and stale pages.

Reference: [README, Shared knowledge](https://github.com/fahnaladitia/dashcrew#shared-knowledge).

## Release lines and ports

For teams that build two releases at once and cut patch lines.

- `project.release_lines` names the main line and the release and hotfix branch patterns.
- Step 0 asks for the release; the branch records it in local git config.
- `sync` holds catalog-driven changes on a release line until you upgrade on purpose.
- `dashcrew check --ports` proves every fix of an older line reached the newer ones (merged, `Ported-from:`, `cherry-pick -x`, or equal patch id). The `port` workflow prepares one worktree per target line; you run the merge.
- `dashcrew release status <version>` writes the release ledger.

Reference: [README, Release lines](https://github.com/fahnaladitia/dashcrew#release-lines).

## Specs

With knowledge set, a large feature gets a PRD and a TRD in the knowledge repo before its tasks start.

- `spec new`, `spec lint`, `spec revise`, `spec status`. IDs (`AC-n`, `C-n`, `D-n`) are never renumbered.
- Step 0 names the spec and revision; the plan lists the ACs it covers and declares every departure from the TRD.
- The guard blocks agents from editing an approved spec. Approval is a merged pull request on the knowledge repo.
- `doctor` warns when the spec moved on since the branch recorded it.

Reference: [README, Specs](https://github.com/fahnaladitia/dashcrew#specs).

## Commit commands

- `dashcrew commit suggest` prints a ready `git add` and `git commit` in the team's pattern (`project.commit`, Conventional Commits by default), with type, scope and ticket from the branch and files. It never commits.
- `dashcrew commit lint` checks a message or a range: pattern, type, length, body rule, trailers, email addresses and AI attribution.
- `dashcrew check` lints every commit of a pull request in CI.
- `dashcrew verify record` stores the verified tree, so `suggest` can name files changed after the last verify.

Reference: [README, dashcrew commit](https://github.com/fahnaladitia/dashcrew#dashcrew-commit) and [the profile's `project.commit` keys](https://github.com/fahnaladitia/dashcrew#the-profile-aiprojectyaml).

## Parallel work

`dashcrew worktree` gives each parallel task its own worktree with no upstream and the toolkit linked in, and `watch` reports commits, pushes, PRs and overlaps. Reference: [README, dashcrew worktree](https://github.com/fahnaladitia/dashcrew#dashcrew-worktree).
