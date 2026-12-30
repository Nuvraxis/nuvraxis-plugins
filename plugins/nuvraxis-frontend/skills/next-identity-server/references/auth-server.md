# The auth server

Next-Identity Server is a Next.js 16 app with Better Auth, PostgreSQL 17 and Drizzle, built on nuvui and shipped as a multi-arch image and a Helm chart, the same way as our apps. One server serves every app; each app is a client of it. The [guide](https://sajanv88.github.io/next-identity-server/docs/) has every step with screenshots; this page is what an app's developer needs from it.

## What it gives every app

- Sign-up with email confirmation, passwords, magic links, password reset.
- Social sign-in (Google, Microsoft, GitHub, any OIDC provider), each on when its keys are set.
- Single sign-on for companies: each signs its people in through its own identity provider (Okta, Entra ID, Google Workspace, Keycloak), over SAML or OpenID Connect. Admins add them on **/admin/sso**; they aren't settings. A sign-in link with `loginHint` sends such a person straight there.
- Two-factor with an authenticator app, and backup codes. Admins can require it per person, or for every admin (`TWO_FACTOR_REQUIRED_FOR_ADMINS`).
- Passkeys, with `PASSKEYS=true`: added on My profile, then used to sign in. They're tied to the host of `BETTER_AUTH_URL` (or `PASSKEY_RP_ID`, a parent domain), so that host can't change later without breaking every passkey.
- Sign-in pages, profile and emails in English, Dutch and Tamil: admins turn languages on (`LOCALES`, **/admin/languages**), people pick one in a menu, and an app asks with `uiLocales`.
- My profile: password, two-factor, passkeys, and every device signed in, with sign-out per device.
- Admin pages: an overview, clients (apps), users (disable, sign out everywhere, roles, delete), companies' identity providers, trusted origins, languages, organizations, and requests from services. Since 1.11, who has access to which app, and an activity log of sign-ins and admin changes, exported to Excel.
- Directory sync since 1.12, with `SCIM=true`: an organization's Okta or Entra ID creates, changes and turns off its people's accounts over SCIM 2.0, and pushes its groups (see [apis-and-tokens.md](apis-and-tokens.md)).
- OIDC: the code flow with PKCE (required on every sign-in), rotating refresh tokens (reuse revokes the family), consent, PAR, RP-initiated logout, back-channel logout, JWT access tokens per API, client credentials, token exchange, MCP client registration.
- Defaults: ID and access tokens last 10 minutes, refresh tokens 30 days; rate limits on sign-in, sign-up, codes, tokens and email.

Endpoints, all from `<issuer>/.well-known/openid-configuration`: `/api/auth/oauth2/authorize`, `/par`, `/token`, `/userinfo`, `/revoke`, `/introspect`, `/end-session`, and the keys at `/jwks` (RS256). nextidp reads discovery; an app never hard-codes them.

## Registering an app

**From a file** (preferred, the same in every environment): declare the clients in JSON and run `pnpm clients:provision clients.json` in the server's repository with `PROVISION_ADMIN_EMAIL` set to an admin. It creates what's missing, updates what changed, never deletes, and prints each new secret once.

```json
{
  "clients": [
    {
      "type": "web",
      "name": "Orders",
      "redirectUris": ["https://orders.example.com/auth/callback"],
      "postLogoutRedirectUris": ["https://orders.example.com/"],
      "backchannelLogoutUri": "https://orders.example.com/auth/backchannel-logout",
      "firstParty": true,
      "scopes": ["orders"],
      "resources": ["https://api.example.com"]
    },
    {
      "type": "machine",
      "name": "Orders jobs",
      "scopes": ["orders"],
      "resources": ["https://api.example.com"]
    }
  ]
}
```

- `web`: signs people in. Its redirect URI is nextidp's callback, `/auth/callback`, exactly, https in production. `firstParty` skips the consent screen: only for our own apps. `backchannelLogoutUri` only with a session store in the app.
- `machine`: a service calling APIs as itself. No redirect URI; it can't sign anyone in.
- `scopes`: the API scopes it may ask for, beside the four of OpenID Connect (`openid`, `profile`, `email`, `offline_access`). Anything else is refused with `invalid_scope`.
- `resources`: the APIs it may get tokens for. Anything else is refused with `invalid_target`.
- `tokenExchange`: only for an MCP server that calls APIs for the person (see [apis-and-tokens.md](apis-and-tokens.md)).

**By hand:** sign in as an admin, **OIDC clients** → New client: name, confidential, redirect URIs one per line. The secret is shown once and stored hashed; lost means **Rotate secret**, which stops the old one at once.

Each environment (local, main, production) is its own client with its own redirect URI and secret.

## Server settings an app depends on

| Setting | For the app |
|---|---|
| `BETTER_AUTH_URL` | The issuer: the app's `IDP_ISSUER`. https in production, no path. |
| `TRUSTED_ORIGINS` | Every app origin, comma-separated, exact. Add the app's when registering it, here or on **/admin/origins**, where admins add origins beside the deployment's (and can't remove those). |
| `OAUTH_RESOURCES` | The APIs, by URI: `https://api.example.com`, an MCP server as `https://mcp.example.com/mcp mcp`, a shorter lifetime as `https://pay.example.com access=5m refresh=8h`. An API's `IDP_AUDIENCE` is its entry here, exactly. |
| `OAUTH_API_SCOPES` | The API scopes, e.g. `orders,crm`. Shown in words on the consent screen. |
| `ACCESS_TOKEN_LIFETIME`, `ID_TOKEN_LIFETIME`, `REFRESH_TOKEN_LIFETIME` | `15m`, `8h`, `30d`. nextidp refreshes before the access token expires. |
| `COOKIE_DOMAIN` | Shares the server's own session cookie with sibling subdomains. Not needed for OIDC apps: leave it empty. |
| `MCP_CLIENT_HOSTS`, `CLIENT_REGISTRATION` | MCP clients signing in (see [apis-and-tokens.md](apis-and-tokens.md)). |
| `MANAGEMENT_API` | `true` for services that manage accounts. |
| `ORGANIZATION_API` | `true`, with `MANAGEMENT_API`, for a platform whose customers are companies (see [apis-and-tokens.md](apis-and-tokens.md)). |
| `SCIM`, `SCIM_TOKEN_SECRET` | `true` serves directory sync at `/api/auth/scim/v2`; needs `ORGANIZATION_API`. The secret is at least 32 random characters, not `BETTER_AUTH_SECRET`, and keys the stored token digests: changing it stops every directory's token. |
| `PASSKEYS`, `PASSKEY_RP_ID` | `true` turns passkeys on. Choose the host before the first passkey is made. |
| `LOCALES`, `DEFAULT_LOCALE` | The languages people may see (`en`, `nl`, `ta`) and the default; English only unless set. What an app's `uiLocales` can pick from. |

## Running it locally

You need Docker, Node 26 and pnpm 12, as for our apps.

```sh
git clone https://github.com/sajanv88/next-identity-server.git && cd next-identity-server
pnpm install
cp .env.example .env      # set BETTER_AUTH_SECRET (openssl rand -base64 32) and SEED_ADMIN_PASSWORD (12+)
docker compose up -d      # PostgreSQL 17 on 127.0.0.1; POSTGRES_PORT=… if 5432 is taken, and match DATABASE_URL
pnpm db:migrate
pnpm db:seed              # admin@localtest.me with SEED_ADMIN_PASSWORD, and its example app
pnpm dev                  # auth server http://auth.localtest.me:3000, its example app :3001, its site :3002
```

`*.localtest.me` resolves to your own machine, so the server and the app get real host names without editing the hosts file. Emails are printed in the terminal, links included. Passkeys need https even locally (`BETTER_AUTH_URL=https://auth.localtest.me:3000` and an mkcert certificate for that name): the server's README has the commands.

Then for your app, on a port the server's apps don't use:

1. Add `http://app.localtest.me:3100` on **/admin/origins** (signed in as the seeded admin), or to the server's `TRUSTED_ORIGINS` in its `.env` and restart it.
2. Register a confidential client with the redirect URI `http://app.localtest.me:3100/auth/callback` and the post-logout URI `http://app.localtest.me:3100/` (sign in at http://auth.localtest.me:3000 as the seeded admin, **OIDC clients**, or a local provisioning file).
3. `apps/<app>/.env.local`:
   ```sh
   IDP_ISSUER=http://auth.localtest.me:3000
   IDP_CLIENT_ID=…
   IDP_CLIENT_SECRET=…
   IDP_APP_URL=http://app.localtest.me:3100
   IDP_SECRET=…   # openssl rand -base64 32
   ```
4. `pnpm --filter <app> dev --port 3100`, and open http://app.localtest.me:3100 (not `localhost`: the cookie belongs to the host in `IDP_APP_URL`).

## Deploying it

- The image `ghcr.io/sajanv88/auth-server:vX.Y.Z` and the chart `oci://ghcr.io/sajanv88/charts/auth-server` at the same version, both public.
- Production needs https, SMTP and PostgreSQL 17 with TLS (`sslmode=verify-full`).
- The chart reads one existing Secret (`existingSecret`, `auth-server-secrets` by default) with `BETTER_AUTH_SECRET`, `DATABASE_URL`, `SMTP_PASSWORD` and each provider's secret. Everything else goes in `config`.
- With Argo CD, migrations run as a PreSync Job; with plain Helm, run them before an upgrade that changes the schema.
- The first admin: sign up, then `update users set role = 'admin' where email = '…';`.
- Keep `BETTER_AUTH_SECRET` stable: it encrypts the token-signing key in the database. A different value makes the token endpoint answer 500 until the `jwks` rows are deleted.
- Set `TRUSTED_PROXIES` to the ingress pods' network, or every request shares one rate limit.

Pick the version from the [latest release](https://github.com/sajanv88/next-identity-server/releases/latest), and read its notes before upgrading.
