# dashcrew wiki

dashcrew renders one neutral AI coding toolkit (rules, skills, workflows, two read-only subagents and a guard) for the agents a team uses: Claude Code, Codex and Antigravity. Flutter is the built-in platform; any other stack works through `platform: other`.

The [README](https://github.com/fahnaladitia/dashcrew#readme) is the reference for every command, profile key and generated file. This wiki is the guide around it: how to start, worked recipes, and why things are the way they are.

Status: pre-release, no tagged release yet. Claude Code output has been run end to end; Codex and Antigravity output is checked against their documentation, not yet against a live session.

## Pages

- [Getting Started](Getting-Started): install, first sync, what to commit.
- [Recipes](Recipes): profiles for a Flutter team, a backend with `platform: other`, a project platform, a team on several agents.
- [Team Features](Team-Features): shared knowledge, release lines and ports, specs, commit commands.
- [Migration](Migration): P3 roles to P4 skills, and the Dart engine to Go.
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
- [Design Notes](Design-Notes): skill-first, no server or database, the guard and its limits.
- [Roadmap](Roadmap): P8 to P11.

## Elsewhere

- Security reports: [SECURITY.md](https://github.com/fahnaladitia/dashcrew/blob/main/SECURITY.md), never a public issue.
- Contributing: [CONTRIBUTING.md](https://github.com/fahnaladitia/dashcrew/blob/main/CONTRIBUTING.md).
- Changes per version: [CHANGELOG.md](https://github.com/fahnaladitia/dashcrew/blob/main/CHANGELOG.md).
