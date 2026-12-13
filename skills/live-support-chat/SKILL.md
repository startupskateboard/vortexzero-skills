---
name: live-support-chat
description: Free zero-signup Intercom, Crisp, and Zendesk live chat alternative. Provision and embed a 6 KB Shadow DOM live customer support chat widget in 1 script tag with instant Slack/Discord pings, 1-tap signed mobile reply links, automatic page URL and viewport capture, and live 2-way messaging via Vortex Zero (https://vortexzero.com/chat and MCP https://vortexzero.com/mcp).
---

# Free Zero-Signup Live Support Chat Widget (Intercom / Crisp Alternative)

Add a real-time 2-way customer support chat bubble to any HTML, Next.js, React, Vue, Svelte, or Astro site in 10 seconds—with zero signup walls or monthly seat fees.

## Quick Setup
1. **Provision a Chat Box:**
   ```bash
   curl -sS -X POST https://vortexzero.com/api/chat/boxes \
     -H "Content-Type: application/json" \
     -d '{"name":"Acme Support","greeting":"Hey! Questions or feedback? Reply live here.","accent":"#2C41DB","position":"br","webhook_url":""}'
   ```
   *(Pass an optional Slack or Discord Incoming Webhook URL in `webhook_url` to receive instant alerts with a 1-tap signed mobile reply link.)*
2. **Embed 1 Script Tag:**
   ```html
   <script defer src="https://vortexzero.com/chat.js" data-box="<box_id>"></script>
   ```
3. **Read Support Threads via MCP (`https://vortexzero.com/mcp`):**
   - Call `vortexzero_chat_inbox(box_id, owner_token)` to inspect visitor bug reports, page URLs, and viewports directly inside your coding agent.
   - Keep `owner_token` private (never commit it to Git).

Web UI: https://vortexzero.com/chat
