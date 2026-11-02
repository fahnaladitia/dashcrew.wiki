# Roadmap

Done: P4 (skill-first, platform layer), the Go engine, P5 (shared knowledge), P5b (commit commands), P6 (release lines and ports), P7 (specs). Next, in order. Each phase gets its own plan in [docs/plans](https://github.com/fahnaladitia/dashcrew/tree/main/docs/plans) before any code; scope can change when the plan is written.

## P8: bridge to other team tools

- dashcrew keeps its own formats; a bridge is a translator, with no server and no long-running process.
- An open, versioned interop contract for the knowledge page, the inbox proposal, the verified marker, and a task status JSON (branch, tier, chain step, last verify, PR).
- Per-tool adapters: import into dashcrew's formats, export only where the user points, read-only on files another tool owns.
- Two tools in one repo: `doctor` warns on contradicting agent instructions, and both guard hooks run as a chain.

## P9: multi-repo tracks, or an adapter

- A workspace above the per-repo toolkit: one track per task, one worktree per repo on the same branch, local links between the repos, and a merge-order check in `dashcrew check`.
- A one-repo track would replace today's `worktree` workflow.
- If another tool already does workspaces and tracks and its author agrees, P9 becomes an adapter to it instead. Decided after P8.

## P10: a second platform

Take the next stack through the levels every stack uses: `platform: other` first, then a project platform written from real repos, then built-in once it proves generic. Go is the current candidate: commands, `go.work` as the link, rules for layering, table-driven tests, `context.Context` and wrapped errors, and stack families only for what real repos use.

## P11: tracker as the team view

- Check the existing tracker pack's status flow live (in progress at branch creation, in review with the PR link).
- Make it an explicit chain step, still only for work that started from a tracker task.
- Add a GitHub Issues and Projects tracker pack.
- Status only, never transcripts.

## Not planned

A hosted dashboard, a database as the source of truth, and an approve command.
