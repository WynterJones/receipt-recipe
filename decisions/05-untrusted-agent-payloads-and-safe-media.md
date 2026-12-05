# ADR 05 — Untrusted Agent Payloads & Safe Content-Addressed Media

## Status
Accepted (Security Invariant)

## Context
AI coding agents construct JSON payloads dynamically from browser runs, terminal tools, and user prompts. Even well-intentioned agents can pass broken URLs, accidentally pass `javascript:` or local `file://` strings, inline massive 20 MB PNGs, or inject untrusted HTML snippets copied from scraped pages.

## Decision
Treat every `POST /api/receipts`, `POST /api/media`, and `/mcp` payload as untrusted input:
1. **Constant-Time Auth:** Verify `Authorization: Bearer <RECEIPT_TOKEN>` via `timingSafeEqual` (fail closed whenever `RECEIPT_TOKEN` is unset in production).
2. **Strict Schema & Bounds:** Validate every field against `spec/contracts/receipt.schema.json` — enforce string caps, array caps (`steps <= 12`, `hops <= 10`, `checks <= 50`), and `http:`/`https:`-only URL validation.
3. **Raster-Only Media Uploads:** Allow only PNG, JPEG, WebP, and GIF up to `5 MB` decoded bytes, verified by file magic bytes (not just filename or data URI label). Reject untrusted SVG uploads to prevent stored XSS.
4. **Content-Addressed Storage:** Hash every uploaded image (`SHA-256`, truncated 16–32 hex chars + verified extension) so duplicate screenshots across steps or runs deduplicate automatically and can be served with `Cache-Control: public, max-age=31536000, immutable` and `X-Content-Type-Options: nosniff`.
5. **Strict Output Escaping & CSP:** HTML-escape every rendered string and ship a strict `Content-Security-Policy` with `frame-ancestors 'none'` and `base-uri 'none'`.

## Consequences
- Agent mistakes fail loudly with clear `400`/`413` JSON messages instead of corrupting the database or introducing XSS vectors.
- Content-addressed storage keeps disk and CDN usage compact even when agents re-push updated receipts.
