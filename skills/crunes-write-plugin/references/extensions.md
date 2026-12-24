# Extensions: Functions for `@utils`

A plugin may have one extension. A rune then writes `import { notes } from '@utils'`.

## `plugin.json`

```json
{
  "format": "1",
  "runes": {},
  "dependencies": { "some-driver": "1.2.3" },
  "extension": {
    "name": "notes",
    "description": "Notebooks on a server",
    "host": "extension/host.js",
    "sandbox": "extension/sandbox.js",
    "functions": { "open": "open(title): a notebook with add(line)" }
  }
}
```

- `name`: letters and digits, starting with a small letter; not a name `@utils` already has.
- `functions`: exactly the functions a rune gets. Each text starts with `<name>(` and is what `crunes docs utils <name>` prints.
- `sandbox` is optional. Pin `dependencies` to exact versions.

## `host`: outside the sandbox, Node allowed

```js
export default $ => ({
  open: {
    permission: title => `notes.open:${title}`,
    run: async title => {
      const { default: driver } = await $.import('some-driver')
      const book = await driver.open(title, { signal: $.signal })
      return $.handle({ add: line => book.add(line), close: () => book.end() })
    },
  },
})
```

- Every function needs a `permission` that starts with `<name>.` and has a value after the colon. Leave secrets out: it is shown in messages and configs.
- `$.handle(methods)` returns something that stays open. crunes calls its `close` when the rune forgets.
- `$.import(package)` finds what `dependencies` lists. A plain `import` may not.
- Return only text, numbers, dates, `Uint8Array`, lists, plain objects, streams and handles. Turn a driver's own objects into plain ones first.

## `sandbox`: web standards only, one file without imports

```js
export default ({ open }) => ({
  open: async title => Object.assign(await open(title), { /* what calls the rune's own functions */ }),
})
```

Use it for anything that takes a callback, such as a transaction: a function cannot leave the sandbox.

## Trust

`crunes plugin trust <plugin>` shows `host` and pins its content; a change needs trusting again. Files it imports are not covered, so keep it in one file. Say in `README.md` why the plugin needs Node.
