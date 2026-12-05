# Phase 1 — Streamable HTTP MCP, CLI Uploader & Owner Admin

> **Goal:** Make Receipt simple for AI coding agents to call at the end of any run via `/mcp` or CLI, and give the owner a private `/admin` archive to inspect or remove past receipts.
> **Target effort:** One focused session after Phase 0 passes.

---

## Scope

1. **Streamable HTTP MCP Endpoint (`POST /mcp`):**
   - Implement MCP over Streamable HTTP conforming to `spec/contracts/mcp-tools.json`.
   - Protect `/mcp` with the exact same constant-time Bearer token (`RECEIPT_TOKEN`).
   - Expose 4 tools:
     - `create_receipt` (calls the same pure core validator + store as `POST /api/receipts`)
     - `get_receipt`
     - `list_receipts`
     - `delete_receipt`
   - Return clean structured JSON text content plus clear validation error messages when an agent sends malformed input.
2. **Zero-Friction Agent CLI (`receipt-push`):**
   - Reads a receipt JSON file path (or `-` from stdin) and `RECEIPT_URL` / `RECEIPT_TOKEN` from environment variables.
   - Automatically scans `desktop`, `iphone`, and `image` fields for local file paths, validates raster extensions (`png`, `jpg`, `jpeg`, `webp`, `gif`), uploads via `POST /api/media` (or encodes inline base64), posts to `POST /api/receipts`, and prints the ready-to-share `/r/:slug` link.
   - Exits non-zero with a plain error message if any file is missing or the server rejects the request.
3. **Owner-Only `/admin` Archive:**
   - Implement the owner auth mode recorded in `.recipe/lock.yaml` (`bearer-session` or `passkey-webauthn`; if `oidc-pkce`, implement the session shell now and wire OIDC in `P3` `oidc-admin-sso`).
   - Unauthenticated `GET /admin` redirects to `/admin/login` (never leaks receipt titles or slugs).
   - Authenticated `/admin` displays a clean warm-paper card grid of past receipts (first screenshot thumbnail or fallback icon, title, relative age, link to `/r/:slug`, and CSRF-protected Delete action).
   - Never link `/admin` prominently in `/r/:slug` so teammates never see owner chrome.

---

## Exit Gate (Must All Pass Before Phase 2)

Verify every P1 scenario in `acceptance/scenarios.yaml`:

- [ ] `AC-P1-01`: Authenticated Streamable HTTP MCP client initializes on `/mcp`, lists the 4 tools, creates a receipt via `create_receipt`, retrieves it via `get_receipt`, lists it via `list_receipts`, and deletes a test receipt via `delete_receipt`.
- [ ] `AC-P1-02`: `receipt-push` CLI uploads local PNG/WebP paths, submits `verify_md`, prints the live `/r/:slug` URL, and exits non-zero on missing files or HTTP 4xx errors.
- [ ] `AC-P1-03`: Unauthenticated `GET /admin` cannot access receipt history; authenticated owner sees stored receipts and can delete one (removing its `/r/:slug` -> `404`).

Update `.recipe/lock.yaml` (`phases.P1: passed`) before starting Phase 2.
