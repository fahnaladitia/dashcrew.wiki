# Migration

Two migrations exist. Both happen on the next `dashcrew sync`; neither has a legacy option.

## P3 roles to P4 skills

P3 projects ran a team of role subagents (planner, engineer, tech-lead, `worktree-monitor` and others) through `orchestrate`, with a plan gate on GitHub. P4 replaces them with one main session that runs the chain and picks skills at step 0.

| P3 | P4 |
|---|---|
| eleven role subagents, plus `design-refiner` and `local-storage-engineer` from packs | deleted; `reviewer` and `explorer` stay, both read-only |
| what the roles checked | skills: `acceptance-criteria`, `feature-architecture`, `figma-design`, `hive-storage`, `qa-identifiers`, and the workflows |
| `orchestrate team` | the default chain: step 0 with a `Skills:` line, then the tier's steps |
| `checkpoint` | removed; `verify` checks a failing test once against the base |
| plan gate (`dashcrew gate`, `plan-approval`, `policy.plan_gate`) | removed; the plan is confirmed in the session, the team reviews in the PR through `dashcrew check` |

What to do:

1. Run `dashcrew sync`. It deletes the files it no longer writes, prints `note: Migrated to P4: ...` once, and rewrites AGENTS.md around your project block.
2. Delete `policy.plan_gate` from `.ai/project.yaml` (ignored with a warning for one release, then rejected).
3. Commit the result. `doctor` lists leftover `<plans>/*/handoff/00-roster.md` files as `info`; delete them when those plans are done.
4. Edit your project block or project packs where they still name a removed role or `orchestrate`. dashcrew never touches files the team wrote.

Reference: [README, Migrating to P4](https://github.com/fahnaladitia/dashcrew#migrating-to-p4).

## Dart engine to Go

Up to 0.0.1, dashcrew was a Dart package installed with `dart pub global activate`. From 0.1.0 it is one Go binary with the catalog built in. Output is byte-identical, so a project sees no diff after upgrading.

| Before (Dart) | After (Go, 0.1.0) |
|---|---|
| `dart pub global activate dashcrew` | `brew install fahnaladitia/tap/dashcrew` or `go install` |
| guard compiled per machine into `~/.dashcrew/guard/` by `dashcrew guard install` | `dashcrew guard`, a subcommand; `guard install` is removed |
| lock field `guard_source` (a hash) | `guard_min_version` (0.1.0) |
| `sync --[no-]compile-guard` | a deprecated no-op that prints a notice |

What to do:

1. `dart pub global deactivate dashcrew`, then install the Go binary (see [Getting Started](Getting-Started)).
2. Run `dashcrew sync` and commit the new `.ai/bin/guard` shim and lock.
3. Delete `~/.dashcrew/guard/`; nothing uses it.

While an old Dart install is still first on `PATH`, the shim refuses every tool call (fail closed) and `doctor` reports `guard-binary: is the Dart one`. See [FAQ and Troubleshooting](FAQ-and-Troubleshooting).
