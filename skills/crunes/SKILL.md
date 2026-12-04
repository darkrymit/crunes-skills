---
name: crunes
description: Use when working in a .crunes project, listing or running runes, deciding whether crunes fits a task, choosing run/repl/job/batch or local/plugin/template, or routing to the next crunes skill.
license: MIT
compatibility: Requires crunes >= 0.14.5
metadata:
  author: DarkRymit
  version: "0.14.5"
---

# crunes

Assumes `crunes >= 0.14.5` — verify with `crunes --version`. Use `-p` (`--plain`) on every call to strip color and box-drawing.

## Decision Flow

```dot
digraph CRUNES_TRIAGE {
    ORIENT; FIT_CHECK; MODE; NEXT_SKILL; SKIP;

    ORIENT     -> FIT_CHECK  [label="DOCTOR + LIST OK"];
    FIT_CHECK  -> MODE       [label="REPEATABLE / STRUCTURED / SANDBOXED"];
    FIT_CHECK  -> SKIP       [label="ONE-OFF SHELL TASK"];
    MODE       -> NEXT_SKILL [label="RUN / REPL / JOB / BATCH"];
}
```

### ORIENT
Check installed state before acting (`crunes -p doctor`, `crunes -p list`).
- **Project mode:** `.crunes/config.json` exists here (or pass `--cwd <dir>` / `--ccd <config-dir>` to decouple config from working directory).
- **Rootless mode:** No `.crunes/` exists; global `~/.crunes/` applies and local state redirects to `~/.crunes/rootless/<hash>/` without touching the directory.

### FIT_CHECK
Use crunes when you need repeatable project tooling, structured `section` output, sandboxed untrusted/portable logic, or persistent REPL state. Use plain shell for one-off ad-hoc commands; never suggest turning a task into a rune unprompted.

### MODE
Pick the lightest execution mode and placement that fits:
- **`run`** (default): One-shot execution (pass `--format jsonl` on `run`/`bench` for structured machine output). If a bare key is ambiguous across plugins, use the `marketplace@plugin:key` form printed in the error.
- **`repl`**: `crunes -p repl <key>` keeps an isolate alive across turns. Needs its own `repl` permission block.
- **`job`**: Long-running background work; manage with `crunes -p job list` and `crunes -p job kill <id>`.
- **`-b` batch**: Chains runes with `+`, but fails unless each rune grants `"batch"` permission.
- **Local vs Template vs Plugin:** Keep repo-specific logic in `.crunes/runes/`. Use `crunes -p template apply` when a repo needs its own editable copy of a pattern. Package a plugin only when multiple repos share identical logic. Avoid global (`-g`) runes unless safe in *every* directory (`crunes -p bench <key>` before wiring into loops).
- **Composing runes & plugins:** Read [references/composition-patterns.md](references/composition-patterns.md) when designing how shared plugins, project overrides, and adapters fit together.

### NEXT_SKILL
- Designing, writing, or testing a rune -> **`crunes-write-rune`**
- Permission denial, blast radius, or config layering -> **`crunes-permissions`**
- Packaging plugins, templates, or marketplaces -> **`crunes-write-plugin`**

## CLI Is the Source of Truth

Never recall flags, command lists, or `@utils` APIs from memory — query the installed CLI (`crunes -p --help`):

```bash
crunes -p docs rune <key>       # args schema, commands, examples, batch status
crunes -p docs utils [ns]       # @utils namespaces or full signatures
crunes -p docs globals          # sandbox globals available without import
crunes -p docs intro            # full workspace handbook
```

## Situations

[Global-Flags-Before-Command]:
- Trap: Placing `--cwd`, `--ccd`, or `-p` after `run` or `repl` (`crunes run --cwd . demo`), causing `Unknown option or misplaced flag`.
- Route: Always put global flags before the subcommand (`crunes --cwd . -p run demo`); verify with `crunes -p run --help`.
- Why: Global options belong to the root parser, not the rune runner.

[Section-Filter-In-Brackets]:
- Trap: Passing `-s <name>` before or after `<key>` (`demo -s out`), which either errors or passes `-s out` straight to the rune.
- Route: Put section filters inside brackets on the key: `crunes -p run "demo[-s out]"`.
- Why: Bracket syntax binds the filter to that specific rune in single or `-b` batched runs.

[Help-Runs-Isolate]:
- Trap: Running `crunes run <key> --help` on an unguarded isolate rune, which executes the rune for real.
- Route: Inspect any rune safely with `crunes -p docs rune <key>` (verify with `crunes -p docs --help`).
- Why: `--help` is only intercepted automatically for script runes that declare an `args` JSON schema.

[Unknown-Subcommand-Falls-Through]:
- Trap: Assuming a typoed subcommand errors; unguarded runes fall through to root with tokens in `args.$rest`.
- Route: Check `crunes -p docs rune <key>` for valid subcommands; in new runes, use `rune.guard(args)`.
- Why: The underlying parser treats unrecognized tokens as positional arguments by default.
