# System Architecture

Receipt is a compact, server-rendered web application and agent ingest service with a strict separation between **pure core domain logic** and the **HTTP / MCP / storage shell**.

---

## 1. Layered Module Boundary

```text
┌────────────────────────────────────────────────────────────────────┐
│  Transport & UI Shell (HTTP Router, SSR HTML/CSS/JS, /mcp, CLI)    │
│  - Route auth guards (public /, owner /admin, Bearer /api & /mcp)  │
│  - Security headers (CSP, X-Robots-Tag, nosniff, X-Request-Id)     │
│  - Media persistence adapter (local disk or CDN/object storage)    │
│  - Database adapter (SQLite default; JSON or Postgres optional)    │
├────────────────────────────────────────────────────────────────────┤
│  Pure Core Library (100% headless, zero HTTP or DB dependencies)   │
│  - PayloadValidator & Normalizer (untrusted agent JSON -> Receipt) │
│  - VerifyMdParser (parses "- [x]" / "- [ ]" checklist lines)       │
│  - ItemProjector (unifies steps[] and hops[] -> SlipItem[])        │
│  - SlugGenerator (readable slug + high-entropy suffix)             │
│  - BarcodeGenerator (deterministic FNV-1a pure-texture SVG bars)   │
│  - UnfurlSummary (plain-English OG description + first raster img) │
└────────────────────────────────────────────────────────────────────┘
```

All core rules MUST be unit-tested headlessly without booting an HTTP server or touching disk.

---

## 2. Route Map & Access Control Matrix

| Route | Method | Audience | Auth Required | Indexing | Purpose |
|---|---|---|---|---|---|
| `/` | `GET` | Public | None | `index, follow` | Calm, minimal 1-page explainer of what Receipt is and how agents use it (no receipt listing, no login wall). |
| `/r/:slug` | `GET` | Teammates / Clients | None (unguessable slug) | `noindex, nofollow` | Single-viewport Thermal Receipt Viewer with OG/Slack unfurl meta tags. |
| `/r/:slug/og.png` | `GET` | Slack / Link Crawlers | None | `noindex` | Pre-rendered or cached `1200×630` raster PNG unfurl card for the receipt. |
| `/admin` | `GET` | Owner only | Owner session (OIDC / Passkey / Owner Token) | `noindex, nofollow` | Owner archive grid of past receipts (thumbnail, title, relative age, link, delete action). |
| `/admin/login` | `GET`/`POST` | Owner only | Public entry -> sets `HttpOnly` session | `noindex, nofollow` | Owner authentication flow (redirects to OIDC IdP if `oidc-admin-sso` enabled). |
| `/admin/logout` | `POST` | Owner only | Owner session + CSRF check | `noindex` | Clears owner session cookie and redirects to `/`. |
| `/admin/receipts/:slug` | `DELETE` / `POST` | Owner only | Owner session + CSRF check | `noindex` | Deletes a receipt and cleans up orphaned media when unreferenced. |
| `/api/receipts` | `POST` | AI Agents / CLI | `Authorization: Bearer <RECEIPT_TOKEN>` | `noindex` | Validates and stores a new receipt, returning `{ slug, url, og_image_url }`. |
| `/api/receipts` | `GET` | AI Agents / Owner | Bearer token or Owner session | `noindex` | Lists recent receipts (`limit`, `offset`, `kind` filter) for agents or admin tools. |
| `/api/receipts/:slug` | `GET` | AI Agents / Owner | Bearer token or Owner session | `noindex` | Returns canonical normalized JSON for one receipt. |
| `/api/receipts/:slug` | `DELETE` | AI Agents / Owner | Bearer token or Owner session | `noindex` | Deletes a receipt cleanly (returns `204` or `200`). |
| `/api/media` | `POST` | AI Agents / CLI | `Authorization: Bearer <RECEIPT_TOKEN>` | `noindex` | Optional binary multipart/raw image upload returning a content-addressed media URL. |
| `/media/:hash.:ext` | `GET` | Public (immutable hash) | None | `noindex` | Serves content-addressed raster media (`png`, `jpg`, `webp`, `gif`) with `Cache-Control: public, max-age=31536000, immutable`. |
| `/mcp` | `POST`/`GET`/`DELETE` | AI Coding Agents | `Authorization: Bearer <RECEIPT_TOKEN>` | `noindex` | Streamable HTTP MCP server exposing `create_receipt`, `get_receipt`, `list_receipts`, `delete_receipt`. |
| `/health` | `GET` | Monitors / Load Balancers | None | `noindex` | JSON health check `{ ok: true, service, release, uptime_s, observability }`. |

Unknown browser routes MUST return an HTTP `404` HTML page; unknown `/api/*` and `/mcp` routes MUST return HTTP `404` JSON. Never serve a `200` SPA catch-all.

---

## 3. Storage Schema (Reference SQLite)

Keep persistence boring and single-file by default (`DATA_DIR/receipt.sqlite` in WAL mode):

- **`receipts` table:**
  - `slug TEXT PRIMARY KEY` (e.g. `checkout-flow-9f3a7c2b`, minimum 8 random hex/base36 entropy characters on unlisted links)
  - `kind TEXT NOT NULL CHECK (kind IN ('single', 'chain'))`
  - `title TEXT NOT NULL`
  - `payload_json TEXT NOT NULL` (normalized canonical receipt document conforming to `spec/contracts/receipt.schema.json`)
  - `og_image_url TEXT` (resolved `1200×630` PNG URL or first raster screenshot URL)
  - `created_at TEXT NOT NULL` (ISO-8601 UTC timestamp)
- **`media` table (optional index for cleanup/dedup):**
  - `sha256 TEXT PRIMARY KEY`
  - `mime TEXT NOT NULL`
  - `bytes INTEGER NOT NULL`
  - `storage_key TEXT NOT NULL`
  - `public_url TEXT NOT NULL`
  - `created_at TEXT NOT NULL`
- **`sessions` table (when using server-side owner sessions):**
  - `id_hash TEXT PRIMARY KEY`
  - `owner_sub TEXT NOT NULL`
  - `expires_at TEXT NOT NULL`
  - `created_at TEXT NOT NULL`

---

## 4. Server-Rendered Front-End (Zero Heavy Bundler Required)

`/`, `/r/:slug`, and `/admin` render semantic HTML directly from the server with a single lightweight stylesheet (`/app.css`) and tiny progressive-enhancement script (`/app.js`, `< 2 KB` uncompressed) for slide switching and arrow-key navigation. No client-side hydration framework is required, keeping First Contentful Paint instant and Lighthouse scores near 100.
