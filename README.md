# ProStandings — Live 4-Sport Standings, Tiebreakers & Remote MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ticklayer-prostandings-7ccb569d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ticklayer-prostandings-7ccb569d)

**ProStandings** ([www.prostandings.com](https://www.prostandings.com)) is an independent, zero-JavaScript sports statistics and analytics publication covering North American **Pro Football (NFL)**, **Pro Basketball (NBA)**, **Pro Baseball (MLB)**, and **Pro Hockey (NHL)** — 124 franchises, official multi-team tiebreakers, deterministic Monte Carlo projections, magic/elimination numbers, reverse draft order, and multi-decade archives (1946–present).

This public repository contains the **Agent Skill (`skills/prostandings/SKILL.md`)**, **Official MCP Registry manifest (`server.json`)**, and **Glama metadata (`glama.json`)** for connecting AI assistants, coding agents, and developer tools directly to ProStandings.

---

## Quick Start: Remote Streamable HTTP MCP

Connect directly to the hosted stateless MCP server — no local binary, no API key required for the 7 core read-only tools:

- **MCP Endpoint:** `https://www.prostandings.com/mcp`
- **Discovery:** `https://www.prostandings.com/.well-known/mcp.json`
- **Agent Card:** `https://www.prostandings.com/.well-known/agent-card.json`
- **OpenAPI 3.1:** `https://www.prostandings.com/openapi.json`
- **llms.txt:** `https://www.prostandings.com/llms.txt`

### Claude Code
```bash
claude mcp add --transport http prostandings https://www.prostandings.com/mcp
```

### Cursor / Antigravity / MCP JSON Config
```json
{
  "mcpServers": {
    "prostandings": {
      "type": "http",
      "url": "https://www.prostandings.com/mcp"
    }
  }
}
```

### Codex / Agent Skills (`skills.sh`)
```bash
npx skills add ticklayer/prostandings
```

---

## Available MCP Tools (10)

| Tool | Tier | Description |
| :--- | :--- | :--- |
| `get_standings` | Free | Live or historical conference/division standings + official tiebreaker audit trails |
| `get_playoff_picture` | Free | Live seeds, wild-card cutlines, play-in matchups, and clinch/elimination tags |
| `get_team_profile` | Free | Franchise hub by slug, code, or alias (`Chiefs`, `KC`, `Utah Mammoth`, `Athletics`) |
| `get_draft_order` | Free | Live reverse standings, SOS tiebreakers, and draft lottery probabilities |
| `get_magic_numbers` | Free | Division and wild-card clinching (`M#`, `M#*`) and elimination (`E#`) numbers |
| `get_analytical_split` | Free | Pythagorean Justice table, SOS, SOV, Clutch, B2B, Home/Away, Last-10 splits |
| `search_prostandings` | Free | Fast search returning canonical URLs, `.md` mirrors, and `prostandings://` URIs |
| `get_monte_carlo_projections` | Pro API / x402 | 2,000-trial deterministic playoff, division, #1 seed, and lottery probabilities (`P10–P90`) |
| `get_league_briefing` | Pro API / x402 | Cross-sport or single-sport prior-snapshot movers, luck regressions, and schedule swings |
| `get_team_season_archive` | Pro API / x402 | Complete single-season franchise splits and game-by-game log |

---

## Direct Markdown Mirrors & Agent Search (`curl` Demos)

```bash
# Compact Markdown mirror for any league hub or team page
curl -s https://www.prostandings.com/football.md
curl -s https://www.prostandings.com/basketball/team/boston-celtics.md

# Worker-native Markdown search (zero auth, sub-15ms edge response)
curl -s "https://www.prostandings.com/.well-known/search?q=nhl+thanksgiving+playoff+rule&limit=5"

# Discover x402 Base Mainnet USDC micropayment terms ($0.005-$0.01/query)
curl -s https://www.prostandings.com/.well-known/x402
```

---

## Free Zero-JS Embeddable Standings Widget (Publishers & Newsrooms)

Embed a fast, ad-free, tracker-free live standings table on any site via [prostandings.com/widget](https://www.prostandings.com/widget):

```html
<iframe
  src="https://www.prostandings.com/embed/standings?sport=football&group=afc&theme=light&compact=0"
  title="Pro Football AFC Standings — ProStandings.com"
  width="100%"
  height="460"
  loading="lazy"
  style="border:0;border-radius:8px"
></iframe>
```

`/embed/standings` is permanently free of third-party scripts, ads, affiliate links, and upsells.

---

## Independent Publication Notice & Data Attribution

Primary sports data powered by the BALLDONTLIE API; all tiebreaker resolutions, Pythagorean expectation tables, SOS/SOV calculations, magic numbers, reverse draft order, and Monte Carlo simulations are independently computed by ProStandings.

ProStandings.com is an independent sports statistics and analytics publication. It is not affiliated with, endorsed by, or sponsored by the NFL, NBA, MLB, NHL, or any member franchise or players association.
