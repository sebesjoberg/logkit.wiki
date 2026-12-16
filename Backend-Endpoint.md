# Backend endpoint

`getHttpSink` posts this JSON:

```json
{
  "context": { "release": "1.4.0" },
  "dropped": 0,
  "records": [
    {
      "timestamp": 1765872000000,
      "level": "warn",
      "category": ["app", "orders"],
      "template": "Order {OrderId} is {MinutesLate} minutes late",
      "message": "Order 1042 is 17 minutes late",
      "properties": { "OrderId": 1042, "MinutesLate": 17 },
      "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
      "spanId": "00f067aa0ba902b7"
    }
  ]
}
```

`timestamp` is milliseconds since the Unix epoch on the sender's clock, `level` is `debug`, `info`, `warn` or
`error`, and `dropped` counts records the sender discarded since the previous batch.

## Rules for the endpoint

Everything in a batch comes from a browser you do not control.

1. Authenticate the request like the rest of your API, with the same CSRF protection, and rate-limit it.
2. Cap the body size before reading it. The sink stays under 60 KB per request.
3. Accept `text/plain` as well as `application/json` and parse both as JSON: beacons sent on page unload are
   `text/plain`.
4. Validate with `parseLogBatch` and answer 400 on failure. The sink retries 408 and 429 and no other 4xx
   answer.
5. Take user, tenant and receive time from the session, never from the body, and keep client fields apart from
   them.
6. Do not use client fields as metric labels or index keys, except `level`.
7. Answer 204, then forward to your log store.

## In Node

```ts
import type { IncomingMessage, ServerResponse } from "node:http";
import { batchToOtlpLogs, parseLogBatch } from "@sebesjoberg/logkit/server";

export async function handleLogs(request: IncomingMessage, response: ServerResponse): Promise<void> {
  const session = await authenticate(request);
  const body = await readBody(request, 256 * 1024);
  if (body === undefined) return send(response, 413);

  const result = parseLogBatch(body, { maxRecords: 50 });
  if (!result.ok) return send(response, 400, result.error);
  send(response, 204);

  await fetch(`${collectorUrl}/v1/logs`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(
      batchToOtlpLogs(result.batch, {
        resource: { "service.name": "shop-web" },
        attributes: { tenant: session.tenant, "user.id": session.userId },
      }),
    ),
  });
}
```

`authenticate`, `readBody`, `send` and `collectorUrl` are your own. A complete relay is in
[logkit-demo](https://github.com/sebesjoberg/logkit-demo/blob/main/relay/server.ts).

`parseLogBatch(body, limits?)` takes text or parsed JSON and returns `{ ok: true, batch }` or
`{ ok: false, error }` with `error.code` `invalid_json`, `invalid_batch`, `too_many_records` or `invalid_record`,
an `error.message` and, for `invalid_record`, the record's `error.index`. Unknown fields are discarded, strings
are cut, nesting is capped and the keys `__proto__`, `constructor` and `prototype` are removed.

| Limit              | Default | Meaning                                        |
| ------------------ | ------- | ---------------------------------------------- |
| `maxRecords`       | 100     | More records than this rejects the batch.      |
| `maxStringLength`  | 8000    | Longer strings are cut.                        |
| `maxDepth`         | 6       | Deeper values become `"[Truncated]"`.          |
| `maxEntries`       | 50      | Keys per object and items per array.           |
| `maxCategoryDepth` | 10      | Category segments kept.                        |
| `allowedLevels`    | all     | A record with another level rejects the batch. |

`batchToOtlpLogs(batch, { resource, attributes?, clientPrefix? })` puts the properties and the batch context
under `clientPrefix` (default `"client."`) and sets `attributes` last, so the browser cannot replace what the
server knows. `toOtlpLogs` is exported here as well; see [[Sinks]].

## Types

`WireBatch`, `WireRecord`, `JsonValue`, `JsonObject` and `LogLevel` are exported from `@sebesjoberg/logkit` and
from `@sebesjoberg/logkit/server`. `ParseLimits`, `ParseResult`, `ParseError`, `ParseErrorCode`,
`RelayOtlpOptions` and the OTLP types are exported from `@sebesjoberg/logkit/server`.
