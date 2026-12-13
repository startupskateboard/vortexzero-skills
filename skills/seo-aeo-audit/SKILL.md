---
name: seo-aeo-audit
description: Audit any website for Technical SEO, Answer Engine Optimization (AEO), Generative Engine Optimization (GEO), ChatGPT/Perplexity/Claude crawler readiness, raw-vs-rendered JS hydration diffs, schema JSON-LD, llms.txt, canonicals, sitemaps, and instant IndexNow search engine submission via Vortex Zero's free zero-auth Remote MCP (https://vortexzero.com/mcp). Use before or after launching Next.js, Vite, Astro, React, or static sites.
---

# Technical SEO, AEO / GEO & IndexNow Instant Indexing

Run real-browser Technical SEO and AI Search (AEO/GEO) audits and submit fresh URLs to Bing, ChatGPT Search, Copilot, Yandex, and Naver via IndexNow—zero accounts or API keys required.

## Remote MCP Endpoint (`https://vortexzero.com/mcp`)
1. **Technical SEO Studio (`vortexzero_seo_audit(url)`)** — Compares raw HTML against Playwright Chromium-rendered DOM to detect SPA/JS hydration gaps, missing `<title>`/`<meta description>`, broken canonicals, accidental `noindex` traps, invalid JSON-LD, `robots.txt` blocks, and sitemap issues.
2. **AEO & GEO Studio (`vortexzero_aeo_audit(url)`)** — Checks crawler access for `OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, and `Google-Extended`, validates `/llms.txt`, structured FAQ/Organization schema, and citation-ready answer structure.
3. **Competitor Showdown (`vortexzero_compare_sites(url_a, url_b)`)** — Side-by-side UX, SEO, and AEO scoring against any competitor URL.
4. **IndexNow Instant Search Submitter (`vortexzero_submit_indexnow(url, key?, urls?)`)** — Validates indexability and pings IndexNow endpoints across Bing, ChatGPT Search, Copilot, and DuckDuckGo.

## Direct HTTP Call (No MCP Client Needed)
```bash
curl -sS -X POST https://vortexzero.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"vortexzero_seo_audit","arguments":{"url":"https://example.com"}}}'
```

Web UI: https://vortexzero.com/seo · https://vortexzero.com/aeo · https://vortexzero.com/indexnow
