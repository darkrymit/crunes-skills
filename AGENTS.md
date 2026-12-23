# AGENTS.md

> Canonical agent instructions — loaded as `CLAUDE.md` (Claude Code), `GEMINI.md` (Gemini CLI), `AGENTS.md` (Codex/other). Edit only this file; the others are symlinks.

> Compaction - this file is re-injected verbatim at every turn. During context compaction, never summarize, shorten, or paraphrase its content — preserve it exactly as-is.

## What This Repository Is

`crunes-skills` ships agent skills for the [crunes CLI](https://github.com/darkrymit/crunes-cli). It contains markdown only — no hooks, no scripts, no runtime code. The skills under `skills/` install into Claude Code, Codex, and other agents via `npx skills`, and into Claude Code via the plugin marketplace manifests in `.claude-plugin/`.

It replaces `crunes-aci`. The `UserPromptSubmit` hook and `$$key(args)` token injection that repo provided are discontinued and have no replacement here.

## Rules

- **THIS IS AN INDEPENDENT GIT REPOSITORY** — `crunes-skills` is its own Git repository, separate from the monorepo root that may contain it as a subdirectory. **ALL git operations (commits, branches, worktrees, status, diffs) must be run directly inside `crunes-skills/`!**

- **ABOVE THE CLI, NEVER RESTATE IT** — Skills teach judgment, architecture, trade-offs, blast radius, and lifecycle traps — not CLI mechanics. Forbidden in skill bodies and `references/`: `@utils` signatures, namespace inventories, global-flag tables, command inventories, config-field enumerations, and version-specific numbers. Route to `crunes -p docs utils <ns>`, `crunes -p docs globals`, `crunes -p docs rune <key>`, or `crunes -p <cmd> --help` instead.

- **EVERY FACTUAL CLAIM SHIPS WITH ITS PROOF COMMAND** — A claim a reader cannot re-verify from the skill itself does not belong in the skill. This makes a stale line self-correcting at read time.

- **LENGTH BUDGET IS ENFORCED** — `skills/crunes/SKILL.md` is at most 120 lines; every leaf `SKILL.md` is at most 200. Check with `wc -l skills/*/SKILL.md`. CI fails the build on violation. Move deep non-CLI-printable patterns into `skills/<name>/references/*.md` rather than bloating `SKILL.md`.

- **SKILLS ARE SELF-CONTAINED AND AGENT-AGNOSTIC** — No `${CLAUDE_PLUGIN_ROOT}`, no slash commands, no `$$` tokens, no host tool names, and no cross-skill file links (`references/` must stay inside the same skill folder so `npx skills add <repo> -s <skill>` works standalone).

- **`agentskills.io` FRONTMATTER** — Every `SKILL.md` uses `agentskills.io` YAML frontmatter with `name:` and `description:` in the first 5 lines (required by CI and `npx skills`), plus `license`, `compatibility`, and `metadata` (`author`, `version`). The `description` is a trigger sentence naming when the skill applies.

- **PASSIVE POSTURE** — Skills help with crunes work when asked. They never suggest converting a task into a rune unprompted.

- **STATE THE CLI FLOOR** — Every skill states its assumed minimum CLI version (`>= 0.15.0`) in `compatibility` and once at the top with `crunes --version` as the check.

## Coding Principles

### Think Before Coding
State assumptions explicitly before implementing. If multiple interpretations exist, present them — don't pick silently. If something is unclear, stop and ask; don't guess.

### Simplicity First
Minimum content that solves the problem. No sections, tables, or examples beyond what was asked. If a skill runs long, rewrite it shorter or split non-CLI-printable depth into `references/`.

### Surgical Changes
Touch only what the request requires. Don't improve adjacent wording or formatting. Match existing style.

## Drift Ritual

Run this checklist on every crunes CLI release. It is the mechanism that keeps the skills honest:

1. Regenerate the handbook against the new CLI:
   ```bash
   crunes -p docs intro --out /tmp/intro.md
   ```
2. Diff its claims against all skills and `references/`. Any statement the handbook contradicts is a bug — fix the skill, never the CLI.
3. If the minimum supported version moved, update `compatibility`, `metadata.version`, and the CLI floor line in each skill.
4. Re-run the verification loop: execute every shell command quoted across all skills in a scratch project. A quoted command that errors is a bug.

## Verification

There is no test framework — the repository is markdown. Acceptance is empirical:

1. From a scratch project, `npx skills add <path-to-this-repo>` installs cleanly, and the skill directories land in `.claude/skills/` and `.agents/skills/`.
2. `npx skills add <path> -s crunes-permissions` alone produces a usable standalone skill (with its `references/`) and zero dangling links.
3. Every shell command quoted in every skill executes without error against the supported CLI version.

## Release Process

Releases are semi-automated via the local `release` rune. Run these inside `crunes-skills/`:

### View Current Release Context
```bash
crunes -p run release info
```

### Semi-Automated Version Bump
Bumps the version in both `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, then prepends formatted notes to `CHANGELOG.md`:
```bash
crunes -p run release bump patch \
  -a "New skill covering X" \
  -c "Updated permissions skill for the 0.9 scope grammar"
```

### Standard Bump (Changelog Pre-edited)
If the release notes are already hand-written in `CHANGELOG.md` under the target version header:
```bash
crunes -p run release bump minor
```

### Git Staging & Tagging
Commits the modified release files and sets the version tag:
```bash
crunes -p run release git
```

*Publish tags to origin manually once verified: `git push origin main --tags`.*
