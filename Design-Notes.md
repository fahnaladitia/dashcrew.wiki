# Design Notes

Why dashcrew is built the way it is. The full history, one plan per change, is in [docs/plans](https://github.com/fahnaladitia/dashcrew/tree/main/docs/plans).

## Why skill-first

Up to P3, a task ran through role subagents: personas for planning, building, reviewing and a tech-lead gate. A measured run of that flow on a small sample app took 16 role runs and about 1.25M output tokens. Each role started with an empty context and re-read the codebase, and the handoff files existed only to coordinate between those contexts. The run ended in NO-GO with no blocking review finding: three roles' rules contradicted each other. Roles were also the least portable output, since not every agent can limit a subagent to a path or a tool list.

What actually produced quality survived as skills and workflow steps: reading package source before use, an independent review of the diff, test-first data layer, and scoped verification with real output. So P4 keeps one main session that plans and builds, skills picked once at step 0 in one visible line, and only two subagents where a separate context earns its cost: `reviewer` and `explorer`, both read-only.

## Why no server and no database

- **Git is the store.** Rules, knowledge pages, specs and plans are Markdown in git: reviewable, diffable, and synced by the tools a team already uses. Approval is a merged pull request, not a button.
- **Indexes are derived.** `knowledge serve` builds its BM25 index in memory and rebuilds it when the clone's HEAD moves. No embeddings, no vector store; nothing to back up or migrate.
- **No hosting.** A server would add auth, hosting and data to protect. The tracker board and GitHub already show who is on what.
- **One static binary.** The catalog is built in, so a pinned version renders the same output on every machine, and CI installs it with one `go install`.

## The guard: fail-open, fail-closed, and its limits

The guard runs before every agent tool call, so it must never be the reason work stops for no reason, and never silently disappear.

- **Fail closed on the binary.** The committed shim refuses every call when `dashcrew` is missing or older than the lock's `guard_min_version`. A teammate without dashcrew cannot run an unguarded agent by accident.
- **Fail open on input.** A hook payload the guard cannot read (not JSON, not UTF-8, a field of the wrong type), and a missing or broken policy, let the call through. A changed agent hook format must not stop a whole team. Each such payload is logged, and `doctor` warns (`guard-log`, `guard-policy`), so the gap is visible.
- **Limits.** The guard prevents mistakes, not a determined attacker. It reads nested shells, wrappers and heredocs up to 8 levels, but it does not block a first word that is a `$` expansion, `source` or `.`, `fish -c`, `stdbuf`, `doas`, or deeper nesting: blocking those would block legitimate scripts. The list is in [README, Guard](https://github.com/fahnaladitia/dashcrew#guard). It is a seatbelt, not a sandbox; run agents with the permissions you would give a new teammate.

## Smaller choices

- **Generated files are never edited by hand.** Changes go to their source, so `sync` is repeatable and `doctor` can report drift.
- **Output is pinned byte for byte** by goldens and CLI transcripts, which is how the Go engine proved it matched the Dart one.
- **Agent-neutral sources.** `core/` never holds agent-specific fields; adapters add them per agent.
- **Commit and push stay with people.** dashcrew prints commands and checks them; it never commits, pushes, merges or approves.
