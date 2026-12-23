---
name: crunes-permissions
description: Use when a rune hits a permission denial, when scoping allow/deny lists, when debugging shell.run with shell explain, or when managing global/rootless and plugin override blast radius.
license: MIT
compatibility: Requires crunes >= 0.15.0
metadata:
  author: DarkRymit
  version: "0.15.0"
---

# Rune Permissions

Assumes `crunes >= 0.15.0` — check with `crunes --version`. Isolate runes have zero ambient access; every capability is an explicit scope in config.

## Decision Flow

```dot
digraph PERMISSIONS {
    DIAGNOSE; CHECK_SHELL; SCOPE_GRANT; CHECK_LAYER; VERIFY;

    DIAGNOSE    -> CHECK_SHELL [label="shell.run DENIAL"];
    DIAGNOSE    -> SCOPE_GRANT [label="EXACT SCOPE PRINTED"];
    CHECK_SHELL -> SCOPE_GRANT [label="STAGE / REDIRECT SPLIT"];
    SCOPE_GRANT -> CHECK_LAYER [label="GLOBAL OR PLUGIN?"];
    CHECK_LAYER -> VERIFY      [label="CONFIG UPDATED"];
}
```

### DIAGNOSE
Read the denial verbatim: `'fs.glob:*.md' is not permitted.` The denial prints the exact `crunes config allow ...` command that grants it; with `--format json` it is the `hint` of a `PERMISSION_DENIED` error. Decide whether the rune should have that power, then run that command rather than guessing a broader wildcard (`fs.read:./**` does *not* satisfy `fs.glob:*.md`; project `@project/` or `./relative` imports also require `fs.read`). Verify what a `@utils` call requires with `crunes -p docs utils <ns>`.

### CHECK_SHELL
Before widening a `shell.run` grant, inspect how crunes parses the command:

```bash
crunes -p shell explain "git log --oneline | head -3 > out.txt"
```

Every pipeline stage needs its own `shell.run` grant, and redirect targets need `fs.write`, not `shell.run`. Verify with `crunes -p shell --help`.

### SCOPE_GRANT
Follow least privilege and block boundaries:
- **Prefer narrow scopes + `deny`:** `deny` is checked before `allow`. Even if using `"allow": ["*"]`, pair it with `"deny": ["fs.write:.env*"]` to protect secrets.
- **Separate blocks:** `"repl"` does not inherit from `"run"` — duplicate shared scopes in `"repl"` if the rune has a REPL.
- **Script runes:** Config refuses `permissions` blocks on non-`.rune.js` runes because they run natively with full OS access.

### CHECK_LAYER
Scope power to the narrowest config layer:
- **Global (`~/.crunes/config.json`) & Rootless:** A global grant applies in **every directory** the rune is invoked from (and `fs`/`@project/` resolve against current cwd). Never grant broad `fs.write` or `shell.run` globally; move repo-specific power to `.crunes/config.json` (or `.crunes/config.local.json` for uncommitted personal overrides).
- **CI:** Set `CRUNES_NO_GLOBAL=1` so developer global configs cannot alter CI runs.
- **Plugin overrides & multi-part `::` scopes:** Read [references/scopes-and-layers.md](references/scopes-and-layers.md) when writing `http.fetch`/`sqlite` scopes, `allow+`/`deny+` lists, or `marketplace@plugin:rune` overrides.

### VERIFY
Confirm config validity and re-test the failing invocation:

```bash
crunes -p doctor
crunes -p run <key>
```

## Situations

[Bare-Plugin-Override]:
- Trap: Keying a project override as `"my-plugin:deploy"` instead of `"my-market@my-plugin:deploy"`.
- Route: Always include the `marketplace@` prefix in `.crunes/config.json` `runes` overrides.
- Why: A bare plugin key makes the entire project config unreadable.

[Wildcard-Reflex]:
- Trap: Responding to `'fs.glob:*.md' is not permitted` by granting `"fs.read:**"` or `"*"`.
- Route: Grant the exact denied scope with the printed command first, or check `crunes -p docs utils <ns>` for the exact action name.
- Why: `glob`, `read`, and `write` are distinct actions; broad wildcards hide accidental blast radius.
