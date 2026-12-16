# Getting started

```sh
npm install @sebesjoberg/logkit
```

## One file for the setup

```ts
// log.ts
import { createLogger, getConsoleSink, getHttpSink } from "@sebesjoberg/logkit";

export const logger = createLogger({
  category: "app",
  sinks: [
    { sink: getConsoleSink(), minLevel: "debug" },
    { sink: getHttpSink({ url: "/api/logs" }), minLevel: "warn" },
  ],
});
```

| Option     | Default   | Meaning                                                        |
| ---------- | --------- | -------------------------------------------------------------- |
| `sinks`    | required  | Each entry is a sink, or `{ sink, minLevel?, categories? }`.   |
| `category` | none      | Category of the root logger: a string or an array of segments. |
| `minLevel` | `"debug"` | Minimum level for sinks that set none.                         |

A sink entry's `categories` is a list of category prefixes, each a string or an array of segments. The prefix
`["app", "orders"]` passes records from `app.orders` and everything below it.

Each logger owns its sinks. There is no global state, and the levels are exactly what you pass here.

## Logging

```ts
import { logger } from "./log";

const log = logger.child("orders");

log.debug("Cache miss for {Key}", { Key: "orders:open" });
log.info("Loaded {Count} orders", { Count: 25 });
log.warn("Order {OrderId} is {MinutesLate} minutes late", { OrderId: 1042, MinutesLate: 17 });

try {
  await saveOrder(order);
} catch (error) {
  log.error("Could not save order {OrderId}", error, { OrderId: order.id });
}
```

- The methods are `debug`, `info`, `warn` and `error`, as on `console`. `log` is the same as `info`.
- The levels, lowest first, are `debug`, `info`, `warn` and `error`. `logLevels` is that list and
  `isLogLevel(value)` tells whether a value is one of them.
- The template is a constant string. `{Name}` is filled from the property of that name; a placeholder without a
  property stays as written. Keep values out of the template, so every record from one call site has the same
  template and the values stay searchable fields.
- `error(template, caught, properties?)` stores what was thrown as the property `error`. A plain object as the
  second argument is read as properties.
- `child(name)` returns a logger for a subcategory that writes to the same sinks. The name is a string or an
  array of segments.
- Logging never throws. A value that cannot be rendered becomes a marker, and a sink that throws is contained.

A sink receives each record as a `LogRecord`: `timestamp` (milliseconds since the Unix epoch), `level`, `category`
(an array of segments), `template`, `message` (the template with its placeholders filled) and `properties`.

## Flush and dispose

Only the root logger has these.

```ts
import { logger } from "./log";

await logger.flush(); // sends what the sinks still hold; never rejects
logger.dispose(); // releases the sinks' timers and listeners; the logger is silent afterwards
```

On a server, `await logger.flush()` before the process exits. In a browser the network sinks send what is queued
when the page is hidden.

## Unhandled errors

logkit registers no global error handlers. Register them in your own code and decide there what is worth logging.

In a browser:

```ts
import { logger } from "./log";

const log = logger.child("unhandled");

window.addEventListener("error", (event) => {
  log.error("Unhandled error: {Message}", event.error, { Message: event.message, Source: event.filename });
});
window.addEventListener("unhandledrejection", (event) => {
  log.error("Unhandled rejection: {Reason}", event.reason, { Reason: String(event.reason) });
});
```

In Node:

```ts
import { logger } from "./log";

const log = logger.child("unhandled");

process.on("unhandledRejection", (reason) => {
  log.error("Unhandled rejection: {Reason}", reason, { Reason: String(reason) });
});
```

With this listener registered, Node does not exit on an unhandled rejection. To keep that behaviour, flush and
exit in the listener.

## Types

`LoggerOptions`, `SinkConfig`, `Category`, `Logger`, `RootLogger`, `LogLevel` and `LogRecord` are exported from
`@sebesjoberg/logkit`.
