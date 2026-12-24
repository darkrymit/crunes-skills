# crunes-skills

Agent skills for [crunes](https://github.com/darkrymit/crunes-cli) — sandboxed project-local and plugin tools (*runes*) that AI coding agents and developers run through a single CLI.

This repository contains markdown skills only: no hooks, no scripts, no runtime code. Skills sit a level **above** the CLI — they teach judgment, trade-offs, blast radius, and lifecycle traps, while routing all syntax and API lookups to `crunes -p docs`.

## Prerequisites

All rune logic lives in the CLI. Install it first:

```bash
npm install -g @darkrymit/crunes-cli
crunes --version
```

Requires `crunes >= 0.15.0`.

## Installation

Install into whichever agents you use — the skills CLI detects them and routes files to the right directories:

```bash
npx skills add darkrymit/crunes-skills
```

Install a single skill:

```bash
npx skills add darkrymit/crunes-skills -s crunes-permissions
```

Claude Code users can also install through the plugin marketplace:

```bash
/plugin marketplace add darkrymit/crunes-skills
/plugin install crunes-skills
```

Each skill is standalone — installing one alone includes its `references/` and works with zero cross-skill dependencies.

## Skills

| Skill | Use when |
|---|---|
| `crunes` | Deciding whether crunes fits a task, choosing `run`/`repl`/`job` or local/`template`/plugin, orienting in a `.crunes` project, routing to the next skill |
| `crunes-write-rune` | Choosing isolate vs native script, designing agent-friendly `args`/`section`s, guarding `--help`, testing with `setupCrunesTest`, managing `repl`/`dispose` |
| `crunes-permissions` | Diagnosing denials, applying least-privilege scopes, inspecting `shell explain`, managing global/rootless blast radius and config layers |
| `crunes-write-plugin` | Deciding local rune vs `template` vs plugin, authoring `crunes.json` manifests and libraries, handling script-plugin `trust`, testing marketplace installs |

## Design

These skills deliberately contain no `@utils` signatures, namespace lists, flag tables, or command inventories. The CLI generates all of that from the installed version:

```bash
crunes -p docs rune <key>       # a rune's args schema, commands, examples
crunes -p docs utils <ns>       # full signatures for one namespace
crunes -p docs globals          # sandbox globals available without import
crunes -p docs intro            # the full workspace handbook
```

Skills carry what the CLI cannot print: when to use crunes vs plain shell, isolate vs script trade-offs, permission blast radius, and the traps that waste a run. Every factual claim ships with the command that re-proves it.

## Replaces crunes-aci

This repository supersedes [crunes-aci](https://github.com/darkrymit/crunes-aci), which was Claude Code-only. Its `UserPromptSubmit` hook and `$$key(args)` prompt-token injection are discontinued and have no replacement — agents call the CLI directly instead, which works identically in a terminal, in CI, and in any agent.

## License

MIT — [Tamerlan Hurbanov (DarkRymit)](https://github.com/darkrymit)
