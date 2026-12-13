---
name: vortexzero-launch-audit
description: Run zero-signup Pre-Flight Launch Gate, real Chromium UX/WCAG contrast checks, Technical SEO raw-vs-rendered diffs, AEO/AI-search readiness audits, side-by-side competitor comparisons, and IndexNow instant search pings via Vortex Zero's free Remote MCP server (https://vortexzero.com/mcp). Use before deploying or launching any website, landing page, or web app.
---

# Vortex Zero Launch & Website Audit

Use this skill whenever the user wants to audit, benchmark, debug, or prepare a public website or preview deployment for launch—zero API keys or signup required.

## Connection (Zero-Auth Remote MCP)
If Vortex Zero MCP is configured in the client (`https://vortexzero.com/mcp`), invoke its tools directly. Otherwise, call the Streamable HTTP JSON-RPC 2.0 endpoint directly with `curl` or HTTP POST:

```bash
curl -sS -X POST https://vortexzero.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"vortexzero_preflight","arguments":{"url":"https://example.com"}}}'
```

## Recommended Workflow

1. **Before Shipping (Pre-Flight Launch Gate):**
   - Call `vortexzero_preflight(url)` to get a `PASS / WARN / FAIL` release verdict across HTTPS, HTTP 200, runtime console errors, failed network requests, broken images, mobile horizontal overflow, Open Graph card metadata, accidental `noindex` traps, and UX/SEO/AEO scores.
   - Fix all blocking issues first before proceeding.

2. **Deep-Dive Diagnostics (When Specific Areas Need Work):**
   - **UX & Accessibility:** Call `vortexzero_ux_measure(url)` for desktop (`1440px`) and mobile (`390px`) WCAG 2.2 AA contrast ratios, overflow measurements, and mobile tap-target checks.
   - **Technical SEO:** Call `vortexzero_seo_audit(url)` to compare raw HTML vs. JS-rendered DOM, redirect chains, canonicals, `robots.txt`, `sitemap.xml`, and JSON-LD syntax.
   - **AI Search / Answer Engine Readiness (AEO/GEO):** Call `vortexzero_aeo_audit(url)` to measure raw-HTML extractability % and verify `robots.txt` policies for `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, and `CCBot`.
   - **Competitor Benchmarking:** Call `vortexzero_compare_sites(url_a, url_b)` for a head-to-head scorecard and prioritized Win-Plan.

3. **After Shipping (Instant Search Indexing):**
   - Call `vortexzero_submit_indexnow(url)` to inspect `sitemap.xml` and generate a verification key (`/<key>.txt`).
   - Once `/<key>.txt` is deployed at the site root, re-run `vortexzero_submit_indexnow(url, key)` to notify Bing (ChatGPT Search, Copilot, DuckDuckGo, Yahoo), Yandex, Naver, Seznam, Yep, Wayback Machine, and WebSub RSS.

## Rules
- Only pass public HTTP/HTTPS URLs (internal/localhost destinations are blocked by SSRF guards).
- Share the returned private `/r/<id>` report link with the user so they can visually inspect screenshots and findings.
