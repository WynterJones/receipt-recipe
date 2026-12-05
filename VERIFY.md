# VERIFY.md

## Happy Path
- [ ] An AI agent calls `POST /api/receipts` (or MCP `create_receipt`) with a valid Bearer token and receives a `201` response containing an unguessable `/r/:slug` link.
- [ ] A teammate with zero cookies or login opens `/r/:slug` on desktop (`1440×900`) and reviews every proof slide by clicking numbered lines on the paper slip, clicking `<` / `>` arrows, and pressing physical `ArrowRight` / `ArrowLeft` keys.
- [ ] A teammate opens a multi-app chain receipt and sees screenshots, an email arrival card, and a structured record card render cleanly on the same unified slip-and-stage layout.
- [ ] A visitor opening `/` sees a calm, login-free 1-page explainer, while `/admin` blocks unauthenticated visitors and loads the owner's receipt list only after real owner sign-in.

## Invariants
- [ ] Desktop receipt view (`/r/:slug` at `1440×900`) fits inside a single `100dvh` viewport with zero vertical page scroll and unclipped paper drop-shadow (`clip-path`, never `overflow: hidden` clipping side shadows).
- [ ] Malformed payloads (missing title, `javascript:` URLs, non-image MIME types, oversized strings or images > 5 MB, missing/wrong Bearer token) return `400` / `401` / `413` JSON errors and never persist corrupt records.
- [ ] Every `/r/:slug` response emits `<meta name="robots" content="noindex, nofollow">`, `X-Robots-Tag: noindex, nofollow`, strict `Content-Security-Policy`, and valid Open Graph tags with a raster `og:image`.
- [ ] Persisted receipts survive a full server restart without losing metadata or uploaded media.

## Surface Checks
- [ ] Desktop (`1440×900`) and mobile (`375×812`): zero horizontal overflow, legible `>= 4.5:1` contrast, and phone view (`<= 600px`) prioritizes the iPhone screenshot when both desktop and iPhone frames exist.
- [ ] Optional `PR`, `Site`, and `Slack` reference links render neatly above the barcode only when provided, and disappear cleanly when omitted.
- [ ] Unknown pages and unknown receipt slugs return a real HTTP `404` status (HTML for browser paths, JSON for `/api/*`), never a `200` fallback.
- [ ] `GET /health` returns HTTP `200` JSON (`{ ok: true, service, release, uptime_s }`).

## Proof Required to Ship
- Evidence: Desktop (`1440×900`) and mobile (`375×812`) screenshots of `/`, `/r/:slug` (single-app and multi-app), live HTTP status transcripts for `201`/`401`/`400`/`404`/`200`, and a real MCP `create_receipt` round-trip.
- Handshake: Run every check against the live running server with real browser clicks and keypresses. Leave any unrun box `[ ]` and state plainly what was not run — never mark `[x]` from code reading or mocks.
