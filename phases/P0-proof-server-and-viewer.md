# Phase 0 — Proof Server & Thermal Receipt Viewer Vertical Slice

> **Goal:** Prove the complete end-to-end spine works in one session: untrusted payload validation, SQLite persistence, content-addressed raster media upload, calm public `/` explainer, and the exact single-viewport Thermal Receipt Viewer at `/r/:slug`.
> **Target effort:** Reachable in one focused agent session.

---

## Scope

Build strictly the working proof spine:

1. **Pure Core Module (Headless, Unit-Tested):**
   - `PayloadValidator` & `Normalizer` conforming to `spec/contracts/receipt.schema.json` (accepting `snake_case` and `camelCase` aliases, rejecting invalid URLs, oversized strings, > 5 MB images, and untrusted SVGs).
   - `VerifyMdParser` extracting `- [x]` and `- [ ]` lines into `{ label, ok }`.
   - `ItemProjector` unifying `steps[]` and `hops[]` into `SlipItem[]` (`spec/receipt-model.md`).
   - `SlugGenerator` producing `<slugified-prefix>-<8+ random hex chars>`.
   - `BarcodeGenerator` producing deterministic FNV-1a pure-texture SVG bars (no printed numbers).
2. **Persistence & Media Store:**
   - SQLite database (`DATA_DIR/receipt.sqlite`, WAL mode) with `receipts` and `media` tables (`spec/architecture.md`).
   - Content-addressed raster media writer (`SHA-256` + magic-byte check for PNG/JPEG/WebP/GIF) served at `/media/:hash.:ext` with `immutable` caching and `X-Content-Type-Options: nosniff`.
3. **HTTP Server & REST Endpoints:**
   - `GET /` — calm, minimal 1-page public explainer (zero login wall, never lists private receipts).
   - `GET /r/:slug` — single-viewport Thermal Receipt Viewer with `noindex, nofollow` (HTML + header), `Referrer-Policy: no-referrer`, and full `spec/design-system.md` craft (dark brushed printer slot, `clip-path` unclipped paper drop-shadow, serrated bottom edge, borderless Desktop + iPhone side-by-side stage, `<` / `>` arrows, short caption, optional quiet `PR`/`Site`/`Slack` reference row above the faint barcode, keyboard `ArrowLeft`/`ArrowRight`, and iPhone-first `<= 600px` responsive stack).
   - `POST /api/receipts`, `GET /api/receipts`, `GET /api/receipts/:slug`, `DELETE /api/receipts/:slug`, `POST /api/media` protected by constant-time Bearer token auth (`RECEIPT_TOKEN`).
   - `GET /health` returning `{ ok: true, service, release, uptime_s }`.
   - Real HTTP `404` for unknown browser paths (HTML) and `/api/*` paths (JSON).

---

## Exit Gate (Must All Pass Before Phase 1)

Verify every P0 scenario in `acceptance/scenarios.yaml` (using `acceptance/fixtures/single-app-receipt.json` and `acceptance/fixtures/invalid-payloads.json`):

- [ ] `AC-P0-01`: `POST /api/receipts` enforces constant-time Bearer auth, stores normalized receipt + content-addressed images in SQLite, survives restart, and rejects malformed/unsafe payloads with `400`/`401`/`413`.
- [ ] `AC-P0-02`: `/r/:slug` renders the single-viewport (`100dvh`) thermal slip + borderless Desktop/iPhone stage on `1440×900` with unclipped paper shadow (`clip-path`), working slip-line clicks, `<` / `>` buttons, and physical `ArrowLeft` / `ArrowRight` keys.
- [ ] `AC-P0-03`: Optional `PR`/`Site`/`Slack` reference row appears above the faint barcode only when provided, and zero novelty fluff (no stamps, comments, serial numbers, or timing chatter) exists anywhere on `/r/:slug`.
- [ ] `AC-P0-04`: `GET /` renders a calm login-free explainer without exposing stored receipts; unknown routes return real HTTP `404`; `GET /health` returns HTTP `200` JSON.

Update `.recipe/lock.yaml` (`phases.P0: passed`) before starting Phase 1.
