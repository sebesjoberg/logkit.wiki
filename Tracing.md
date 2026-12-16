# Tracing

`createTracedFetch` wraps `fetch`. It sets a W3C `traceparent` header on the requests you choose, and logs a
warning with the same trace id when a request fails, so a log line can be matched to the backend's trace.

```ts
import { createTracedFetch } from "@sebesjoberg/logkit";
import { logger } from "./log";

export const tracedFetch = createTracedFetch({ logger: logger.child("fetch") });

const response = await tracedFetch("/api/orders/1042");
```

| Option        | Default                         | Meaning                                                 |
| ------------- | ------------------------------- | ------------------------------------------------------- |
| `logger`      | none                            | Where failures are logged. Left out: nothing is logged. |
| `propagateTo` | same-origin requests, in a page | `(url: URL) => boolean`, which requests get the header. |
| `fetch`       | global                          | Replaces `fetch`.                                       |

- A request fails when the network fails or the status is 500 or above. The response is returned and the error
  rethrown unchanged. Aborted requests are not logged.
- The warning has the properties `traceId` and `spanId` (when the request got the header), `method`, `path`,
  `durationMs`, and `status` for an answer or `reason` and `error` for a network failure. `path` never includes
  the query string, and includes the origin when the request goes to another origin.
- A `traceparent` the caller already set is continued, not replaced.
- On a server there is no page origin, so no request gets the header until `propagateTo` names the hosts:

```ts
import { createTracedFetch } from "@sebesjoberg/logkit";
import { logger } from "./log";

export const tracedFetch = createTracedFetch({
  logger: logger.child("fetch"),
  propagateTo: (url) => url.hostname === "orders.internal.example",
});
```

The HTTP sink moves a well-formed `traceId` and `spanId` out of the properties to the top of the wire record, and
the OTLP mapping sets them on the log record.

## The header itself

```ts
import { createTraceparent, parseTraceparent } from "@sebesjoberg/logkit";

const header = createTraceparent(); // "00-<32 hex>-<16 hex>-01"
const context = parseTraceparent(header); // { traceId, spanId, sampled } or undefined
```

## Types

`TracedFetchOptions` and `TraceContext` are exported from `@sebesjoberg/logkit`.
