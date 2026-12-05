# ADR 03 — Borderless Proof Stage & Unclipped Printer Chute Shadow

## Status
Accepted (Core Visual Craft)

## Context
Two subtle CSS mistakes make visual proof pages look synthetic instead of calm and physical:
1. Wrapping screenshots inside bordered white cards creates "boxes inside boxes" (browser chrome inside a card inside a viewport) that steals stage space and competes with the actual UI being reviewed.
2. Using `overflow: hidden` on the container below the thermal printer slot cleanly masks the paper emerging from the top slot during the feed animation, *but* brutally slices off the paper slip's soft side and bottom drop-shadows.

## Decision
1. **Borderless Stage:** Float desktop (`.wide`, 74% basis) and iPhone (`.tall`, 23% basis) screenshots directly on the `#F7F7F5` desk surface with soft layered `filter: drop-shadow(...)` — no enclosing card, border, or backdrop container. Reserve `.card` boxes strictly for non-screenshot evidence (`email` arrival cards and `record` tables).
2. **Unclipped Chute (`clip-path` over `overflow: hidden`):** Keep `.chute` at `overflow: visible` and mask only the top edge right inside the printer mouth with `clip-path: inset(0 -56px -72px -56px)`. Apply layered `filter: drop-shadow(...)` directly on `.slip` so the shadow wraps naturally around both the straight paper sides and the serrated SVG bottom teeth.

## Consequences
- Screenshots get maximum pixel clarity and instant visual calm with zero decorative clutter.
- The thermal paper feels genuinely lifted off the desk with smooth unclipped shadows along every serrated tooth.
