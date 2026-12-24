---
name: crunes
description: Use when working in a .crunes project, listing or running runes, deciding whether crunes fits a task, choosing run/repl/job or local/plugin/template, or routing to the next crunes skill.
license: MIT
compatibility: Requires crunes >= 0.15.0
metadata:
  author: DarkRymit
  version: "0.15.0"
---

# crunes

This skill says when to reach for what. The knowledge itself comes with the installed crunes, so it always fits its version: `crunes -p docs list` shows all of it. Assumes `crunes >= 0.15.0`, check with `crunes --version`. Use `-p` (`--plain`) on every call.

## Look first

```bash
crunes -p doctor          # is this a crunes project, and is it healthy
crunes -p list            # its runes
crunes -p docs rune       # how each one is called
```

Prefer a rune the project has over writing the same thing again.

## Find what you need

Never recall flags, commands or `@utils` functions from memory.

| You want to | Read |
|---|---|
| find a function or page by what it does | `crunes -p docs search <words>` |
| know how a rune or its command is called | `crunes -p docs rune <key> <key>.<command>` |
| look up functions, several at once | `crunes -p docs read fs.read shell.exec 'utils/http#'` |
| decide between rune, script, template, plugin and library, or run, REPL and job | `crunes -p docs read recipes/choose` |
| call a rune, pass its options, or read its result from a program | `crunes -p docs read reference/calling` |
| find out why a run failed | `crunes -p docs read recipes/errors` |
| change a setting | `crunes -p docs read recipes/change-config` |
| let runes share logic or call each other | `crunes -p docs read recipes/compose` |

What an installed plugin knows about its own subject is there too, under its name in `docs list`.

## Judgement

- crunes fits work that is repeated, whose result is read by a program, or that should run without access to everything. Use the plain shell for anything done once, and never suggest turning a task into a rune unprompted.
- Every flag of crunes stands before the rune key: `crunes -p run --format json demo`. What follows the key belongs to the rune.
- Do not run a rune to see what it does. A rune without declared arguments runs for real even with `--help`; `crunes -p docs rune <key>` shows how it is called and does not call `run`.
- Do not parse text output. Use `--format json`.

## Next skill

- Designing, writing or testing a rune: **`crunes-write-rune`**
- A permission was denied, or permissions are to be set: **`crunes-permissions`**
- Plugins, templates, libraries, marketplaces: **`crunes-write-plugin`**
