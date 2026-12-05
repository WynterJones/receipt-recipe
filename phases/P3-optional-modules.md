# Phase 3 — Optional Modules

> **Goal:** Layer strictly the optional capability modules recorded in `.recipe/lock.yaml` (`modules[]`). Skip any module not listed in the user's lockfile.

---

## Module Execution Order

For each enabled module, read its full spec before writing code and verify its matching scenario in `acceptance/scenarios.yaml`:

1. **`multi-app-chain-proofs`** -> [`modules/multi-app-chain-proofs/SPEC.md`](../modules/multi-app-chain-proofs/SPEC.md)
   - Multi-app connected hops (`hops[]`), rendered email arrival inbox cards, and plain key/value record cards projected onto the exact same thermal slip and stage.
2. **`cdn-object-media`** -> [`modules/cdn-object-media/SPEC.md`](../modules/cdn-object-media/SPEC.md)
   - Offload content-addressed uploaded screenshots and `1200×630` OG PNGs to S3, Cloudflare R2, or Bunny Storage/CDN so the web container stays lean.
3. **`oidc-admin-sso`** -> [`modules/oidc-admin-sso/SPEC.md`](../modules/oidc-admin-sso/SPEC.md)
   - Owner-only OIDC + PKCE sign-in for `/admin` using standard `.well-known/openid-configuration` discovery and explicit owner allowlist (`OIDC_ALLOWED_EMAILS` / `OIDC_ALLOWED_SUBS`).
4. **`short-link-redirect`** -> [`modules/short-link-redirect/SPEC.md`](../modules/short-link-redirect/SPEC.md)
   - Optional short domain (`SHORT_URL`, e.g. `https://r.example.com/<slug>`) returning clean `302` redirects to `/r/<slug>`.
5. **`slack-notify-hook`** -> [`modules/slack-notify-hook/SPEC.md`](../modules/slack-notify-hook/SPEC.md)
   - Optional non-blocking incoming webhook notification when an agent publishes a new receipt.

---

## Exit Gate

- [ ] Every enabled module passes its matching `AC-MOD-*` scenario in `acceptance/scenarios.yaml`.
- [ ] Every checkbox in the user's root `VERIFY.md` has real attached proof (or any unrun box is honestly left `[ ]` with an explanation).
- [ ] Update `.recipe/lock.yaml` (`phases.P3: passed`, or `skipped` if no extra modules beyond P0–P2 were selected).
