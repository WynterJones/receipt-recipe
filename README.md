<div align="center">

# Receipt

### **Build your own agent-generated visual proof server & Streamable HTTP MCP.**

*An [Open Recipe](https://openrecipe.wynter.ai) — not open source. Zero lines of app code. Point your AI coding agent at this repo: it confirms your Living Intent Stack (`IKIGAI.md`, `VERIFY.md`, `NEVER.md`), asks a few quick questions, and builds your own personal proof server from scratch.*

[![Open Recipe](https://img.shields.io/badge/Open_Recipe-v1.0.0-116946?style=flat-square)](./SPEC_VERSION)
[![App Code](https://img.shields.io/badge/App_Code-0_Lines-18181B?style=flat-square)](./OPEN_RECIPE.md)
[![Modules](https://img.shields.io/badge/Modules-Multi--App_Chains_%C2%B7_CDN_%C2%B7_OIDC_%C2%B7_Short_Links_%C2%B7_Slack-52525B?style=flat-square)](#optional-modules)
[![License: MIT](https://img.shields.io/badge/License-MIT-71717a?style=flat-square)](./LICENSE)

<br />

<img src="./assets/wireframe.svg" alt="Receipt — Concept wireframe showing a dark brushed printer slot feeding a warm-paper serrated thermal slip on the left, where each numbered line selects a borderless Desktop and iPhone proof slide on the right, fed by Streamable HTTP MCP and REST ingest" width="100%" />

<sub><em>Concept wireframe — your coding agent tailors the runtime stack, owner auth, media storage, and modules to your interview answers.</em></sub>

</div>

---

## Start in 10 Seconds

Clone this recipe and point **Claude Code**, **Codex**, **Antigravity**, **Cursor**, or **OpenCode** at it:

```bash
git clone https://github.com/WynterJones/receipt-recipe.git
cd receipt-recipe
```

Then give your coding agent one prompt:

```text
Read AGENTS.md and interview me to build my own version of Receipt.
```

Your agent will:
1. **Auto-detect** your OS, available runtimes (`node`, `bun`, `go`, `python3`, `sqlite3`, `docker`), and workspace folder.
2. **Confirm the Living Intent Stack first** — review [`IKIGAI.md`](./IKIGAI.md), [`VERIFY.md`](./VERIFY.md), and [`NEVER.md`](./NEVER.md) to settle *why* your server exists, *what observable laws prove it works*, and *what clutter it refuses*.
3. **Interview you** in <= 7 focused questions to choose your starting profile, runtime stack, owner `/admin` auth mode, media storage, and optional modules.
4. **Create a fresh repo** for *your* server with your intent stack, validated `.recipe/lock.yaml`, and `.recipe/decisions.md`.
5. **Build in verified vertical slices** — proving real authenticated ingest, SQLite persistence, and the single-viewport Thermal Receipt Viewer in Phase 0 before layering Streamable HTTP MCP, owner `/admin`, raster OG unfurls, and optional modules.

> **No Receipt source code lives here.** You own 100% of the code your agent writes, in the stack you choose, on your own domain, with zero upstream lock-in. See the live product at **[receipt.wynter.ai](https://receipt.wynter.ai)**.

---

## Why Receipt Is Architected This Way

When an AI coding agent finishes an hour-long task, it usually leaves behind a wall of terminal text or a raw staging link. Non-technical teammates and clients do not want diffs or build logs — they want to see the finished experience in 15 seconds. This recipe encodes the core ideas behind [Receipt](https://receipt.wynter.ai):

- **Unified Thermal Receipt Mental Model** — one desktop viewport (`100dvh`, zero page scroll). A dark brushed printer slot at top-left feeds out a warm-paper serrated slip (`clip-path` unclipped layered drop-shadow) where **every numbered line IS one visual proof slide** — working identically for single-app step walkthroughs and multi-app connected chains (`Landing Page -> CRM -> Email -> App`).
- **Borderless Visual Proof Stage** — desktop and iPhone screenshots float side-by-side directly on the calm `#F7F7F5` desk canvas (no nested card frames), flanked by clean `<` / `>` arrows, keyboard navigation, and one short caption under 8 words. Non-UI hops show crisp email arrival cards or plain key/value record tables.
- **Quiet Optional References & Zero Novelty Fluff** — optional `PR`, `Site`, and `Slack` links tuck neatly above a faint pure-texture barcode only when provided. Approval stamps, comment boxes, receipt numbers, timing chatter, and copy-link toolbars are intentionally cut ([ADR 02](./decisions/02-no-novelty-fluff-cut-list.md)).
- **Clear Three-Surface Access Boundary** — `/` is a calm, login-free 1-page explainer; `/admin` is owner-only (OIDC SSO, passkey, or owner session); `/r/:slug` is zero-login unlisted (`noindex, nofollow`, `Referrer-Policy: no-referrer`) so teammates open it in one tap.
- **Built for AI Agents (`/mcp` + REST + CLI)** — Streamable HTTP MCP (`create_receipt`, `get_receipt`, `list_receipts`, `delete_receipt`) plus `POST /api/receipts` and a local-image-uploading CLI that treats every agent payload as untrusted input.

---

## Choose Your Starting Profile

During the interview, your agent recommends one of three curated profiles:

| Profile | Best For | Includes |
|---|---|---|
| **[`01-local-proof-server`](./profiles/01-local-proof-server.yaml)** | Fastest local build & demo | Single-process Node 22 + SQLite, local disk media, REST API, CLI uploader, `/`, owner `/admin`, and the full Thermal Receipt Viewer |
| **[`02-personal-cloud-mcp`](./profiles/02-personal-cloud-mcp.yaml)** *(Recommended)* | Personal cloud server for AI agents | Everything above + Streamable HTTP `/mcp`, multi-app chain cards, `VERIFY.md` check parsing, real `1200×630` PNG OG/Slack unfurls, and mobile iPhone-first polish |
| **[`03-team-multi-app-studio`](./profiles/03-team-multi-app-studio.yaml)** | Full hosted cloud rig | Everything above + OIDC + PKCE SSO for `/admin`, external S3/R2/Bunny CDN media, short-link redirect domain, and optional Slack webhook pings |

*Reference stack: Node 22+ (`node:http` + `node:sqlite`, server-rendered HTML/CSS/JS, minimal dependencies). Swap cleanly to Bun, Go, Python, or Rails during the interview.*

---

## Optional Modules

Only the modules you choose during the interview get built into your server:

| Module | What It Adds |
|---|---|
| [`multi-app-chain-proofs`](./modules/multi-app-chain-proofs/SPEC.md) | Connected multi-app hops (`hops[]`), rendered email arrival inbox cards, and plain key/value record tables on the same slip |
| [`cdn-object-media`](./modules/cdn-object-media/SPEC.md) | Content-addressed S3, Cloudflare R2, or Bunny Storage/CDN media uploads for stateless server deploys |
| [`oidc-admin-sso`](./modules/oidc-admin-sso/SPEC.md) | Owner-only OIDC + PKCE sign-in for `/admin` with explicit email/subject allowlist |
| [`short-link-redirect`](./modules/short-link-redirect/SPEC.md) | Optional short domain (`https://r.example.com/<slug>` -> `302` to `/r/<slug>`) with open-redirect protection |
| [`slack-notify-hook`](./modules/slack-notify-hook/SPEC.md) | Non-blocking incoming Slack webhook notification when an agent publishes a receipt (with per-receipt opt-out) |

---

## Phased Build Gates

`AGENTS.md` enforces four bounded vertical slices backed by declarative acceptance scenarios and synthetic fixtures:

1. **[Phase 0 — Proof Server & Thermal Receipt Viewer](./phases/P0-proof-server-and-viewer.md):** Pure validation core, SQLite + content-addressed raster media store, REST API, calm public `/`, and the complete `100dvh` Thermal Receipt Viewer at `/r/:slug`.
2. **[Phase 1 — Streamable HTTP MCP, CLI & Owner Admin](./phases/P1-mcp-and-cli-ingest.md):** Authenticated `/mcp` endpoint (4 tools), local-image-uploading `receipt-push` CLI with `VERIFY.md` parsing, and owner-only `/admin` archive.
3. **[Phase 2 — Raster OG Unfurls & Production Ops](./phases/P2-unfurls-and-production-ops.md):** Real `1200×630` PNG OG/Slack unfurl cards, `375px` iPhone-first responsive layout, `noindex` + `Referrer-Policy: no-referrer`, strict CSP, and full `VERIFY.md` + `NEVER.md` audit.
4. **[Phase 3 — Optional Modules](./phases/P3-optional-modules.md):** Layer only the optional modules recorded in `.recipe/lock.yaml`.

<details>
<summary><strong>Repository Map</strong></summary>

```text
receipt-recipe/
├── README.md                              # Overview, quick start, concept wireframe
├── IKIGAI.md                              # Reason for being — confirmed before code
├── VERIFY.md                              # Human-observable laws proven on the live server
├── NEVER.md                               # Aesthetic anchor + visual, copy & novelty-fluff refusals
├── AGENTS.md                              # Agent entry point & strict execution protocol
├── CLAUDE.md / GEMINI.md                  # 1-line pointers -> AGENTS.md
├── OPEN_RECIPE.md                         # The Open Recipe format standard
├── SPEC_VERSION                           # Semver (1.0.0)
├── LICENSE                                # MIT License
├── assets/
│   └── wireframe.svg                      # Concept wireframe of the thermal slip & borderless stage
├── interview/
│   ├── protocol.md                        # Auto-detect + intent stack + <=7 questions + lockfile
│   ├── questions.yaml                     # Conditional interview graph
│   └── profile.schema.json                # JSON Schema for the user's .recipe/lock.yaml
├── profiles/
│   ├── 01-local-proof-server.yaml
│   ├── 02-personal-cloud-mcp.yaml
│   └── 03-team-multi-app-studio.yaml
├── spec/
│   ├── principles.md                      # 5 core tenets & explicit non-goals
│   ├── architecture.md                    # Layered core/shell, route access matrix, SQLite schema
│   ├── receipt-model.md                   # Unified slip-line = proof-slide projection & references row
│   ├── design-system.md                   # Warm desk & paper tokens, clip-path chute, borderless stage
│   ├── lifecycle.md                       # Untrusted payload validation, media hashing, OG & security
│   └── contracts/
│       ├── receipt.schema.json            # Canonical Receipt JSON Schema (Draft 2020-12)
│       ├── api.openapi.yaml               # OpenAPI 3.1 REST API contract
│       └── mcp-tools.json                 # Streamable HTTP MCP (/mcp) tool definitions
├── decisions/                             # 5 ADRs including the no-novelty-fluff cut list
├── phases/                                # 4 bounded vertical slices with explicit exit gates
├── modules/                               # 5 self-contained opt-in capability specs
└── acceptance/
    ├── scenarios.yaml                     # Declarative Given/When/Then checks per phase & module
    └── fixtures/
        ├── single-app-receipt.json
        ├── multi-app-chain-receipt.json
        └── invalid-payloads.json
```

</details>

---

## License

MIT — use this recipe freely to build your own personal visual proof server and MCP endpoint. Your generated server and source code belong completely to you.

---

<div align="center">
<sub>An <a href="https://openrecipe.wynter.ai">Open Recipe</a> distilled from <a href="https://receipt.wynter.ai">Receipt</a> by <a href="https://wynter.ai">Wynter Jones</a>.</sub>
</div>
