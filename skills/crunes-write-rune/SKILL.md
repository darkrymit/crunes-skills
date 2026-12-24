---
name: crunes-write-rune
description: Use when deciding between isolate and script runes, designing rune args and sections, guarding --help, testing with setupCrunesTest, or managing repl/dispose lifecycles.
license: MIT
compatibility: Requires crunes >= 0.15.0
metadata:
  author: DarkRymit
  version: "0.15.0"
---

# Writing Runes

This skill says in which order to go and what to weigh. The steps, samples and signatures come with the installed crunes. Assumes `crunes >= 0.15.0`, check with `crunes --version`.

## The way

| Step | Read |
|---|---|
| 1. Sandboxed or script, and where it belongs | `crunes -p docs read recipes/choose` |
| 2. Create, write, allow and check it | `crunes -p docs read recipes/first-rune` |
| 3. Make it good to use: help, sections, problems, cleaning up | `crunes -p docs read recipes/good-runes` |
| 4. Test it | `crunes -p docs read recipes/test-a-rune` |

## When it comes up

| You need | Read |
|---|---|
| options, commands and positionals | `crunes -p docs read exports/args` |
| what `run` gets, and `dispose` | `crunes -p docs read exports/run` |
| an interactive session | `crunes -p docs read exports/repl exports/input-repl` |
| a script, a program or several of them as a rune | `crunes -p docs read reference/script-runes` |
| imports, npm packages, and life without `Buffer` and `node:*` | `crunes -p docs read reference/rune-files` |
| a function, by name or by what it does | `crunes -p docs read fs.glob`, `crunes -p docs search <words>` |
| the exact types as data | `crunes -p docs utils section --format json` |

## Judgement

- Start with a sandboxed rune. Take a script only when it needs native programs, a `.venv` or packages made for Node.
- Let `crunes create` write the skeleton. It also registers the rune, which is easy to forget by hand.
- `const stop = rune.guard(args); if (stop) return stop` is the first line of `run`. Anything above it also happens when someone only asks for help.
- A check that finds something has not failed: return `problems`. Throw only when the check could not be done.
- `run` and `repl` share neither arguments nor permissions.
- It is finished when `crunes -p docs rune <key>`, `crunes -p run <key> --help` and `crunes -p run --time <key>` have been looked at, not when the test passes.
