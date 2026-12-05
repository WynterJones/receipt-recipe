# Module: `slack-notify-hook`

*Requires: `P0` (and recommended `P2` for raster OG unfurls).*

Optionally notifies a private Slack channel (or generic webhook receiver) whenever an agent publishes a new receipt.

---

## 1. Configuration

- `SLACK_WEBHOOK_URL` (optional `https://` incoming webhook URL; disabled cleanly when unset)

---

## 2. Behavior & Safety Rules

1. **Non-Blocking Best-Effort Delivery:** Fire the webhook asynchronously after SQLite persistence succeeds with a strict `5s` timeout. A Slack outage or timeout MUST NEVER fail `POST /api/receipts` or `create_receipt` — log a structured JSON warning with `request_id` and still return `201`.
2. **Quiet, Plain Message Format:** Send one concise line — zero emoji spam, zero timing chatter, zero dev logs:
   - Single-app: `"<title> — <N> steps shown: <short_url || url>"`
   - Multi-app chain: `"<title> — <N> connected apps shown: <short_url || url>"`
   - If `open_checks > 0`, append `" (<open_checks> checks still open)"`.
3. **Opt-Out Per Receipt:** Support an optional boolean `notify: false` flag on `POST /api/receipts` (or skip notifications for test/smoke runs) so automated verification tests do not spam the team channel.
