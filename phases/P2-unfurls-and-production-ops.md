# Phase 2 — Raster OG Unfurls, Mobile Polish & Production Hardening

> **Goal:** Make every `/r/:slug` link unfurl crisply in Slack/iMessage, read cleanly on a `375px` iPhone, and ship with strict security headers and deterministic `NEVER.md` compliance.
> **Target effort:** One focused session after Phase 1 passes.

---

## Scope

1. **Real Raster Open Graph / Slack Unfurls (`/r/:slug/og.png`):**
   - Render or cache a `1200×630` raster PNG preview card for every receipt with screenshots (or cleanly fall back to the first raster screenshot's absolute `https://` URL — never emit an SVG `og:image`).
   - Emit `og:type`, `og:site_name`, `og:title`, `og:description` (`"N steps shown"` / `"N connected apps shown"`), `og:url`, `og:image`, and `twitter:card=summary_large_image`.
2. **Mobile & Phone-First Polish (`960px` & `375px`):**
   - Verify `<= 960px` stacks the paper slip cleanly above the visual stage with smooth scroll into view when tapping a slip line.
   - Verify `<= 600px` hides `.wide` when `.tall` (iPhone screenshot) exists on the same slide so mobile reviewers see the iPhone screen directly without pinching.
   - Verify zero horizontal overflow (`scrollWidth <= innerWidth`) on `/`, `/r/:slug`, and `/admin` at `375×812`.
3. **Production Security & Indexing Hardening:**
   - `robots.txt` (`Disallow: /r/` and `Disallow: /admin`).
   - Strict `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Request-Id`, `X-Robots-Tag: noindex, nofollow` on `/r/:slug`, and `Referrer-Policy: no-referrer` on `/r/:slug`.
   - Structured JSON error logging on unexpected `500` errors (including `request_id`, never leaking stack traces to clients).
   - Graceful `SIGINT`/`SIGTERM` shutdown closing HTTP server and SQLite handle cleanly.
4. **Living Intent Stack Final Audit:**
   - Run all laws in `VERIFY.md` against the real running server with real browser clicks and physical keypresses.
   - Verify zero violations of `NEVER.md` (contrast `>= 4.5:1`, no orphan headline words, no eyebrow captions, no thick left borders, no banned buzzwords, no input placeholders).

---

## Exit Gate (Must All Pass Before Phase 3)

Verify every P2 scenario in `acceptance/scenarios.yaml`:

- [ ] `AC-P2-01`: `/r/:slug` HTML contains valid absolute `og:title`, `og:description`, `og:url`, and a raster `og:image` returning HTTP `200` `image/png` (or `image/jpeg`/`image/webp`), plus `noindex, nofollow` meta and HTTP header.
- [ ] `AC-P2-02`: At `375×812`, `/r/:slug` has zero horizontal overflow, displays the iPhone screenshot when both desktop and iPhone frames exist, and tapping a slip line switches the active slide cleanly.
- [ ] `AC-P2-03`: Production security headers (`CSP`, `X-Content-Type-Options`, `X-Request-Id`, `Referrer-Policy: no-referrer` on `/r/:slug`), `robots.txt`, and fail-closed `RECEIPT_TOKEN` check all pass live inspection.

Update `.recipe/lock.yaml` (`phases.P2: passed`) before starting Phase 3.
