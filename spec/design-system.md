# Design System & Thermal Receipt Craft

Receipt feels like a calm, physical desk: one warm-paper thermal slip emerging from a dark brushed printer slot on the left, and clean floating screens on the right.

---

## 1. Color & Typography Tokens

```json
{
  "surface": {
    "desk": "#F7F7F5",
    "paper": "#FFFDF9",
    "paperTopTint": "#F9F7F1",
    "paperBottomTint": "#F9F6EF",
    "lineHover": "#F3EFE6",
    "card": "#FFFFFF",
    "footer": "#0A0A0D"
  },
  "ink": {
    "primary": "#18181B",
    "heading": "#141417",
    "muted": "#52525B",
    "numeral": "#6E6B63",
    "activeNumeral": "#A1A1AA"
  },
  "border": {
    "hairline": "#E4E2DC",
    "dash": "#D8D4C9",
    "control": "#D6D3CB",
    "controlHover": "#A8A29E"
  },
  "status": {
    "passed": "#116946",
    "passedOnDark": "#5EEAD4",
    "open": "#9A5B04"
  },
  "typography": {
    "sans": "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Inter\", system-ui, sans-serif",
    "mono": "\"SF Mono\", ui-monospace, Menlo, Consolas, monospace"
  }
}
```

- Force light color scheme (`<meta name="color-scheme" content="light">`, `<meta name="theme-color" content="#F7F7F5">`) so the warm thermal paper always reads like paper on a desk.
- Apply `font-variant-numeric: tabular-nums` to all `.mono` slip numerals (`01`, `02`, `03`).
- Apply `text-wrap: balance` to slip headings, captions, and public explainer headlines to prevent orphan words.

---

## 2. Desktop Layout Geometry (`> 960px`)

- **Body shell (`body.page-receipt`):** `height: 100dvh; overflow: hidden; display: flex; flex-direction: column;` — zero vertical page scroll on desktop.
- **Top bar (`.bar`):** `height: 56px`, subtle bottom hairline (`1px solid #E4E2DC`), max-width `1400px` container, brand mark on the left (clean logo; optional subtle tilt `-3deg` straightening to `0deg` on hover). Zero clutter on `/r/:slug` (no login button, no copy-link bar, no stamp controls).
- **Main desk (`.desk`):** `flex: 1; min-height: 0; max-width: 1400px; padding: 24px 28px 20px; display: grid; grid-template-columns: 340px minmax(0, 1fr); gap: 40px;`
- **Footer (`.foot`):** `height: 48px`, quiet minimal signature or attribution line.

---

## 3. Printer Slot, Unclipped Chute & Serrated Slip

The physical illusion depends on four exact CSS details (`decisions/03-borderless-stage-and-unclipped-paper.md`):

1. **Brushed Dark Printer Slot (`.slot`):**
   - `height: 18px`, rounded top lip (`border-radius: 10px 10px 5px 5px`), metallic dark vertical gradient (`#303036` -> `#1B1B1F` -> `#111114`), subtle top specular highlight (`inset 0 1px 0 rgba(255,255,255,.22)`), and a deep `3px` black inner mouth slit (`::after`) where paper exits.
2. **Unclipped Chute (`.chute`):**
   - **Never use `overflow: hidden`** (it chops off the paper's side drop-shadows).
   - Use `overflow: visible; clip-path: inset(0 -56px -72px -56px); padding: 0 14px 24px; margin-top: -5px;` so the paper cleanly emerges from the top slot edge while its layered drop-shadow spills naturally onto the desk on the left, right, and bottom.
3. **Thermal Slip (`.slip` & `.slip-body`):**
   - Layered realistic paper drop-shadow via `filter: drop-shadow(0 1px 2px rgba(28,25,23,.07)) drop-shadow(0 10px 22px rgba(28,25,23,.09)) drop-shadow(0 24px 40px rgba(28,25,23,.06))` so the shadow follows the serrated bottom teeth.
   - Subtle top cast shadow (`::before`, `height: 18px`) directly under the printer lip.
   - One-shot subtle feed animation on initial load (`0.48s cubic-bezier(.2,.88,.3,1)` stepping slightly like a thermal feed), completely disabled under `@media (prefers-reduced-motion: reduce)`.
   - Dashed dividers (`1px dashed #D8D4C9`) separating header, numbered lines, optional references row, and faint texture barcode.
4. **Serrated Bottom Edge (`.slip-edge`):**
   - `height: 9px` repeating crisp triangle teeth matching `#F9F6EF` (rendered via inline SVG data URI or CSS mask/SVG strip) so the drop-shadow traces every tooth.

---

## 4. Slip Lines & Active Selection

- Each line (`.line`) is a full-width `<button type="button">` using a 3-column grid: `22px minmax(0, 1fr) 16px` (`01` monospace numeral | step/hop title | emerald checkmark or amber dash).
- **Inactive hover:** warm paper tint `#F3EFE6`.
- **Active line (`.is-on`, `aria-current="step"`):** dark charcoal pill (`#18181B` with subtle `#27272B -> #161619` gradient, white text, `#A1A1AA` numeral, `#5EEAD4` passed mark, subtle elevation shadow).
- If a receipt has many items (> 8), `.lines` scrolls cleanly inside the slip (`overflow-y: auto; min-height: 0`) without breaking the desktop `100dvh` viewport lock.

---

## 5. Borderless Visual Proof Stage

- **No enclosing card frame:** `.stage` sits directly on `#F7F7F5` with zero background card or border.
- **Screenshot container (`.shots`):** `aspect-ratio: 2.4; max-height: calc(100% - 44px); display: flex; align-items: center; justify-content: center; gap: 30px; padding: 0 60px;`
- **Desktop + iPhone proportion:** When both exist on the same slide, `.wide` takes `flex-basis: 74%` and `.tall` takes `flex-basis: 23%`. Every screenshot image floats with `filter: drop-shadow(0 18px 30px rgba(24,24,27,.14)) drop-shadow(0 2px 6px rgba(24,24,27,.08))`.
- **Single short caption (`.cap`):** Centered beneath the frames (`15px`, `#52525B`, `< 8` words recommended, `text-wrap: balance`). On tablet/phone, prefix with the bold step title so context stays clear after scrolling down to the stage.
- **Navigation arrows (`.arrow`):** Clean `44×44` circular buttons (`prev` at `left: 0`, `next` at `right: 0`, vertically centered on the shots), rendered only when `items.length > 1`.
- **Non-UI cards (`.card`):** Email arrival card and `<dl class="card rec">` record card are the only boxed surfaces on the stage (`#FFFFFF`, `1px solid #E4E2DC`, `border-radius: 14px`, `max-width: 500px`).

---

## 6. Responsive Breakpoints & Keyboard Map

- **Tablet & Phone (`<= 960px`):** Restore normal vertical scroll (`height: auto; overflow: visible`), stack `.desk` to 1 column (slip centered up to `400px` wide on top, stage below), shrink arrows to `38×38`, and smooth-scroll the stage into view when tapping a slip line.
- **Phone (`<= 600px`):** When a slide has both `.wide` (desktop) and `.tall` (iPhone) frames, hide `.wide` and expand `.tall` to `100%` basis so the reviewer gets a crisp, legible iPhone screenshot immediately.
- **Keyboard shortcuts on `/r/:slug`:**
  - `ArrowRight` -> next proof slide (wraps around)
  - `ArrowLeft` -> previous proof slide (wraps around)
  - Standard `Tab` + `Enter`/`Space` on slip line buttons and arrows.
