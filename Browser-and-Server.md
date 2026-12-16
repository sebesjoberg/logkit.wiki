# Browser and server

The same entry point runs in a browser and on a server runtime: Node 20 or later, Deno, Bun and workers. Nothing
browser-specific is touched unless it exists, and no polyfill is needed.

| Behaviour                       | Browser                                 | Server                                                |
| ------------------------------- | --------------------------------------- | ----------------------------------------------------- |
| Logger and memory sink          | yes                                     | yes                                                   |
| Console sink                    | `[category] message` and the properties | the same, after the time and the level                |
| HTTP, OTLP and batching sinks   | yes                                     | yes, with the global `fetch`                          |
| Sending the queue on page leave | `sendBeacon` or a keepalive `fetch`     | none: `await logger.flush()` before the process exits |
| Flush interval timer            | a normal timer                          | unreferenced where timers have `unref`, as in Node    |
| `createTracedFetch` by default  | `traceparent` on same-origin requests   | on no request, until `propagateTo` says which         |
| `@sebesjoberg/logkit/server`    | not meant for it                        | yes                                                   |
| Unhandled errors                | not registered; see [[Getting Started]] | not registered; see [[Getting Started]]               |

An unreferenced timer does not keep the process alive. A batch that is waiting to be retried does, until its
retries are used up.

"Browser" means a page. A web worker has no `document`, so the console sink and the page-leave row behave as on
a server there.

## On a server

```ts
import { createLogger, getConsoleSink, getHttpSink } from "@sebesjoberg/logkit";

export const logger = createLogger({
  category: "worker",
  sinks: [getConsoleSink(), { sink: getHttpSink({ url: "https://logs.example/api/logs" }), minLevel: "warn" }],
});

logger.info("Started with {Workers} workers", { Workers: 4 });

await logger.flush();
```

The types need either the DOM library or `@types/node` in your project, for `fetch`.
