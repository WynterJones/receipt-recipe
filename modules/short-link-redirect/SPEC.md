# Module: `short-link-redirect`

*Requires: `P0`.*

Supports an optional short domain (e.g. `https://r.example.com/<slug>`) so links pasted into Slack or messages stay compact and deliberate.

---

## 1. Configuration

- `SHORT_URL` (optional, e.g. `https://r.example.com` — stripped of trailing slash)

---

## 2. Behavior

1. **API & MCP Responses:** When `SHORT_URL` is configured, include `short_url: "<SHORT_URL>/<slug>"` alongside canonical `url: "<PUBLIC_URL>/r/<slug>"` in `POST /api/receipts`, `GET /api/receipts/:slug`, and MCP `create_receipt` responses.
2. **Host-Based Redirect:** When the server receives a `GET /<slug>` request whose `Host` matches `SHORT_URL`'s hostname:
   - If `<slug>` matches `^[a-z0-9-]+$` and exists in the database, respond with HTTP `302 Found`, `Location: <PUBLIC_URL>/r/<slug>`, `Cache-Control: private, max-age=300`, `X-Robots-Tag: noindex, nofollow`.
   - If `<slug>` is empty (`GET /`), redirect `302` to `<PUBLIC_URL>/`.
   - If `<slug>` does not exist, return HTTP `404` HTML (never redirect blindly to an arbitrary path — prevent open redirects).
3. **Canonical OG Tags:** Always keep `og:url` pointing to canonical `<PUBLIC_URL>/r/<slug>` so link unfurlers follow the redirect cleanly and cache one canonical card.
