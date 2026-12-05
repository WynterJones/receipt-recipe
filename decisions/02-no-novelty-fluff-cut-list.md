# ADR 02 — No Novelty Fluff (Why Stamps, Comments, Numbers & Timing Were Cut)

## Status
Accepted (Core Product Discipline)

## Context
The "receipt" metaphor makes it tempting to pile on playful novelties and workflow chrome: animated rubber "VERIFIED" stamps, viewer approval buttons, comment boxes, printed receipt numbers under the barcode, "Agent ran for 42 minutes" metadata banners, and prominent "Copy Slack Link" toolbars. Every prototype iteration that included these made the page feel noisier, slower to scan, and closer to a miniature Jira ticket.

## Decision
Cut every piece of novelty and workflow fluff from `/r/:slug`:
1. **No rubber approval stamps or viewer-stamp buttons:** The link is only shared when the builder wants to show finished proof. Adding stamp states adds ceremony without adding clarity.
2. **No comment boxes or feedback threads:** Teammates already reply in Slack, email, or the PR where the link was pasted. A second comment box splits conversation into two places.
3. **No printed receipt numbers under the barcode:** The barcode at the bottom of the slip is pure subtle paper texture (`opacity: 0.22`). Printing a fake serial number or slug string underneath adds visual noise nobody reads.
4. **No timing chatter ("ran for 42m", "0.4s handoff"):** Reviewers care whether the finished experience works, not how long an agent spent running commands.
5. **No loud "Copy Link" toolbar chrome on `/r/:slug`:** The browser URL bar and the agent's returned link already handle sharing. Removing action bars keeps `/r/:slug` completely calm for the recipient.
6. **Optional reference links stay quiet:** When provided, compact `PR`, `Site`, and `Slack` links tuck unobtrusively above the faint barcode — never as bulky header buttons.

## Consequences
- Opening `/r/:slug` immediately directs the eye to the paper slip and the real screens — review finishes in under 15 seconds.
- Zero write endpoints are exposed to unauthenticated viewers on `/r/:slug`, shrinking the security surface to read-only HTML.
