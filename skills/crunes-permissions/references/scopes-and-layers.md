# Scopes & Config Layers

<!-- Verify @utils permission requirements with `crunes -p docs utils <ns>` and command parsing with `crunes -p shell explain "<cmd>"`. -->

## Scope Grammar

Scopes follow `<namespace>.<action>:<target>`. Some targets use `::` to separate two parts:
- `fs.read:src/**`, `fs.write:dist/**`, `fs.glob:*.md` (`fs` paths resolve from the project root containing `.crunes/`)
- `http.fetch:GET::https://api.github.com/*` (method `::` URL pattern)
- `sqlite.read:./state::db`, `sqlite.write:./state::db` (location `::` db name)
- `shell.run:git *`, `rune.run:<key>` (command prefix or target rune key)

## Auto-Permits (Project vs. Plugin)

- **Project runes** automatically receive `fs.read:./.crunes/**`, `cache.*:@local-cache/**`, and `sqlite.*`/`fs.*` on `@local-sqlite/**`.
- **Plugin runes** automatically receive `fs.*:@plugin/**`, `cache.*:@global-plugin-cache/**`, and `sqlite.*`/`fs.*` on `@global-plugin-sqlite/**` — they do **not** receive `@local-*` without explicit grants.

## Config Merge Order & Plugin Overrides

1. `~/.crunes/config.json` (global; dropped when `CRUNES_NO_GLOBAL=1`)
2. `<project>/.crunes/config.json` (skipped along with `config.local.json` in rootless mode)
3. `<project>/.crunes/config.local.json` (uncommitted)

`plugins` is a boolean map (`"my-market@my-plugin": true`), so `crunes plugin disable <name>` writes `false` in project config without touching global. Project overrides for a plugin rune **must** use `marketplace@plugin:rune` (or a local alias `{ "plugin": "plugin:rune" }`) under `"runes"`.

A plain `allow` or `deny` **replaces** the list it inherits, a plugin's baseline grants included. To change a list, extend it:

```json
"permissions": { "allow+": ["fs.read:docs/**"], "deny+": ["fs.write:.env*"] }
```

- `key+` adds entries and `key-` removes them; `crunes config allow` and `crunes config deny` add to the list an entry already has, and otherwise start an `allow+` or `deny+`. See the result with `crunes -p config list --show-origin`.
- `allow-` is not a deny: a broader grant still on the list may allow the same thing.
- `crunes -p doctor` reports a plain list that hides a plugin's grants.
