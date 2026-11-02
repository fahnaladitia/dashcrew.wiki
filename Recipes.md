# Recipes

Complete starting profiles. Every key is explained in [README, The profile](https://github.com/fahnaladitia/dashcrew#the-profile-aiprojectyaml); `dashcrew init` writes most of this for you from what it detects.

## A Flutter team

```yaml
toolkit: 1
platform: flutter
agents: [claude-code]
stack:
  state: bloc
  di: get_it
  router: go_router
  network: dio
  storage: hive
  test: manual-fakes
  qa: semantics-identifier
  design: figma
project:
  flavors: { dev: lib/main_dev.dart, prod: lib/main_prod.dart }
  base_branches: [main, develop]
policy:
  agent_commit: false
  formatter: false
ci: { github: true, dashcrew_ref: v0.1.0 }
```

- Options per family: [README, Stack options](https://github.com/fahnaladitia/dashcrew#stack-options). A library without a pack: `network: { use: other, name: graphql_flutter }`.
- Pack params use the map form: `state: { use: bloc, shared_dir: lib/shared/blocs/ }`.
- `qa: semantics-identifier` adds the `qa-identifiers` review checklist; `mobile-security` is always there on flutter.
- `ci.github` writes the merge gate workflow; see [README, Merge gate on GitHub](https://github.com/fahnaladitia/dashcrew#merge-gate-on-github).

## A backend with `platform: other`

Any stack gets all of core on day one: the chain, skills, guard, `reviewer`, `explorer`, the PR template and `dashcrew check`. You declare the commands; core renders them.

```yaml
toolkit: 1
platform: other
platform_config:
  detect: [package.json]
  commands:
    analyze: npm run lint
    test: npm test
    test_scoped: npx vitest run
    deps: npm ci
    format: npx prettier --write
agents: [claude-code, codex]
project:
  base_branches: [main]
```

- `test_scoped` gets test files appended; `format` is optional.
- There are no stack-specific rules at this level. Put the team's conventions in the project block of AGENTS.md, in a project pack, or graduate to a project platform (next recipe).
- The README shows the same for Go: [README, Platforms](https://github.com/fahnaladitia/dashcrew#platforms).

## A project platform

When `other` is not enough, write the platform in your own repo. No dashcrew release is needed.

```
.ai/platforms/go/
  platform.yaml                 detect, commands, optional link, doc_comment, mcp_servers
  rules/architecture.md         fragment: front matter (target: agents_md, order) + Markdown
  skills/<name>/meta.yaml       description, when_to_use, optional review: true
  skills/<name>/<part>.md       fragment with target: skill/<name>
  workflows/<name>/...          replaces or adds a workflow
  packs/<family>/<option>/      the platform's stack families
```

```yaml
# .ai/platforms/go/platform.yaml
description: Go services.
detect: [go.mod]
commands:
  analyze: go vet ./...
  test: go test ./...
  test_scoped: go test
  deps: go mod download
link: go.work
```

Then set `platform: go`. A fragment at the same path as a core fragment replaces it; a project platform with a built-in name replaces that platform whole. Format: [docs/catalog-format.md, Platforms](https://github.com/fahnaladitia/dashcrew/blob/main/docs/catalog-format.md#platforms). Write rules from the team's real code, not from general advice.

## A team on several agents

```yaml
agents: [claude-code, codex, antigravity]
```

- Everyone shares one AGENTS.md, one skill set, the two subagents and one guard policy; each agent gets them in its own format. See [README, What sync writes](https://github.com/fahnaladitia/dashcrew#what-sync-writes).
- Codex users trust the project when Codex asks, then approve the dashcrew hook in `/hooks`. Until both are done Codex ignores `.codex/`, and `doctor` reports `codex-trust`.
- AGENTS.md is kept under the smallest cut of the selected agents (Codex 32 KiB, Antigravity 24,000 bytes); `doctor` warns above it.
- What each agent enforces differs slightly (Antigravity limits the read-only subagents by their `tools` allowlist, the others by the guard): [README, What each agent enforces](https://github.com/fahnaladitia/dashcrew#what-each-agent-enforces).
- Everyone installs the same dashcrew version. `sync` refuses a lock written by a newer one.
