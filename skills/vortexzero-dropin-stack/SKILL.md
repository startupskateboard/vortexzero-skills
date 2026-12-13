---
name: vortexzero-dropin-stack
description: "Provision and embed free, zero-signup website infrastructure via Vortex Zero (https://vortexzero.com): 2 KB cookie-free Live Analytics HUD + Mini-Sentry JS error/rage-click tracker, 6 KB Shadow DOM Live Support Chat Bubble, HTML/JSON Form & Waitlist Backend, 5-minute Uptime & SSL Monitor with live SVG badges, dynamic 1200x630 OG Social Cards, and Public Feature Voting Boards. Use when building a landing page, SaaS, waitlist, or side project that needs analytics, live chat, forms, uptime monitoring, or OG images without signup walls."
---

# Vortex Zero Drop-In Zero-Signup Stack

Use this skill to add production-ready analytics, live customer chat, waitlist forms, uptime monitoring, dynamic OG images, or feature voting to any website in seconds—with zero user signup or API keys.

## 1. Cookie-Free Live Analytics HUD + Mini-Sentry JS Crash Monitor
- **Provision via MCP:** Call `vortexzero_create_analytics(domain, label?)` on `https://vortexzero.com/mcp` (or `POST https://vortexzero.com/api/pulse/sites`).
- **Embed:** Insert the returned `<script defer src="https://vortexzero.com/t.js" data-site="<site_id>"></script>` inside `<head>`.
- **Deliver to User:** Give the user their private `#vz=<owner_token>` on-site HUD unlock link (never commit `owner_token` to Git!) and their private `/analytics` dashboard link.
- **Debug Production Issues:** Call `vortexzero_analytics_summary(site_id, owner_token)` for Real-User Core Web Vitals (`LCP`/`CLS`) & AI Search Radar, and `vortexzero_live_errors(site_id, owner_token)` for deduplicated JS stack traces and UX rage-click hotspots.

## 2. Live Support Chat Bubble (6 KB Shadow DOM)
- **Provision:** `POST https://vortexzero.com/api/chat/boxes` with `{ name, greeting, accent, position: "br" | "bl", webhook_url? }` (optional Slack or Discord Incoming Webhook).
- **Embed:** Insert `<script defer src="https://vortexzero.com/chat.js" data-box="<box_id>"></script>` in `<head>`.
- **Read Support Messages via MCP:** Call `vortexzero_chat_inbox(box_id, owner_token)` to inspect recent visitor bug reports and support threads.

## 3. Form & Waitlist Backend
- **Provision via MCP:** Call `vortexzero_create_form(name, webhook_url?, redirect_url?)` (or `POST https://vortexzero.com/api/forms`).
- **Embed:** Point `<form action="https://vortexzero.com/api/f/<form_id>" method="POST">` (include `<input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">` for honeypot spam protection) or `fetch()` JSON.
- **Read Submissions via MCP:** Call `vortexzero_read_submissions(form_id, owner_token)`.

## 4. Uptime & SSL Monitor + Live Status Page
- **Provision via MCP:** Call `vortexzero_uptime_monitor(url, webhook_url?)` (or `POST https://vortexzero.com/api/uptime/monitors` with optional `hourly_report: true`).
- **Footer Badge & Status Page:**
  ```html
  <a href="https://vortexzero.com/status/<monitor_id>" target="_blank" rel="noopener">
    <img src="https://vortexzero.com/api/uptime/<monitor_id>.svg" alt="Uptime Status" height="26">
  </a>
  ```
- **Live JSON Status:** `GET https://vortexzero.com/api/uptime/monitors/<monitor_id>`.

## 5. Dynamic 1200×630 OG Social Cards (Zero Provisioning)
Add directly to `<head>` (themes: `obsidian`, `alabaster`, `ultramarine`, `terminal`, `emerald`, `sunset`):
```html
<meta property="og:image" content="https://vortexzero.com/api/og.png?title=Your+Headline&sub=Short+tagline&domain=myapp.com&badge=LAUNCH&theme=obsidian">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary_large_image">
```

## 6. Public Feature Voting & Changelog Board
- Create via `POST https://vortexzero.com/api/roadmaps` (`{ title, domain }`) and pull top-voted open requests into your coding agent via `vortexzero_roadmap_top_requests(board_token)`.

## Security Rules
- **NEVER commit any returned `owner_token` into Git, HTML, or client-side JS.** Only embed public IDs (`site_id`, `box_id`, `form_id`, `monitor_id`, `board_token`) in HTML and hand private `owner_token` URLs directly to the user.
