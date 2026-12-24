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

This skill says when to stop and what to weigh. The steps and rules come with the installed crunes. Assumes `crunes >= 0.15.0`, check with `crunes --version`.

## A rune was denied something

```bash
crunes -p docs read recipes/blocked
```

It shows the latest refusals in this folder, the config files that count here, and how to allow just what is missing. The refusal itself prints the exact command.

## Which page

| You want to | Read |
|---|---|
| handle a refusal | `crunes -p docs read recipes/blocked` |
| write a rule, or see what its parts mean | `crunes -p docs read reference/permissions` |
| know what a function needs | `crunes -p docs read fs.glob http.fetch` |
| see how crunes takes a shell command apart | `crunes -p shell explain "<command>"` |
| know which config file wins | `crunes -p docs read 'reference/config#config-layers'` |

## Judgement

- **The printed command is an offer, not an order.** Ask first whether this rune should have that power. When it is the user's project and the rule is wider than what was refused, ask them.
- **Do not widen to make an error go away.** `fs.read:**` or `*` removes the protection for everything the rune will ever do, and `glob`, `read` and `write` stay different permissions anyway.
- **A global permission counts in every folder.** Keep `fs.write` and `shell.run` in the project's config, or in `config.local.json` when only one person needs them.
- **Guard secrets with `deny`**, such as `fs.write:.env*`. It wins over every `allow`.
- **A rune of a plugin is written with its full name**, `marketplace@plugin:rune`. The short one makes the whole config unreadable.
