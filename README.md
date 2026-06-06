# ztex

A tiny templating engine with **commands** (`/name`), **macros** (`@name(args)`), and **resolvers** (`@name: content`). Async-friendly, middleware-aware, recursion-safe.

- **Source:** `ztex.js`
- **Global:** `window.ztex`
- **Pairs with:** any text source; often fed by `zinc`/`zcomponents` content or `zixi` responses

## Install

```html
<script src="ztex.js"></script>
```

## Quick start

```js
const t = ztex.create();

t.command('greet', (args) => `Hello, ${args}!`);
t.macro('upper', (s) => s.toUpperCase());
t.resolve('box', (content) => `[ ${content} ]`);

await t.process('/greet Ada  @upper(hello)  @box: nested @upper(text) ');
"Hello, Ada!  HELLO  [ nested TEXT ]"
```

## Syntax

| Syntax | Type | Evaluated by |
|---|---|---|
| `/name args` (at start of line) | command | registered `command` handlers |
| `@name` | macro | registered `macro` handlers |
| `@name(args)` | macro with args | same |
| `@name: content` | resolver | registered `resolve` handlers; content extends until the next `@` or line-start `/` |

Escape `\\`, `\@`, and `\/` with a backslash. Escape `\\`, `\@`, `\:` inside resolver content.

Built-in commands: `/set key value` and `/get key` for variable storage.

## API

```js
const t = ztex.create({ maxDepth: 100 });

t.command(name, fn)      // register a command
t.resolve(name, fn)      // register a resolver
t.macro(name, value)     // value may be a string or (args, ctx) => string|Promise
t.use(async (input, ctx) => transformedInput)  // middleware
t.set(key, value)        // variable
t.get(key)               // read variable

await t.process(input, ctx)        // main entry
t.tag`/greet ${name}`               // tagged-template shortcut
```

`ctx` passed to handlers contains:

```ts
{
  vars:      { [key]: value },       // variables set with /set or t.set
  depth:     number,                  // current recursion depth
  process:   (input, childCtx?) => Promise<string>,   // nested t.process
}
```

Command/macro results are re-tokenized and evaluated, so output can contain more templates (bounded by `maxDepth`, default 100).

## Errors

Failures are swallowed into the output: `[name error: message]` for macros/resolvers, `[/name error: ...]` for commands, `[middleware error: ...]` for middleware, `[ztex error: ...]` for the global catch.

## Bulk registration

```js
t.commands({ alpha: fn1, beta: fn2 });
t.resolvers({ box: fnBox });
t.macros({ upper: 'UP', wrap: (s) => `[${s}]` });
```
