# Isolate vs Script Runes

<!-- Verify @utils namespaces and globals against `crunes -p docs utils` and `crunes -p docs globals` before assuming availability. -->

## Choosing the Tier

| Factor | Isolate Rune (`.rune.js`) | Script Rune (`.sh`, `.py`, `.js`, binary) |
|---|---|---|
| **Sandbox** | `isolated-vm` V8 isolate; zero ambient access | Caller's full native OS permissions |
| **Permissions** | Explicit `allow`/`deny` scopes in config | Refused by config (runs native) |
| **Plugin trust** | User consents to declared scopes on install | Requires explicit `crunes plugin trust` per user |
| **Use when** | Portable utilities, file/API/SQLite extraction, plugins, cross-rune calls (`utils.rune.*`) | Host tooling, `.venv`/npm packages, complex shell pipelines |

## Isolate Import Rules

1. `@utils` — always available (`crunes -p docs utils`).
2. `./relative` — resolved relative to the rune file. Plugin runes need no grant; project runes need `fs.read` covering the target.
3. `@project/path` — resolves from project root; requires `fs.read`.
4. `@plugin/path` — plugin runes only; resolves from plugin root (always readable).
5. `node:*` — **always blocked** in isolates.

## Cross-Rune Composition

Isolates can invoke other runes via `utils.rune.exec`, `spawn`, and `job.*` (`crunes -p docs utils rune`), gated by `rune.run:<key>` without needing `shell.run`.
