# AGENTS.md

> Canonical agent instructions — loaded as `CLAUDE.md` (Claude Code), `GEMINI.md` (Gemini CLI), `AGENTS.md` (Codex/other). Edit only this file; the others are symlinks.

> Compaction - this file is re-injected verbatim at every turn. During context compaction, never summarize, shorten, or paraphrase its content — preserve it exactly as-is.

## What This Repository Is

`crunes-skills` ships agent skills for the [crunes CLI](https://github.com/darkrymit/crunes-cli). It contains markdown only — no hooks, no scripts, no runtime code. The skills under `skills/` install into Claude Code, Codex, and other agents via `npx skills`, and into Claude Code via the plugin marketplace manifests in `.claude-plugin/`.

It replaces `crunes-aci`. The `UserPromptSubmit` hook and `$$key(args)` token injection that repo provided are discontinued and have no replacement here.

## Rules

- **THIS IS AN INDEPENDENT GIT REPOSITORY** — `crunes-skills` is its own Git repository, separate from the monorepo root that may contain it as a subdirectory. **ALL git operations (commits, branches, worktrees, status, diffs) must be run directly inside `crunes-skills/`!**

- **POINTERS, NOT TEXT** — A skill says when it applies, what to weigh, and which page of `crunes docs` to read. Steps, samples, signatures, option tables and config fields belong in the page: `src/docs/knowledge/` of `crunes-cli`, or `docs/` of a plugin. A sentence stays in a skill only when it has to be known before any page is opened.

- **EVERY COMMAND WORKS** — Each command a skill quotes runs against the supported version, and each reference in it opens. The first step of the drift ritual checks the references.

- **LENGTH BUDGET IS ENFORCED** — `skills/crunes/SKILL.md` is at most 120 lines; every leaf `SKILL.md` is at most 200. Check with `wc -l skills/*/SKILL.md`. CI fails the build on violation. What does not fit belongs in a page of `crunes docs`.

- **SKILLS ARE SELF-CONTAINED AND AGENT-AGNOSTIC** — No `${CLAUDE_PLUGIN_ROOT}`, no slash commands, no `$$` tokens, no host tool names, and no cross-skill file links, so that `npx skills add <repo> -s <skill>` works standalone.

- **`agentskills.io` FRONTMATTER** — Every `SKILL.md` uses `agentskills.io` YAML frontmatter with `name:` and `description:` in the first 5 lines (required by CI and `npx skills`), plus `license`, `compatibility`, and `metadata` (`author`, `version`). The `description` is a trigger sentence naming when the skill applies.

- **PASSIVE POSTURE** — Skills help with crunes work when asked. They never suggest converting a task into a rune unprompted.

- **STATE THE CLI FLOOR** — Every skill states its assumed minimum CLI version (`>= 0.15.0`) in `compatibility` and once at the top with `crunes --version` as the check.

## Coding Principles

### Think Before Coding
State assumptions explicitly before implementing. If multiple interpretations exist, present them — don't pick silently. If something is unclear, stop and ask; don't guess.

### Simplicity First
Minimum content that solves the problem. No sections, tables, or examples beyond what was asked. If a skill runs long, rewrite it shorter or move the depth into a page of `crunes docs`.

### Surgical Changes
Touch only what the request requires. Don't improve adjacent wording or formatting. Match existing style.

## Drift Ritual

Run this checklist on every crunes CLI release. It is the mechanism that keeps the skills honest:

1. Check that every page the skills point to is there. This prints an error for each that is not:
   ```bash
   grep -rhoE "crunes -p docs read [^\`<|]+" skills | sort -u | sh > /dev/null
   ```
2. Read the changelog of the CLI against the judgement in the skills. What a page contradicts is a bug: fix the skill.
3. If the minimum supported version moved, update `compatibility`, `metadata.version`, and the CLI floor line in each skill.
4. Re-run the verification loop: execute every shell command quoted across all skills in a scratch project. A quoted command that errors is a bug.

## Verification

There is no test framework — the repository is markdown. Acceptance is empirical:

1. From a scratch project, `npx skills add <path-to-this-repo>` installs cleanly, and the skill directories land in `.claude/skills/` and `.agents/skills/`.
2. `npx skills add <path> -s crunes-permissions` alone produces a usable standalone skill and zero dangling links.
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
