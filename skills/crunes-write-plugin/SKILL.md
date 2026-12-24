---
name: crunes-write-plugin
description: Use when deciding between a local rune, template, or plugin, scaffolding a plugin with plugin create, authoring crunes.json or templates, handling script-plugin trust, or testing marketplace installs.
license: MIT
compatibility: Requires crunes >= 0.15.0
metadata:
  author: DarkRymit
  version: "0.15.0"
---

# Writing Plugins

This skill says when a plugin is right and what to weigh. The steps come with the installed crunes. Assumes `crunes >= 0.15.0`, check with `crunes --version`.

## Which page

| You want to | Read |
|---|---|
| know whether it should be a plugin at all | `crunes -p docs read 'recipes/choose#where-it-belongs'` |
| write and try a plugin or template | `crunes -p docs read recipes/write-plugin` |
| write functions that several runes import | `crunes -p docs read recipes/write-library` |
| ship recipes and a specification with it | `crunes -p docs read reference/knowledge-pages` |
| set up a plugin's rune for one project | `crunes -p docs read reference/plugin-runes recipes/change-config` |
| write the runes in it | the skill **`crunes-write-rune`** |

## Judgement

- **Not too early.** Logic that reads one project's paths or services belongs in that project. When others only want the same beginning, ship a template.
- **Ask for little.** Users read the permissions before they accept them, and `fs.write:./**` makes careful people decline.
- **Avoid script runes in a plugin.** They stay blocked until each user has read and trusted them, and every change ends that trust. When one is needed, the README says why.
- **Help and knowledge are two things.** Help comes from `args`. What goes beyond it, how to do something well and what goes wrong, belongs in `docs/`, where users find it with `crunes docs`.
- Try it from a local marketplace before publishing. Missing permissions only show there.
