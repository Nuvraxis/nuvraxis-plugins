---
name: fast-http-client
description: >-
  Server-side calls from Nuvraxis apps to other HTTP APIs with fast-http-client (createHttp) — one client per API in a server-only module, base URL and timeout from the environment, responses parsed with valibot, HttpError and CircuitOpenError handling, retries only for idempotent requests, the per-origin circuit breaker, cancellation with the request's signal, Next.js caching instead of the client's own cache, the signed-in person's token through a request interceptor, and service tokens through nextidp's useServiceToken. Use when package.json has fast-http-client, code imports createHttp, or an app calls another HTTP API (a microservice, a REST API, a third party) from a Server Component, Server Action, route handler or job.
when_to_use: >-
  "call this API", "fetch from the orders service", "add an API client", "add retries", "the API is flaky", "set a timeout", "circuit breaker", "cache this API response", "send the token to the API", "the service is down and pages hang".
---

# fast-http-client

[fast-http-client](https://www.npmjs.com/package/fast-http-client) is the HTTP client for every call a Nuvraxis app makes to another API. It's a small layer over `fetch` with no dependencies:
- a base URL and JSON in both directions;
- errors for non-2xx responses;
- a timeout per attempt;
- retries with backoff that honour `Retry-After`;
- a circuit breaker per origin;
- interceptors, and an optional cache.

nextidp uses it for service tokens (`next-identity-server`).

Baseline: fast-http-client 0.2.0. It's ESM only, Node 22 or later, with its own types. Every option, default and error: [references/api.md](references/api.md).

## Rules

1. **One client per API, in a server-only module, created on first use.**
   `src/server/clients/<api>.ts` starts with `import "server-only"` and exports a function that creates the client once. The retries, the breaker's state and the interceptors live on the client, so every request in the process shares it.
   ```ts
   // src/server/clients/orders.ts
   import "server-only";
   import { createHttp, type HttpClient } from "fast-http-client";
   import { env } from "@/env";

   let client: HttpClient | undefined;

   // Created on first use, not at import: `next build` loads this module without runtime settings.
   export function orders(): HttpClient {
     client ??= createHttp({ baseUrl: env().ORDERS_API_URL, timeoutMs: 5_000 });
     return client;
   }
   ```
   Never create a client inside a component or per request, and never at module scope from `env()`, which would make the build need the runtime settings.

2. **Call APIs from the server only.** That means Server Components, Server Actions, route handlers and jobs (`nextjs-production` rules 1–2). A Client Component never calls another API directly. It gets data as props or through a Server Action, so tokens, internal hosts and secrets stay on the server, and `connect-src` stays `'self'`.

3. **The base URL comes from the environment; the timeout is explicit.**
   - Add the URL to `src/env.ts` as `v.pipe(v.string(), v.url())`, and to the chart's `config` per environment. Never hard-code a host that differs between environments.
   - The default timeout is 10 seconds per attempt, plus the wait between retries. For a call that renders a page, set 2–5 seconds.

4. **Parse every response with valibot.** `get<T>` is only a type assertion: nothing checks the data at runtime.
   ```ts
   const { data } = await orders.get<unknown>(`/orders/${id}`);
   return v.parse(Order, data);
   ```

5. **Handle the errors you expect, and let the rest throw.**
   - `HttpError` has `status`, `data` (the parsed body) and `headers`. Turn a 404 into `notFound()` or `null`, and a 409 or 422 into a typed result for the form.
   - `CircuitOpenError` means the API is resting after repeated failures: show the page without that part, or "try again shortly".
   - Never return `error.data` or `error.message` to the client (`nextjs-security` rule 13). Log it.

6. **Retries are for idempotent requests.**
   - By default only `GET`, `HEAD`, `PUT`, `DELETE` and `OPTIONS` are retried, on 408, 425, 429, 5xx, network errors and timeouts, three attempts in all.
   - Retry a `POST` or `PATCH` only when the API honours an idempotency key, and send one: `{ headers: { "idempotency-key": key }, retry: { methods: ["POST"] } }`, with the same key on every attempt.
   - Turn retries off (`retry: false`) for calls a person is waiting on that can't succeed later anyway.

7. **Leave the breaker on.** It counts consecutive 5xx, network errors and timeouts per origin, opens after 5 by default, and tries again after 30 seconds. A 4xx doesn't count: the server is answering. Log `onStateChange`; never set `circuitBreaker: false` on a whole client to hide a flaky service.

8. **Cache with Next.js, not with the client, in an app.**
   - For data that's the same for everyone, wrap the call in a `"use cache"` function with `cacheLife` and `cacheTag`, and invalidate with `updateTag` (`nextjs-production` rule 3).
   - Leave the client's `cache` off in Next.js apps: two caches with two expiry rules serve stale data that `updateTag` can't clear.
   - A response that depends on who asks (the person's token) is never cached across requests. Within one request, dedupe it with React `cache()`.
   - The client's cache (`"memory"`, `redisCache`) is for workers and jobs outside Next.js. A per-user cache there needs `cacheKey` naming the user, and `cache.clear()` when they sign out.

9. **Tokens through interceptors and nextidp, never by hand at each call.**
   - **The signed-in person:** a request interceptor, added where the client is created, reads `await auth.session()` and sets `authorization` to `Bearer` plus its `accessToken` (code in `next-identity-server`'s `apis-and-tokens.md`). Never call such a client inside `"use cache"`, because the interceptor reads cookies. The proxy already refreshes the token, so don't add `refreshAuth` for it.
   - **A service:** `auth.useServiceToken(client, { scopes, resource })`. It sends the token only to that API's origin, and gets a new one after a 401.
   - `refreshAuth` is for other APIs' own token schemes. Never call the refresh endpoint through the same client: a 401 there waits on itself forever.

10. **Pass the request's signal on long calls.** In a route handler, `{ signal: request.signal }` stops the call and any wait before a retry when the caller goes away. A cancelled request is never retried.

11. **Install from the catalog.** Add `fast-http-client: 0.2.0` to `pnpm-workspace.yaml`'s `catalog:` and `"fast-http-client": "catalog:"` to the app. Not axios, ky, got or node-fetch.

## Verify

```sh
pnpm typecheck && pnpm lint && pnpm build
grep -rn "createHttp(" apps/*/src | grep -v "src/server/"   # nothing: clients live in server modules
grep -rln "createHttp(" apps/*/src | xargs grep -L 'import "server-only"'   # nothing
```

Then stop the API (or point the URL at a closed port) and load the page. It must answer within the timeout with the part degraded, not hang or fail as a whole, and after five failures the log shows the circuit opening.

## Sources

- https://sajanv88.github.io/create-http/docs/
- https://github.com/sajanv88/create-http/tree/main/packages/create-http (README)
- https://www.npmjs.com/package/fast-http-client
- https://github.com/sajanv88/next-identity-server/tree/main/packages/nextidp#calling-an-api-as-a-service (useServiceToken)
- https://nextjs.org/docs/app/api-reference/directives/use-cache
- https://www.rfc-editor.org/rfc/rfc9110#name-retry-after
- https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
