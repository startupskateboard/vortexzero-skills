---
name: wcag-ux-audit
description: Run real Chromium UX critiques, WCAG 2.2 AA/AAA color contrast and palette verification, mobile horizontal overflow and touch-target audits, dynamic 1200x630 Open Graph social card generation (Placid alternative), visual review pins (Markup.io alternative), and public feature voting boards (Canny alternative) via Vortex Zero (https://vortexzero.com and MCP https://vortexzero.com/mcp).
---

# Real-Browser UX Critique, WCAG 2.2 Contrast, OG Cards & Voting Boards

Audit real rendered pages in headless Chromium, guarantee WCAG 2.2 AA contrast across Light and Dark modes, generate crisp Open Graph preview cards, and collect feature votes—all free and zero-signup.

## Available Zero-Auth Tools (`https://vortexzero.com/mcp`)
- **AI Website Critic (`vortexzero_ux_measure(url)`)** — Captures desktop (`1440×900`) & mobile (`390×844`) views in real Chromium, checks console errors, failed network requests, broken images, mobile horizontal overflow, touch targets, and returns prioritized fixes + a copy-ready remediation prompt.
- **WCAG 2.2 Color Contrast (`vortexzero_ux_measure(url)` / `/colors`)** — Exact luminance contrast ratio and AA/AAA pass/fail for normal text, large text, and UI components.
- **Dynamic 1200×630 OG Social Cards (`/og`)** — Generate instant Open Graph PNGs without Puppeteer/Canvas pipelines (`https://vortexzero.com/api/og.png?title=...&sub=...&theme=dark`).
- **Public Feature Voting Board (`vortexzero_roadmap_top_requests(board_id)` / `/roadmap`)** — Free Canny alternative with IP-deduped upvoting and coding-agent feature spec export (`vortexzero_roadmap_top_requests`).
- **Visual Pin Feedback (`/feedback`)** — Free Markup.io alternative for sharing annotated webpage screenshots.

Web UI: https://vortexzero.com/critic · https://vortexzero.com/colors · https://vortexzero.com/og · https://vortexzero.com/roadmap · https://vortexzero.com/feedback
