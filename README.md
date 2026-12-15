# Vortex Zero — 52 Free Zero-Signup Web SaaS Tools, Agent Skills (`skills.sh`) & 37-Tool Remote MCP

[![Vortex Zero MCP connector](https://glama.ai/mcp/connectors/com.vortexzero/vortexzero/badges/score.svg)](https://glama.ai/mcp/connectors/com.vortexzero/vortexzero)

Official Agent Skills & Remote MCP repository for **[Vortex Zero](https://vortexzero.com)** (operated by [Demist AI, Inc.](https://demist.ai)) — **52 free, ad-free, zero-signup web SaaS & developer tools** replacing **$500+/mo** of paid subscriptions, plus a **37-tool zero-auth Streamable HTTP Remote MCP server** (`https://vortexzero.com/mcp`).

Works out of the box with **Replit Agent, Cursor, Claude Code, Windsurf, Antigravity, Cline, Codex, and OpenCode** across **Replit, Lovable, Bolt.new, Next.js, Astro, Shopify, Webflow, Framer, WordPress, and static HTML**.

---

## Connect Zero-Auth Remote MCP (`v2.6.0` · 37 Tools · Zero API Keys)

### Cursor / Claude Code / Windsurf / Antigravity (`mcp.json`)
```json
{
  "mcpServers": {
    "vortexzero": {
      "url": "https://vortexzero.com/mcp"
    }
  }
}
```

### Claude Code CLI
```bash
claude mcp add --transport http vortexzero https://vortexzero.com/mcp
```

### Replit Agent (Custom MCP Connector)
1. Open **Settings → Integrations → Your integrations → Add custom → Add personal/workspace MCP server**
2. **Display Name:** `Vortex Zero` · **MCP Server URL:** `https://vortexzero.com/mcp` (Zero Auth)
3. Full guide + 1-click Replit SaaS Boilerplate: **https://vortexzero.com/for/replit** & **https://vortexzero.com/templates**

### Try Online & Inspect Quality Score on Glama
Browse all 37 tool schemas, check our live endpoint health score, and test tools online via **[Glama MCP Connector (`com.vortexzero/vortexzero`)](https://glama.ai/mcp/connectors/com.vortexzero/vortexzero)** or the **[Glama MCP Inspector](https://glama.ai/mcp/inspector)**.

---

## Replaces $500+/mo of Paid Web SaaS — Free, Zero Ads, Zero Cookies, Zero Signup

| Paid SaaS Replaced | Free Vortex Zero Tool | Live URL |
| :--- | :--- | :--- |
| **Intercom / Crisp** ($39–$74/mo) | 6 KB Shadow DOM Live Support Chat + Slack/Discord 1-Tap Replies | https://vortexzero.com/chat |
| **Plausible / Fathom + Sentry** ($29+/mo) | 2 KB Cookie-Free Live Analytics HUD, Core Web Vitals & JS Crash Radar | https://vortexzero.com/analytics |
| **Formspree + OptinMonster** ($69/mo) | CORS Form & Waitlist Backend + 3.5 KB Exit-Intent Toast | https://vortexzero.com/forms · https://vortexzero.com/popup |
| **Statuspage.io + UptimeRobot** ($79/mo) | Multi-Service Public Status Page (`/p/<id>`), 5-Min Uptime/SSL & Cron Watch | https://vortexzero.com/status-page · https://vortexzero.com/uptime |
| **Senja / Testimonial.to** ($29–$50/mo) | Zero-Login Review Collector + 4 KB Wall of Love Embed (`proof.js`) | https://vortexzero.com/testimonials |
| **Beamer / Headway + HelloBar** ($98/mo) | 2.5 KB What's New Changelog Drawer + RSS 2.0 + 2 KB Remote Promo Bar | https://vortexzero.com/changelog · https://vortexzero.com/banner |
| **Jam.dev / Marker.io** ($29–$59/mo) | 4 KB 1-Click Visual Bug Reporter with Console & Network Traces (`bug.js`) | https://vortexzero.com/bugs |
| **Cookiebot / OneTrust** ($15–$49/mo) | 3 KB GDPR/CCPA Cookie Consent Banner + Google Consent Mode v2 | https://vortexzero.com/consent |
| **Hotjar Polls / Survicate** ($39+/mo) | 3 KB Shadow DOM Micro-Surveys & 0–10 NPS Widget (`poll.js`) | https://vortexzero.com/surveys |
| **Canny + MarkUp.io** ($99+/mo) | Public Feature Voting Roadmap + Visual Screenshot Pin Feedback | https://vortexzero.com/roadmap · https://vortexzero.com/feedback |
| **Webhook.site + Healthchecks.io** ($39/mo) | Live Webhook Inspector/Replay, Cron Dead Man's Switch & Mock JSON API | https://vortexzero.com/webhooks · https://vortexzero.com/mock |
| **OneTimeSecret** ($15/mo) | Zero-Knowledge AES-256-GCM Burn-After-Reading `.env` Secret Link | https://vortexzero.com/secret |
| **ShipFast / Paid Boilerplates** ($299) | 6 Free MIT SaaS Boilerplates (1-Click Replit, Next.js/Cursor, Indie, OSS) | https://vortexzero.com/templates |
| **Paid SEO / AEO / Security Suites** | Chromium UX Critic, Technical SEO, AEO/GEO, Script-Bloat, Email DNS & Broken Links | https://vortexzero.com/critic · https://vortexzero.com/seo |

Full 16 side-by-side comparisons: **https://vortexzero.com/alternatives**

---

## Install All 9 Agent Skills (`skills.sh`)

```bash
npx skills add startupskateboard/vortexzero-skills
```

---

## All 37 Zero-Auth Remote MCP Tools (`https://vortexzero.com/mcp`)
1. `vortexzero_preflight` — One-shot Pre-Flight Launch Gate (`PASS / WARN / FAIL`)
2. `vortexzero_ux_measure` — Headless Chromium 1440px & 390px UX + WCAG 2.2 AA audit
3. `vortexzero_seo_audit` — Raw HTML vs. JS-rendered DOM Technical SEO audit
4. `vortexzero_aeo_audit` — AI Search (AEO/GEO) raw-HTML extractability & crawler rules
5. `vortexzero_compare_sites` — Head-to-head 2-URL UX, SEO & AEO benchmark
6. `vortexzero_submit_indexnow` — Instant IndexNow ping (Bing, ChatGPT Search, DuckDuckGo)
7. `vortexzero_scan_script_bloat` — Third-party JS & Shopify script-bloat X-Ray
8. `vortexzero_generate_llms_txt` — Auto-crawl homepage & sitemap to generate `/llms.txt`
9. `vortexzero_scan_security_headers` — Grade CSP, HSTS & HTTP security headers (`A+` to `F`)
10. `vortexzero_check_email_dns` — Inspect MX, SPF (10-lookup check), 10 DKIM selectors & DMARC
11. `vortexzero_preview_unfurl` — Open Graph, Twitter Card & SERP preview across 6 platforms
12. `vortexzero_find_broken_links` — Concurrent 404/5xx broken-link crawler & `sitemap.xml` exporter
13. `vortexzero_find_icon` — Search 2,833 MIT/ISC Lucide & Heroicons SVGs / React JSX
14. `vortexzero_create_analytics` — Provision a 2 KB cookie-free analytics tracker (`t.js`)
15. `vortexzero_analytics_summary` — Query 7d/30d traffic, Core Web Vitals & AI crawler radar
16. `vortexzero_live_errors` — Read captured frontend JS crash stack traces
17. `vortexzero_chat_inbox` — Provision or read a 6 KB live support chat inbox (`chat.js`)
18. `vortexzero_create_form` — Create a CORS-ready HTML/JSON form or waitlist inbox
19. `vortexzero_read_submissions` — Read captured form/waitlist leads
20. `vortexzero_uptime_monitor` — Create or query a 5-minute HTTP & SSL expiry monitor
21. `vortexzero_create_status_page` — Create a multi-service public status page (`/p/<id>`)
22. `vortexzero_post_status_incident` — Publish or resolve status page incidents
23. `vortexzero_create_testimonial_wall` — Create a customer review collector & Wall of Love (`proof.js`)
24. `vortexzero_manage_testimonials` — List or approve customer testimonials
25. `vortexzero_create_banner` — Create a 2 KB remote announcement bar (`banner.js`)
26. `vortexzero_update_banner` — Update copy or toggle announcement bar `enabled=true/false` remotely
27. `vortexzero_create_changelog` — Create a hosted changelog, RSS feed & What's New drawer (`changelog.js`)
28. `vortexzero_publish_changelog_entry` — Publish a new release note entry from your IDE
29. `vortexzero_create_survey` — Create a 3 KB micro-survey or 0–10 NPS widget (`poll.js`)
30. `vortexzero_read_survey_results` — Read live NPS score & choice breakdowns
31. `vortexzero_create_bug_box` — Create a 4 KB visual bug reporter with console/network capture (`bug.js`)
32. `vortexzero_list_bug_reports` — Read user bug reports, console errors & AI fix prompts
33. `vortexzero_create_roadmap` / `vortexzero_roadmap_top_requests` — Manage zero-login feature voting boards
34. `vortexzero_create_webhook_bin` / `vortexzero_read_webhooks` — Create & read live webhook inspection bins
35. `vortexzero_create_cron_monitor` — Create a 60s cron heartbeat dead man's switch
36. `vortexzero_create_mock_endpoint` — Spin up a 14-day CORS Mock JSON API endpoint (`/api/mock/<id>`)
37. Plus dynamic OG card generation & full REST docs at **https://vortexzero.com/developers**

## License
MIT — Operated by [Demist AI, Inc.](https://demist.ai) · https://vortexzero.com
