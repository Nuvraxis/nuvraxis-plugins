# APIs, service tokens and MCP servers

An access token is meant for one API. The app names that API when it asks for tokens (`resource`, RFC 8707), and the API checks that the token names it (`audience`). Each API is listed on the auth server in `OAUTH_RESOURCES`, with its scopes in `OAUTH_API_SCOPES`, and a client gets tokens only for the APIs it's linked to (`resources` in the provisioning file); any other is refused with `invalid_target`.

## Calling an API as the signed-in person

1. On the auth server: the API in `OAUTH_RESOURCES` (`https://orders.example.com`), its scopes in `OAUTH_API_SCOPES` (`orders`), and the app's client given `"scopes": ["orders"]` and `"resources": ["https://orders.example.com"]`.
2. In the app: `IDP_RESOURCE=https://orders.example.com` and the scope added to `idp({ scopes: ["openid", "profile", "email", "offline_access", "orders"] })`. People who signed in before the change sign in again to get it.
3. `session.accessToken` is now a JWT for that API, refreshed by the proxy before it expires. Send it from server code only:

```ts
// src/server/clients/orders.ts
import "server-only";
import { createHttp, type HttpClient } from "fast-http-client";
import { auth } from "@/auth";
import { env } from "@/env";

let client: HttpClient | undefined;

// Created on first use: `next build` loads this module without runtime settings.
export function orders(): HttpClient {
  if (client) return client;
  client = createHttp({ baseUrl: env().ORDERS_API_URL, timeoutMs: 5_000 });
  // The signed-in person's token on every call, read in the request that makes it.
  client.interceptors.request.use(async (config) => {
    const session = await auth.session();
    if (!session) return config;
    return {
      ...config,
      headers: { ...config.headers, authorization: `Bearer ${session.accessToken}` },
    };
  });
  return client;
}
```

```ts
// src/server/orders.ts
import "server-only";
import * as v from "valibot";
import { orders } from "./clients/orders";
import { requireSession } from "./session";

const Order = v.object({ id: v.string(), total: v.number() });

export async function listOrders() {
  await requireSession();
  const { data } = await orders().get<unknown>("/orders");
  return v.parse(v.array(Order), data);
}
```

A token asked for without `resource` is opaque: it's for `/oauth2/userinfo` and introspection, not for your APIs. One sign-in gets tokens for one `resource`. An app that calls several APIs as the person is unusual: put one API in front of them.

## Protecting a route handler

For a Next.js app that is itself an API for other clients (another service, a mobile app, an MCP client):

```sh
IDP_ISSUER=https://auth.example.com
IDP_AUDIENCE=https://app.example.com   # exactly as in the server's OAUTH_RESOURCES
```

```ts
// src/app/api/orders/route.ts
import { auth } from "@/auth";
import { ordersOf } from "@/server/orders";

export const GET = auth.withToken({ scopes: ["orders:read"] }, async (_request, { token }) =>
  Response.json(await ordersOf(token.subject)),
);
```

- nextidp checks the signature against the server's `/jwks`, `typ` `at+jwt`, the issuer, the audience, the expiry and every scope listed, with no call to the auth server per request.
- Refused: 401 (no token, or a bad one) or 403 (a scope missing), with RFC 6750's `WWW-Authenticate` naming the scopes. The keys can't be fetched: 503, never a pass.
- `token.subject` is the person, or for a service its client ID; `token.isService` says which; `token.clientId` is the calling app; `token.scopes`, `token.claims`.
- `IDP_AUDIENCE` is never taken from `IDP_RESOURCE`: one is the API this app *is*, the other the API it *calls*.
- Authorise on top: the token says who and which scopes; the data function still checks that this subject may read this order.
- Opaque tokens (asked for without `resource`) need introspection: the API's own confidential `clientId` and `clientSecret`. Prefer JWTs.

The same in other frameworks: `nextidp/express` (`auth.requireToken({ scopes })`), `nextidp/fastify` (`{ onRequest: auth.requireToken(...) }`), `nextidp/hono`, and `nextidp/nestjs` (`IdpModule.forRoot()`, `@Scopes`, `@CurrentToken`, `@Public`).

## A service calling an API as itself

No person involved: a job, a webhook worker, a backend talking to another. It needs a **machine** client (client credentials):

```json
{ "type": "machine", "name": "Nightly jobs", "scopes": ["orders:read"], "resources": ["https://orders.example.com"] }
```

```sh
IDP_ISSUER=https://auth.example.com
IDP_CLIENT_ID=…
IDP_CLIENT_SECRET=…
IDP_RESOURCE=https://orders.example.com   # optional: the API when a call names none
```

```ts
import "server-only";
import { createHttp } from "fast-http-client";
import { idp } from "nextidp"; // or nextidp/next in a Next.js app, same instance as sign-in

const auth = idp();
const orders = createHttp({ baseUrl: "https://orders.example.com" });

// The token on every request to that origin only; a 401 gets a new one, once.
auth.useServiceToken(orders, { scopes: ["orders:read"], resource: "https://orders.example.com" });

const { data } = await orders.get("/orders");
```

- Tokens are kept until a minute before they expire, one per scopes and API, and concurrent calls share one request.
- `useServiceToken` sends the token only to the `resource`'s origin (or the `origins` you list): a request through the same client to another origin goes without it.
- Without fast-http-client: `await auth.serviceToken({ scopes, resource })`, and `auth.dropServiceToken(token)` after a 401.
- A refusal throws `IdpError` `service_token_failed`: `invalid_scope` (a scope the client may not have) or `invalid_target` (an API it isn't linked to).
- A web client can't use client credentials, and a machine client can't sign anyone in: an app that does both has two clients.

## An MCP server

An MCP client (Claude, Cursor, VS Code) finds the auth server from the MCP server's first 401.

On the auth server: the MCP endpoint in `OAUTH_RESOURCES` marked `mcp` (`https://mcp.example.com/mcp mcp`), its scopes in `OAUTH_API_SCOPES`, and `MCP_CLIENT_HOSTS` (for example `claude.ai`) so agents can sign in with a Client ID Metadata Document. Cursor registers itself instead, which needs `CLIENT_REGISTRATION=open` or `token`.

```ts
const auth = idp({
  issuer: "https://auth.example.com",
  audience: "https://mcp.example.com/mcp", // exactly as in OAUTH_RESOURCES, marked mcp
  resourceMetadata: { scopes: ["orders:read"], name: "Orders" },
});
```

In Next.js, serve the metadata at `src/app/.well-known/oauth-protected-resource/[[...path]]/route.ts`:

```ts
import { auth } from "@/auth";

export const { GET, OPTIONS } = auth.resourceMetadata();
```

and protect the MCP route with `auth.withToken({ scopes: ["orders:read"] }, handler)`. Every 401 and 403 then names the metadata in `WWW-Authenticate`.

**Calling another API for the person:** never forward the token the MCP server was sent; it's for the MCP server alone. Exchange it (RFC 8693), with the MCP server's own confidential client and a `tokenExchange` policy on the server:

```json
{
  "type": "machine",
  "name": "MCP server",
  "scopes": ["crm:read"],
  "resources": ["https://api.example.com"],
  "tokenExchange": [{ "from": "https://mcp.example.com/mcp", "to": ["https://api.example.com"], "scopes": ["crm:read"] }]
}
```

```ts
const crm = await auth.exchangeToken({ subjectToken: token.raw, resource: "https://api.example.com", scopes: ["crm:read"] });
```

The new token is the person's, for that API only, with an `act` claim naming the MCP server. A refusal throws `token_exchange_failed`. Give exchanged-for APIs a short lifetime (`access=5m` after the URL in `OAUTH_RESOURCES`). [apps/example-mcp](https://github.com/sajanv88/next-identity-server/tree/main/apps/example-mcp) is a whole MCP server built this way.

## Managing accounts from a product's own screens

For an operator console that looks people up and asks to sign them out, disable or enable them. Needs `MANAGEMENT_API=true` on the server and a machine client with `management:users.read` and/or `management:users.manage` and the resource `<issuer>/api/auth/management`.

```ts
import "server-only";
import { isManagementError, management } from "nextidp/management";

const accounts = management(); // IDP_ISSUER, IDP_CLIENT_ID, IDP_CLIENT_SECRET

const user = await accounts.findUser({ email }); // undefined if none
const request = await accounts.disable(user.id, { until: "2027-01-31T00:00:00Z", reason: "Chargeback" });
// request.status is "pending": store request.id. An admin approves it on the auth server.
const later = await accounts.request(request.id); // approved, denied, expired, failed
```

Nothing a service asks for happens until an admin approves it on **/admin/requests**, so a change is a request to track, not a result to show as done. Admin accounts are refused (`admin_account`). Errors: `isManagementError(error)` and `error.refusal` (`not_disabled`, `disabled_by_admin`, `too_many_pending`, `insufficient_scope`, …).

### Organizations: a platform whose customers are companies

With `ORGANIZATION_API=true` (and `MANAGEMENT_API=true`) on the server, one machine client, chosen as the platform on **/admin/organizations**, with the scopes `organizations:manage` and `organizations:accounts` (`ORGANIZATION_SCOPES`), gets `accounts.organizations`:

```ts
// id: the platform's own UUID for the customer, kept by the auth server; at most ten domains, no free mail.
const org = await accounts.organizations.create({ id: customer.id, name: customer.name, domains: ["acme.com"] }, { actingUser });
await accounts.organizations.verifyDomains(org.id, { actingUser }); // DNS: _next-identity.<domain>; setDomains to change them
await accounts.organizations.settings(org.id, { requireSso: true, requireTwoFactor: true }, { actingUser });
const { url, expiresAt } = await accounts.organizations.setupLink(org.id, { actingUser }); // for the company's IT admin
```

- Unlike the user requests above, these act at once, on the accounts at the organization's verified domains: `accounts`, `findAccount`, `signOut`, `disable`, `enable`, `resetTwoFactor`.
- Every change takes `{ actingUser }`, sent as `X-Acting-User`: the operator who did it, for the server's history.
- Refusals add `not_the_platform`, `exists`, `domain_taken` and `disabled_elsewhere`.
- Sign-in links then pass `organization: id` (SKILL.md rule 7), so the page shows the company's name and its own sign-in first.

#### Directory sync (SCIM)

With `SCIM=true` on the server, a company's Okta or Entra ID keeps its people's accounts in step over SCIM 2.0, at `/api/auth/scim/v2` with a token of the organization's own. The platform needs `organizations:directory` (`ORGANIZATION_SCOPES.directory`) for the token, and `organizations:accounts` for the groups:

```ts
const { url } = await accounts.organizations.setupLink(org.id, { actingUser, directorySync: true }); // the IT admin makes the token there
const { token } = await accounts.organizations.directoryToken(org.id, { actingUser }); // or the platform makes it: shown once, replaces the last
const { groups } = await accounts.organizations.groups(org.id); // 50 a page; groupMembers(id, groupId), accountGroups(id, userId)
```

- One token per organization, valid for a year, stored only as a digest. `directory(id)` shows the SCIM URL and the token in force; `revokeDirectoryToken` ends it.
- A directory reaches only accounts at the organization's verified domains, never an admin's. Turning someone off disables the account, ends their sessions with back-channel logout and revokes their apps' tokens, so apps need `backchannelLogoutUri` (below).
- The server never turns a group into a role. The app maps groups to its own roles, in its own tables (SKILL.md rule 6).

## Sessions in a store, and back-channel logout

```ts
import type { SessionStore } from "nextidp/next";

const store: SessionStore = {
  get: (key) => redis.get(key),
  set: async (key, value, ttlSeconds) => { await redis.set(key, value, "EX", ttlSeconds); },
  delete: async (key) => { await redis.del(key); },
};

export const auth = idp({ userinfo: true, pushedAuthorization: true, store });
```

- The cookie then holds a sealed reference; the store holds the session, already encrypted.
- Signing out ends the session for good, a copied cookie included.
- With `backchannelLogoutUri: "https://app.example.com/auth/backchannel-logout"` on the client, the auth server tells the app when the person's session ends there (sign-out, "sign out everywhere", a disabled account), and nextidp ends the app's sessions from it. It's sent only for sessions holding a refresh token: keep `offline_access`.
- Apps sharing one Redis are kept apart by their client ID. Each session read costs one to three store lookups.
