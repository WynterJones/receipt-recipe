# Receipt Lifecycle, Validation & Security

This document specifies the exact end-to-end lifecycle of a receipt from agent submission through media persistence, unfurl generation, unlisted sharing, and owner cleanup.

---

## 1. End-to-End Lifecycle

```text
Agent finishes task
   │
   ├─► Optional: CLI / MCP resolves local screenshot files -> base64 or /api/media upload
   │
   ├─► POST /api/receipts (or MCP create_receipt) with Bearer token
   │      1. Constant-time Bearer token check (401 on failure)
   │      2. Strict payload validation & normalization (400 / 413 on failure)
   │      3. Content-addressed media storage (SHA-256 hash + MIME check)
   │      4. Generate unguessable slug (<readable-prefix>-<random-hex>)
   │      5. Persist normalized JSON + metadata in SQLite
   │      6. Generate or resolve 1200x630 raster PNG OG unfurl image
   │
   └─► Returns { slug, url: "<PUBLIC_URL>/r/<slug>", og_image_url }
          │
          ├─► Teammate opens /r/:slug (zero login, noindex, < 15s visual review)
          └─► Owner manages history at /admin (authenticated)
```

---

## 2. Untrusted Agent Payload Validation Rules

Agents hallucinate fields, pass relative paths, or accidentally include huge files. Reject bad input deterministically with HTTP `400` (or `413` for oversized bodies) and a plain-English JSON `{ "error": "..." }` message:

1. **Request Body Cap:** Default `25 MB` max JSON body on `POST /api/receipts` (supports multiple inline base64 screenshots); `5 MB` max decoded bytes per individual image.
2. **CamelCase & SnakeCase Compatibility:** Accept both `snake_case` (preferred in API/MCP) and `camelCase` aliases for ergonomic agent calls (`verify_md`/`verifyMd`, `live_url`/`liveUrl`, `received_at`/`receivedAt`). Normalize internally to canonical schema keys.
3. **Strict String Bounds:** Trim all strings; enforce max lengths from `spec/contracts/receipt.schema.json` (e.g. `title <= 160`, step/hop `title <= 60`, `caption`/`does <= 160` soft / `300` hard, `checks[] <= 50`, `steps[] <= 12`, `hops[] <= 10`).
4. **URL Protocol Allowlist:** Every link (`references.pr`, `references.site`, `references.slack`, `hops[].url`, `evidence.link.url`, remote image URLs) MUST parse via `URL` and use `https:` (or `http:` only when explicitly allowed on localhost/dev). Reject `javascript:`, `vbscript:`, `file:`, and `data:text/html`.
5. **Safe Image Ingestion:**
   - Accept either:
     - `data:image/(png|jpeg|webp|gif);base64,...` (decode, verify decoded byte size `<= 5 MB`, verify magic bytes match the declared MIME type, hash via `SHA-256`, write once to content-addressed storage, replace with `/media/<hash16>.<ext>` or CDN URL), OR
     - An already-uploaded `/media/<hash>.<ext>` path, OR
     - An `https://` image URL.
   - **Never allow untrusted uploaded SVGs** to execute scripts (`image/svg+xml` is rejected on user/agent upload endpoints to eliminate stored XSS; if static built-in demo SVGs exist, serve them with `Content-Security-Policy: default-src 'none'`).
6. **HTML Escaping:** Escape `&`, `<`, `>`, `"`, `'` on every single dynamic value interpolated into SSR HTML. Never render unescaped Markdown or raw HTML from agent payloads.
7. **`VERIFY.md` Check Parsing:** When `verify_md` is supplied, extract every line matching `/^\s*[-*]\s*\[( |x|X)\]\s*(.+)$/` into `{ label, ok: mark !== ' ' }` and append to `checks[]`. Unchecked `[ ]` lines MUST remain `ok: false`.

---

## 3. Slug Generation & Unlisted Privacy

- Optional `slug` hint may be supplied by an agent, normalized to lowercase `[a-z0-9-]` (max 48 chars).
- **Mandatory entropy for unlisted privacy:** Unless running in explicit local-demo seed mode, always append at least **8 random hex characters** (32+ bits, e.g. `4` random bytes) to prevent enumeration of unlisted `/r/:slug` links (`checkout-flow-a9f3c21e`). If a collision occurs, regenerate the random suffix.
- Every `/r/:slug` response MUST include:
  - HTML: `<meta name="robots" content="noindex, nofollow">`
  - HTTP Header: `X-Robots-Tag: noindex, nofollow`
  - `robots.txt`: `Disallow: /r/` and `Disallow: /admin` (while allowing `/` if desired).

---

## 4. Open Graph & Slack Unfurls

Slack, iMessage, and Discord ignore SVG `og:image` tags and require an absolute `https://` raster image (`png` or `jpeg`).

- Emit `og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:image`, and `twitter:card=summary_large_image` on every `/r/:slug`.
- `og:description` is short and factual: e.g. `"4 steps shown"` (single-app) or `"4 connected apps shown"` (chain), or `"3 of 4 checks passed"` if checks exist without screenshots.
- `og:image` resolves to either:
  - A generated `1200×630` PNG preview card (`/r/:slug/og.png` or CDN URL) compositing the first proof screenshot onto the warm desk background, OR
  - Directly to the first raster screenshot's absolute URL if image compositing is not installed (always PNG/JPEG/WebP, never SVG).

---

## 5. Authentication & HTTP Security Headers

- **Agent Bearer Auth (`/api/receipts`, `/api/media`, `/mcp`):** Compare `Authorization: Bearer <token>` against `RECEIPT_TOKEN` using constant-time byte comparison (`timingSafeEqual`). Fail closed (`503` or `401`) if `RECEIPT_TOKEN` is unset in production (`NODE_ENV=production`).
- **Owner Admin Auth (`/admin*`):** Cookies MUST set `HttpOnly`, `SameSite=Lax`, `Path=/`, and `Secure` (when `PUBLIC_URL` is `https://`). Protect all state-changing `/admin/*` form actions with CSRF verification (`Origin`/`Referer` match or synchronizer token).
- **Standard Response Headers:**
  - `X-Request-Id` on every response (echoing sanitized incoming request ID or generating UUIDv4)
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: no-referrer` on `/r/:slug` (so unlisted receipt slugs are never leaked in `Referer` headers when clicking optional `PR`/`Site`/`Slack` reference links!) and `strict-origin-when-cross-origin` on `/`
  - `Content-Security-Policy`: `default-src 'self'; img-src 'self' https: data:; script-src 'self'; style-src 'self'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'` (extend `img-src` / `script-src` only when the user enables external CDN media or analytics).
