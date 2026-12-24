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

Assumes `crunes >= 0.15.0` — check with `crunes --version`. Query `crunes -p docs --help` (lifecycle topics: `args`, `run`, `repl`, `input-repl`), `crunes -p docs utils`, and `crunes -p docs globals` instead of memorizing signatures.

## Decision Flow

```dot
digraph WRITE_RUNE {
    CHOOSE_TIER; SCAFFOLD; DESIGN_CONTRACT; TEST_LOOP;

    CHOOSE_TIER     -> SCAFFOLD        [label="ISOLATE (.rune.js) OR SCRIPT"];
    SCAFFOLD        -> DESIGN_CONTRACT [label="create OR template apply"];
    DESIGN_CONTRACT -> TEST_LOOP       [label="GUARD + SECTIONS + DISPOSE"];
    TEST_LOOP       -> DESIGN_CONTRACT [label="TEST FAILS OR TOO SLOW"];
}
```

### CHOOSE_TIER
Default to an **Isolate Rune** (`.rune.js` in `isolated-vm`) for portable utilities, data extraction, and plugins: zero ambient access, ~48ms cold start, and first-class `setupCrunesTest` support. Reach for a **Script Rune** (`--lang bash|python|node`) only when you need native binaries, project `.venv`/packages, or host workflows.
- Read [references/isolate-vs-script.md](references/isolate-vs-script.md) when weighing tiers or checking `@project/` / `./relative` import rules.

### SCAFFOLD
Run `crunes -p -y create <key> --format markdown` (or `--lang bash|python|node`, or `crunes -p template apply <tpl> --as <key>`) instead of hand-writing boilerplate — it generates `{src,test}/`, the `args` + `rune.guard` skeleton, and config registration. Verify flags with `crunes -p create --help`.

### DESIGN_CONTRACT
Make every rune safe and predictable for both humans and agents:
- **Guard the top of `run(args)`:** Declare `-h, --help` in `args(builder)` and call `const stop = rune.guard(args); if (stop) return stop` before any I/O or dispatch. This catches a missing command and missing positionals. crunes itself stops a rune with an `args` export on an undeclared option or command; a rune that forwards options must say so with `allowUnknownOptions()`, and one that takes free text beside its commands must declare a positional for it (`crunes -p docs args`).
- **Read each option by its one name:** Camel case, so `--dry-run` is `args.dryRun`; `--no-docker` is `args.docker`, true unless it is given.
- **Return named sections:** Use `section.create(name, data)` so callers can slice output with `run -s name <key>`. Pick the type that matches the data (a table as `table`, not markdown), so JSON callers get values instead of text; a wrong shape fails the rune. Text output shows a heading only when you set `title`. Use `section.emit(...)` for progress on long work (`crunes -p docs utils section`).
- **Report findings as `problems`:** A check that finds something has not failed; return a section of type `problems` instead of throwing a message. Errors in it end the run with status 1 and callers get the list as data (`crunes -p docs utils section`).
- **Clean up handles:** Export `dispose()` (or `disposeRepl()` in REPL mode) when holding DB/file/timer resources (`crunes -p docs run`, `crunes -p docs repl`).
- **Script runes:** Read [references/script-runes.md](references/script-runes.md) when configuring `args` JSON schemas, `pass: "mapped"`, or `output: "sections"`.

### TEST_LOOP
Run unit/E2E tests with `node --test` via `@darkrymit/crunes-cli/test` (`setupCrunesTest`), then verify live CLI behavior:

```bash
crunes -p docs rune <key>        # schema, commands
crunes -p run <key> --help       # help path stops cleanly without side effects
crunes -p run --time <key>       # expected sections, and how long they took
```

Read [references/testing-and-repl.md](references/testing-and-repl.md) when writing `setupCrunesTest` suites (including `sqlite`) or implementing REPL exports.

## Situations

[Unguarded-Help-Side-Effects]:
- Trap: Declaring `-h, --help` but dispatching on `args.$command` before `rune.guard(args)` or `args.help`, causing `--help` to run mutations.
- Route: Always put `const stop = rune.guard(args); if (stop) return stop` on line 1 of `run(args)`.
- Why: crunes answers `--help` only while it is undeclared; once `args` declares it, the rune must handle it.

[Node-Builtin-Import]:
- Trap: Importing `node:fs`, `node:path`, or `node:child_process` inside a `.rune.js` isolate.
- Route: Use `@utils` (`crunes -p docs utils`) and web standards (`crunes -p docs globals`), or switch to a script rune if native modules are mandatory.
- Why: `node:*` imports are hard-blocked inside `isolated-vm`, and `Buffer` does not exist there.

[Repl-Args-And-Grants-Trap]:
- Trap: Assuming `repl` inherits `args()` or `run.permissions` from `run`.
- Route: Export `argsRepl(builder)` explicitly and declare scopes inside the `"repl"` config block.
- Why: `run` and `repl` are isolated lifecycles with separate permission blocks.
