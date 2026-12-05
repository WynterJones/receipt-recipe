# ADR 01 — Unified "Every Slip Line IS One Proof Slide" Model

## Status
Accepted (Core Mental Model)

## Context
Early prototypes split Receipt into two distinct page layouts: a step gallery for single-app changes and a horizontal node-and-arrow workflow diagram for multi-app connected flows (`Landing Page -> CRM -> Email -> App`). Maintaining two layouts added visual complexity, broke single-viewport reading on desktop, and forced non-technical reviewers to learn diagram conventions just to see if a signup flow worked.

## Decision
Collapse single-app steps (`steps[]`) and multi-app connected hops (`hops[]`) into **one unified projection (`SlipItem[]`)**:
- Every numbered line (`01`, `02`, `03`…) on the left thermal paper slip IS one visual proof slide on the right stage.
- For single-app receipts, each line is a user-visible step (`title`, `caption`, desktop/iPhone screenshots).
- For multi-app chains, each line is one connected app stop (`app`, `does`, desktop/iPhone screenshots, email arrival card, or structured key/value record card).
- Clicking any line, clicking `<` / `>`, or pressing `ArrowLeft` / `ArrowRight` walks both kinds with identical muscle memory.

## Consequences
- One renderer, one CSS layout, and one mental model a non-technical teammate understands in 2 seconds.
- Multi-app flows stay readable on both 1440px desktops and 375px phones without awkward horizontal flowcharts.
