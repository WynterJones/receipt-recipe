# Interactive Interview Protocol

The interview exists for two purposes: **confirm the user's Living Intent Stack (`IKIGAI.md`, `VERIFY.md`, `NEVER.md`)** and **produce a clean, validated `.recipe/lock.yaml` and `.recipe/decisions.md` in the user's new project directory** so you build *their* version of Receipt rather than guessing.

Keep the interview fast, sharp, and low-ceremony. Never turn it into a 25-question form.

---

## Step 1 — Auto-Detect First (Zero Questions Needed)

Before asking the user anything, run lightweight read-only checks on their local machine (only if your environment allows shell execution; otherwise ask):

- **Operating System & Arch:** `uname -sm`
- **Available Runtimes & Tools:** Check `node -v`, `bun -v`, `go version`, `python3 --version`, `ruby -v`, `sqlite3 --version`, `docker --version`
- **Likely Workspace Root:** Check if `~/Work`, `~/Projects`, `~/Code`, or `~/dev` exists

Present a compact 4–5 line summary of what you detected so the user sees you already did the legwork.

---

## Step 2 — Confirm the Living Intent Stack First (Before Stack & Modules)

Before choosing profiles or modules, settle *why* the user is building this, *what proves it works*, and *what it refuses*:

1. Share this recipe's root `IKIGAI.md` (`Reason`, `For`, `Without it`, `Never`, `Enough`, `Verdict`) as a starting draft.
2. Ask if that reason fits them as-is or if they want to sharpen it for their own workflow. Push back on vague answers or buzzwords, and enforce the one-sentence `Reason` rule (`This exists so that [who] can [action] without [pain]` — **no `"and"`**).
3. If the user realizes they don't actually need to build their own version (`Verdict: Don't do this project.`), respect that verdict and stop cleanly without scaffolding code.
4. Briefly confirm `VERIFY.md` (human-observable laws) and `NEVER.md` (aesthetic anchor + no-novelty-fluff refusals), noting any personal taste rules they want added.

---

## Step 3 — Ask At Most 7 Questions

Use `interview/questions.yaml` as your guide. Follow these rules:

1. **Skip questions already answered by detection** unless there is a meaningful choice.
2. **Ask only questions that change an architectural decision.** Every question maps to a profile, runtime stack, `/admin` auth method, media storage backend, hosting target, or optional module.
3. **Offer a crisp recommended default** for every question so the user can reply with "defaults" or tweak just 1–2 answers.
4. **Group questions cleanly** (1–2 tight batches, never 7 separate back-and-forth turns).
5. **Default to starting clean:** Recommend `02-personal-cloud-mcp` unless the user only wants a local proof server (`01-local-proof-server`) or wants full multi-app chain cards + short-link domain + Slack notifications (`03-team-multi-app-studio`).

---

## Step 4 — Resolve Conflicts & Confirm the Plan

Before writing any code:

- Check for conflicts:
  - `oidc-admin-sso` requires a public callback URL (or local callback config) and an OIDC issuer (`OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_ALLOWED_EMAILS` / `OIDC_ALLOWED_SUBS`); if the user chose `01-local-proof-server`, default `/admin` auth to `bearer-session` or `passkey` instead.
  - `cdn-object-media` requires bucket/storage env vars (`MEDIA_BUCKET` / `MEDIA_STORAGE_URL` / `MEDIA_PUBLIC_BASE_URL`); if omitted, store content-addressed media on a persistent disk volume (`DATA_DIR/media`).
  - `short-link-redirect` requires a second hostname (e.g. `r.example.com`) routed to the same server or edge redirect rule.
- Show a short **Build Plan Summary**:
  - Target directory (e.g., `~/Work/my-receipt`)
  - Selected profile, runtime stack, and storage driver (`SQLite` default)
  - Owner `/admin` auth strategy and public domain plan
  - Enabled modules (and explicitly omitted modules)
  - What Phase 0 will prove first

Wait for a simple confirmation ("looks good" / tweaks) before scaffolding.

---

## Step 5 — Initialize the User's Repo, Intent Stack & Lockfile

Inside the **user's new target directory** (never inside this recipe repo):

1. Initialize git (`git init -b main`) with a clean `.gitignore` (excluding `.env*`, `data/`, `*.sqlite*`, `node_modules/`, build outputs).
2. Write the confirmed `IKIGAI.md`, `VERIFY.md`, and `NEVER.md` at the root of their new repository.
3. Create `.recipe/lock.yaml` conforming to `interview/profile.schema.json`.
4. Create `.recipe/decisions.md` summarizing:
   - The user's answers, chosen domain/URL structure, and `/admin` auth mode
   - Chosen runtime stack (and any intentional deviations from the Node 22 + `node:sqlite` reference stack)
   - Enabled modules and explicit non-goals
   - Detected OS and runtime versions at build time
5. Proceed directly into `phases/P0-proof-server-and-viewer.md`.
