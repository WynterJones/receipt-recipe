# Module: `multi-app-chain-proofs`

*Enabled by default in all profiles; requires `P0`.*

Extends Receipt's unified thermal slip so work spanning several connected services (for example: `Opt-In Page -> CRM Contact -> Welcome Email -> Course App`) renders with the exact same one-line-equals-one-slide clarity as a single-app walkthrough.

---

## 1. Unified Hop Projection

- When `hops[]` is non-empty, set `kind: "chain"` and project each hop into a `SlipItem`:
  - `title` = `hop.app` (e.g. `"Opt-In Page"`, `"CRM Contact"`, `"Welcome Email"`, `"App Access"`)
  - `caption` = `hop.does` (one short plain sentence under 8 words)
  - `ok` = `(hop.checks || []).every(c => c.ok)` — if any check on that hop failed, its slip line displays the amber open-dash mark instead of the emerald check.
- Never build a separate flowchart or node-diagram page; keep every hop as a numbered line on the thermal paper slip (`decisions/01-unified-line-equals-slide-model.md`).

---

## 2. Non-UI Proof Cards

Connected flows often include hops with no browser screen (an email that landed in an inbox, a CRM tag applied, or a billing record created). Support two clean stage cards in addition to borderless screenshots:

1. **Email Arrival Card (`evidence.type == "email"`):**
   - White card (`max-width: 500px`, `1px solid #E4E2DC`, `border-radius: 14px`, soft elevation shadow).
   - Displays bold `subject`, muted `from` line, plain-text body (HTML-escaped, `\n` converted to `<br>`, clamped cleanly to 7 lines), and an optional emerald `cta` label pill.
   - Never render raw HTML email payloads directly into the DOM.
2. **Structured Record Card (`evidence.type == "record"` or `"webhook"`):**
   - White `<dl class="card rec">` (`max-width: 500px`) with dashed `#D4D1C8` row dividers.
   - Left `<dt>` shows plain-English field label (muted); right `<dd>` shows bold value (right-aligned).
   - Never dump raw JSON blobs or stack traces.

---

## 3. Unfurl Description

- Set `og:description` for chain receipts to `"N connected apps shown"` so Slack previews communicate immediately that the proof spans multiple services.
