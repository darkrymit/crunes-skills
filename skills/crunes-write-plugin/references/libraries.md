# Libraries: Functions for Runes

A library is a package that runes import as `@lib/<name>`. Verify commands with `crunes -p library --help`.

## `crunes.json`

```json
{
  "format": "1",
  "kind": "library",
  "main": "src/index.js",
  "native": "native/index.js",
  "types": "index.d.ts",
  "dependencies": { "some-driver": "1.2.3" }
}
```

- `main` runs in the rune's sandbox; its exports are what runes import. It may use its own files, `@utils` and its `dependencies`.
- `native` is optional. Leave it out unless the sandbox truly cannot do the job: without it, users have nothing to trust.
- `types` is the documentation `crunes -p docs library <name>` prints. Write it for a reader.
- Offer it under `"libraries"` in `marketplace.json`. The name there is the import name.
- A plugin or library that needs others lists them: `"libraries": ["db"]`.

## `native`: outside the sandbox, Node allowed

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

`main` reaches it with `import native from '@native'`, as `native.open(title)`.

- Every function needs a `permission` that starts with `<name>.` and has a value after the colon. Leave secrets out: it is shown in messages and configs.
- `$.handle(methods)` returns something that stays open. crunes calls its `close` when the rune forgets.
- `$.import(package)` finds what `dependencies` lists. A plain `import` may not. Pin exact versions: trust does not cover packages.
- Return only text, numbers, dates, `Uint8Array`, lists, plain objects, streams and handles. Turn a driver's own objects into plain ones first.
- Anything that takes a callback, such as a transaction, belongs in `main`: a function cannot leave the sandbox.
- Keep the native half in a folder of its own. Trust covers that whole folder, and writing into it ends the trust.

## Testing a rune that uses one

Mock it before importing the rune: `setupCrunesTest({ libraries: { notes: { notes: { open: async () => … } } } })`, then `await import('…')`.
