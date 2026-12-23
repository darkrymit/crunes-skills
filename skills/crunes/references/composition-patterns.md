# Crunes Composition Patterns

<!-- Verify cross-rune APIs with `crunes -p docs utils rune` and config layering with `crunes -p docs intro`. -->

Pick the lightest pattern that separates shared logic from project-specific state:

| Pattern | Best for | Trade-off / Key rule |
|---|---|---|
| **1. `vars` + `config.local.json` override** | Declarative per-repo config inside `.crunes/config.json` (never invent a separate `.crunes/<plugin>.json`) | A plain `permissions.allow` or `deny` **replaces** the plugin's list; `allow+` and `deny+` extend it. |
| **2. Cross-rune orchestration (`utils.rune.*`)** | Isolate calling another rune (`exec`, `spawn`, `job.*`) | Gated by `rune.run`/`repl`/`job.*`. A rune may call itself, but a chain of waiting runes that gets too deep fails; one that must keep running starts itself as a job. Breadth is not limited, so give a recursive rune a `run.timeout`. |
| **3. Isolate core + host `.mjs` adapter** | Global plugin needing custom per-project/user JS logic | Isolate validates args/state and shells out to `node "${CRUNES_PLUGIN_ROOT}/src/runner.mjs"` (`shell.run:node *`). |
| **4. Global `~/.<tool>` registry** | Cross-repo indexes, timers, or caches across directories | Works in rootless mode; use token/state files when coordinating across project folders. |
| **5. Explicit data file (CLI arg) vs `@local-cache`** | User-passed data files (`source check <file>`) vs ephemeral runtime state | Resolve relative paths from the passed file's directory; keep `jobId`/timestamps in `@local-cache`. |
| **6. Pure-core / DI split + starter generator** | Unit-testable plugins & Day-1 repo onboarding | Keep `src/<core>.js` free of `@utils` (or inject `{ fs, sqlite }`) so `node --test` runs without an isolate. |
