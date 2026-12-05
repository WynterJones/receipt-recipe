# NEVER.md

Telling an AI what you want leaves a hundred ways to clutter a calm proof page. Telling it what you **refuse** locks in Receipt's craft from the first commit.

## Aesthetic Anchor (3 Lines)
- **Surface:** Calm warm desk (`#F7F7F5`) holding a single warm-paper thermal slip (`#FFFDF9`) fed out of a dark brushed printer slot, with generous breathing room.
- **Type:** Clean system sans (`-apple-system`, `Inter`, system-ui) with balanced titles (`text-wrap: balance`) and crisp tabular monospace numerals (`01`, `02`, `03`) for slip indices.
- **Accent:** Ink charcoal (`#18181B`) for the active slip line, deep emerald (`#116946`) for passed marks, and warm amber (`#9A5B04`) for open checks — never default browser blue or neon gradients.

## Visual & Layout Refusals
- **No nested card frames around screenshots** on the proof stage — desktop and iPhone frames float directly on the calm desk canvas with soft drop-shadows.
- **No clipped drop-shadows on the printer chute** — never use `overflow: hidden` on the chute; use `clip-path: inset(0 -56px -72px -56px)` so the slip emerges cleanly from the slot while keeping soft side and bottom shadows intact.
- **No thick colored left borders** on cards, callouts, or alerts (`border-left-width >= 3px`).
- **No eyebrow captions** (tiny uppercase tracked labels sitting above `h1` or `h2`).
- **No orphan headline or subheadline words** at `1440px` or `375px` (`text-wrap: balance` + disciplined `max-width`).
- **No fake HTML/CSS UI mockups** pretending to be real product screenshots on live receipts.
- **No low-contrast muted text** (every readable string must clear WCAG AA `>= 4.5:1`; `>= 3:1` for `>= 24px` headings) and **no horizontal overflow** at `375px`.

## Product & Novelty-Fluff Refusals (Receipt-Specific)
- **No rubber approval stamps, "Stamp Verified" buttons, or viewer stamp widgets** — the receipt itself IS the proof.
- **No comment boxes, feedback threads, or emoji reactions** on `/r/:slug` — discussion stays in Slack, email, or the PR.
- **No printed receipt numbers under the barcode, no "agent ran for 42m" timing chatter, and no loud "Copy Link" toolbar chrome** — keep the barcode pure subtle texture and let the browser URL bar do its job.
- **No diffs, raw JSON dumps, or terminal logs** on `/r/:slug` — show what a human sees (screens, rendered emails, plain key/value tables).
- **No login wall on `/` or `/r/:slug`** — `/` is a calm 1-page explainer, `/r/:slug` is zero-login unlisted (`noindex`), and only `/admin` requires owner sign-in.

## Copy & Form Refusals
- **No AI buzzwords** in rendered copy: `seamless`, `powerful`, `unlock`, `supercharge`, `elevate`, `effortless`, `game-changing`, `revolutionary`, `delve`, `tapestry`, `vibrant`, `streamline`.
- **No placeholder text inside form inputs** (no `"you@example.com"` or fake names stuffed into `<input placeholder>` — use clear visible `<label>` elements).
- **No dev or pipeline leaks** in user-facing copy (no build status notes, internal codenames, staging URLs, or agent commentary).
