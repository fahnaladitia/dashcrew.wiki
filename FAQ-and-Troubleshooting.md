# FAQ and Troubleshooting

The table of error messages and fixes is in [README, Troubleshooting](https://github.com/fahnaladitia/dashcrew#troubleshooting). Start with `dashcrew doctor`: it writes nothing and names the failing check.

## FAQ

**Does dashcrew run a server or need an account?**
No. It is one binary and files in your repo. Nothing runs in the background unless it is started: the agent starts the optional `knowledge serve` MCP server over stdio, and you start `dashcrew worktree watch`. See [Design Notes](Design-Notes).

**Which agents are supported?**
Claude Code, Codex and Antigravity. Claude Code output has been run end to end; the other two are checked against their documentation.

**Does it work on Windows?**
Not yet. The guard shim is a POSIX `sh` script.

**Can my stack use it if it is not Flutter?**
Yes, through `platform: other` or a project platform. See [Recipes](Recipes).

**Can the agent commit?**
Only with `policy.agent_commit: true`. Push, history rewrites, merge and cherry-pick stay blocked in every policy.

**Can I edit a generated file?**
No; `doctor` reports it as drift. Change the source (profile, project pack, project platform, or the AGENTS.md project block) and run `sync`.

**Is the guard a security boundary?**
No. It prevents mistakes, not a determined attacker. See [Design Notes](Design-Notes) and [SECURITY.md](https://github.com/fahnaladitia/dashcrew/blob/main/SECURITY.md).

**Two teammates use different dashcrew versions.**
Pin one version for the team. `sync` refuses a lock written by a newer dashcrew.

## Common problems

| Symptom | Cause and fix |
|---|---|
| Every agent tool call is refused with `[dashcrew guard] dashcrew is not on PATH` | Install dashcrew; the next call goes through |
| `[dashcrew guard] the dashcrew on PATH is older than X` | Install X or newer; `doctor` names the one it found |
| `guard-binary: is the Dart one` | `dart pub global deactivate dashcrew`, then install the Go binary ([Migration](Migration)) |
| `Files changed outside dashcrew` on `sync` | Move the change to its source, then `dashcrew sync --force` |
| `AGENTS.md exists and was not written by dashcrew` | `dashcrew sync --adopt` keeps it as the project block |
| `.ai/lock.json was written by dashcrew X` | Install that version instead of forcing |
| `codex-trust: project not trusted` | Trust the project in Codex, then approve the hook in `/hooks` |
| `guard-log: the guard let N malformed payloads through` | An agent changed its hook format; update dashcrew |
| `plan_gate was removed in P4` | Delete `policy.plan_gate` ([Migration](Migration)) |
| `check`: `pr-sections` `missing: ## ...` | Add the heading to the PR body; write "None" under it if it does not apply |
| `gitignore`: `.ai/bin/ is in .gitignore` | Remove that line and commit the shim |
| `sync` exits 1 with held files on a release line | Catalog-driven changes wait for `dashcrew sync --upgrade`, or upgrade on the main line and merge down ([Team Features](Team-Features)) |

Found a bug? Open an issue with the bug template. Found a way around the guard that the README does not list? Report it privately ([SECURITY.md](https://github.com/fahnaladitia/dashcrew/blob/main/SECURITY.md)).
