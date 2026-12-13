# Vortex Zero — Agent Skills & Remote MCP

Official public agent skills repository for **[Vortex Zero](https://vortexzero.com)** (operated by [Demist AI, Inc.](https://demist.ai)) — **15 free, zero-signup developer & website tools** plus a **15-tool zero-auth Remote MCP server**.

## Install Agent Skills (`skills.sh`)

Works with **Claude Code, Cursor, Antigravity, Codex, Windsurf, Cline, and OpenCode**:

```bash
npx skills add startupskateboard/vortexzero-skills
```

### Included Skills
| Skill | What It Enables |
| :--- | :--- |
| **`vortexzero-launch-audit`** | Pre-Flight Launch Gate (`PASS/WARN/FAIL`), real Chromium UX/WCAG contrast checks, Technical SEO raw-vs-rendered diffs, AEO/AI-search readiness, Competitor Showdown & IndexNow instant search pings. |
| **`vortexzero-dropin-stack`** | Provision and embed 2 KB cookie-free Live Analytics HUD + Mini-Sentry crashes, 6 KB Shadow DOM Live Support Chat Bubble, HTML/JSON Form Backend, 5-min Uptime & SSL Monitor + live SVG badges, dynamic 1200×630 OG Social Cards, and Public Feature Voting Boards. |
| **`vortexzero-icons`** | Search 2,833 verified MIT/ISC Lucide & Heroicons SVGs/JSX via Vortex Zero so coding agents never hallucinate broken `<svg>` paths. |

## Connect Remote MCP Directly (Zero Auth)

```json
{
  "mcpServers": {
    "vortexzero": {
      "url": "https://vortexzero.com/mcp"
    }
  }
}
```

- **Website:** https://vortexzero.com
- **MCP Setup Docs:** https://vortexzero.com/mcp
- **MCP Discovery Card:** https://vortexzero.com/.well-known/mcp.json
- **Public REST API Docs:** https://vortexzero.com/developers
- **LLMs Full Reference:** https://vortexzero.com/llms-full.txt
