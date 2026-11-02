# Getting Started

## 1. Install

One static binary per OS with the catalog built in. You also need git and a POSIX shell: the guard shim is a `sh` script, so Windows is not supported yet.

```bash
brew install fahnaladitia/tap/dashcrew
# or, with Go 1.26 or later:
go install github.com/fahnaladitia/dashcrew/cmd/dashcrew@latest
dashcrew --version
```

Both need the first tagged release (`v0.1.0`). A build from `main` before that tag reports a `v0.0.0-...` pre-release version, and the guard shim refuses it, so agents cannot run tool calls in a synced project.

A team pins one version, for example `go install ...@v0.1.0` or a commit after the tag. Details: [README, Install](https://github.com/fahnaladitia/dashcrew#install).

## 2. Init, sync, doctor

In the project root:

```bash
dashcrew init      # detects the platform and stack, asks, writes .ai/project.yaml
dashcrew sync      # writes the toolkit
dashcrew doctor    # checks it; exit 1 on any failure
```

`init` shows what it detected with the evidence and asks about each stack family; Enter keeps the proposal. `--yes` takes the detection as is. The profile keys are in [README, The profile](https://github.com/fahnaladitia/dashcrew#the-profile-aiprojectyaml).

## 3. Commit the toolkit

Commit everything `sync` wrote: `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`, `.agents/`, `.mcp.json` and `.ai/` (`project.yaml`, `lock.json`, `guard.json`, `bin/guard`, and your `packs/` and `platforms/`). Teammates get it on pull. Keep `.ai/bin/` out of `.gitignore`; `doctor` warns when it is ignored.

## 4. Work with an agent

Every task starts with step 0: the agent prints one block (task, tier, assumptions, questions, `Skills:`, success criteria, branch options) and you confirm or edit it once. The tier decides the rest of the chain: `plan`, `tdd`, `code-review`, `verify`. See [README, Choosing skills](https://github.com/fahnaladitia/dashcrew#choosing-skills).

Every tool call goes through the guard: no push, no commit (unless `policy.agent_commit`), no history rewrite, no formatter (unless `policy.formatter`). The task ends with a `git commit` command for you to run, from `dashcrew commit suggest`.

## 5. Change rules the right way

Edit `.ai/project.yaml`, `.ai/packs/`, `.ai/platforms/` or the project block of AGENTS.md (between `dashcrew:project:begin` and `dashcrew:project:end`), then run `dashcrew sync`. Never edit generated files: `doctor` reports them as drift.

## Next

- [Recipes](Recipes) for complete profiles.
- [README, Merge gate on GitHub](https://github.com/fahnaladitia/dashcrew#merge-gate-on-github) to run `dashcrew check` on every pull request.
