# Vortex Zero — Agent Skills (`skills.sh`) & Zero-Auth Remote MCP

Official public Agent Skills & Remote MCP repository for **[Vortex Zero](https://vortexzero.com)** (operated by [Demist AI, Inc.](https://demist.ai)) — **15 free, zero-signup developer & website tools** plus a **15-tool zero-auth Remote MCP server** (`https://vortexzero.com/mcp`).

Works with **Claude Code, Cursor, Antigravity, Windsurf, OpenAI Codex, Cline, Gemini CLI, and OpenCode** across **Next.js, Vite, Astro, React, Vue, Svelte, Tailwind CSS, and static HTML** projects.

---

## Install All 9 Agent Skills (`skills.sh`)

```bash
npx skills add startupskateboard/vortexzero-skills
```

### Included Skills
| Skill | Best For / Keywords |
| :--- | :--- |
| **`vortexzero-launch-audit`** | Pre-Flight Launch Gate (`PASS/WARN/FAIL`), real Chromium UX/WCAG checks, Technical SEO, AEO/GEO, Competitor Showdown & IndexNow. |
| **`vortexzero-dropin-stack`** | Full zero-signup drop-in website stack: analytics HUD, live chat, forms, uptime monitor, OG cards & voting boards. |
| **`vortexzero-icons`** | Search 2,833 authentic MIT/ISC Lucide & Heroicons SVGs/JSX so coding agents never hallucinate broken `<svg>` paths. |
| **`seo-aeo-audit`** | Technical SEO raw-vs-rendered hydration diffs, AEO/GEO AI Search Readiness (ChatGPT, Perplexity, Claude), `llms.txt` & IndexNow. |
| **`cookie-free-analytics`** | Free Plausible/Fathom + Mini-Sentry alternative: 2 KB cookie-free analytics HUD, Core Web Vitals (`LCP`/`CLS`), JS crashes & rage clicks. |
| **`live-support-chat`** | Free Intercom/Crisp/Zendesk alternative: 6 KB Shadow DOM live chat bubble, Slack/Discord pings & 1-tap signed mobile replies. |
| **`uptime-status-page`** | Free UptimeRobot/BetterStack alternative: 5-min HTTP & SSL expiry monitoring, live SVG status badges & public `/status/<id>` pages. |
| **`form-waitlist-backend`** | Free Formspree/Web3Forms alternative: zero-signup HTML/JSON forms & waitlists, honeypot spam filter, CSV export & webhooks. |
| **`wcag-ux-audit`** | Real Chromium UX critique, WCAG 2.2 AA/AAA contrast checker, mobile overflow checks, dynamic 1200×630 OG cards & voting boards. |

---

## Replaces \$250+/mo of Paid Web SaaS — Free, Zero Signup

| Paid SaaS Replaced | Vortex Zero Tool | Live URL |
| :--- | :--- | :--- |
| **Plausible / Fathom** + **Sentry** | 2 KB Cookie-Free Live Analytics HUD + Mini-Sentry JS Crashes & Core Web Vitals | https://vortexzero.com/analytics |
| **Intercom / Crisp / Zendesk** | 6 KB Shadow DOM Live Support Chat + Slack/Discord 1-Tap Mobile Replies | https://vortexzero.com/chat |
| **Formspree / Web3Forms / Basin** | Zero-Signup HTML & JSON Form / Waitlist Backend + Webhooks + CSV | https://vortexzero.com/forms |
| **UptimeRobot / BetterStack** | 5-Min Uptime & SSL Expiry Monitor + Live SVG Badges + Public Status Pages | https://vortexzero.com/uptime |
| **Canny / Featurebase** | Public Feature Voting Board + Coding-Agent Spec Prompts | https://vortexzero.com/roadmap |
| **Markup.io / Pastel** | Visual Pinned Website Feedback & Annotated Screenshots | https://vortexzero.com/feedback |
| **Placid / Bannerbear** | Instant Dynamic 1200×630 Open Graph Social Card API | https://vortexzero.com/og |
| **Screaming Frog / Lighthouse** | Pre-Flight Launch Gate, AI Website Critic, Technical SEO & AEO/GEO Audits | https://vortexzero.com/critic |

---

## Connect Zero-Auth Remote MCP Directly

Works out of the box with **zero API keys or OAuth**:

```json
{
  "mcpServers": {
    "vortexzero": {
      "url": "https://vortexzero.com/mcp"
    }
  }
}
```

### All 15 Remote MCP Tools
1. `vortexzero_preflight` — Ship/no-ship `PASS / WARN / FAIL` release gate
2. `vortexzero_ux_measure` — Real Chromium 1440px/390px WCAG 2.2 contrast, mobile overflow & console critique
3. `vortexzero_seo_audit` — Raw vs. rendered Technical SEO audit
4. `vortexzero_aeo_audit` — AEO / GEO & AI Search crawler readiness audit
5. `vortexzero_compare_sites` — Side-by-side competitor UX/SEO/AEO benchmark + AI Win-Plan
6. `vortexzero_submit_indexnow` — Pre-submit indexability check + IndexNow instant ping
7. `vortexzero_create_analytics` — Provision 2 KB cookie-free Analytics HUD + Mini-Sentry
8. `vortexzero_analytics_summary` — Live visitors, Core Web Vitals & AI referrer radar
9. `vortexzero_live_errors` — Deduplicated JS stack traces & rage-click hotspots
10. `vortexzero_create_form` — Provision HTML/JSON form & waitlist endpoint
11. `vortexzero_read_submissions` — Read form/waitlist entries directly in your editor
12. `vortexzero_uptime_monitor` — Provision or check 5-min uptime + SSL monitor & status badge
13. `vortexzero_roadmap_top_requests` — Fetch top-voted feature requests & engineering specs
14. `vortexzero_chat_inbox` — Read live visitor support chat threads & page context
15. `vortexzero_find_icon` — Search 2,833 authentic MIT/ISC Lucide & Heroicons SVGs/JSX

---

## Links & Discovery Manifests
- **Website:** https://vortexzero.com
- **MCP Setup Guide:** https://vortexzero.com/mcp
- **MCP Discovery Card:** https://vortexzero.com/.well-known/mcp.json
- **Public REST API Docs:** https://vortexzero.com/developers
- **LLMs Full Reference:** https://vortexzero.com/llms-full.txt
