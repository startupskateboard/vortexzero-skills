---
name: cookie-free-analytics
description: Free zero-signup Plausible, Fathom, and Mini-Sentry alternative. Provision a 2 KB cookie-free Live Analytics HUD, live visitor counter, Real-User Core Web Vitals (LCP/CLS), AI Search Radar, deduplicated JS crash stack traces, UX rage-click detector, and Slack/Discord crash alerts via Vortex Zero (https://vortexzero.com/analytics and MCP https://vortexzero.com/mcp). Ideal for Next.js, Vite, Astro, React, SaaS, and vibe-coded web apps.
---

# Cookie-Free Analytics HUD + Mini-Sentry Error Tracker

Drop a privacy-first, GDPR-friendly 2 KB analytics and JavaScript crash monitoring tag onto any website with zero accounts, zero cookie banners, and zero paywalls.

## Quick Setup via MCP (`https://vortexzero.com/mcp`) or REST API
1. **Provision Site:** Call `vortexzero_create_analytics(domain, label?)` via MCP (or `POST https://vortexzero.com/api/pulse/sites`).
2. **Embed 1 Tag in `<head>`:**
   ```html
   <script defer src="https://vortexzero.com/t.js" data-site="<site_id>"></script>
   ```
3. **Unlock the On-Site Live HUD:** Hand the user their private `#vz=<owner_token>` link (never commit `owner_token` to Git!) so they can view live visitors, top pages, referrers, and errors directly on their own site.
4. **Query Telemetry from Your Coding Agent:**
   - `vortexzero_analytics_summary(site_id, owner_token)` — Live online count, 24h/7d/30d views, Core Web Vitals (`LCP` & `CLS`), and AI referrer radar (ChatGPT, Perplexity, Claude).
   - `vortexzero_live_errors(site_id, owner_token)` — Deduplicated runtime JS exceptions, stack traces, and UX rage-click hotspots ready for instant bug fixes.

Web UI: https://vortexzero.com/analytics
