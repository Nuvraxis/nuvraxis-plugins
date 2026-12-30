# Sign-in in a Next.js app

Each file a scaffolded app needs, in the order to write them. The code was built and run against `nextidp` 0.5.0 in an app made from the template: `pnpm typecheck`, `pnpm lint`, `pnpm build`, then the standalone server.

## Install

In `pnpm-workspace.yaml`'s `catalog:`, then in the app:

```yaml
catalog:
  nextidp: 0.9.2
```

```json
"dependencies": { "nextidp": "catalog:" }
```

The one-day `minimumReleaseAge` applies to it like to any package: a release is installable a day after it's published.

## `src/auth.ts`

```ts
import { idp } from "nextidp/next";

// Sign-in through Next-Identity Server. The IDP_* variables are read on the first request, so
// `next build` needs none of them: IDP_ISSUER, IDP_CLIENT_ID, IDP_CLIENT_SECRET, IDP_APP_URL,
// IDP_SECRET. A missing or wrong one fails that request with every setting named.
export const auth = idp({
  // Next-Identity Server puts the email and the name in userinfo, not in the ID token.
  userinfo: true,
  // The sign-in's parameters go to the server first (PAR); the browser carries a request_uri.
  pushedAuthorization: true,
  // After signing out, the next sign-in asks for the password again (shared computers).
  reauthenticateAfterSignOut: true,
  errorPath: "/sign-in-failed",
});
```

Other settings, all optional: `scopes` (default `openid profile email offline_access`; keep `offline_access`, it's the refresh token), `resource` (`IDP_RESOURCE`, the API the access token is for), `afterSignIn` and `afterSignOut` (default `/`), `signOutOfIdp` (default for the logout form), `sessionMaxAge` (7 days, renewed at each refresh), `store`, and `onError`, which is told about every failure without tokens or claims in the message.

## `src/app/auth/[...nextidp]/route.ts`

```ts
import { auth } from "@/auth";

// /auth/login, /auth/callback, /auth/logout, /auth/refresh (and /auth/backchannel-logout with a store).
export const { GET, POST } = auth.routes();
```

## `src/proxy.ts`

The template's file with sign-in added: its CSP function becomes `withCsp`, nextidp's proxy runs first, and `form-action` names the auth server.

```ts
import { type NextRequest, NextResponse } from "next/server";
import { auth } from "@/auth";

// A fresh nonce per request, sent as the Content-Security-Policy. Next reads the nonce from
// the request's CSP header and puts it on its own scripts; the root layout reads x-nonce for
// anything else that needs it (nuvui's ScrollArea and code editors, next/script).
function withCsp(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const isDev = process.env.NODE_ENV === "development";
  // "Sign out everywhere" posts to /auth/logout, which redirects to the auth server's
  // end-session endpoint: form-action must allow that origin, or the browser blocks it.
  const idp = process.env.IDP_ISSUER ? ` ${new URL(process.env.IDP_ISSUER).origin}` : "";

  const csp = [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${isDev ? " 'unsafe-eval'" : ""}`,
    // nuvui: ScrollArea's and the code editors' <style> elements take the nonce;
    // components set style attributes.
    `style-src 'self' ${isDev ? "'unsafe-inline'" : `'nonce-${nonce}'`}`,
    "style-src-attr 'unsafe-inline'",
    "img-src 'self' blob: data:",
    "font-src 'self'",
    "connect-src 'self'",
    "worker-src 'self' blob:",
    "object-src 'none'",
    "base-uri 'self'",
    `form-action 'self'${idp}`,
    "frame-ancestors 'none'",
  ].join("; ");

  // request.headers carries the cookie nextidp just refreshed, so pages read the new session.
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-nonce", nonce);
  requestHeaders.set("Content-Security-Policy", csp);

  const response = NextResponse.next({ request: { headers: requestHeaders } });
  response.headers.set("Content-Security-Policy", csp);
  return response;
}

// Signed-out visitors of /dashboard go to sign in and come back; tokens are refreshed before
// they expire. Then the CSP above, for every document.
export const proxy = auth.proxy({ protect: ["/dashboard"], next: withCsp });

export const config = {
  matcher: [
    {
      // Documents only: not route handlers (/api/health included), static files, image
      // optimisation, or prefetches.
      source: "/((?!api/|_next/static|_next/image|favicon.ico|robots.txt|sitemap.xml).*)",
      missing: [
        { type: "header", key: "next-router-prefetch" },
        { type: "header", key: "purpose", value: "prefetch" },
      ],
    },
  ],
};
```

- `protect` takes path prefixes (`/dashboard` covers `/dashboard/…`) or a function of the pathname. A whole signed-in app is `protect: (path) => path !== "/" && !path.startsWith("/sign-in-failed")`.
- The matcher stays the template's. Route handlers under `/api/` aren't refreshed by the proxy: an API route handler for your own pages shouldn't exist (`nextjs-production` rule 7), and one for other clients takes bearer tokens, not the cookie.
- If the app shows people's pictures (`session.user.picture`), add that host to `img-src` and to `images.remotePatterns`.

## `src/server/session.ts`

The boundary the rest of the app uses (`nextjs-security`, rule 2). The app's own permissions come from its own tables.

```ts
import "server-only";
import { cache } from "react";
import { auth } from "@/auth";
import { Unauthenticated } from "./errors";

export type Session = {
  userId: UserId; // the auth server's sub: the same person in every app
  email: string | undefined;
  name: string | undefined;
};

// Deduplicated per request: layout, page and actions share one read.
export const getSession = cache(async (): Promise<Session | null> => {
  const session = await auth.session();
  if (!session) return null;
  return { userId: session.user.id as UserId, email: session.user.email, name: session.user.name };
});

export async function requireSession(): Promise<Session> {
  const session = await getSession();
  if (!session) throw new Unauthenticated();
  return session;
}
```

- A page that should send a signed-out visitor to sign in calls `await auth.requireSession("/its/path")`, which redirects and comes back. Data functions call `requireSession()` and throw. The page or action maps `Unauthenticated` to `redirect(auth.signInPath(path))`.
- Roles: look up the person's membership by `userId` in the app's database (`assertCan(session, action, resource)` as in `nextjs-security`). A person signing in for the first time has no row yet: create it on first use, or show an "ask for access" page.
- Never cache `getSession()` with `"use cache"`: it reads cookies.

## Signing in and out

Plain HTML, styled with nuvui like any other control (read the nuvui `Button` page for how it renders as a link or a submit button).

```tsx
<a href="/auth/login?returnTo=/dashboard">Sign in</a>
<a href="/auth/login?reauthenticate=false">Create account</a>

<form method="post" action="/auth/logout">
  <button type="submit">Sign out</button>
  <button type="submit" name="signOutOfIdp" value="true">Sign out everywhere</button>
</form>
```

- `auth.signInPath("/settings", { prompt: "login" })` builds a link that asks for the password again, for a sensitive screen. `prompt` takes `login`, `consent`, `select_account`, and `create` for an invitation to someone who may have no account yet (sign-up first).
- `loginHint: email` sends someone whose company signs them in through its own identity provider straight there.
- `uiLocales: "nl"` (or a list, best first) shows sign-in in the app's language, when the auth server has it on.
- `organization: id` names the organization someone is signing in to: the page shows its name and its company sign-in first. Each one passes through PAR with the rest.
- "Create account" goes through `/auth/login` too: the auth server's sign-in page has the sign-up link. `reauthenticate=false` keeps `reauthenticateAfterSignOut` from showing the password form again right after sign-up.
- The forms post to this app's own route, so they need no Server Action. `/auth/logout` revokes the refresh token, clears the cookie, and with `signOutOfIdp` ends the auth server's session too.

## `src/app/sign-in-failed/page.tsx`

```tsx
import { isSignInErrorCode } from "nextidp/next";

const MESSAGES = {
  access_denied: "You chose not to sign in.",
  expired: "The sign-in took too long. Try again.",
  state_mismatch: "That sign-in wasn't started here. Try again.",
  token_failed: "The sign-in couldn't be finished. Try again.",
  invalid_id_token: "The sign-in couldn't be finished. Try again.",
  refresh_failed: "Your session ended. Sign in again.",
} as const;

export default async function SignInFailed({ searchParams }: PageProps<"/sign-in-failed">) {
  const { error } = await searchParams;
  const message = isSignInErrorCode(error) ? MESSAGES[error] : "Something went wrong.";

  return (
    <main>
      <h1>Sign-in failed</h1>
      <p>{message}</p>
      <a href="/auth/login">Try again</a>
    </main>
  );
}
```

Build the real page from a nuvui block or `Empty` (read nuvui first); the mapping stays.

## Settings

| Variable | Where | Value |
|---|---|---|
| `IDP_ISSUER` | chart `config` | The auth server's origin, e.g. `https://auth.example.com`. Its `BETTER_AUTH_URL`. |
| `IDP_CLIENT_ID` | chart `config` | From the provisioning output, per environment. |
| `IDP_APP_URL` | chart `config` | This app's public origin, e.g. `https://app.example.com`. Must match the registered redirect URI's origin. |
| `IDP_CLIENT_SECRET` | the existing Secret | Shown once by provisioning. |
| `IDP_SECRET` | the existing Secret | At least 32 random characters; a comma-separated list to rotate. |
| `IDP_RESOURCE` | chart `config` | Optional: the API the access token is for. |

```yaml
# values-production.yaml
config:
  IDP_ISSUER: https://auth.example.com
  IDP_CLIENT_ID: "…"
  IDP_APP_URL: https://app.example.com
existingSecret: app-secrets   # holds IDP_CLIENT_SECRET and IDP_SECRET
```

All instances of the app share `IDP_SECRET`: it encrypts the session cookie, so a pod with another value signs everyone out.

For development, put them in `apps/<app>/.env.local` (ignored by git; Next reads it itself, so Turborepo's environment filtering doesn't matter). In development nextidp accepts http, and the cookie drops its `__Host-` prefix.

## When something fails

| Symptom | Cause |
|---|---|
| Every page answers 500, `/api/health` is fine; the log says `nextidp is misconfigured` | A missing or wrong `IDP_*`, or an http URL in production. The message names each one. |
| `/auth/login` answers 503; the log says `discovery_failed` or `pushed_authorization_failed` | The app can't reach the issuer, or the client isn't registered / the secret is wrong. |
| The sign-in comes back with `?error=token_failed` | The redirect URI or the secret doesn't match the registration. |
| `?error=state_mismatch` on every sign-in after one was left unfinished | nextidp before 0.9.1, which keeps the old flow cookie: update it. |
| A person signed out on the auth server, or turned off by their company's directory, stays signed in to the app | nextidp before 0.9.2 loses the session's `sid` when a refreshed ID token leaves it out, so back-channel logout can't find it: update it, and check `backchannelLogoutUri` on the client. |
| `session.user.name` and `email` are empty | `userinfo: true` is missing. |
| "Sign out everywhere" does nothing; the console shows a `form-action` violation | The issuer's origin isn't in `form-action`. |
| The person lands on the auth server's "Logged out" page instead of the app | The app's home isn't in the client's `postLogoutRedirectUris`. |
| A link to `/auth/login` shows "Sign-in needs a full page load." | It's a `<Link>` or a `router.push`: use `<a>`. |
