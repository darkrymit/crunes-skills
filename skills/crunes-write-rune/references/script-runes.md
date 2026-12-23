# Script Runes

<!-- Verify script rune config fields and schema options against `crunes -p docs intro` if behavior differs. -->

## When & How Script Runes Run

- A script rune sets `"run": { "command": "scripts/tool.py", "argv": [...] }` (any non-`.rune.js` command).
- **Interpreter resolution:** Node uses crunes' own Node binary; Python checks `CRUNES_PYTHON`, `VIRTUAL_ENV`, `.venv/`/`venv/`, then system Python; bash checks `CRUNES_BASH`, Git Bash (Windows), then system `bash`.
- **Programs:** A bare name such as `eslint` is found in the project's `node_modules/.bin`, `.venv/` or `venv/`, then on `PATH` (global and plugin runes: `PATH` only). On Windows this includes `.cmd` files, and `./mvnw` starts `mvnw.cmd`. `crunes` is the running one, so a rune can call another: `{ "command": "crunes", "argv": ["run", "<key>"] }`.
- **Environment:** Runs at project root with `CRUNES_PROJECT_ROOT`, `CRUNES_RUNE_KEY`, `CRUNES_LIFECYCLE`, `CRUNES_VARS`, and `CRUNES_ARGS` (when an `args` schema is declared).

## `args` Schema & Output Modes

- **Always declare an `args` block** (inline or `.json` path) for non-trivial scripts: crunes validates types/required flags and handles `--help` before spawning the process.
- **`"pass": "mapped"`:** Translates validated caller flags into native CLI tokens (e.g. `"to": "-n{value}"`). With `commands` in the schema, one rune covers a family (`lab up`, `lab down`): options declared for the rune go before the command, options of a command after it, and a call without a command lists them and exits 2.
- **Different programs in one family:** Give a command in the inline `args` schema its own `"run"`; if all have one, the rune needs none. Folder and variables go in `"cwd"` and `"env"` of any script `run`.
- **Several in a row:** `"run": [{ ... }, { ... }]` stops at the first failure and takes no options. For conditions, pipes or clean-up after a failure, write a script.
- **`"output": "sections"`:** Parses stdout JSON lines matching `{"type": "section", "section": {"name": "...", "data": {"type": "markdown", "content": "..."}}}` into structured sections, which must have a shape listed by `crunes -p docs utils section`.
- **Without it**, text output gives the script the caller's own streams and exit code. With `--format json|jsonl`, in a job, or called by another rune, stdout is captured as one section and a non-zero exit also makes the rune failed. The script's exit code is passed on either way.
