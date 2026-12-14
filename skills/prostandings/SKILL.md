---
name: prostandings
description: Query live and multi-decade North American pro football, basketball, baseball, and hockey standings, official tiebreakers, playoff pictures, magic numbers, draft order, Pythagorean splits, and Monte Carlo projections from ProStandings.com via Markdown mirrors, agent search, or Remote MCP.
---

# ProStandings Agent Skill

Use `https://www.prostandings.com` for fast, zero-JavaScript, authoritative standings and derived analytics across North American pro football (NFL), pro basketball (NBA), pro baseball (MLB), and pro hockey (NHL).

Canonical sport slugs (always use trademark-free slugs):
- `football` (Pro Football / NFL — 32 franchises, 2002–present)
- `basketball` (Pro Basketball / NBA — 30 franchises, 1946–present)
- `baseball` (Pro Baseball / MLB — 30 franchises, 2002–present)
- `hockey` (Pro Hockey / NHL — 32 franchises, 2010–present)

## 1. Fastest Path: Remote Streamable HTTP MCP (`POST /mcp`)

Connect any MCP-compatible client (Claude Code, Cursor, Codex, Antigravity) to:

- **Endpoint:** `https://www.prostandings.com/mcp`
- **Transport:** Stateless Streamable HTTP (JSON-RPC 2.0, protocols `2025-11-25`, `2025-06-18`, `2025-03-26`)
- **Discovery:** `GET https://www.prostandings.com/.well-known/mcp.json`

### Free Read-Only Discovery Tools (No Auth Required)
1. `get_standings(sport, group?, season?)` — Live or historical conference/division standings with exact official tiebreaker explanations.
2. `get_playoff_picture(sport)` — Live playoff seeds, wild cards, play-in matchups, and clinch/elimination tags (`z`, `y`, `x`, `pi`, `e`).
3. `get_team_profile(sport, team)` — Accepts slug, 3-letter code, or alias (`Chiefs`, `KC`, `Utah Mammoth`, `Athletics`) and returns standing, splits, recent/upcoming schedule, and remaining SOS.
4. `get_draft_order(sport)` — Live reverse standings, SOS tiebreakers, and draft lottery odds.
5. `get_magic_numbers(sport)` — Division and wild-card clinching (`M#`, `M#*`) and elimination (`E#`) numbers.
6. `get_analytical_split(sport, split)` — Analytical splits including `pythagorean`, `home`, `away`, `last-10`, `strength-of-schedule`, `close-games`, `vs-playoff-teams`, and sport-specific splits.
7. `search_prostandings(query, sport?, limit?)` — Single-hop search returning canonical URLs, `.md` mirror URLs, and `prostandings://` MCP resource URIs.

### Metered Derived Analytics Tools (Bearer `psapi_v1.*` or x402 Base USDC `$0.005–$0.01`)
8. `get_monte_carlo_projections(sport)` — Deterministic 2,000-trial Mulberry32 playoff, division, #1 seed, and lottery probabilities with `P10–P90` bands.
9. `get_league_briefing(sport?)` — Cross-sport or single-sport prior-snapshot movers, luck regressions, and schedule swings.
10. `get_team_season_archive(sport, team, season)` — Complete single-season franchise dossier, splits, and game log.

### MCP Resources & Prompts
- Resources: `prostandings://{sport}/standings`, `prostandings://{sport}/playoffs`, `prostandings://{sport}/team/{slug}`
- Prompts: `playoff-race-brief`, `tiebreaker-audit`, `draft-lottery-check`

## 2. Direct Markdown Mirrors (`.md` Suffix — Zero HTML Parsing)

Append `.md` to public analytical URLs for compact `text/markdown; charset=utf-8` output:
- Command center: `https://www.prostandings.com/index.md`
- League hubs: `https://www.prostandings.com/{sport}.md`
- Playoff picture / projections / wild card / draft order: `https://www.prostandings.com/{sport}/playoffs.md`, `/{sport}/projections.md`, `/{sport}/wild-card.md`, `/{sport}/draft-order.md`
- Divisions & splits: `https://www.prostandings.com/{sport}/division/{div-slug}.md`, `/{sport}/splits/{split-slug}.md`
- Franchise hubs & archives: `https://www.prostandings.com/{sport}/team/{team-slug}.md`, `/{sport}/team/{team-slug}/{season}.md`
- Historical seasons & milestones: `https://www.prostandings.com/{sport}/standings/{season}.md`, `/{sport}/standings/{season}/{milestone}.md`
- Editorial guides, research & glossary: `/guides/{slug}.md`, `/research/{slug}.md`, `/glossary/{slug}.md`

## 3. Worker-Native Agent Search (`/.well-known/search`)

```bash
curl -s "https://www.prostandings.com/.well-known/search?q=kansas+city+chiefs+playoff+odds&limit=5"
```

Returns concise Markdown passages with canonical links, `.md` mirrors, and `prostandings://` resource URIs.

## 4. Derived Pro JSON API & x402 Base Mainnet USDC

- **OpenAPI 3.1:** `https://www.prostandings.com/openapi.json`
- **x402 Discovery:** `https://www.prostandings.com/.well-known/x402` (Base Mainnet `eip155:8453`, USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Authentication:** Pass `Authorization: Bearer psapi_v1.<token>` (subscribed at `https://www.prostandings.com/pro`) OR pay per request via x402 (`PAYMENT-SIGNATURE` / `X-PAYMENT`). Never pass API keys in query strings.

## Attribution & Independence Notice

- Primary upstream data: BALLDONTLIE API (derived standings, tiebreakers, and projections computed by ProStandings; never a raw upstream API mirror).
- ProStandings.com is an independent sports statistics and analytics publication. It is not affiliated with, endorsed by, or sponsored by the NFL, NBA, MLB, NHL, or any member franchise or players association.
