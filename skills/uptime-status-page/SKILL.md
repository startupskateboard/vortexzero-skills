---
name: uptime-status-page
description: Free zero-signup UptimeRobot and BetterStack alternative. Create a 5-minute HTTP uptime and SSL certificate expiry monitor with Slack/Discord downtime alerts, hourly health digests, an embeddable live SVG status badge, and a public /status/<id> page via Vortex Zero (https://vortexzero.com/uptime and MCP https://vortexzero.com/mcp).
---

# Free Uptime Monitor, SSL Expiry Alerts & Public Status Page

Monitor any public website or API endpoint every 5 minutes without creating an account—and embed a live status badge linked to a hosted public status page.

## Quick Setup via MCP (`https://vortexzero.com/mcp`) or REST API
1. **Create Monitor:** Call `vortexzero_create_uptime_monitor(url, label?, webhook_url?)` via MCP (or `POST https://vortexzero.com/api/uptime/monitors`).
2. **Embed Live SVG Status Badge Linked to Public Status Page:**
   ```html
   <a href="https://vortexzero.com/status/<monitor_id>" target="_blank" rel="noopener">
     <img src="https://vortexzero.com/api/uptime/badge/<monitor_id>.svg" alt="Service status">
   </a>
   ```
3. **Inspect Live Uptime & SSL Expiry JSON:**
   - `GET https://vortexzero.com/api/uptime/monitors/<monitor_id>` returns current HTTP status, latency (ms), 24h uptime %, and SSL certificate days remaining.
   - Optional Slack/Discord alerts fire immediately on down/recovery and optionally send hourly status summaries.

Web UI: https://vortexzero.com/uptime
