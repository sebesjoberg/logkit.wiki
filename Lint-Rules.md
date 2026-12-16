# Lint rules

`@sebesjoberg/logkit/lint` is a plugin for ESLint and oxlint that checks the message templates of logging calls.

## constant-template

The template must be a constant string, so every record from one call site has the same template.

```ts
import { logger as log } from "./log";

log.info(`Saved order ${order.id}`); // reported
log.info("Saved order {OrderId}", { OrderId: order.id });
```

A string literal, a template literal without `${}`, a `+` of those, and a `const` in the same file initialised
with one are constant. For a template literal that is the only argument and whose values are names, editors offer
a rewrite as a suggestion. The placeholder takes the last part of the name: `${order.id}` becomes `{Id}` with
`{ Id: order.id }`.

## placeholders-have-properties

Every placeholder needs a property of exactly that name, and a name may appear once.

```ts
import { logger as log } from "./log";

log.warn("Order {OrderId} is late", { orderId: 7 }); // reported: no property "OrderId"
log.warn("Order {OrderId} is late", { OrderId: 7 });
```

Only an object literal without spread is judged; extra keys are fine. In `error(template, caught, properties)`
the third argument holds the properties and `{error}` is always available. A two-argument `error` call is judged
only when the second argument is an object literal, because a variable there may be the caught value.

## placeholder-casing

Placeholder names follow one convention: `"PascalCase"` (default) or `"camelCase"`. The fix renames the
placeholder and the matching key together. `{error}` in an `error` call is exempt.

```ts
import { logger as log } from "./log";

log.info("Loaded {count} orders", { count: 3 }); // reported, fixed by --fix
log.info("Loaded {Count} orders", { Count: 3 });
```

## Which calls are checked

No type information is used. A call is checked when its method is `log`, `debug`, `info`, `warn` or `error` and
the object is named `log` or `logger` or ends in `Log` or `Logger`. `this.log`, `ctx.logger` and
`logger.child("x")` count; `console` never does. `loggerNames` (a list of names, or the source of a regular
expression) replaces that pattern, and `placeholderCasing` sets the casing. Both can be given in a rule's options
object, as in `["error", { "loggerNames": ["audit"] }]`, or once under `settings.logkit`. `placeholder-casing`
also takes the casing alone, as in the oxlint example below.

## ESLint

```js
// eslint.config.js
import logkit from "@sebesjoberg/logkit/lint";

export default [logkit.configs.recommended];
```

`configs.recommended` registers the plugin as `logkit` and sets the three rules to `"error"`. The module also
exports `rules`, `meta`, `plugin` (the same object as the default export) and the types `SharedOptions` and
`PlaceholderCasing`.

## oxlint

oxlint loads the plugin through its JS plugin support, which is in alpha.

```json
{
  "jsPlugins": ["@sebesjoberg/logkit/lint"],
  "rules": {
    "logkit/constant-template": "error",
    "logkit/placeholders-have-properties": "error",
    "logkit/placeholder-casing": ["error", "PascalCase"]
  },
  "settings": {
    "logkit": { "loggerNames": ["log", "logger", "audit"] }
  }
}
```
