# Isolate vs Script Runes

<!-- Verify @utils namespaces and globals against `crunes -p docs utils` and `crunes -p docs globals` before assuming availability. -->

## Choosing the Tier

| Factor | Isolate Rune (`.rune.js`) | Script Rune (`.sh`, `.py`, `.js`, binary) |
|---|---|---|
| **Sandbox** | `isolated-vm` V8 isolate; zero ambient access | Caller's full native OS permissions |
| **Permissions** | Explicit `allow`/`deny` scopes in config | Refused by config (runs native) |
| **Plugin trust** | User consents to declared scopes on install | Requires explicit `crunes plugin trust` per user |
| **Use when** | Portable utilities, file/API/SQLite extraction, plugins, npm packages that run in browsers, cross-rune calls (`utils.rune.*`) | Host tooling, `.venv`, npm packages that need Node, complex shell pipelines |

## Isolate Import Rules

1. `@utils` — always available (`crunes -p docs utils`).
2. `./relative` — resolved relative to the rune file. Plugin runes need no grant; project runes need `fs.read` covering the target.
3. `@project/path` — resolves from project root; requires `fs.read`.
4. `@plugin/path` — plugin runes only; resolves from plugin root (always readable).
5. `<package>` and `<package>/part` — npm packages, with `module:<package>` in `allow`. Install for project runes with `npm install --prefix .crunes <package>`; plugins list them under `dependencies`. The version for browsers is used; one that needs Node fails with one line saying so.
6. `node:*` — **always blocked** in isolates.

## What an Isolate Has

Web standards, as in Node: `fetch`, `URL`, streams, `crypto.subtle`, `File`, `CompressionStream`, `structuredClone` and more (`crunes -p docs globals`). There is no `Buffer`, `process` or `require`:

- Text and bytes: `new TextEncoder().encode(text)`, `new TextDecoder().decode(bytes)`.
- Join: `await new Blob([a, b]).bytes()`. Hex and base64: `codec` from `@utils`.
- Text in pieces: one decoder with `{ stream: true }`, or `stream.pipeThrough(new TextDecoderStream())`. A new decoder per piece breaks characters.
- A body can be read once; call `clone()` first to read it twice.

## Cross-Rune Composition

Isolates can invoke other runes via `utils.rune.exec`, `spawn`, and `job.*` (`crunes -p docs utils rune`), gated by `rune.run:<key>` without needing `shell.run`.
