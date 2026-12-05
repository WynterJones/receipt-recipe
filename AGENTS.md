# Receipt — Open Recipe Agent Entry Point

You are reading an **Open Recipe**: a zero-code, agent-buildable specification for **Receipt**, an owner-only personal proof server, Streamable HTTP MCP endpoint (`/mcp`), and REST API that lets AI coding agents hand back a calm, unlisted visual proof link (`/r/:slug`) at the end of any task.

Your job is to **interview the user**, align the architecture to their stack, auth, and hosting preferences, and **build their own personal version from scratch** in a target workspace they choose — NOT inside this recipe repository.

---

## Strict Order of Operations

Follow these steps in order. Do not skip directly to writing code.

1. **Read the Living Intent Stack and core framing (now):**
   - `IKIGAI.md` *(reason for being — the filter and tie-breaker for every scope decision)*
   - `VERIFY.md` *(human-observable laws that prove the live build works)*
   - `NEVER.md` *(aesthetic anchor and explicit visual, product, and copy refusals)*
   - `spec/principles.md`
   - `spec/architecture.md`
   - `spec/receipt-model.md`
2. **Confirm the Living Intent Stack & run the interview (`interview/protocol.md` + `interview/questions.yaml`):**
   - Auto-detect the user's OS, installed runtimes (`node`, `bun`, `go`, `python3`, `ruby`, `sqlite3`, `docker`), and likely workspace root first.
   - Start from this repo's `IKIGAI.md`, `VERIFY.md`, and `NEVER.md` as drafts and confirm or tailor the user's own copies (keep `IKIGAI.md` to the exact 6 headings and a one-sentence `Reason` with no `"and"`). If their verdict is `"Don't do this project."`, stop cleanly without scaffolding code.
   - Ask at most **7 concise questions** (skip anything already detected unless ambiguous) and recommend one profile from `profiles/`.
   - Confirm the target folder for the user's new app repository, then write `IKIGAI.md`, `VERIFY.md`, `NEVER.md`, `.recipe/lock.yaml` (validated against `interview/profile.schema.json`), and `.recipe/decisions.md` inside **their** new app repo.
3. **Read only the specs, contracts, phases, and modules enabled in `.recipe/lock.yaml`:**
   - Always read `spec/design-system.md`, `spec/lifecycle.md`, `spec/contracts/receipt.schema.json`, and `spec/contracts/api.openapi.yaml`.
   - When MCP is enabled (`P1`), read `spec/contracts/mcp-tools.json`.
   - Before implementing any architectural boundary, read all 5 ADRs in `decisions/`.
   - Execute phases strictly in order: `phases/P0-proof-server-and-viewer.md` -> `phases/P1-mcp-and-cli-ingest.md` -> `phases/P2-unfurls-and-production-ops.md` -> `phases/P3-optional-modules.md` (only for modules listed in `.recipe/lock.yaml`).
4. **Verify every phase gate against `acceptance/scenarios.yaml`, `acceptance/fixtures/`, and the user's `VERIFY.md`** before moving to the next phase.

---

## Non-Negotiable Rules (Never Violate)

1. **`IKIGAI.md`, `VERIFY.md`, and `NEVER.md` govern scope and craft.** Confirm them before writing `.recipe/lock.yaml` or any code. Every feature must serve `## Reason` and obey every refusal in `NEVER.md`.
2. **Unified Thermal Receipt Mental Model (`decisions/01-unified-line-equals-slide-model.md`).** A single-app step walkthrough (`steps[]`) and a multi-app connected flow (`hops[]`) normalize into the exact same list of numbered slip items. Every numbered line (`01`, `02`, `03`) on the thermal slip IS one visual proof slide on the stage.
3. **Borderless stage & unclipped paper shadow (`decisions/03-borderless-stage-and-unclipped-paper.md`).** Never wrap desktop or iPhone screenshots inside a nested card frame on the stage; float them directly on the calm `#F7F7F5` desk with layered drop-shadows. Never apply `overflow: hidden` to the printer chute (it clips the paper's side shadows) — use `clip-path: inset(0 -56px -72px -56px)` instead.
4. **Zero novelty fluff (`decisions/02-no-novelty-fluff-cut-list.md`).** Never add approval stamps, viewer stamp buttons, comment threads, receipt numbers printed under the barcode, "agent ran for X minutes" timing chatter, or prominent copy-link toolbar clutter to `/r/:slug`.
5. **Exact route access boundary (`decisions/04-public-explainer-owner-admin-unlisted-share.md`).**
   - `GET /` is a calm, minimal 1-page public explainer (zero login wall).
   - `GET /admin` (and admin mutation routes) is strictly owner-only (OIDC SSO, passkey, or owner session per `.recipe/lock.yaml`).
   - `GET /r/:slug` is zero-login, unlisted (`noindex, nofollow`), and protected by unguessable slugs.
   - `POST /api/receipts` and `POST /mcp` require constant-time Bearer token verification (never fail-open in production).
6. **Treat all agent payloads as untrusted (`decisions/05-untrusted-agent-payloads-and-safe-media.md`).** Validate every field length, URL protocol (`http:` / `https:` only — reject `javascript:` and `data:` HTML), image MIME magic/header and 5 MB per-image cap, and escape every rendered string. Serve uploaded media with `X-Content-Type-Options: nosniff` and never serve arbitrary user-uploaded SVGs with script access.
7. **One viewport on desktop, iPhone-first on phones.** On desktop (`> 960px`), `/r/:slug` fits cleanly in `100dvh` with zero vertical page scroll. On phones (`<= 600px`), when a slide has both desktop and iPhone frames, display the iPhone frame directly so reviewers never pinch-zoom a tiny desktop shot.
8. **Optional reference row only when provided.** If `references` (`pr`, `site`, `slack`) are present, tuck a compact single row cleanly above the faint texture barcode on the slip. If none are provided, render nothing in that slot.
9. **Pure Core stays decoupled from HTTP and storage.** Payload validation/normalization, `VERIFY.md` check parsing, unified item projection, slug generation, and deterministic barcode generation MUST live in pure, headless unit-testable modules independent of the web framework and database driver.
10. **Honest verification & recorded deviations.** Never mark a `VERIFY.md` checkbox `[x]` from code inspection or mocks. Record every intentional user deviation in `.recipe/decisions.md`.
