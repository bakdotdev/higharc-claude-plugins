---
name: ha-design-app
description: Use when building, planning, or modifying a static webapp intended for Higharc's internal Sandbox app uploader (tools.hafds.dev → Sandbox). Triggers when the user mentions "Higharc sandbox", "ha-design-app", "sandbox app", "upload to sandbox", "tools.hafds.dev", or asks to build a static HTML/zip app intended to run in that environment, or asks to add features (chat, auth, API calls, PWA) to one. Covers the file layout the extractor expects, what browser features are available, secret/API-key patterns, and common pitfalls. Read this BEFORE generating code targeting that sandbox.
---

# Higharc Sandbox App Guide

## What this sandbox is

Higharc's Sandbox is a **statically-hosted, browser-only app host** for internal employee uploads. It lives inside the `tools-higharc-design` desktop ("tools.hafds.dev → Sandbox app"). Any logged-in employee can upload a `.html` or `.zip` and immediately get a live, shareable launch URL.

**A note on "static":** "static" describes how the *server* delivers files — pre-built, no server-side execution. It does **not** describe what your app can do. A sandbox app can be richly dynamic: chatbots, real-time UI, streaming LLM responses, fetch from any CORS-permitting API, IndexedDB, WebSockets, WebGL, you name it. The runtime is just JavaScript in the browser. So "static app" in this context means "no server-side code in the sandbox host" — your app is free to be as interactive as you like, it just runs entirely client-side.

The sandbox doesn't bundle, transpile, or build anything for you. The bytes you upload are exactly what the browser fetches. If you want to use a bundler (Vite, Webpack, etc.) you run it locally and upload the build output.

Key constraints to keep in mind from the start:

- **Pre-built files only.** No server-side code, no DB, no custom HTTP headers. If a feature needs a backend, you ship a separate backend or use someone else's hosted API. Bundling happens on your machine, not in the host.
- **Single-file is preferred when the app is simple.** A self-contained `.html` (CSS in `<style>`, JS in `<script>`, libraries imported from CDN) is the most ergonomic shape and what the uploader most often expects. Reach for a `.zip` only when the app has enough complexity to justify multiple files.
- **Per-launch URL** at `/sandbox-host/<token>/<appId>/<path>`, served from the same origin as the host site. Tokens are HMAC-signed and expire after 30 minutes.
- **50 MB total / 200 file cap** per upload.
- **Trusted-employee isolation model** — everyone uploading is authenticated, so the sandbox is intentionally permissive (clipboard, fullscreen, camera, USB, etc. are all allowed). Don't treat it as a public-internet sandbox.

## Single-file HTML vs zip — which to ship

The uploader accepts both `.html` and `.zip`. Default to a single `.html` file unless you have a concrete reason to split things up.

### Prefer a single `.html` file when

- The whole app is < ~500 lines of HTML + CSS + JS combined.
- You're prototyping or sharing a demo where the source IS the deliverable.
- You don't need a build step (no JSX, no TypeScript compilation, no Tailwind compilation if you're using the CDN build).
- Dependencies come from CDNs (`<script src="https://cdn.jsdelivr.net/...">` or ESM `import` from `esm.sh` / jsdelivr `+esm`).

A canonical single-file app looks like this:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>My App</title>

    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600;9..40,700&display=swap"
    />

    <!-- Tailwind (CDN, no build step) — optional -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>

    <!-- Markdown rendering — optional -->
    <script src="https://cdn.jsdelivr.net/npm/marked@12/marked.min.js"></script>

    <style>
      body { font-family: "DM Sans", ui-sans-serif, system-ui, sans-serif;
             background: #171717; color: #EBEBEB; }
      /* …rest of your inline styles… */
    </style>
  </head>
  <body class="min-h-screen p-6">
    <main id="app">…</main>

    <!-- Module-style inline script so you can use top-level await
         and ES module imports from CDNs. -->
    <script type="module">
      // Vanilla Anthropic call — the host's sandbox-sdk.js intercepts
      // window.fetch so this works with no auth header. See Pattern A.
      const r = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-haiku-4-5",
          max_tokens: 1024,
          messages: [{ role: "user", content: "hi" }],
        }),
      });
      const data = await r.json();
      document.getElementById("app").innerHTML =
        marked.parse(data.content[0].text);
    </script>
  </body>
</html>
```

That's a complete sandbox app: one upload, no extraction step, no relative-path footguns, easy to read and diff.

### Reach for a `.zip` when

- You have a build step (Vite/Webpack/Next.js static export emitting hashed chunks, code-split bundles, etc.).
- You need image / font / data assets that can't reasonably be base64-inlined.
- You're shipping a multi-page app with real navigation across distinct HTML files.
- You want a Service Worker (`./sw.js` must be a separate file at a stable URL).

When you do go to zip, the file layout rules below apply.



The zip extractor (`packages/convex-backend/convex/lib/zipExtract.ts`) does these things automatically — design your project around them, not against them:

1. **Strips a single common root folder.** Whether you zip `myapp/` or its contents, the result is the same. Don't fight this.
2. **Filters macOS/Windows cruft.** `__MACOSX/`, `._*` AppleDouble files, `.DS_Store`, `Thumbs.db` are dropped silently.
3. **Picks the entry HTML** by basename — `index.html` (case-insensitive), then shallowest depth, then alphabetical. Always include an `index.html` somewhere; preferably at the root.
4. **Whitelists** these extensions; everything else is dropped (and surfaced as "flagged"):
   `html css js mjs json svg png jpg jpeg gif webp ico woff woff2 ttf otf map txt wasm`
5. **Rejects** zip-slip, backslash separators, oversized entries, encrypted/multi-volume archives, and CRC-mismatched archives with clear errors.

If you need a file extension that isn't whitelisted (xml, mp3, mp4, webmanifest, etc.), it'll be silently dropped. Inline the data, change the extension, or request that the whitelist be extended.

## Path rules — the #1 source of breakage

The browser resolves relative URLs against the document URL, which has the prefix `/sandbox-host/<token>/<appId>/`. Two rules:

- **Always use relative paths** — `./css/main.css`, `../foo/bar.js`. They resolve correctly against the document URL.
- **Never use root-relative paths** — `/css/main.css` drops the entire prefix and 404s. This is the most common reason a "working locally" build breaks in the sandbox.

For bundlers, configure them to emit relative paths:

| Tool | Config |
|---|---|
| Vite | `base: './'` in `vite.config.ts` |
| esbuild | `--public-path=./` |
| webpack | `output.publicPath: './'` |
| Parcel | `--public-url=./` |
| Create React App | `"homepage": "."` in `package.json` |
| Next.js (static export) | `assetPrefix: '.'` and `basePath` left unset |

The host **does** support these conveniences:

- **Directory-style URLs** — `/pages/` resolves to `pages/index.html`. Extension-less paths get the same treatment.
- **SPA fallback** — a 404 with `Accept: text/html` (i.e., a navigation, not an asset fetch) serves `entryPath`. So `BrowserRouter` survives refreshes and deep links. Asset 404s still 404, so this doesn't mask broken `<script>` URLs.

## What works in the sandbox

The iframe element grants `allow-scripts allow-same-origin allow-forms allow-popups allow-modals allow-downloads allow-pointer-lock allow-top-navigation-by-user-activation allow-presentation allow-popups-to-escape-sandbox allow-storage-access-by-user-activation allow-orientation-lock`, with a Permissions-Policy `allow=` granting the iframe the right to *request* most APIs (cameras still trigger user prompts). Practically:

- **All modern JS** — ES modules, dynamic `import()`, top-level await, `eval()` / `new Function()` (no `script-src` CSP).
- **Storage** — `localStorage`, `sessionStorage`, IndexedDB, cookies. (See isolation note below.)
- **Network** — same-origin `fetch()` to peer assets, cross-origin `fetch()` to any CORS-permitting API, WebSockets, EventSource (SSE), `postMessage` to the parent.
- **Rendering** — Canvas 2D, WebGL, WebAssembly, Web Workers (`type: 'module'`), Service Workers (scoped to the per-launch URL).
- **History API** — `pushState`/`replaceState`. Combined with the SPA fallback, refresh-safe BrowserRouter works.
- **Media & sensors** — `requestFullscreen`, pointer lock, autoplay, encrypted-media (DRM), camera/microphone (with prompt), geolocation, accelerometer/gyroscope/magnetometer, screen-wake-lock, Web Share, Web MIDI, WebXR.
- **Hardware (Chrome-only)** — Web USB, Web Serial, Web HID, Web Bluetooth.
- **UX** — `alert`/`confirm`/`prompt`, `<a download>`, JS-triggered file downloads, clipboard read & write, forms, popups (which can escape the sandbox to act as full new tabs).
- **External resources** — fonts from Google Fonts, scripts from any CDN (jsdelivr, esm.sh, unpkg). Both classic `<script src>` and ESM `import` from CDN URLs work.
- **User-clicked top navigation** — links/buttons can navigate the parent tab when the click is a real user gesture.

## What doesn't work

- **Top-level navigation without user activation.** Scripts can't auto-redirect the parent tab. If you need a "go back to desktop" button, attach it to a click handler.
- **Custom HTTP headers, cookies set with `Domain=` overrides, custom MIME types** — the host sets the Content-Type from the file extension and sends `X-Content-Type-Options: nosniff`, so your file's extension must match its content.
- **Service workers escalating scope upward.** The host doesn't send `Service-Worker-Allowed`, so `register('./sw.js')` is scoped to the launch URL and can't intercept the host site or other apps.
- **Persistent server state.** No DBs, no FS, no env vars. Hold state in localStorage/IDB or call out to your own backend.
- **Background tasks beyond the page lifecycle** unless you've registered a Service Worker (and even then, browsers throttle SW work aggressively in this context).

## Cross-app isolation — important caveats

Because all sandbox apps are served from the same origin (e.g. `tools.hafds.dev`), the browser treats them as the **same origin** for storage purposes. This means:

- `localStorage`, `sessionStorage`, IndexedDB **leak across apps.** App A can read App B's storage if it knows the keys.
- `document.cookie` defaults to host-wide path/domain — same leakage.
- A Service Worker registered by App A is scoped to App A's launch URL, so SW interception is isolated, but the *registration record* persists in the browser per-origin until cleared.

**Practical advice for what you build:**
- Don't store anything sensitive in localStorage that another sandbox app shouldn't see.
- Namespace keys explicitly: `localStorage.setItem("myapp:settings", …)` not `localStorage.setItem("settings", …)`.
- Treat the sandbox as a single-tenant scratch space, not as an isolation boundary.

## What the host auto-injects

The host route streams uploaded HTML through a small post-processor before serving. Two pieces are inserted at the top of `<head>`:

```html
<style data-slot="sandbox-baseline">html,body{height:100%;margin:0}</style>
<script src="/sandbox-sdk.js"></script>
```

App-supplied styles and scripts load *after*, so anything you set in your own `<head>` overrides ours. Practical implications:

- **Inner scroll containers work.** You don't have to set `html, body { height: 100% }` yourself — the baseline does it. If you want a fixed-height splash with no scroll, set `html, body { overflow: hidden }` in your CSS and you'll override the baseline.
- **The SDK is always loaded.** You don't need `<script src="/sandbox-sdk.js"></script>` in your HTML — but including it is safe (the SDK guards against double-install).
- **`fetch` is wrapped.** The SDK installs a transparent interceptor on `window.fetch` so vanilla apps can POST to `https://api.anthropic.com/v1/messages` and have credentials + bridging applied automatically (see Pattern A below).
- **Console + errors forward to the parent.** `console.error/warn/info`, uncaught exceptions, and unhandled rejections inside the iframe re-emit on the parent's DevTools console with a `[sandbox/<app-name>]` prefix. Debug the iframe without opening a separate inspector context.

## API keys & secrets — the only correct patterns

**Static hosting cannot keep secrets.** Anything in your uploaded files is publicly readable by anyone who opens DevTools. Do **not** bake API keys, OAuth client secrets, or anything sensitive into the upload.

Five patterns, in order of preference:

### Pattern A (preferred for Anthropic/MCP): write vanilla code, the bridge handles the rest

The SDK installs a `fetch` interceptor that catches POSTs to `https://api.anthropic.com/v1/messages` and reroutes them through the sandbox bridge. **Apps shipped with the official Anthropic SDK or hand-rolled `fetch` calls work without modification** — no auth header in your code, no `mcp_servers` token to inject, no SDK awareness needed. Just write the code as if you were calling Anthropic directly.

```html
<!doctype html>
<head><!-- no script tag needed; the host injects sandbox-sdk.js --></head>
<body>
  <script>
    const r = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "claude-haiku-4-5",
        max_tokens: 1024,
        messages: [{ role: "user", content: "hi" }],
        // For Notion access (or any other MCP server), pass mcp_servers
        // exactly as you would direct-to-Anthropic. The interceptor maps
        // each server URL to its bridge service slug.
        mcp_servers: [
          { type: "url", url: "https://mcp.notion.com/mcp", name: "notion" },
        ],
      }),
    });
    const data = await r.json();   // SSE is reassembled into Anthropic's
                                   // non-streaming JSON shape automatically.
    output.textContent = data.content
      .filter((b) => b.type === "text")
      .map((b) => b.text)
      .join("\n");
  </script>
</body>
```

What the interceptor does behind the scenes:
- Strips any client-supplied `x-api-key` (you don't have one anyway).
- Maps each `mcp_servers[i].url` to the bridge's service slug (`mcp.notion.com` → `notion`).
- POSTs to `/api/sandbox-bridge/anthropic` with the launch token + a translated payload.
- The bridge resolves the company Anthropic key and the configured Notion auth, calls upstream Anthropic, and streams the SSE response back.
- The interceptor reassembles the SSE stream into the non-streaming JSON shape `r.json()` expects, including all `content` blocks (text, `mcp_tool_use`, `mcp_tool_result`).

Caveats:
- **Streaming responses (`stream: true` + `body.getReader()`)** aren't transparently passed through — the interceptor assembles SSE → JSON. If you need streamed output, use Pattern B's `SandboxBridge.anthropicChatStream`.
- **Unknown model IDs silently downgrade to `claude-haiku-4-5`.** See "Anthropic model selection" below — the bridge enforces a strict allowlist.

### Pattern B (explicit Anthropic): SandboxBridge.anthropicChatStream / .anthropicChat

Use when you want streaming UI, when you need to inspect SSE events directly, or when you prefer being explicit about which sandbox path you're on. Same routing as Pattern A — same credentials, same model resolution, same MCP service mapping — just an explicit API.

```html
<script src="/sandbox-sdk.js"></script>
<script>
  for await (const ev of SandboxBridge.anthropicChatStream({
    model: "claude-haiku-4-5",
    messages: [{ role: "user", content: "hi" }],
    max_tokens: 1024,
    mcpServices: ["notion"],          // omit if no MCP needed
    // system: "You are concise.",     // optional
  })) {
    if (ev.type === "content_block_delta" && ev.delta?.type === "text_delta") {
      output.textContent += ev.delta.text;
    }
  }
</script>
```

`anthropicChat({...})` returns the assembled text in one shot if you don't want streaming.

**Supported `mcpServices` slugs:** `notion`, `scribe`, `linear`. All three are OAuth-connected from the Higharc OS Profile dialog → Connections tab and surface the same bridge contract. You can request multiple in one call (`mcpServices: ["notion", "linear"]`) — Anthropic will route tool calls to whichever server makes sense for the prompt.

### Pattern C (cheap, non-Anthropic): SandboxBridge.chat — shared company OpenRouter key

Use when you don't need MCP or Anthropic-specific features and want the cheapest path. Routes to OpenRouter with the company key. Defaults to `google/gemini-3.1-flash-lite` — fine for short summarization, classification, generation, etc. Zero per-user setup.

```html
<script src="/sandbox-sdk.js"></script>
<script>
  // Returns assembled text.
  const reply = await SandboxBridge.chat({
    messages: [{ role: "user", content: "hi" }],
    max_tokens: 1024,
    // model: "anthropic/claude-haiku-4-5",  // optional OpenRouter ID
    // system: "You are concise.",
    // temperature: 0.7,
  });

  // Or stream plain text chunks:
  for await (const chunk of SandboxBridge.chatStream({ messages })) {
    output.textContent += chunk;
  }
</script>
```

**Important:** OpenRouter strips Anthropic's `mcp_servers` parameter even when routing through Anthropic-direct. So this path **cannot** access Notion / GitHub / any MCP server. If you need MCP, use Pattern A or B.

For dev-mode (claude.ai artifact preview, localhost): mint a key at `tools.hafds.dev → profile → API Keys`, then `SandboxBridge.devKey({ haKey: "ha_dev_..." })` at the top of your script. The `devKey` call is a no-op inside the sandbox — safe to leave in shipped code.

### Pattern D (fallback): per-user key in `localStorage` for non-bridge services

Use only when the service you need isn't yet supported by the bridge AND you don't want to extend it. Otherwise prefer A/B/C — they're safer (encrypted at rest in the user vault, no cross-app leakage), reusable (one token serves many apps), and the user already knows where to manage tokens.

```js
function getApiKey(promptText, storageKey) {
  let k = localStorage.getItem(storageKey);
  if (!k) {
    k = prompt(promptText);
    if (k) {
      k = k.trim();
      localStorage.setItem(storageKey, k);
    }
  }
  return k;
}
```

Namespace with an app prefix (`localStorage.setItem("myapp:openai", k)`) — sandbox apps share origin and storage leaks across them.

### Pattern E: proxy through your own backend

Best when you need OAuth client secrets, bespoke rate limiting, or want to bill API usage to a specific cost center independently of the user. Stand up a Convex HTTP action, Vercel function, or Cloudflare Worker. The uploaded app calls *your* endpoint; the proxy calls the upstream API.

## Anthropic model selection

The bridge enforces a strict allowlist before forwarding to Anthropic. Anything not on the list is silently substituted with `claude-haiku-4-5`. So apps that hardcode retired or fictional model IDs still function — they just lose the original model intent.

| Model ID | When to use |
|---|---|
| `claude-haiku-4-5` | Default. Fast and cheap. Plenty for classification, extraction, simple chat, analytics over Notion data, short generation. |
| `claude-sonnet-4-6` | Coding, reasoning over multi-step problems, writing assistance, agentic loops with multiple tool calls. |
| `claude-opus-4-7` | Reach for it only when you need the deepest reasoning — architectural reviews, hard math/logic, long-context synthesis. Most expensive. |

If your app is "mostly data analytics over Notion" or "answer questions from a knowledge base," default to **Haiku 4.5** — it's the bridge default anyway, and you'll keep costs negligible.

If you ship a model ID that doesn't match any of these (typos, retired snapshots, foreign vendors like `gpt-5`), the bridge swaps it for Haiku 4.5 — your app will work, but tell users they're getting Haiku regardless of what the source code says.

To add a model: have an admin verify it works against the company key, then add the exact ID to `ALLOWED_ANTHROPIC_MODELS` in `packages/convex-backend/convex/sandboxBridge.ts`.

## MCP service access — Notion, Scribe, Linear

All three MCP services are wired the same way. The bridge holds the user's OAuth-issued access token (refreshes it automatically); you just declare which services you need:

```js
SandboxBridge.anthropicChatStream({
  model: "claude-haiku-4-5",
  messages,
  max_tokens: 1024,
  mcpServices: ["notion", "scribe", "linear"],   // any subset
});
```

| Service | MCP endpoint | What it exposes | Auth model |
|---|---|---|---|
| `notion` | `mcp.notion.com/mcp` | Pages, databases, blocks, comments | OAuth (PKCE + DCR). Internal Integration secrets also work as a legacy fallback. |
| `scribe` | `mcp.scribe.com/mcp` | Step-by-step guides, search, browse by team/date | OAuth (PKCE + DCR). |
| `linear` | `mcp.linear.app/mcp` | Issues, projects, cycles, comments, teams | OAuth (PKCE + DCR). |

### How users connect

**Higharc OS → Profile dialog → Connections tab → Connect <Service>.** Each row opens an OAuth popup; once authorized, the bridge can resolve the user's access token on every call (with automatic refresh).

A second entry point exists inside the per-app Services row in the upload dialog and the app's settings dialog — same `ConnectMcpButton`, same flow. Users who haven't connected a service get this affordance inline when they try to run an app that declares it.

### Notion-specific: workspace + share-access matter

Notion has two extra failure modes the other two services don't:

1. **Wrong workspace.** Notion's OAuth screen asks which workspace to authorize. If the user picks their personal workspace but the data lives in the org workspace, every tool call succeeds but the model sees zero pages. Tell users to verify the workspace selector matches where the data lives.
2. **Missing share grants.** Notion integrations only see pages that have been explicitly shared with them. Open the page in Notion → ⋯ menu → **Connections** → confirm the integration is in the list. For databases, share the database container — child pages inherit. If the model says "I searched but couldn't find that page," 90% of the time it's this.

Scribe and Linear inherit OAuth scopes from the user's authorization grant — no per-resource sharing needed.

### Per-app mode (Personal vs Shared)

Each MCP service the app declares gets a per-app mode chosen by the uploader (in the upload dialog and editable from App Settings):

- **`Personal (per user)`** — every user running the app sees their own connection. Best when users work in their own data.
- **`Shared (mine)`** — every user uses the uploader's connection. Best for org-shared resources (e.g., a team-wide Linear board or Notion tracker).

Defaults at upload: if the uploader has connected a service, `Shared (mine)` is auto-selected; otherwise `Personal (per user)`. The Personal default still surfaces a Connect <Service> row inline for users who haven't OAuth'd yet.

## Service modes — Personal / Shared (mine) / Shared (company key)

Each external service the app uses has a per-app **mode** that decides whose credentials power the call. Three options:

| Mode | Whose creds | When to use |
|---|---|---|
| **Personal (per user)** | Each running user's own token | User-specific data, per-user permissions, audit trail per user. |
| **Shared (mine)** | The uploader's stored token | Org-shared resources (e.g., team Notion databases). Every user runs against the uploader's connection. |
| **Shared (company key)** | Admin-managed env var | Available only for services declared as company-eligible in the bridge's `SERVICE_REGISTRY`. Today: **`anthropic`** (uses `ANTHROPIC_API_KEY` from Convex env). Apps using Anthropic get this for free with no per-user setup. |

The Shared (mine) option is hidden for company-eligible services since the company key is the canonical shared path.

### Defaults applied at upload time

When the uploader uploads a new app, the picker auto-selects, per service:

1. **Company-eligible AND env var set** (Anthropic today) → `Shared (company key)`.
2. **Uploader has a personal token / OAuth connection for that service** (e.g. they've Connected Notion) → `Shared (mine)`.
3. **Otherwise** → `Personal (per user)`.

If the uploader doesn't change anything, those defaults are persisted to the app's config when they click Upload. Re-computed at submit time from the latest queries so a slow-resolving Notion connection isn't lost. The picker also appears in `App Settings → External services` for the uploader to change later.

If a service is in `Personal (per user)` mode and a user hasn't granted access for that app, the bridge surfaces `Access denied by user` — the consent dialog the SDK shows on first call adds the grant.

### Setup checklist by app type

| App needs | What the user must do | What you must tell them |
|---|---|---|
| Anthropic LLM only (no MCP) | Nothing — company key handles it. | Nothing. |
| Anthropic + Notion MCP, org-shared data | Uploader: Higharc OS → Profile → Connections → Connect Notion → pick the org workspace → share the relevant databases with the integration. | "Make sure you authorized the org workspace and shared the pages the app reads." |
| Anthropic + Notion MCP, per-user data | Each user: Higharc OS → Profile → Connections → Connect Notion. Uploader sets `notion` mode to Personal. | "First launch will pop up a consent dialog — grant Notion access. Authorize the workspace where your data lives." |
| Anthropic + Scribe MCP | Higharc OS → Profile → Connections → Connect Scribe. OAuth handles everything. | "First launch will pop up a consent dialog — grant Scribe access." |
| Anthropic + Linear MCP | Higharc OS → Profile → Connections → Connect Linear. OAuth handles everything. | "First launch will pop up a consent dialog — grant Linear access." |
| Multiple MCP services in one app | Each service the app declares triggers its own consent on first call. Connect each one ahead of time to skip the popup chain. | "You'll see one consent prompt per service on first launch." |
| OpenRouter (no MCP) via SandboxBridge.chat | Nothing. | Nothing. |
| Some other service via Pattern D (localStorage) | Paste their key when prompted; it stays in browser localStorage. | Tell them where to get the key, and that it's per-browser-per-app. |

## Visual style — basic styling that reads as Higharc

Sandbox apps run inside `tools.hafds.dev`, so a user opens your app from the same chrome they use for every other Higharc internal tool. Apps that pick random colors and radii feel jarring in that context; apps that match the brand palette + scale read as part of the suite. The goal is consistency, not pixel-perfect FDS parity — you don't need the full design system, just a few right values.

### Color palette

Use these exact hex values. Brand green for primary actions, neutral grays for surfaces and text. Reach for the semantic accents (red / blue / orange / yellow) only when there's a meaning behind the color.

| Role | Hex | Notes |
|---|---|---|
| Brand (primary) | `#4CD688` | Use for primary buttons, key accents, links |
| Brand bright | `#00F07C` | Hover or focus glow on the brand color |
| Brand dark | `#17261E` | Deep accent surface |
| Background (dark) | `#171717` | Page background in dark mode |
| Surface (dark) | `#1C1C1C` | Card / panel background |
| Border (dark) | `#242424` | Subtle dividers |
| Foreground (dark) | `#EBEBEB` | Body text on dark |
| Muted-foreground (dark) | `#575757` | Secondary text, captions |
| Background (light) | `#FAFAFA` | Page background in light mode |
| Surface (light) | `#EBEBEB` | Card / panel background |
| Foreground (light) | `#171717` | Body text on light |
| Destructive | `#F55C56` | Errors, delete confirmation |
| Info | `#326CB8` | Neutral signal blue |
| Warning | `#F0C051` | Caution states |

### Spacing scale (4px base)

Stick to multiples of 4px. The Tailwind default scale is the same, so `p-3` (12px) and `gap-4` (16px) compose cleanly with custom CSS.

`4px · 8px · 12px · 16px · 24px · 32px · 48px · 64px`

### Border radius

`4px · 8px · 12px · 16px` for typical surfaces, plus `9999px` for pills/chips. Pick one tier and stay there per surface — mixing `4px` and `12px` arbitrarily makes things look ad-hoc.

### Font sizes & weights

Type ramp is a perfect-fourth scale (ratio 1.3) anchored at a 16px body, with two steps down for captions/labels and five steps up for headings and display. Pixel-rounded:

| Step | Size | Typical use |
|---|---|---|
| −2 | `9px`  | Tiny labels, eyebrow text, table footer captions |
| −1 | `12px` | Hints, badges, secondary metadata |
| 0  | `16px` | **Body / default** |
| +1 | `21px` | Lead paragraphs, large body, small headings |
| +2 | `27px` | h3 |
| +3 | `35px` | h2 |
| +4 | `46px` | h1 |
| +5 | `59px` | Display / hero |

Weights: 400 body, 500 buttons / labels, 600 headings. Headings get a faint negative letter-spacing (`-0.015em`) for crispness.

For Tailwind, declare the ramp once on the theme so `text-base`, `text-lg`, etc. resolve to these exact sizes:

```html
<style type="text/tailwindcss">
  @theme {
    --text-2xs: 9px;
    --text-xs:  12px;
    --text-base: 16px;
    --text-lg:  21px;
    --text-xl:  27px;
    --text-2xl: 35px;
    --text-3xl: 46px;
    --text-4xl: 59px;
  }
</style>
```

### Typography — DM Sans

DM Sans (Google Fonts) is the recommended app font. It feels modern without being ostentatious and pairs cleanly with the FDS aesthetic.

```html
<head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    rel="stylesheet"
    href="https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600;9..40,700&display=swap"
  />
</head>
```

```css
body {
  font-family: "DM Sans", ui-sans-serif, system-ui, -apple-system, sans-serif;
}
code,
pre {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}
```

### Frameworks — Tailwind + shadcn/ui

Both work inside the sandbox; pick based on whether your app has a build step.

**Tailwind (CDN, no build)** — for vanilla static HTML apps. Drop in the v4 browser build and you get the full utility set immediately:

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

You can keep using the hex values above directly in arbitrary-value classes (`bg-[#4CD688]`, `text-[#EBEBEB]`), or define them as theme variables at the top of your stylesheet so utilities like `bg-brand` resolve naturally:

```html
<style type="text/tailwindcss">
  @theme {
    --color-brand: #4CD688;
    --color-surface: #1C1C1C;
    --color-border-soft: #242424;
    --font-sans: "DM Sans", ui-sans-serif, system-ui, sans-serif;
  }
</style>
```

**shadcn/ui** — for sandbox apps with a build step (Vite/React/etc.). It's the recommended component framework: copy-paste React components built on Radix primitives + Tailwind, every component is yours to customize, and the default styling sits cleanly next to FDS. Same color/spacing/font tokens map straight into a shadcn `globals.css`. Install with `npx shadcn@latest init` and add components on demand (`npx shadcn@latest add button card input`).

If you're not using a framework, write small handwritten classes (`.btn`, `.card`, `.input`, `.chip`, `.badge`) that read as the same vocabulary FDS uses — it makes the markup recognizable to anyone who's seen the design system before. The `_tests/test-webapp/css/fds.css` file is a working example you can crib from.

### Icons — Phosphor

**Phosphor Icons is the canonical icon set.** It's what FDS uses (`@phosphor-icons/react` throughout the higharc codebase), and it has the same neutral, flexible aesthetic as DM Sans — six weights (thin, light, regular, bold, fill, duotone), 9000+ icons, consistent stroke. Prefer it over Heroicons, Lucide, Feather, Material Icons, etc., even when those would be one-click cheaper, so the app reads as part of the suite.

**Vanilla static apps (no build) — use the web CDN.** One CSS link per weight you need, then drop `<i>` tags with the `ph` / `ph-bold` / `ph-fill` / `ph-duotone` class plus an icon name:

```html
<head>
  <!-- Pick the weights you actually use. Each weight is ~100 KB; don't load
       all six unless you really need them. -->
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2/src/regular/style.css" />
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2/src/duotone/style.css" />
</head>

<body>
  <i class="ph ph-house"></i>           <!-- regular weight -->
  <i class="ph-duotone ph-rocket"></i>  <!-- duotone -->
  <i class="ph-bold ph-arrow-right"></i><!-- bold -->
  <i class="ph-fill ph-heart"></i>      <!-- filled -->
</body>
```

The icon is a font glyph — size it with `font-size` and color it with `color`:

```css
.icon-md { font-size: 16px; color: var(--foreground); }
.icon-brand { color: #4CD688; }
```

**React/build-step apps — use the npm package.** Same look, but you get tree-shakable imports and a `weight` prop instead of a class:

```jsx
import { House, Rocket, ArrowRight, Heart } from "@phosphor-icons/react";

<House size={16} weight="regular" />
<Rocket size={20} weight="duotone" />
<ArrowRight size={16} weight="bold" />
<Heart size={16} weight="fill" />
```

**Icon conventions used in FDS** — follow these so app icons feel native:

- **Regular** for most inline icons.
- **Duotone** for app-level chrome (toolbar icons, app-launcher tiles, status dots) — adds a brand-tinted second layer.
- **Bold** for navigation arrows, action affordances ("next", "expand").
- **Fill** sparingly, for primary toggle states (a filled heart for "favorited").
- **Size 16** for inline (`font-size: 16px` or `size={16}`). **Size 14** for tight labels. **Size 20–24** for buttons. **Size 32+** for empty-state hero icons.

Browse the full catalog at <https://phosphoricons.com> to find icon names.

### Rendering markdown from LLM output

LLM responses are usually markdown. Render them with `marked` from a CDN — same pattern as `cdn.html` in the test-webapp:

```html
<script src="https://cdn.jsdelivr.net/npm/marked@12/marked.min.js"></script>
<script type="module">
  import { renderMarkdown } from "./js/markdown.js"; // tiny wrapper around marked.parse
  el.innerHTML = renderMarkdown(text);
</script>
```

Style the rendered HTML with prose rules: tight paragraph margins (~`0.5em`), code blocks on the page background with a thin border, links in brand green. The chat.css file in `_tests/test-webapp/` is a working example you can copy.

### What to avoid

- **Don't import `@bakdotdev/fds`** — it's a React package and pulls in too many React-only dependencies to resolve cleanly inside a static sandbox app, even with a build step. Use Tailwind + shadcn or vanilla CSS with the values above.
- **Don't pick arbitrary colors.** Stick to brand green for primary actions and the neutral grays for everything else. Other accents (red / blue / yellow) only when there's a semantic reason.
- **Don't mix radii arbitrarily.** Use the scale (`4 / 8 / 12 / 16` + `pill`) and stay consistent within a surface.
- **Don't load Bootstrap** or other component frameworks with strong visual opinions — they'll fight DM Sans and the brand palette. Tailwind + shadcn is the recommended stack; vanilla CSS with the values above is the fallback.

## Common bridge errors — what they mean

| Bridge response | Cause | Fix |
|---|---|---|
| `Access denied by user` | User dismissed the consent dialog OR the resolveServices flow couldn't find a token for a `Personal` service. | Open profile → Connections → connect the missing service, then re-launch. For Anthropic specifically, this should never happen now — that path is Shared (company key) by default. |
| `Add a <service> token in your profile to use this app` | Service is in `Personal` mode but user has no token for it. | Connect the service from profile → Connections, then re-launch. |
| `App not found (appId=..., no row)` | The launch token references a deleted appId. | Close the stale launcher tab, hard-refresh `tools.hafds.dev`, re-launch. |
| `Company key for 'anthropic' not configured (env var ANTHROPIC_API_KEY unset)` | Admin hasn't set the env var on this Convex deployment. | Admin: `cd packages/convex-backend && npx convex env set ANTHROPIC_API_KEY <key>` (and `--prod` for prod). |
| `Service '<svc>' is not eligible for company mode` | App config says `company` for a service that doesn't declare a `companyKeyEnvVar` in `SERVICE_REGISTRY`. | Open App Settings → External services → switch the service to Personal or Shared (mine). |
| `Anthropic 404: model: <id>` | Should never happen — bridge enforces an allowlist. If it does, the upstream model dropped from Anthropic's catalog. | Check the model ID. If it's on the allowlist but Anthropic dropped it, remove it from `ALLOWED_ANTHROPIC_MODELS`. |

## Recipe: Anthropic Claude chatbot (with Notion MCP)

Two ways to write the same chatbot. Both end up at the same upstream — pick whichever style fits.

**Style 1 — vanilla Anthropic API (Pattern A).** Reads like a textbook Anthropic example. The host's auto-injected SDK quietly intercepts the `fetch` and routes through the bridge. Best when porting an app written elsewhere or generating code that "looks like" Anthropic's docs.

```html
<!doctype html>
<body>
  <div id="out"></div>
  <textarea id="input"></textarea>
  <button id="send">Send</button>
  <script>
    const history = [];
    document.getElementById("send").onclick = async () => {
      const text = document.getElementById("input").value.trim();
      if (!text) return;
      history.push({ role: "user", content: text });
      const bubble = document.createElement("div");
      document.getElementById("out").appendChild(bubble);
      try {
        const r = await fetch("https://api.anthropic.com/v1/messages", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            model: "claude-haiku-4-5",
            max_tokens: 1024,
            messages: history,
            mcp_servers: [
              { type: "url", url: "https://mcp.notion.com/mcp", name: "notion" },
            ],
          }),
        });
        const data = await r.json();
        const reply = (data.content ?? [])
          .filter((b) => b.type === "text")
          .map((b) => b.text)
          .join("\n");
        bubble.textContent = reply;
        history.push({
          role: "assistant",
          content: data.content ?? [{ type: "text", text: reply }],
        });
      } catch (e) {
        bubble.textContent = `Error: ${e.message}`;
      }
    };
  </script>
</body>
```

**Style 2 — explicit SandboxBridge API (Pattern B).** Streams text as it arrives so the bubble fills in progressively. Best for chat UIs where the perceived latency matters.

```html
<!doctype html>
<head><script src="/sandbox-sdk.js"></script></head>
<body>
  <div id="out"></div>
  <textarea id="input"></textarea>
  <button id="send">Send</button>
  <script>
    const history = [];
    document.getElementById("send").onclick = async () => {
      const text = document.getElementById("input").value.trim();
      if (!text) return;
      history.push({ role: "user", content: text });
      const bubble = document.createElement("div");
      document.getElementById("out").appendChild(bubble);
      let assembled = "";
      try {
        for await (const ev of SandboxBridge.anthropicChatStream({
          model: "claude-haiku-4-5",
          messages: history,
          max_tokens: 1024,
          mcpServices: ["notion"],
        })) {
          if (ev.type === "content_block_delta" && ev.delta?.type === "text_delta") {
            assembled += ev.delta.text;
            bubble.textContent = assembled;
          }
        }
        history.push({ role: "assistant", content: assembled });
      } catch (e) {
        bubble.textContent = `Error: ${e.message}`;
      }
    };
  </script>
</body>
```

For OpenAI or other services not yet in the bridge's `SERVICE_REGISTRY`, fall back to Pattern D (per-user `localStorage` + direct fetch) or have an admin extend the bridge.

**Model picks for chat apps:**
- Default to `claude-haiku-4-5` — cheapest, fastest, plenty for question-answering and analytics over Notion data.
- Bump to `claude-sonnet-4-6` if the app needs multi-step reasoning, code generation, or longer chains of tool use.
- Reserve `claude-opus-4-7` for genuinely hard reasoning — it's expensive.

Anything outside that allowlist silently routes to Haiku 4.5.

## Recipe: SPA with BrowserRouter

The SPA fallback in the host means refresh on `/dashboard` works — but you still need to configure your router and bundler correctly:

```js
// vite.config.ts
export default defineConfig({ base: "./" });
```

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

export function App() {
  return (
    <BrowserRouter basename="/">
      <nav><Link to="/">Home</Link><Link to="/dashboard">Dashboard</Link></nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </BrowserRouter>
  );
}
```

Why this works: a refresh on `/sandbox-host/<token>/<appId>/dashboard` 404s the file lookup, but the host detects `Accept: text/html` and serves `index.html`, which boots React, which routes to `/dashboard`. If your route fetches assets afterward, those use relative URLs that resolve correctly against the new document URL.

For maximum simplicity if you don't need link-shareable routes, use `HashRouter` — refreshes always work because the hash isn't sent to the server.

## Recipe: PWA-style offline cache (optional)

Service workers register and run — scope is the launch URL, so they don't interfere with other apps. Useful for cache-first asset loading:

```js
// register from your main page:
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("./sw.js");
}
```

```js
// sw.js — minimal cache-first
const VERSION = "v1";
self.addEventListener("install", (e) => {
  self.skipWaiting();
  e.waitUntil(caches.open(VERSION).then((c) => c.addAll(["./", "./index.html", "./style.css", "./app.js"])));
});
self.addEventListener("activate", (e) => e.waitUntil(self.clients.claim()));
self.addEventListener("fetch", (e) => {
  e.respondWith(caches.match(e.request).then((r) => r ?? fetch(e.request)));
});
```

Caveat: launch tokens expire every 30 minutes. After expiry, a fresh launch URL is issued — your cached entries under the old URL aren't reachable from the new one. So SW caching helps within a launch, not across launches.

## Performance notes

- **Each file is one Convex round-trip + one storage URL fetch.** A 50-chunk webpack output = 50 round-trips per cold load. Bundle aggressively.
- **`Cache-Control: private, no-store`** is set on every response, so browsers don't cache between launches. Aggressive bundling matters more here than on a normal CDN.
- **Base64 upload doubles bytes**, so the practical raw-content cap is ~37 MB even though the soft limit is 50 MB.
- **Many small assets > one giant bundle for incremental rendering**, but only marginally — the round-trip dominates.

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| "Failed to fetch" / blank app | Root-relative paths (`/css/foo.css`) | Use `./css/foo.css` or set `base: "./"` |
| Nested page renders unstyled | App used a `<base href>` that fights the host URL | Don't inject `<base>`; use relative paths |
| Refresh on `/dashboard` 404s | Your zip lacks `index.html` at root | Ship a top-level `index.html`; SPA fallback uses it |
| BinaryAsset arrives as text | Wrong file extension | Match the actual content; `nosniff` is enforced |
| API call fails with CORS | Calling Anthropic/etc. directly from browser | Use the Sandbox Bridge (Pattern A) — it talks to upstream server-to-server |
| Bridge call rejected with "Access denied by user" | User didn't approve the consent dialog | Tell the user to open profile → Tokens, ensure they have a token for that service, then re-launch |
| Bridge call rejected with "No grant for X" | User has the token but hasn't approved this app | Re-launch the app — first call triggers the consent prompt |
| Bridge call rejected with "Service 'X' is not configured for this app" | Uploader didn't set the mode in App Settings | Uploader: App Settings → External services → set mode for that service |
| `localStorage` persists after re-upload | Storage is per-origin, not per-app | Prefer the bridge vault. If you must use localStorage, namespace your keys |
| File silently missing after upload | Extension not whitelisted | Use a whitelisted extension or request the whitelist be extended |
| Token expires mid-session | 30-min TTL | Re-launch from the Sandbox app |

## Upload mechanics

- Open the **Sandbox** app on the desktop. Drag-drop a `.html` or `.zip` into the left pane (or click **Upload app** in the toolbar).
- Filename becomes the app name (auto-derived: `my-cool-app.zip` → "My Cool App"). Editable in the upload dialog.
- Re-uploading a file with the same source filename you used before offers **Replace contents** (preserves the appId/launch URL) or **Create new** (new appId).
- Limits: `.html` or `.zip`, ≤ 50 MB, ≤ 200 files after extraction, only whitelisted extensions are kept.

## Quick checklist before shipping an app

- [ ] If the app is simple enough, it's a single `.html` file. Only reach for a `.zip` if there's a build step or multiple HTML pages
- [ ] Top-level `index.html` exists in the upload (or one common-root folder is auto-stripped to surface it)
- [ ] All asset URLs are relative (`./` or `../`), not root-relative
- [ ] Bundler `base`/`publicPath` is `./` (or unset to default to relative)
- [ ] No secrets are baked into uploaded files
- [ ] Any model ID passed to Anthropic is on the allowlist (`claude-haiku-4-5`, `claude-sonnet-4-6`, `claude-opus-4-7`) — anything else silently downgrades to Haiku 4.5
- [ ] If the app declares any MCP service (`notion`, `scribe`, `linear`), tell users to Connect it via **Higharc OS → Profile dialog → Connections** tab. For Notion specifically, also verify (a) they OAuth'd the workspace where the data lives and (b) the relevant pages/databases are shared with the integration
- [ ] Visual style uses the brand palette (green `#4CD688` + neutral grays), the 4px spacing scale, the 4/8/12/16/pill radius set, and DM Sans loaded from Google Fonts. Tailwind CDN (no build) or Tailwind + shadcn/ui (with build) are both fine; vanilla CSS works too
- [ ] Icons come from Phosphor (`@phosphor-icons/web` via CDN for vanilla apps, `@phosphor-icons/react` for build-step apps). Don't mix multiple icon sets in one app
- [ ] LLM markdown output is rendered via `marked` (or equivalent), not shown as plain text
- [ ] If using `BrowserRouter`, refresh on a deep link works locally with the same `base`
- [ ] All file extensions are whitelisted
- [ ] Total post-extraction size ≤ 50 MB, file count ≤ 200
- [ ] No need to embed `<script src="/sandbox-sdk.js">` — the host injects it. Including it explicitly is harmless (idempotent), but only required if you want Pattern B's `SandboxBridge.*` API surface to be referenced at parse time. For Pattern A (vanilla `fetch` to `api.anthropic.com`), the interceptor wraps `window.fetch` automatically.

## Best practices

A condensed playbook drawn from the patterns above. Skim before you start an app, then refer back when the temptation to shortcut shows up.

### Auth & secrets

- **Default to the bridge** (Patterns A/B/C). It's the only mechanism that keeps secrets server-side; anything in the upload itself is publicly readable.
- **Pattern A vs Pattern B**: A works without changes to vanilla Anthropic code (great for porting examples and AI-generated snippets), B gives you streaming + direct SSE event access. Use B for chat UIs; use A when you want non-streaming or are pasting an Anthropic example verbatim.
- **For non-Anthropic models you don't care about MCP for, use `SandboxBridge.chat`** — it's the cheapest path (shared OpenRouter key, no user setup, Gemini default). Don't reach for it if you need MCP; OpenRouter strips `mcp_servers`.
- **Pattern D (`localStorage`) is a last resort.** Use it only when the bridge doesn't yet support the service AND you don't want to extend the bridge. Namespace your keys (`myapp:openai`) — storage leaks across sandbox apps.

### MCP services

- **Declare what you need explicitly.** `mcpServices: ["notion"]` is clearer than the equivalent `mcp_servers: [{...}]` and survives bridge URL changes.
- **For org-shared data, default to Shared (mine) mode at upload.** It saves every user from doing their own OAuth and ensures everyone sees the same data set.
- **For per-user data, default to Personal mode.** Each user OAuths their own workspace; the bridge surfaces a consent prompt on first call.
- **Tell users which service they're about to connect** in the app's intro copy or hint text. "Open Higharc OS → Profile → Connections → Connect Notion" is concrete; "configure Notion access" is not.
- **Be defensive about Notion failures.** When the model says "no results found," 90% of the time it's missing share access, not a missing connection. Surface a hint with that diagnosis if you can detect it.

### Model selection

- **Default to `claude-haiku-4-5`.** Fast, cheap, plenty for classification / extraction / short generation / analytics over Notion data. It's also the bridge fallback, so unknown model IDs land here anyway.
- **Bump to `claude-sonnet-4-6`** for codegen, multi-step reasoning, or agentic chains with multiple tool calls.
- **Reserve `claude-opus-4-7`** for architectural reviews and genuinely hard reasoning — it's the most expensive.
- **Never hardcode dated snapshots** (`claude-sonnet-4-20250514`). The bridge silently rewrites them to Haiku 4.5; your app will run but with the wrong model.

### Layout & UX

- **Use the documented palette and scales** (brand green, neutral grays, 4px spacing, 4/8/12/16/pill radii) — see the Visual style section. Tailwind CDN or Tailwind + shadcn/ui is the recommended way to apply them; vanilla CSS works too.
- **Load DM Sans from Google Fonts.** It's the recommended app font and slots in cleanly with brand visuals.
- **Use Phosphor for every icon.** `@phosphor-icons/web` via CDN for vanilla apps, `@phosphor-icons/react` for build-step apps. Stick to one weight per visual role (regular inline, duotone for chrome, bold for nav). Don't mix icon sets — Phosphor next to Lucide or Heroicons reads as inconsistent.
- **Render markdown.** LLM output is markdown by default — show it as such. The `marked` UMD build from jsdelivr is proven in the sandbox; wrap it in a small helper for streaming-friendly re-rendering.
- **Stream when you can.** `anthropicChatStream` / `chatStream` makes the app feel orders of magnitude more responsive than awaiting a full reply. Re-render markdown on each chunk; it's cheap.
- **Keep the chrome quiet.** The Higharc OS shell already provides the window frame, title, and connect-button row for any MCP services your app uses (`McpConnectButton` per registered service). Don't duplicate those in your app's own header.

### Hosting hygiene

- **Ship as a single `.html` file when the app is simple enough.** Inline `<style>`, inline `<script type="module">`, import libraries from a CDN. One upload, zero relative-path footguns, easy to diff and share. Only switch to a `.zip` when you have a build step or multiple distinct pages.
- **All asset URLs are relative.** `./css/main.css`, never `/css/main.css`. This is the #1 source of sandbox-app breakage when you do split into multiple files.
- **Configure your bundler for relative paths** (`base: "./"` in Vite, `homepage: "."` in CRA, etc.) before building the upload.
- **Bundle aggressively.** Each file = one Convex round-trip + one storage URL fetch on every launch (the host sets `Cache-Control: no-store`). A 50-chunk webpack output costs 50 round-trips on cold load. (Single-file apps sidestep this entirely.)
- **Always include `index.html` at the root.** The extractor strips one common-root folder but won't dig deeper. SPA fallback also relies on a root `index.html`.
- **Whitelisted extensions only.** `html css js mjs json svg png jpg jpeg gif webp ico woff woff2 ttf otf map txt wasm`. Anything else is dropped silently. Inline the data if you can't change the extension.
- **"Static" means hosting, not behavior.** Your client-side app can be as dynamic as it wants — chatbots, real-time UI, streaming responses, IndexedDB, WebSockets. The only constraint is that there's no server-side execution at the host layer.

### Resilience

- **Handle empty token states gracefully.** When the user lacks a connection for a Personal-mode MCP service, the bridge returns `Add a <svc> token in your profile`. Catch that error message and surface a useful hint pointing at Higharc OS → Profile → Connections.
- **Don't replay errored history.** If a model call fails, drop the failed turn from your conversation history before the next call — otherwise the next call echoes the error as user-provided context.
- **Treat the launch token as ephemeral.** 30-minute TTL, then the user has to re-launch from Higharc OS. Persist app state (drafts, settings) to localStorage; don't bet on the launch token surviving a long-idle session.

### Anti-patterns

- ❌ Hardcoding API keys, OAuth secrets, or anything sensitive in the upload.
- ❌ Importing `@bakdotdev/fds` (React-only, won't resolve in a static app).
- ❌ Loading Bootstrap or other component frameworks with strong visual opinions (they'll fight DM Sans + the brand palette). Tailwind CDN + shadcn/ui (build step) are the recommended stack; vanilla CSS is the fallback.
- ❌ Picking icons from a non-Phosphor set (Material, Heroicons, Lucide, Feather, Font Awesome). Use `@phosphor-icons/web` or `@phosphor-icons/react`; mixing icon sets in one app looks ad-hoc.
- ❌ Using root-relative paths (`/css/main.css`, `/api/...`) anywhere.
- ❌ Calling `https://api.anthropic.com/...` with a hardcoded `x-api-key` — the bridge strips it and replaces with the resolved company/user key; including it in your code is wasted bytes and leaks intent.
- ❌ Picking arbitrary colors and radii. Use the FDS scale or stay neutral.
- ❌ Rendering LLM markdown as plain text (`textContent`). Always render via a markdown library so headings/code/lists show correctly.
- ❌ Telling users to "Configure Notion" without specifying _where_. Always say "Higharc OS → Profile → Connections" with the exact tab name.
