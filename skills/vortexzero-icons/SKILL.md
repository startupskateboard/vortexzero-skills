---
name: vortexzero-icons
description: Search 2,833 authentic MIT/ISC open-source Lucide and Heroicons SVGs via Vortex Zero (https://vortexzero.com/api/icons/search and MCP vortexzero_find_icon) and retrieve clean, copy-ready SVG markup and React JSX components. Use whenever adding UI icons to HTML, React, Vue, or Svelte so you never hallucinate broken or distorted inline SVG paths.
---

# Vortex Zero Verified Open-Source Icon Search

Never hand-author or hallucinate complex `<svg><path d="..."/></svg>` UI icons when building frontends. Fetch authentic MIT (Heroicons) and ISC (Lucide) icons directly from Vortex Zero's zero-auth API or MCP server.

## Option 1: Via Vortex Zero Remote MCP (`https://vortexzero.com/mcp`)
Call `vortexzero_find_icon`:
- `query` (required): search keyword (e.g. `"shield"`, `"arrow right"`, `"sparkles"`, `"chart"`, `"check circle"`).
- `set` (optional): `"all"` (default), `"lucide"`, or `"heroicons"`.
- `limit` (optional): `1`–`20` (default `6`).
- `size` (optional): pixel width/height (default `24`).

## Option 2: Via Public REST JSON (No Auth Needed)
```bash
curl -sS "https://vortexzero.com/api/icons/search?q=shield&limit=6"
```

Returns exact icon metadata (`name`, `set`, `license`, `svg`, `jsx`) ready to paste directly into HTML, JSX, TSX, Vue, or Svelte with clean `currentColor` stroke styling and crisp `viewBox="0 0 24 24"` geometry.
