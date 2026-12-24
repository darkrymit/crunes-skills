---
name: crunes-write-plugin
description: Use when deciding between a local rune, template, or plugin, scaffolding a plugin with plugin create, authoring plugin.json or templates, handling script-plugin trust, or testing marketplace installs.
license: MIT
compatibility: Requires crunes >= 0.15.0
metadata:
  author: DarkRymit
  version: "0.15.0"
---

# Writing Plugins

Assumes `crunes >= 0.15.0` — check with `crunes --version`. Verify manifest/CLI commands with `crunes -p plugin --help`, `crunes -p marketplace --help`, and `crunes -p template --help`.

## Decision Flow

```dot
digraph WRITE_PLUGIN {
    SHOULD_PACKAGE; SCAFFOLD; AUTHOR; LOCAL_E2E;

    SHOULD_PACKAGE -> SCAFFOLD  [label="SHARED ACROSS REPOS"];
    SCAFFOLD       -> AUTHOR    [label="plugin create"];
    AUTHOR         -> LOCAL_E2E [label="NARROW GRANTS + DOCS"];
    LOCAL_E2E      -> AUTHOR    [label="DENIAL OR TRUST ISSUE"];
}
```

### SHOULD_PACKAGE
Pick the right distribution unit before creating a repo:
- **Local rune (`.crunes/runes/`):** Logic depends on this repo's layout, services, or conventions.
- **Template (`templates/<name>/`):** Each repo needs its own editable copy (e.g., project-specific workspace setup or custom scripts). Users instantiate it with `crunes -p template apply <tpl> --as <key>`.
- **Plugin:** Multiple repos run the exact same tool unchanged.

### SCAFFOLD
Never hand-build `.crunes-plugin/` from scratch — run `crunes -p -y plugin create <name> --description "..."` (add `--multi` for multi-rune layout). It generates `.crunes-plugin/plugin.json`, `.crunes-plugin/marketplace.json`, `src/`, `test/`, and `templates/`.

### AUTHOR
- **Least-privilege `plugin.json`:** Users review and consent to declared scopes at install time (and on updates when scopes expand). Requesting `fs.write:./**` makes careful users decline.
- **`@plugin/` access:** Plugin runes always hold read access to their own plugin root (`@plugin/...`); only external access (project files, shell, network, sqlite) needs grants.
- **Avoid script runes in plugins unless required:** Native scripts in a plugin stay blocked after install until each user runs `crunes plugin trust <plugin> [rune]` — and any change to the script, command, or schema invalidates trust. Document in `README.md` why an isolate couldn't be used.
- **Extension (rare):** Only when runes need something the sandbox cannot do and an npm package or script rune cannot give them, such as an open database connection. It adds functions to `@utils` and needs `crunes plugin trust <plugin>`. Read [references/extensions.md](references/extensions.md).
- **Manifest & templates:** Read [references/manifest-and-templates.md](references/manifest-and-templates.md) when editing `plugin.json`, authoring `templates/<name>/`, or documenting project overrides.

### LOCAL_E2E
Test from a local marketplace path in a scratch project before publishing; undeclared permissions surface here immediately (after local edits, refresh with `crunes -p marketplace update <name>` and `crunes -p plugin update <name>`):

```bash
crunes -p -y marketplace add ./<name>
crunes -p -y plugin install <name>@<name>
crunes -p list
crunes -p docs rune <name>:<key>
crunes -p run <name>:<key>
```

## Situations

[Premature-Plugin]:
- Trap: Building a plugin for logic that reads one repo's specific paths, `.env`, or services.
- Route: Keep it in `.crunes/runes/`, or ship a `template` if other repos only share the starting skeleton.
- Why: Rigid plugins force awkward `vars` overrides everywhere instead of clean local runes.

[Silent-Script-Block]:
- Trap: Shipping a native script rune in a plugin and assuming `plugin install` makes it runnable.
- Route: Prefer `.rune.js` isolates; if native is unavoidable, document `crunes plugin trust <plugin> [rune]` in the plugin `README.md`.
- Why: Crunes blocks untrusted plugin scripts by default and re-prompts on any edit.
