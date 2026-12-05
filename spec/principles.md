# Core Principles & Non-Goals

These tenets govern every architectural and UX trade-off in **Receipt**. Preserve them unless the user records an intentional deviation in `.recipe/decisions.md`.

---

## Five Core Tenets

1. **Every Numbered Slip Line IS One Proof Slide**
   A receipt has one mental model: a warm-paper thermal slip on the left, real visual proof on the right. Whether the work touched one screen flow (`steps[]`) or four connected services (`hops[]`), each numbered line (`01`, `02`, `03`) selects the exact visual proof on the stage. Clicking a line, clicking `<` / `>`, or pressing Left/Right arrows walks the proof in under 15 seconds.

2. **Borderless Visual Proof on a Calm Desk**
   Real screenshots do not need boxes inside boxes. Desktop and iPhone frames float side-by-side directly on the warm desk surface (`#F7F7F5`) with soft layered drop-shadows, flanked only by clean `<` / `>` navigation arrows and one plain caption under 8 words. Non-UI hops render crisp email-arrival cards or plain label/value record tables — never raw JSON or terminal output.

3. **One Viewport on Desktop, iPhone-First on Phones**
   On desktop (`> 960px`), `/r/:slug` fits inside `100dvh` with zero vertical page scrolling so the slip and the active proof stay locked together. On phones (`<= 600px`), when a slide includes both desktop and iPhone frames, hide the wide desktop frame and display the iPhone frame at full stage width so a reviewer never pinch-zooms a tiny desktop shot.

4. **Public Explainer, Owner-Only Admin, Zero-Login Unlisted Proof**
   Three surfaces, three strict roles:
   - `GET /` is a calm, minimal 1-page explainer with no login wall.
   - `GET /admin` is owner-only (OIDC SSO, passkey, or owner session) for browsing, inspecting, or deleting past receipts.
   - `GET /r/:slug` requires zero login, carries `noindex, nofollow`, and uses unguessable slugs so teammates open any link in one click from Slack or email.

5. **Built for Agents to Call as Their Final Step**
   AI coding agents already capture screenshots and verify checks before finishing a run. Receipt turns those existing artifacts into one structured call (`POST /api/receipts` or MCP `create_receipt`) — treating every incoming payload as untrusted, validating strictly, and returning one clean shareable URL.

---

## Explicit Non-Goals (Do Not Build)

- **Not a manual screen recorder or video editor.** Never add a record button or timeline editor. Agents push finished visual evidence; humans just open the link and read it.
- **Not a stamp, approval, or comment-thread workflow (`decisions/02-no-novelty-fluff-cut-list.md`).** Cut rubber approval stamps, viewer-stamp buttons, comment boxes, receipt serial numbers, agent runtime chatter, and loud copy-link toolbars. Discussion already lives in Slack, email, or the PR.
- **Not a code diff viewer or log dump.** Keep terminal transcripts, stack traces, and raw webhook JSON out of `/r/:slug`. Show what a real person sees on screen or receives in their inbox.
- **Not a multi-tenant SaaS dashboard.** Receipt is an owner-operated personal proof server. One owner manages `/admin`; agents publish via Bearer token; teammates only ever open `/r/:slug`.
