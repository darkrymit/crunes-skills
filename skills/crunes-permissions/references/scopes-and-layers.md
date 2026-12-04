# Scopes, Gates & Config Layers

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

## Batch Gate

`batch` sits beside `run` (not inside it). Patterns match the argument string after `<key>`, and `deny` wins:

```json
"release": {
  "run": ".crunes/runes/release.rune.js",
  "batch": { "allow": ["info*"], "deny": ["bump*"] }
}
```

## Config Merge Order & Plugin Overrides

1. `~/.crunes/config.json` (global; dropped when `CRUNES_NO_GLOBAL=1`)
2. `<project>/.crunes/config.json` (skipped along with `config.local.json` in rootless mode)
3. `<project>/.crunes/config.local.json` (uncommitted)

`plugins` is a boolean map (`"my-market@my-plugin": true`), so `crunes plugin disable <name>` writes `false` in project config without touching global. Project overrides for a plugin rune **must** use `marketplace@plugin:rune` (or a local alias `{ "plugin": "plugin:rune" }`) under `"runes"`. When an override specifies `permissions.allow`, it **replaces** the plugin's `allow` list entirely (restate baseline grants), while `deny` **concatenates**.
