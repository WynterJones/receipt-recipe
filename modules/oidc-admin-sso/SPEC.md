# Module: `oidc-admin-sso`

*Requires: `P1` (Owner `/admin` Archive).*

Protects `/admin` and admin mutations with standard **OIDC + PKCE** authentication so the owner signs in through their existing identity provider (any OIDC issuer exposing `/.well-known/openid-configuration`) instead of managing a separate password.

---

## 1. Configuration

- `OIDC_ISSUER` (e.g. `https://auth.example.com` — discovered via `/.well-known/openid-configuration`)
- `OIDC_CLIENT_ID` (and `OIDC_CLIENT_SECRET` if confidential client)
- `OIDC_REDIRECT_URI` (e.g. `https://receipt.example.com/auth/callback`)
- `OIDC_ALLOWED_SUBS` and/or `OIDC_ALLOWED_EMAILS` (comma-separated explicit owner allowlist — fail closed if empty!)

---

## 2. Auth Flow & Invariants

1. `GET /admin/login`:
   - Generates cryptographically random `state`, `nonce`, and PKCE `code_verifier` (`S256` `code_challenge`).
   - Stores short-lived auth state (`10m` TTL) in an `HttpOnly`, `SameSite=Lax`, `Secure` (on HTTPS) cookie or server session row.
   - Redirects to the discovered `authorization_endpoint` with `response_type=code`, `scope=openid email profile`, `code_challenge`, `code_challenge_method=S256`, `state`, and `nonce`.
2. `GET /auth/callback`:
   - Verifies `state` matches and exchanges `code` + `code_verifier` at `token_endpoint`.
   - Verifies ID token signature via JWKS (`jwks_uri`), `iss`, `aud`, `exp`, and `nonce`.
   - Enforces the owner allowlist (`sub` in `OIDC_ALLOWED_SUBS` or verified `email` in `OIDC_ALLOWED_EMAILS`). Reject any other authenticated user with HTTP `403` and no session cookie.
   - Creates a server-side session row (hashed ID in `sessions` table), sets `HttpOnly`, `SameSite=Lax`, `Secure` session cookie, and redirects to `/admin`.
3. `POST /admin/logout`:
   - Deletes the server-side session row, clears the cookie, and redirects to `/`.
4. **Never gate `/` or `/r/:slug`:** Public explainer and unlisted receipt viewing stay 100% login-free.
