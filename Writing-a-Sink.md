# Writing a sink

A sink is a function that takes a record. Pass one straight to `createLogger`:

```ts
import { createLogger, type Sink } from "@sebesjoberg/logkit";

const toastSink: Sink = (record) => showToast(record.message);

export const logger = createLogger({
  sinks: [{ sink: toastSink, minLevel: "error" }],
});
```

A sink may throw: the logger contains it and the other sinks still get the record. A record a sink logs while
it handles one is not handed back to that sink.

## Lifecycle

If the sink holds records or resources, give the function a `flush` and a `dispose`. The root logger's `flush()`
and `dispose()` call the ones that are there.

```ts
import type { FlushableSink, LogRecord } from "@sebesjoberg/logkit";

const pending: LogRecord[] = [];

export const storeSink: FlushableSink = Object.assign((record: LogRecord) => void pending.push(record), {
  flush: async () => {
    await saveRecords(pending.splice(0));
  },
  dispose: () => {
    pending.length = 0;
  },
});
```

## A batched sink

`createBatchingSink` is what the HTTP and OTLP sinks are made with. You say how a record is mapped, how a batch
becomes a body and how a body is sent. It supplies the capped queue, batching by size and interval, retries with
backoff, and sending what is queued when a page is hidden.

```ts
import { createBatchingSink, toWireRecord, type WireRecord } from "@sebesjoberg/logkit";

export const vendorSink = createBatchingSink<WireRecord>({
  map: (record) => toWireRecord(record),
  serialize: (records, dropped) => JSON.stringify({ app: "shop-web", dropped, records }),
  send: async (body) => {
    const response = await fetch("https://logs.vendor.example/v1/ingest", {
      method: "POST",
      headers: { "Content-Type": "application/json", "X-Api-Key": vendorKey },
      body,
      keepalive: true,
    });
    if (response.ok) return "ok";
    return response.status >= 500 ? "retry" : "drop";
  },
});
```

| Option           | Meaning                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| `map`            | `(record) => T`, the item that is queued. A record it throws on is skipped.                          |
| `serialize`      | `(items, dropped) => string`, one body. `dropped` counts records discarded since the previous one.   |
| `send`           | `(body) => Promise<"ok" \| "retry" \| "drop">`. A rejection counts as `"retry"`.                     |
| `sendOnPageHide` | `(body) => void`, fire-and-forget delivery when a page is hidden. Default: `send`.                   |
| batching options | `maxBatchSize`, `flushIntervalMs`, `maxQueueSize`, `maxPayloadBytes`, `maxAttempts`, `retry*DelayMs` |

`toWireRecord(record)` converts a record to plain JSON data, and `toJsonSafe(value)` does the same for one value:
an `Error` becomes `{ name, message, stack?, cause? }`, cycles become `"[Circular]"` and long strings are cut.
Both take the `limits` of the HTTP sink as a second argument; see [[Sinks]].

The sink that `createBatchingSink` returns has `flush()` and `dispose()`, as the built-in network sinks do.

## Types

`Sink`, `FlushableSink`, `LogRecord`, `BatchingSink`, `BatchingSinkConfig`, `BatchOptions`, `SendOutcome`,
`SerializeLimits`, `WireRecord`, `JsonValue` and `JsonObject` are exported from `@sebesjoberg/logkit`.
