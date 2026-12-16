# Sinks

| Sink                       | Import from                | What it does                                                 |
| -------------------------- | -------------------------- | ------------------------------------------------------------ |
| `getConsoleSink()`         | `@sebesjoberg/logkit`      | Writes to `console.debug`, `info`, `warn` or `error`.        |
| `getHttpSink(options)`     | `@sebesjoberg/logkit`      | Posts batches as JSON to your own backend.                   |
| `getOtlpHttpSink(options)` | `@sebesjoberg/logkit/otlp` | Posts batches as OTLP/HTTP JSON to a collector.              |
| `getMemorySink(options?)`  | `@sebesjoberg/logkit`      | Keeps the latest records, for tests and for an in-page view. |

To write your own, see [[Writing a Sink]].

## Console

Prints `[category] message` and the properties as an object. Outside a browser the line starts with the time
and the level.

## HTTP

```ts
import { getHttpSink } from "@sebesjoberg/logkit";

const sink = getHttpSink({
  url: "/api/logs",
  headers: () => ({ "X-CSRF-Token": readCsrfToken() }),
  context: () => ({ release: "1.4.0" }),
});
```

| Option             | Default     | Meaning                                                                                                     |
| ------------------ | ----------- | ----------------------------------------------------------------------------------------------------------- |
| `url`              | required    | Where batches are posted.                                                                                   |
| `headers`          | none        | `() => Record<string, string>`, called for every request.                                                   |
| `context`          | none        | `() => Record<string, unknown>`, fields sent once per batch.                                                |
| `maxBatchSize`     | 20          | Records per request. A full batch is sent at once.                                                          |
| `flushIntervalMs`  | 5000        | How long a record waits for more records.                                                                   |
| `maxQueueSize`     | 200         | Records held in memory. When full, the oldest is discarded and counted.                                     |
| `maxPayloadBytes`  | 60000       | Largest request body in bytes. Larger batches are split; a record too large alone is discarded and counted. |
| `maxAttempts`      | 3           | Tries per batch. After the last one the batch is discarded and counted.                                     |
| `retryBaseDelayMs` | 1000        | Wait before the second try. Doubles per try, with jitter.                                                   |
| `retryMaxDelayMs`  | 30000       | Longest wait between tries.                                                                                 |
| `limits`           | 8000, 6, 50 | `{ maxStringLength, maxDepth, maxEntries }`, applied to record properties.                                  |
| `fetch`            | global      | Replaces `fetch`, for tests.                                                                                |

- Requests are `POST` with `Content-Type: application/json` and `keepalive: true`.
- A network error or a 408, 429 or 5xx answer is retried. Any other answer that is not 2xx discards the batch at
  once.
- When a page is hidden or unloaded the queue is sent with `navigator.sendBeacon` as `text/plain`. If the browser
  refuses the beacon, or `headers` is set, a keepalive `fetch` is used.
- The sink never throws into your code and never logs. Give it the plain `fetch`, not a traced one.
- `sink.flush()` sends what is queued and never rejects. `sink.dispose()` stops the timers and page listeners and
  discards what is queued. The root logger's `flush()` and `dispose()` call them.

The body is described in [[Backend Endpoint]].

## OTLP

```ts
import { getOtlpHttpSink } from "@sebesjoberg/logkit/otlp";

const sink = getOtlpHttpSink({
  url: "https://collector.example/v1/logs",
  resource: { "service.name": "shop-web" },
  context: () => ({ release: "1.4.0" }),
});
```

Takes the options of the HTTP sink, with two differences: `resource` (resource attributes, required), and
`context` returns strings, numbers and booleans, which are added to every record of a batch as attributes.

- Each category becomes a scope, the message the body, the properties typed attributes and the template the
  attribute `log.record.template`.
- Records the sink discarded are reported as one extra `warn` record in the category `logkit`.
- The beacon sent when a page is hidden is `application/json`.
- From a browser the collector must allow the page's origin. Sending through your own backend avoids that; see
  [[Backend Endpoint]].

`toOtlpLogs(records, resource, options?)`, from the same entry point, maps wire records to the OTLP request body
without sending it. Its options are `propertyPrefix` (a prefix for the attributes that come from properties) and
`attributes` (set on every record, after its properties).

## Memory

```ts
import { createLogger, getMemorySink } from "@sebesjoberg/logkit";

const sink = getMemorySink({ maxRecords: 50 });
const logger = createLogger({ sinks: [sink] });

logger.info("Saved order {OrderId}", { OrderId: 7 });

const messages = sink.records.map((record) => record.message); // ["Saved order 7"]
sink.clear();
```

`maxRecords` defaults to 100. When one more record arrives, the oldest is discarded. `records` lists them oldest
first.

## Types

`HttpSinkOptions`, `MemorySink`, `MemorySinkOptions`, `BatchingSink`, `BatchOptions`, `TransportOptions` and
`SerializeLimits` are exported from `@sebesjoberg/logkit`. `OtlpHttpSinkOptions`, `OtlpMappingOptions`,
`OtlpAttributeValue` and the request types (`OtlpLogsRequest`, `OtlpScopeLogs`, `OtlpLogRecord`, `OtlpKeyValue`,
`OtlpAnyValue`) are exported from `@sebesjoberg/logkit/otlp`.
