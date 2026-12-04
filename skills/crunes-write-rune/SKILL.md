---
name: crunes-write-rune
description: Use when deciding between isolate and script runes, designing rune args and sections, guarding --help, testing with setupCrunesTest, or managing repl/dispose lifecycles.
license: MIT
compatibility: Requires crunes >= 0.14.5
metadata:
  author: DarkRymit
  version: "0.14.5"
---

# Writing Runes

Assumes `crunes >= 0.14.5` — check with `crunes --version`. Query `crunes -p docs --help` (lifecycle topics: `args`, `run`, `repl`, `input-repl`), `crunes -p docs utils`, and `crunes -p docs globals` instead of memorizing signatures.

## Decision Flow

```dot
digraph WRITE_RUNE {
    CHOOSE_TIER; SCAFFOLD; DESIGN_CONTRACT; TEST_LOOP;

    CHOOSE_TIER     -> SCAFFOLD        [label="ISOLATE (.rune.js) OR SCRIPT"];
    SCAFFOLD        -> DESIGN_CONTRACT [label="create OR template apply"];
    DESIGN_CONTRACT -> TEST_LOOP       [label="GUARD + SECTIONS + DISPOSE"];
    TEST_LOOP       -> DESIGN_CONTRACT [label="TEST OR BENCH FAIL"];
}
```

### CHOOSE_TIER
Default to an **Isolate Rune** (`.rune.js` in `isolated-vm`) for portable utilities, data extraction, and plugins: zero ambient access, ~48ms cold start, and first-class `setupCrunesTest` support. Reach for a **Script Rune** (`--lang bash|python|node`) only when you need native binaries, project `.venv`/packages, or host workflows.
- Read [references/isolate-vs-script.md](references/isolate-vs-script.md) when weighing tiers or checking `@project/` / `./relative` import rules.

### SCAFFOLD
Run `crunes -p -y create <key> --format markdown` (or `--lang bash|python|node`, or `crunes -p template apply <tpl> --as <key>`) instead of hand-writing boilerplate — it generates `{src,test}/`, the `args` + `rune.guard` skeleton, and config registration. Verify flags with `crunes -p create --help`.

### DESIGN_CONTRACT
Make every rune safe and predictable for both humans and agents:
- **Guard the top of `run(args)`:** Declare `-h, --help` in `args(builder)` and call `const stop = rune.guard(args); if (stop) return stop` before any I/O or dispatch. This catches unknown commands (`Did you mean?`), `--help`, unknown options, and missing positionals.
- **Return named sections:** Use `section.create(name, { type: 'markdown' | 'tree', content | root })` so callers can slice output with `key[-s name]`; use `section.emit(...)` for progress on long work (`crunes -p docs utils section`).
- **Clean up handles:** Export `dispose()` (or `disposeRepl()` in REPL mode) when holding DB/file/timer resources (`crunes -p docs run`, `crunes -p docs repl`).
- **Script runes:** Read [references/script-runes.md](references/script-runes.md) when configuring `args` JSON schemas, `pass: "mapped"`, or `output: "sections"`.

### TEST_LOOP
Run unit/E2E tests with `node --test` via `@darkrymit/crunes-cli/test` (`setupCrunesTest`), then verify live CLI behavior:

```bash
crunes -p docs rune <key>        # schema, commands, batch status
crunes -p run <key> --help       # help path stops cleanly without side effects
crunes -p run <key>              # expected sections
crunes -p bench <key>            # fast / ok / slow verdict
```

Read [references/testing-and-repl.md](references/testing-and-repl.md) when writing `setupCrunesTest` suites (including `sqlite`) or implementing REPL exports.

## Situations

[Unguarded-Help-Side-Effects]:
- Trap: Dispatching on `args.$command` before checking `rune.guard(args)` or `args.help`, causing `--help` to run mutations.
- Route: Always put `const stop = rune.guard(args); if (stop) return stop` on line 1 of `run(args)`.
- Why: Isolate runes do not intercept `--help` in the CLI runner.

[Node-Builtin-Import]:
- Trap: Importing `node:fs`, `node:path`, or `node:child_process` inside a `.rune.js` isolate.
- Route: Use `@utils` (`crunes -p docs utils`), or switch to a script rune if native modules are mandatory.
- Why: `node:*` imports are hard-blocked inside `isolated-vm`.

[Repl-Args-And-Grants-Trap]:
- Trap: Assuming `repl` inherits `args()` or `run.permissions` from `run`.
- Route: Export `argsRepl(builder)` explicitly and declare scopes inside the `"repl"` config block.
- Why: `run` and `repl` are isolated lifecycles with separate permission blocks.
