# Unified Thermal Receipt Mental Model

Receipt deliberately avoids maintaining two separate UIs for "single-app walkthroughs" and "multi-app connected flows." Both normalize into **one unified list of slip items** rendered on the exact same desk.

---

## 1. The Projection Rule (`ItemProjector`)

Every receipt contains either:
- **`steps[]`** (`kind: "single"`) — sequential screens inside one app (e.g. `01 Sign in`, `02 Upgrade plan`, `03 Confirmation`), OR
- **`hops[]`** (`kind: "chain"`) — sequential stops across connected apps (e.g. `01 Opt-In Page`, `02 CRM Contact`, `03 Welcome Email`, `04 Course Access`).

The pure `ItemProjector` projects either structure into an ordered array of **`SlipItem`** records:

| Field | From `steps[i]` (`kind: "single"`) | From `hops[i]` (`kind: "chain"`) |
|---|---|---|
| `index` | `01`, `02`, `03`… (1-based, zero-padded to 2 digits) | `01`, `02`, `03`… (1-based, zero-padded to 2 digits) |
| `title` | `step.title` (target 2–5 words, max 60 chars) | `hop.app` (target 2–5 words, max 60 chars) |
| `caption` | `step.caption` (target < 8 words, max 160 chars) | `hop.does` (target < 8 words, max 160 chars) |
| `desktop` | `step.desktop` (optional raster image URL) | First `evidence` of `type: "screenshot"` where `device != "iphone"` |
| `iphone` | `step.iphone` (optional raster image URL) | First `evidence` of `type: "screenshot"` where `device == "iphone"` |
| `email` | `null` | First `evidence` of `type: "email"` |
| `record` | `null` | First `evidence` of `type: "record"` (or `type: "webhook"` normalized to `record`) |
| `ok` | `step.ok ?? true` | `(hop.checks || []).every(c => c.ok)` |

### Checks-Only Fallback
If an agent pushes a receipt containing top-level `checks[]` (or `verify_md`) with zero `steps[]` and zero `hops[]`, the slip still prints each check as a numbered non-interactive line with its pass/open mark, and the stage shows a quiet `"No screenshots attached."` message.

---

## 2. Visual Proof Slide Priority

For each `SlipItem`, the stage renders **one primary visual proof** using this deterministic priority order:

1. **Screenshots (`desktop` and/or `iphone`):**
   - If both exist: display side-by-side directly on the desk (`wide` 74% basis + `tall` 23% basis on desktop; iPhone-only on `<= 600px` screens).
   - If only one exists: center it cleanly on the stage at `100%` container height/width bounds without distortion.
2. **Email Arrival Card (`email`):**
   - Renders a crisp white inbox preview card (`max-width: 500px`) showing bold `subject`, muted `from` address, up to 7 lines of plain-text `body`, and an optional emerald `cta` button badge — proving a real transactional or delivery email arrived without dumping raw MIME headers.
3. **Structured Record Card (`record`):**
   - Renders a crisp white `<dl>` card (`max-width: 500px`) with dashed horizontal dividers between plain-English `label` (left, muted) and `value` (right, bold) pairs — proving a CRM contact, Stripe customer, webhook, or database row landed without dumping raw JSON.
4. **Fallback:** Quiet muted text `"No visual proof attached for this step."`

---

## 3. Top-Level Open-Check Indicator

If the receipt includes top-level `checks[]` or `verify_md` lines and one or more checks are unchecked (`ok: false`), render a single quiet amber line below the slip list:

- `"1 check still open"` (singular) or `"N checks still open"` (plural).
- Never hide failed checks and never silently coerce `- [ ]` lines into passed checks.

---

## 4. Optional Unobtrusive Reference Row

When the agent provides optional `references` (`pr`, `site`, `slack` — each validated as `http://` or `https://`), render a single compact row of quiet links tucked directly **above the faint texture barcode** at the bottom of the slip:

```text
────────────────────────────────
  PR  ·  Site  ·  Slack
  ||| || | |||| || | ||| ||
```

- Only render links whose URL is present and valid (e.g. if only `site` is provided, show just `Site`).
- If no references are provided, omit the entire row and its separator so the slip stays minimal.
- Every external reference link opens in a new tab with `target="_blank" rel="noopener noreferrer"`.

---

## 5. Pure Texture Barcode

At the very bottom of the thermal slip sits a deterministic SVG barcode seeded from `receipt.slug` (FNV-1a hash generating ~42 crisp vertical bars at `height: 18px`, `opacity: 0.22`, `aria-hidden="true"`).

- **Pure visual texture only:** Never print a serial number, slug string, or timestamp underneath the barcode.
