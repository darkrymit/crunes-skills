# Plugin Manifests, Templates & Project Overrides

<!-- Verify plugin and template CLI flags with `crunes -p plugin --help` and `crunes -p template --help`. -->

## `crunes.json` (`"kind": "plugin"`)

```json
{
  "format": "1",
  "kind": "plugin",
  "runes": {
    "example": {
      "name": "Example Rune",
      "description": "What this rune does",
      "run": {
        "command": "src/index.rune.js",
        "permissions": { "allow": [], "deny": [] }
      }
    }
  },
  "templates": {
    "example-template": {
      "name": "Example Template",
      "description": "What this template scaffolds"
    }
  }
}
```

- A rune has REPL mode only if `"repl"` is declared beside `"run"`, and `"repl"` does not inherit `"run"` permissions.
- Nothing is auto-discovered by filename: every rune must be declared in `"runes"`, and `.rune.js` is what runs it in `isolated-vm`.

## Templates (`templates/<name>/`)

- `crunes -p template list` lists project and plugin templates; `crunes -p template apply <template> --as <key>` copies `{src,test}/` into the target project and registers it.
- Applying a script-based template prints the script and requires `-y` (`crunes -p -y ...`) after review.

## Project-Side Overrides

Projects can pass `vars` or grant extra permissions to an installed plugin rune under `"runes"` using the mandatory `marketplace@plugin:rune` key (never bare `plugin:rune`).
