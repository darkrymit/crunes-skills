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

Assumes `crunes >= 0.15.0` — verify with `crunes --version`. Use `-p` (`--plain`) on every call to strip color and box-drawing.

## Decision Flow

```dot
digraph CRUNES_TRIAGE {
    ORIENT; FIT_CHECK; MODE; NEXT_SKILL; SKIP;

    ORIENT     -> FIT_CHECK  [label="DOCTOR + LIST OK"];
    FIT_CHECK  -> MODE       [label="REPEATABLE / STRUCTURED / SANDBOXED"];
    FIT_CHECK  -> SKIP       [label="ONE-OFF SHELL TASK"];
    MODE       -> NEXT_SKILL [label="RUN / REPL / JOB"];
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
- **`run`** (default): One-shot execution of one rune. Chain several in your shell: `crunes -p run a && crunes -p run b`. If a bare key is ambiguous across plugins, use the `marketplace@plugin:key` form printed in the error.
- **`repl`**: `crunes -p repl <key>` keeps an isolate alive across turns. Needs its own `repl` permission block.
- **`job`**: Long-running background work; manage with `crunes -p job list`, `crunes -p job kill <id>` and `crunes -p job clear` (removes finished ones and their output).
- **Local vs Template vs Plugin:** Keep repo-specific logic in `.crunes/runes/`. Use `crunes -p template apply` when a repo needs its own editable copy of a pattern. Package a plugin only when multiple repos share identical logic. Avoid global (`-g`) runes unless safe in *every* directory (`crunes -p run --time <key>` before wiring into loops).
- **Composing runes & plugins:** Read [references/composition-patterns.md](references/composition-patterns.md) when designing how shared plugins, project overrides, and adapters fit together.

### NEXT_SKILL
- Designing, writing, or testing a rune -> **`crunes-write-rune`**
- Permission denial, blast radius, or config layering -> **`crunes-permissions`**
- Packaging plugins, templates, or marketplaces -> **`crunes-write-plugin`**

## CLI Is the Source of Truth

Never recall flags, command lists, or `@utils` APIs from memory — query the installed CLI (`crunes -p --help`):

```bash
crunes -p docs rune <key>       # args schema, commands, examples
crunes -p docs utils [ns]       # @utils namespaces or full signatures
crunes -p docs globals          # sandbox globals available without import
crunes -p docs intro            # full workspace handbook
```

## Situations

[Flags-After-The-Key]:
- Trap: Placing a crunes flag after the rune key (`crunes run demo -s out`, `run demo --format json`), where it belongs to the rune.
- Route: Put every crunes flag before the key: `crunes -p run --format json -s out demo`; verify with `crunes -p run --help`.
- Why: Everything after the key is the rune's own arguments, so a rune may define flags with the same names.

[Text-Output-Is-For-Reading]:
- Trap: Parsing text output, or looking for section names in it; it prints only each section's content.
- Route: Use `--format json` for one document, or `--format jsonl` for events as the rune runs. A failure is an object with `code`, `message` and, when one command fixes it, `hint`.
- Why: Text output has no stable markers; the JSON formats carry names, attributes and typed data.

[Help-Runs-Rune-Without-Args]:
- Trap: Running `crunes run <key> --help` on a rune that declares no arguments, which executes it for real.
- Route: Inspect any rune safely with `crunes -p docs rune <key>` (verify with `crunes -p docs --help`).
- Why: `--help` is answered only for runes with an argument schema.

[Unknown-Subcommand-Falls-Through]:
- Trap: Assuming a typoed subcommand errors; unguarded runes fall through to root with tokens in `args.$rest`.
- Route: Check `crunes -p docs rune <key>` for valid subcommands; in new runes, use `rune.guard(args)`. Unknown *options* do stop a rune that declares arguments, with exit status 2.
- Why: The underlying parser treats unrecognized tokens as positional arguments by default.
