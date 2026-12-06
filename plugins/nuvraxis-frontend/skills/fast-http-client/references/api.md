# fast-http-client 0.2.0: the API

Everything `createHttp` takes and gives back, condensed from the package's README. The [documentation site](https://sajanv88.github.io/create-http/docs/) has the long form.

## Creating a client

```ts
import { createHttp } from "fast-http-client";

const api = createHttp({
  baseUrl: "https://api.example.com/v1",
  headers: { accept: "application/json" },
  timeoutMs: 5_000,
});
```

| Option | Default | |
|---|---|---|
| `baseUrl` | none | A relative URL is resolved against it, keeping its path: `/users` and `users` both go to `…/v1/users`. An absolute URL ignores it. In Node, without a `baseUrl`, URLs must be absolute. |
| `headers` | none | Merged under each request's headers; names are case-insensitive. |
| `timeoutMs` | `10000` | Per attempt. |
| `retry` | `DEFAULT_RETRY` | `false`, or the fields to change. |
| `circuitBreaker` | `DEFAULT_BREAKER` | `false`, or the fields to change. |
| `cache` | off | `"memory"`, `"indexeddb"`, or an adapter (`memoryCache(n)`, `redisCache(client, prefix)`, your own). |
| `cacheTtlMs` | `60000` | |
| `cacheKey` | the full URL | `(config, url) => string`. Requests with `Authorization`, `Cookie` or `Proxy-Authorization` aren't cached without one. |
| `refreshAuth` | none | `() => Promise<void>`, called once for all the requests that got a 401 at the same time. |

## Requests

```ts
api.get<T>(url, options?)        api.post<T>(url, body?, options?)
api.head<T>(url, options?)       api.put<T>(url, body?, options?)
api.delete<T>(url, options?)     api.patch<T>(url, body?, options?)
api.options<T>(url, options?)    api.request<T>({ url, method, body, ...options })
```

Each resolves to `{ status, statusText, headers, data, config, fromCache }`. `T` is an assertion: parse `data` with valibot.

Per-request options: `query` (arrays repeat the key; `null` and `undefined` are skipped), `headers`, `baseUrl`, `timeoutMs`, `signal`, `retry` (`false` or fields), `circuitBreaker: false`, `cache: false`, `cacheTtlMs`.

| Body you pass | Sent as |
|---|---|
| an object, array, number or boolean | JSON, with `content-type: application/json` unless you set one |
| `string`, `Blob`, `FormData`, `URLSearchParams`, `ArrayBuffer`, a typed array, `ReadableStream` | as it is |
| `undefined`, `null` | no body |

| Response | `data` |
|---|---|
| `HEAD`, 204, 205, 304 | `undefined` |
| `application/json`, `*+json` | parsed (`undefined` if empty, the text if it isn't valid JSON) |
| `text/*`, `*/xml`, `*+xml`, no content type | a string |
| anything else | a `Blob` |

## Errors

| Thrown | When |
|---|---|
| `HttpError` | A status outside 200–299: `status`, `statusText`, `data` (parsed body), `headers`, `config`. |
| `CircuitOpenError` | That origin's circuit is open; nothing was sent: `circuit` (the origin), `retryAt` (epoch ms). |
| `DOMException` `TimeoutError` | An attempt ran past `timeoutMs` and retries didn't help. |
| `DOMException` `AbortError` | Your `signal` was aborted. |
| `TypeError` | A network failure: DNS, a refused connection. |

```ts
import { CircuitOpenError, HttpError } from "fast-http-client";

try {
  const { data } = await orders().get<unknown>(`/orders/${id}`);
  return v.parse(Order, data);
} catch (error) {
  if (error instanceof HttpError && error.status === 404) notFound();
  if (error instanceof CircuitOpenError) return null; // the page shows "unavailable"
  throw error;
}
```

## Retries

| Field | Default |
|---|---|
| `attempts` | `3`, the first included |
| `baseDelayMs` | `200` |
| `maxDelayMs` | `5000`, also the cap on `Retry-After` |
| `methods` | `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS` |
| `statusCodes` | `408`, `425`, `429`, `500`, `502`, `503`, `504` |

Retried on those statuses, network errors and timeouts. Not after a cancel, an open circuit, or with a `ReadableStream` body. The wait is `Retry-After` when the response has one, otherwise a random time up to `min(maxDelayMs, baseDelayMs × 2^(n−1))` (full jitter). Per-request fields merge over the client's, which merge over `DEFAULT_RETRY`.

## Circuit breaker

One circuit per origin. Closed: requests go through, consecutive failures are counted, a success resets the count. Open, after `failureThreshold` failures: every request fails at once with `CircuitOpenError` for `resetTimeoutMs`. Half-open: one trial goes through; success closes it, failure opens it again. Every retry attempt passes through it.

| Field | Default |
|---|---|
| `failureThreshold` | `5` |
| `resetTimeoutMs` | `30000` |
| `isFailure` | 5xx, network errors, timeouts (a 4xx is a success: the server answered) |
| `onStateChange` | none: `(circuit, from, to) => void`, for logs and metrics |

A cancelled request counts neither way. The state lives in the process: each pod has its own.

## Cache (outside Next.js)

Off until you pick a store. Only `GET`, only a 200, only without `no-store`, `no-cache` or (without a `cacheKey`) `private`, only JSON or text bodies, only without credential headers unless `cacheKey` is set. The TTL is the only expiry rule; `max-age` and `ETag` aren't read. A successful `POST`, `PUT`, `PATCH` or `DELETE` drops the cached `GET` for the same URL. A failing cache never fails the request. `api.cache.clear()` and `api.cache.delete(url)`.

In a Next.js app use `"use cache"` instead (SKILL.md rule 8).

## Interceptors

```ts
const stop = api.interceptors.request.use(async (config) => ({
  ...config,
  headers: { ...config.headers, "x-request-id": crypto.randomUUID() },
}));
stop(); // removes it

api.interceptors.response.use({
  onRejected(error) {
    if (error instanceof HttpError) logger.warn({ status: error.status, url: error.config.url });
    throw error;
  },
});
```

Request interceptors run in order, after the client's defaults, and may be async. Return a new object. A throw sends nothing and goes to the response interceptors' `onRejected`. Response interceptors chain like `.then(onFulfilled, onRejected)`: `onRejected` may return a response to recover.

## Refreshing a token on 401

On a 401, `refreshAuth` runs once for every request waiting on it. Then each request is sent once more, through the request interceptors again (`config.retried === true`), so an interceptor that adds the token sends the new one. A second 401 is thrown; a failing `refreshAuth` throws the original 401. It runs after the response interceptors, and never for a `ReadableStream` body.

Don't call the refresh endpoint through the same client. For nextidp tokens, use the proxy's refresh (the person) or `useServiceToken` (a service) instead.

## The order of a request

```
defaults (baseUrl, headers, timeoutMs) → request interceptors → cache lookup (GET)
  → [circuit breaker → fetch with timeout and signal → retry wait]… → cache store
  → response interceptors → 401? refreshAuth, then the whole flow once more → response or error
```
