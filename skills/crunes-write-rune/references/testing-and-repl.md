# Testing & REPL Lifecycle

<!-- Verify lifecycle signatures with `crunes -p docs run`, `crunes -p docs repl`, and `crunes -p docs input-repl`. -->

## Testing with `setupCrunesTest`

`crunes create` scaffolds `test/<key>.test.js` using Node's built-in test runner and `@darkrymit/crunes-cli/test`:
- Use `setupCrunesTest` to run isolate or script runes in a controlled test harness (supports `sqlite` fixtures in `crunes >= 0.14.1`).
- Prefer testing both happy paths and `rune.guard` edge cases (`--help`, unknown command, missing positional) via `node --test`.
- Keep tests fast and deterministic; verify real CLI integration with `crunes -p docs rune <key>` and `crunes -p run --time <key>`.

## REPL Lifecycle Traps

- **State:** The isolate stays alive across inputs, so module-level variables hold session state.
- **`argsRepl` does not fall back to `args`:** If `argsRepl` is omitted, `repl(args)` receives `{}`.
- **Separate grants:** `"repl"` in config does **not** inherit `"run"` permissions; list shared scopes in both blocks.
- **`inputRepl(input)` events:** Handles `line`, `command`, `interrupt`, and `eof`. Return `{ type: 'done' }` on `eof`/`interrupt`, `{ type: 'prompt', value }` to update the prompt, or nothing to continue.
- **Cleanup:** Export `dispose()` (for `run`) and `disposeRepl()` (for `repl`) to close handles cleanly on exit.
