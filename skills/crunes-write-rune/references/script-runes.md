# Script Runes

<!-- Verify script rune config fields and schema options against `crunes -p docs intro` if behavior differs. -->

## When & How Script Runes Run

- A script rune sets `"run": { "command": "scripts/tool.py", "argv": [...] }` (any non-`.rune.js` command).
- **Interpreter resolution:** Node uses crunes' own Node binary; Python checks `CRUNES_PYTHON`, `VIRTUAL_ENV`, `.venv/`/`venv/`, then system Python; bash checks `CRUNES_BASH`, Git Bash (Windows), then system `bash`.
- **Environment:** Runs at project root with `CRUNES_PROJECT_ROOT`, `CRUNES_RUNE_KEY`, `CRUNES_LIFECYCLE`, `CRUNES_VARS`, and `CRUNES_ARGS` (when an `args` schema is declared).

## `args` Schema & Output Modes

- **Always declare an `args` block** (inline or `.json` path) for non-trivial scripts: crunes validates types/required flags and handles `--help` before spawning the process.
- **`"pass": "mapped"`:** Translates validated caller flags into native CLI tokens (e.g. `"to": "-n{value}"`).
- **`"output": "sections"`:** Parses stdout JSON lines matching `{"type": "section", "section": {"name": "...", "data": {"type": "markdown", "content": "..."}}}` into structured sections, which must have a shape listed by `crunes -p docs utils section`.
- **Without it**, text output gives the script the caller's own streams and exit code. With `--format json|jsonl`, in a job, or called by another rune, stdout is captured as one section and a non-zero exit also makes the rune failed. The script's exit code is passed on either way.
