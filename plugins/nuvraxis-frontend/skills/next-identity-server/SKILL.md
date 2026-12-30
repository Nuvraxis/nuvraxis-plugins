---
name: next-identity-server
description: >-
  Sign-in and API auth for Nuvraxis apps with Next-Identity Server, the self-hosted OpenID Connect server, and its nextidp SDK — registering the app as an OIDC client, src/auth.ts with idp() from nextidp/next, the /auth/[...nextidp] route, auth.proxy wrapped around the CSP proxy, auth.session() and requireSession() in pages and the data layer, sign-in links and sign-out forms, sign-in error codes, the IDP_* settings in the chart's ConfigMap and Secret, protecting route handlers with withToken and scopes, calling APIs with the person's token or a service token, token exchange for MCP servers, sessions in a store with back-channel logout, and running the auth server locally. Use when the project has nextidp in package.json, src/auth.ts, an app/auth/[...nextidp] route, IDP_* variables, or when adding sign-in, sessions, roles or API tokens to any app.
when_to_use: >-
  "add login", "add sign-in", "who is signed in", "protect this page", "sign out", "sign out everywhere", "call the API as the user", "protect this API route", "service token", "secure the MCP server", "register the app on the auth server", "IDP_ISSUER", "sign-in failed", "every page is 500 after adding auth".
---

# Next-Identity Server and nextidp

Every Nuvraxis app signs people in through [Next-Identity Server](https://github.com/sajanv88/next-identity-server): OpenID Connect and OAuth 2.0 on our own domain and database, with sign-up, two-factor, social sign-in, consent, admin pages and API tokens. People have one account for every app. The app is an OIDC client, and the [`nextidp`](https://www.npmjs.com/package/nextidp) SDK does its side in one call: the code flow with PKCE, the ID token's checks, an encrypted session cookie, refreshing tokens, and signing out.

Baseline: nextidp 0.8.0 (Node 24 or later; `pushedAuthorization` since 0.3.0, `nextidp/management` since 0.5.0, `loginHint` since 0.6.0, `uiLocales` since 0.7.0, `organization`, `prompt: "create"` and the organization API since 0.8.0, directory sync and its groups since 0.9.0), Next-Identity Server 1.12. Read the app's installed `nextidp` version before using a setting.

The wiring for a Next.js app, file by file: [references/nextjs-app.md](references/nextjs-app.md). APIs, service tokens, MCP servers and account management: [references/apis-and-tokens.md](references/apis-and-tokens.md). Registering apps, the server's settings and running it locally: [references/auth-server.md](references/auth-server.md).

## Rules

1. **Sign-in is Next-Identity Server through nextidp. Nothing else.**
   No login form, password hashing, session table or "remember me" of the app's own, and no other auth library (Auth.js / NextAuth, Better Auth in the app, Clerk, Supabase Auth, Passport, a hand-rolled OIDC client). That holds for an "internal admin page" too. Social sign-in, two-factor, password reset and account deletion are the auth server's: link to it, don't rebuild them.

2. **Register the app before writing code: a confidential web client, one per environment.**
   - Redirect URI: exactly `https://<app host>/auth/callback`.
   - `postLogoutRedirectUris`: the app's home, if it offers "Sign out everywhere".
   - `firstParty: true` for our own apps, so the consent screen is skipped.
   - `scopes` and `resources` for the APIs it calls.

   Declare it in the provisioning file (`pnpm clients:provision`) rather than clicking it together, so every environment has the same client. The secret is shown once: it goes straight into the app's Secret.

3. **One `src/auth.ts`, one `idp()`, settings from `IDP_*`.**
   ```ts
   import { idp } from "nextidp/next";
   export const auth = idp({ userinfo: true, pushedAuthorization: true, errorPath: "/sign-in-failed" });
   ```
   - `userinfo: true`, because Next-Identity Server puts the email and the name in userinfo, not in the ID token. Without it `session.user.email` and `name` are empty.
   - `pushedAuthorization: true`, because the server supports PAR. The browser then carries only a one-time `request_uri`.
   - `idp()` reads `IDP_ISSUER`, `IDP_CLIENT_ID`, `IDP_CLIENT_SECRET`, `IDP_APP_URL` and `IDP_SECRET` on the first request, so `next build` needs none of them. Don't copy them into `src/env.ts`: nextidp checks them itself, and names every setting that's missing or wrong.

4. **The routes live at `/auth`: `src/app/auth/[...nextidp]/route.ts` exports `{ GET, POST } = auth.routes()`.**
   They are `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/refresh`, and `/auth/backchannel-logout` with a store. Keep the default `basePath`. The proxy's matcher skips only `/api/`, so the session is refreshed on every page.

5. **One proxy: `auth.proxy({ protect, next: withCsp })`.**
   - nextidp redirects signed-out visitors of the `protect` prefixes and refreshes tokens before they expire. It then hands the request, with the refreshed cookie, to the template's CSP function.
   - `withCsp` builds its headers from `request.headers`. Copying the incoming request's headers again would drop the new cookie.
   - Never export a second proxy, and never replace the CSP proxy with nextidp's alone.
   - `protect` is a convenience, not the check: rule 6 is.

6. **Authorise in the data layer, with the auth server's user id.**
   - `src/server/session.ts` wraps `auth.session()` in `getSession()` and `requireSession()`, as `nextjs-security` describes. The person is `session.user.id`, the token's `sub`.
   - The app's roles, organisations and memberships are rows in the app's own tables, keyed by that id. The auth server's `admin` role is for its own admin pages. It is never an app permission.

7. **Sign in with a plain `<a href="/auth/login?returnTo=…">`, sign out with a `<form method="post" action="/auth/logout">`.**
   - Never a `<Link>`, `router.push` or `fetch` to `/auth/login`. The client router can't follow the redirect to another origin, so nextidp answers it with "Sign-in needs a full page load."
   - Never a `GET` link to `/auth/logout`: it's POST only, and nextidp checks that the post comes from this app's own pages.
   - `auth.signInPath(returnTo, { prompt, loginHint, uiLocales, organization })` builds sign-in links:
     - `loginHint`: the person's email, which sends someone whose company signs them in straight to that sign-in;
     - `uiLocales`: the app's language, so sign-in matches it;
     - `organization`: the organization's id, whose name and company sign-in come first;
     - `prompt: "create"`: an invitation to someone who may have no account yet.
   - `returnTo` only goes to paths of this app.

8. **"Sign out everywhere" needs the issuer in `form-action`.**
   `<button name="signOutOfIdp" value="true">` makes `/auth/logout` redirect to the auth server's end-session endpoint. The browser applies `form-action` to that redirect, so build it as `` `form-action 'self' ${new URL(IDP_ISSUER).origin}` `` in `proxy.ts`. With only `'self'`, the redirect is blocked, and the person stays signed in at the auth server. Add `reauthenticateAfterSignOut: true` for apps used on shared computers.

9. **The session is request data: never inside `"use cache"`.**
   `auth.session()` reads cookies. Read it in the page, action or data function, then pass `userId` into cached functions as an argument, and tag their entries per user (``cacheTag(`orders:${userId}`)``).

10. **Tokens stay on the server.**
    - `session.accessToken` goes to APIs from server code only, as `Authorization: Bearer`.
    - Never pass it to a Client Component, return it from an action, or put it in a URL, `localStorage` or a log.
    - The refresh token and the ID token never leave the encrypted cookie.

11. **Settings per environment: three in the ConfigMap, two in the Secret, https in production.**
    - In the chart's `config`: `IDP_ISSUER`, `IDP_CLIENT_ID` and `IDP_APP_URL`, the app's public origin.
    - In the existing Secret: `IDP_CLIENT_SECRET` and `IDP_SECRET` (at least 32 characters, `openssl rand -base64 32`). To rotate `IDP_SECRET`, give a comma-separated list: the first value encrypts, all of them decrypt.
    - With `NODE_ENV=production`, nextidp refuses http URLs. A wrong or missing setting turns every page into a 500, because the proxy reads the settings on every request, while `/api/health` keeps answering. Read the pod's log: it names each setting.

12. **A failed sign-in lands on `errorPath?error=<code>`.** That page maps `isSignInErrorCode(error)` to a sentence for each code (`access_denied`, `expired`, `state_mismatch`, `token_failed`, `invalid_id_token`, `refresh_failed`), with a link to try again. Never show the raw value.

13. **An API takes tokens meant for it, checked by nextidp.**
    - A route handler that other clients call with a bearer token is `auth.withToken({ scopes: [...] }, handler)`, with `IDP_AUDIENCE` set to the API's URI exactly as in the server's `OAUTH_RESOURCES`.
    - nextidp checks the signature, the issuer, the audience, the expiry and the scopes. It answers 401, 403, or 503 when the keys can't be fetched.
    - Never decode a JWT yourself or trust one unverified.

14. **To call our APIs as the person, ask for tokens for them.**
    - Set `IDP_RESOURCE` to the API's URI, and link the client to it on the server (`resources`). `session.accessToken` is then a JWT for that API.
    - A job or service with no person calls as itself: a machine client and `auth.serviceToken()`, or `auth.useServiceToken()` on a fast-http-client (`fast-http-client` skill).
    - An MCP server exchanges the person's token (`auth.exchangeToken()`) and never passes it on.

15. **Cookie sessions by default, a store when signing out must stick.**
    - The encrypted cookie needs no infrastructure and works across replicas.
    - Give `idp({ store })` a Redis-backed store when ending a session has to take effect at once: an admin disables the account, the person signs out everywhere, a copied cookie must stop working. Then register `backchannelLogoutUri: https://<app host>/auth/backchannel-logout` on the client, and keep `offline_access` in the scopes.
    - `memoryStore()` is one process only: never with more than one replica.

## Adding sign-in to an app

1. Register the client (rule 2): [references/auth-server.md](references/auth-server.md).
2. Add `nextidp` to the workspace catalog, and `"nextidp": "catalog:"` to the app.
3. Write `src/auth.ts`, the `auth/[...nextidp]` route, the wrapped proxy with the issuer in `form-action`, `src/server/session.ts`, the sign-in and sign-out controls, and the error page: [references/nextjs-app.md](references/nextjs-app.md).
4. Add the settings to `apps/<app>/.env.local` for development, and to the chart's `config` and Secret for each environment.
5. Read nuvui before writing the sign-in controls and the error page (`nextjs-production`): they're ordinary UI.

## Verify

```sh
pnpm typecheck && pnpm lint && pnpm build
# Against a running build with the IDP_* settings:
curl -s -D - -o /dev/null localhost:3000/                    # CSP has form-action 'self' <issuer origin>
curl -s -D - -o /dev/null localhost:3000/dashboard           # 307 to /auth/login?returnTo=%2Fdashboard (a protected path)
curl -s -D - -o /dev/null localhost:3000/auth/login          # 302 to the issuer (503: issuer unreachable)
curl -s -o /dev/null -w "%{http_code}\n" -X POST -H "origin: https://evil.example" localhost:3000/auth/logout   # 403
```

Then sign in once in a browser against the auth server (locally: [references/auth-server.md](references/auth-server.md)). Check that the name shows, that a protected page comes back after sign-in, and that "Sign out everywhere" ends at the auth server with no CSP violation in the console.

## Sources

- https://sajanv88.github.io/next-identity-server/docs/
- https://github.com/sajanv88/next-identity-server (README: settings, endpoints, provisioning, MCP clients, management API, deploy)
- https://github.com/sajanv88/next-identity-server/tree/main/packages/nextidp (README and CHANGELOG)
- https://www.npmjs.com/package/nextidp
- https://openid.net/specs/openid-connect-core-1_0.html
- https://www.rfc-editor.org/rfc/rfc9126 (PAR), https://www.rfc-editor.org/rfc/rfc8707 (resource indicators), https://www.rfc-editor.org/rfc/rfc8693 (token exchange), https://www.rfc-editor.org/rfc/rfc9728 (protected resource metadata)
- https://www.w3.org/TR/CSP3/#directive-form-action
