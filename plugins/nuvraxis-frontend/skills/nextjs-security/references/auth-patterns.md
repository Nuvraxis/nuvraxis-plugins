# Auth patterns

Sessions come from Next-Identity Server through nextidp (`next-identity-server`): `auth.session()` is who is signed in. Everything below is what the app builds on top of it: the session boundary, its own permissions, and how errors map.

## Layout

```
src/server/
├─ session.ts        # getSession(), requireSession(): nextidp's session, plus the app's role
├─ authz.ts          # assertCan(session, action, resource)
├─ errors.ts         # Unauthenticated, Forbidden
└─ invoices.ts       # data functions: every one starts with requireSession() + assertCan()
```

Every file in `src/server/` begins with `import "server-only"`.

## Session

```ts
// src/server/session.ts
import "server-only";
import { cache } from "react";
import { auth } from "@/auth";
import { Unauthenticated } from "./errors";

export type Session = { userId: UserId; orgId: OrgId; role: "admin" | "member" | "viewer" };

// Deduplicated per request: layout, page and actions share one lookup.
export const getSession = cache(async (): Promise<Session | null> => {
  const signedIn = await auth.session(); // nextidp: the encrypted cookie, checked
  if (!signedIn) return null;
  const userId = signedIn.user.id as UserId; // the auth server's sub
  const membership = await membershipOf(userId); // the app's own table
  return membership ? { userId, orgId: membership.orgId, role: membership.role } : null;
});

export async function requireSession(): Promise<Session> {
  const session = await getSession();
  if (!session) throw new Unauthenticated();
  return session;
}
```

Sign-in, sign-out and the cookie are nextidp's (`/auth/login`, `/auth/logout`). The app's role is its own row for that user id, never the auth server's `admin` role. Someone signed in with no membership yet gets `null` here: send them to an "ask for access" page, or create the row on first sign-in if the app is open to everyone.

## Authorisation

```ts
// src/server/authz.ts
import "server-only";
import { Forbidden } from "./errors";

type Action = "invoice:read" | "invoice:update" | "user:delete";

export function assertCan(session: Session, action: Action, resource: { orgId: OrgId }) {
  if (resource.orgId !== session.orgId) throw new Forbidden();
  if (action === "user:delete" && session.role !== "admin") throw new Forbidden();
}
```

Check against the loaded resource (`resource.orgId`), not against an id the client sent. Load, then check, then act.

## A data function

```ts
// src/server/invoices.ts
import "server-only";

export async function markInvoicePaid(id: InvoiceId) {
  const session = await requireSession();
  const invoice = await db.invoice.findUnique({ where: { id } });
  if (!invoice) return { ok: false as const, error: "not-found" as const };
  assertCan(session, "invoice:update", invoice);
  await db.invoice.update({ where: { id }, data: { paidAt: new Date() } });
  return { ok: true as const };
}
```

The Server Action is then thin: parse `FormData`, call the data function, `updateTag`, return.

## Mapping errors

- In a page: catch `Unauthenticated` → `redirect(auth.signInPath("/the/page"))`, or call `await auth.requireSession("/the/page")` first; `Forbidden` → `forbidden()` or `notFound()` (don't reveal that the record exists).
- In a Server Action: return `{ ok: false, error: "forbidden" }`; the client shows a message.
- In a route handler: `401` / `403` with a JSON body, no details.

## Origin check for route handlers

```ts
// src/server/origin.ts
import "server-only";

// For cookie-authenticated, state-changing route handlers. Server Actions already do this.
export function isSameOrigin(request: Request): boolean {
  const origin = request.headers.get("origin");
  if (!origin) return false;
  return new URL(origin).host === new URL(request.url).host;
}
```

Behind the ingress, `request.url` carries the public host as long as the ingress forwards `Host` (ingress-nginx does). If it doesn't, compare against a configured `APP_ORIGIN` env var instead.

## Webhooks

Webhooks aren't cookie-authenticated. Verify the provider's signature over the raw body (`await request.text()` before parsing), with a constant-time comparison, and reject stale timestamps. Then parse with valibot.

## Proxy redirect (UX only)

```ts
// in proxy.ts: nextidp's proxy around the template's CSP function
export const proxy = auth.proxy({ protect: ["/app"], next: withCsp });
```

Signed-out visitors of `/app/…` go to sign in and come back, and tokens are refreshed before they expire. This saves a round trip and keeps sessions fresh. It is not the authorisation check: the data functions above are. The whole file is in `next-identity-server`'s [nextjs-app.md](../../next-identity-server/references/nextjs-app.md).
