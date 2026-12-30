# Content Security Policy

The template's `apps/<app>/src/proxy.ts` is the source of truth. This page explains it line by line.

## The policy (production)

```
default-src 'self';
script-src 'self' 'nonce-{nonce}' 'strict-dynamic';
style-src 'self' 'nonce-{nonce}';
style-src-attr 'unsafe-inline';
img-src 'self' blob: data:;
font-src 'self';
connect-src 'self';
worker-src 'self' blob:;
object-src 'none';
base-uri 'self';
form-action 'self';
frame-ancestors 'none'
```

| Directive | Why |
|---|---|
| `script-src 'nonce-…' 'strict-dynamic'` | Next stamps the nonce on its scripts; `strict-dynamic` lets those load their chunks. No host allowlists to maintain. |
| `style-src 'self' 'nonce-…'` | The app's and nuvui's stylesheets, plus the `<style>` elements nuvui writes at run time, which take the nonce: `ScrollArea`'s, and CodeMirror's for `CodeEditor` and `DiffEditor` (`@nuvui/editor/code`). Pass each `nonce={nonce}`, or their styles are blocked and the editor draws unstyled. |
| `style-src-attr 'unsafe-inline'` | nuvui (and Radix, Recharts) set `style` attributes during server rendering: progress width, slider position, chart colors. Without it they're dropped. A `style` attribute can't select other elements, so it can't exfiltrate page content. |
| `img-src blob: data:` | `blob:` for nuvui previews and QR/barcode PNG export; `data:` for small inline images and `next/image` blur placeholders. |
| `worker-src blob:` | `@nuvui/map` starts MapLibre's worker from a blob, and so does hls.js for `@nuvui/media` streams. Drop it if the app has neither. |
| `object-src 'none'`, `base-uri 'self'` | Close two classic injection paths. |
| `form-action 'self'` | Forms (and Server Actions) post only to this origin. The browser applies it to the redirects after a post too, which is why an app with "Sign out everywhere" adds the auth server's origin (below). |
| `frame-ancestors 'none'` | No one can frame the app (clickjacking). Replaces `X-Frame-Options`. |

In development the proxy adds `'unsafe-eval'` to `script-src` (React's dev tooling needs it) and uses `'unsafe-inline'` for `style-src` (dev CSS injection). Never in production.

## Adding a third party

| Need | Change |
|---|---|
| API calls from the browser to `api.example.com` | `connect-src 'self' https://api.example.com` |
| Map tiles from a provider | its host in `connect-src` and `img-src` |
| Images from a CDN | its host in `img-src` (and `images.remotePatterns`) |
| Video or audio files with `@nuvui/media` | none from this origin (`default-src 'self'` covers it); from a CDN, `media-src 'self' https://cdn.example.com`, and its host in `img-src` for a thumbnails picture |
| HLS or DASH streams with `@nuvui/media` | add `blob:` to `media-src`; keep `worker-src blob:` for hls.js, or pass `hlsConfig={{ enableWorker: false }}` |
| `computePeaks` on a file from elsewhere | that file's host in `connect-src` |
| 3D models with `@nuvui/3d` from this origin | nothing (`connect-src 'self'` covers the fetch); from a CDN, its host in `connect-src` |
| `@nuvui/3d` with textures packed in the file, or files the person picks | add `blob:` to `connect-src` (and to `img-src`, already there, for Safari before 17) |
| `@nuvui/3d` with a glTF that embeds its files as `data:` addresses | add `data:` to `connect-src` |
| `@nuvui/3d` with Meshopt compression | `'wasm-unsafe-eval'` in `script-src` (below). It allows compiling WebAssembly, not running strings as script |
| `@nuvui/3d` with KTX2 textures | don't: the transcoder needs `'unsafe-eval'`, which we never allow in production. Re-export with Meshopt |
| `@nuvui/backgrounds`, `@nuvui/flow` | nothing |
| `@nuvui/scheduler` | nothing new, but keep `style-src-attr 'unsafe-inline'`: each event's place, size and color are `style` attributes. Without it, a server-rendered calendar stacks its events at the top of the day, uncolored, until they're next drawn |
| `@nuvui/chat` voice messages (`PromptInputVoice`), or audio files in `PromptInput` | `media-src 'self' blob:`: a recording, or a picked audio file, plays from a `blob:` address before it's sent, and without a `media-src` the fallback `default-src 'self'` blocks it. Recording also needs the microphone, which the template's `Permissions-Policy` turns off: set `microphone=(self)` in `next.config.ts`. `PromptInputCamera` needs neither: it's a file input that opens the phone's camera |
| `@nuvui/effects` (openings, pictures that arrive, `SplitFlap`, `HorizonWordmark`) | nothing: no `style` attribute in the HTML, the openings play from the stylesheet and the canvases are drawn from script. Pictures from another origin need that host in `img-src` |
| `@nuvui/org-chart` | keep `style-src-attr 'unsafe-inline'`: each card's place and size are a `style` attribute, and without it a server-rendered chart piles its cards in one corner. People's photos (`avatar`) from another origin need that host in `img-src` |
| Sign-in with Next-Identity Server (nextidp) | `form-action 'self' <the issuer's origin>`, built from `IDP_ISSUER`: "Sign out everywhere" posts to `/auth/logout`, which redirects to the auth server. Sign-in itself is a link and needs nothing. Wrap this file's function in `auth.proxy({ next })` (`next-identity-server`). People's pictures from another host need it in `img-src` |
| A third-party script | load it with `next/script` and `nonce={nonce}`; `strict-dynamic` covers what it loads |
| Embedding in your own other app | `frame-ancestors https://admin.example.com` |

Add exact hosts. Never `https:` or `*`.

### A directive only some pages need

A policy belongs to the document the browser loaded first. After that, the App Router navigates on the client and the policy doesn't change, so a directive added in `proxy.ts` only for `/models/*` is missing when someone clicks through to a model from the home page, and the viewer fails there but works on reload. So add it to the whole app's policy, and only when the app uses it:

```ts
// apps/<app>/src/proxy.ts: the app shows Meshopt-compressed models (@nuvui/3d)
`script-src 'self' 'nonce-${nonce}' 'strict-dynamic' 'wasm-unsafe-eval'${isDev ? " 'unsafe-eval'" : ""}`,
```

Write the reason in a comment beside it. Remove it when the last such model goes.

## The nonce in components

- Server Components: `(await headers()).get("x-nonce")`.
- Client Components: the template's `NonceProvider` in the root layout puts it in context; `useNonce()` reads it.

```tsx
"use client";
import { ScrollArea } from "@nuvui/react";
import { useNonce } from "@/components/nonce-provider/nonce-provider";

export function LogPanel({ lines }: { lines: string[] }) {
  return <ScrollArea nonce={useNonce()} className="log-panel">{/* … */}</ScrollArea>;
}
```

## Why the app renders per request

A nonce is a fresh value per response. A page prerendered at build time (a Cache Components static shell, or a fully static page) was rendered before any request existed, so its scripts carry no nonce and the browser blocks them. Next's docs say it directly: nonce-based CSP and static shells don't mix.

The template resolves it by reading the nonce in the root layout and setting `export const instant = false` there, which tells Cache Components that blocking on request data is intended. Every page then renders per request; `"use cache"` still caches the data and component output underneath.

If a public, mostly static site is ever more important than a strict CSP, the alternatives are:

- `experimental.sri` (build-time hashes for Next's scripts, keeps static pages; experimental, and Turbopack support is unconfirmed), or
- a CSP without nonces (`script-src 'self'` plus hashes), which Next's inline bootstrap scripts don't satisfy.

Neither is the default. Decide per app and write the reason in the app's `CLAUDE.md`.

## Checking it

```sh
curl -s -D headers.txt -o page.html http://localhost:3000/
grep -i content-security-policy headers.txt
grep -o 'nonce="[^"]*"' page.html | sort -u   # one value, on every script
```

In the browser, the console reports every blocked resource as a CSP violation. Load each main screen once with DevTools open after changing the policy.

## The file

<!-- template: apps/__APP__/src/proxy.ts -->
```ts
import { type NextRequest, NextResponse } from "next/server";

// A fresh nonce per request, sent as the Content-Security-Policy. Next reads the nonce from
// the request's CSP header and puts it on its own scripts; the root layout reads x-nonce for
// anything else that needs it (nuvui's ScrollArea and code editors, next/script).
export function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const isDev = process.env.NODE_ENV === "development";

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
    "form-action 'self'",
    "frame-ancestors 'none'",
  ].join("; ");

  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-nonce", nonce);
  requestHeaders.set("Content-Security-Policy", csp);

  const response = NextResponse.next({ request: { headers: requestHeaders } });
  response.headers.set("Content-Security-Policy", csp);
  return response;
}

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
