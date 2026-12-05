# ADR 04 — Public Explainer `/`, Owner-Only `/admin`, Zero-Login Unlisted `/r/:slug`

## Status
Accepted (Core Access Boundary)

## Context
Putting the owner's full receipt history on `/` leaks private client or internal work to anyone who visits the root domain. Conversely, putting a login wall on `/` makes the root URL look broken or secretive, and putting a login wall on `/r/:slug` ruins the 1-click Slack experience for non-technical teammates and clients.

## Decision
Enforce three distinct route boundaries:
1. **`GET /` (Public Explainer):** Calm, minimal 1-page overview explaining what Receipt is and showing how it works. No login wall, no database query exposing private receipts.
2. **`GET /admin` (Owner-Only Archive):** Requires real owner authentication (configured during the interview as owner session token, WebAuthn passkey, or `oidc-admin-sso`). Displays past receipts, thumbnails, relative ages, links, and delete controls.
3. **`GET /r/:slug` (Zero-Login Unlisted Proof):** Accessible with zero login via unguessable slugs (readable prefix + >= 8 random hex chars), guarded with `noindex, nofollow` in both HTML `<meta name="robots">` and `X-Robots-Tag` headers, plus `Referrer-Policy: no-referrer` so clicking optional `PR`/`Site`/`Slack` links never leaks the unlisted slug to third-party sites.

## Consequences
- Teammates open any proof link on desktop or phone in one tap with zero account friction.
- Private work history stays hidden behind `/admin` and out of search engine indexes.
