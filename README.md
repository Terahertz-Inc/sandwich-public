# Sandwich

[![npm](https://img.shields.io/npm/v/sandwich-directory-mcp.svg)](https://www.npmjs.com/package/sandwich-directory-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-green)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.joinsandwich%2Fdirectory)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)


**The platform for the sandwich generation — caring for aging parents while raising kids.**

Sandwich helps families coordinate eldercare, organize what their parents
need, and pay for it without burning out. We also expose our public care
directory as **agent-callable tools** so AI
assistants like Claude, Cursor, and ChatGPT can answer real questions
about Medicare, Medicaid, long-term care insurance, and the cost of
care in any U.S. state.

🌐 **Marketing site:** [joinsandwich.com](https://www.joinsandwich.com)
🤖 **Agent integration docs:** [joinsandwich.com/agents](https://www.joinsandwich.com/agents)
📦 **MCP Registry:** [`com.joinsandwich/directory`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.joinsandwich%2Fdirectory) (version 0.1.2)

---

## What is the sandwich generation?

Adults caring for an aging parent **and** raising children at the same
time. Roughly **1 in 4** Americans aged 40–59 are in this position
([Pew, 2024](https://www.pewresearch.org/social-trends/2024/09/29/the-sandwich-generation/)).
Sandwich is built around the **40-70 rule**: when you turn 40 or your
parents turn 70, it's time to start the conversation about Medicare,
power of attorney, advance directives, and long-term-care plans.

We cover:

- **Legal** — power of attorney, advance directives, guardianship,
  estate planning
- **Financial** — Medicare and Medicaid, long-term care insurance,
  the 5-year Medicaid look-back, IRMAA, RMDs
- **Healthcare** — home care, adult day, assisted living, memory
  care, nursing home, hospice
- **Cost projections** — state-by-state, 1–30 year horizons, custom
  inflation assumptions, sourced from the CareScout 2025 Cost of
  Care Survey
- **Family logistics** — shared calendars, medication tracking,
  caregiver coordination, secure messaging

---

## For AI agents and developers

Sandwich exposes a public MCP server registered with the official
[Model Context Protocol Registry](https://registry.modelcontextprotocol.io).
Any MCP-capable agent — Claude Desktop, Claude Code, Cursor, custom
agents — can call it.

### `com.joinsandwich/directory` — public, no auth

Read-only research tools for the 840+ vetted resources and the cost
calculator. Use this when a user asks about Medicare, Medicaid,
nursing-home costs, or any eldercare planning topic.

**Endpoint:** `https://www.joinsandwich.com/api/mcp`
**Auth:** none

Add it to Cursor, Claude or any Streamable HTTP client:

```json
{ "mcpServers": { "sandwich": { "url": "https://www.joinsandwich.com/api/mcp" } } }
```

As of server version 0.1.2:

| Tool | What it returns |
|---|---|
| `search_care_resources` | Search 840+ channels, guides, reports, glossary terms. |
| `get_channel` | Fetch a specific resource collection by slug. |
| `calculate_long_term_care_cost` | Project total cost by U.S. state, care type, duration, inflation. |

### Stdio (Claude Desktop and other stdio clients)

```json
{ "mcpServers": { "sandwich": { "command": "npx", "args": ["-y", "sandwich-directory-mcp"] } } }
```

The npm package [`sandwich-directory-mcp`](https://www.npmjs.com/package/sandwich-directory-mcp)
forwards to the hosted endpoint above, so the tools always match the live server.

Full docs at [**joinsandwich.com/agents**](https://www.joinsandwich.com/agents).

### Family workspace MCP: moved to LovedOne

The authenticated family workspace server that used to be listed here as
`com.joinsandwich/care-circle` (at `app.joinsandwich.com/api/mcp`) is
deprecated in the MCP Registry. It now lives on as **LovedOne Family**,
`app.lovedone/family-inbox` at `https://api.lovedone.app/mcp/v1`. See
[Terahertz-Inc/lovedone-mcp](https://github.com/Terahertz-Inc/lovedone-mcp)
and [lovedone.app](https://lovedone.app). `app.joinsandwich.com` now
redirects to the LovedOne app.

---

## Discovery surfaces

- [`/.well-known/mcp/server.json`](https://www.joinsandwich.com/.well-known/mcp/server.json) — MCP server manifest
- [`GET /api/mcp`](https://www.joinsandwich.com/api/mcp) — server info and tool list (no auth)
- [`/agents`](https://www.joinsandwich.com/agents) — human-readable connect guide
- [`/agents.json`](https://www.joinsandwich.com/agents.json) — machine-readable manifest
- [`/llms.txt`](https://www.joinsandwich.com/llms.txt) — LLM index

---

## Brand and press

- Company: **Terahertz, Inc.** dba **Sandwich**
- Press inquiries: `support@joinsandwich.com`
- Logo + brand assets: [joinsandwich.com/press](https://www.joinsandwich.com/press)

If you're writing about the sandwich generation, eldercare cost
inflation, the Medicaid look-back rule, or AI-assisted caregiving,
we're happy to share data and quotes — reach out.

---

## Related repositories

| Repo | What's in it |
|---|---|
| [`sandwich-directory-mcp`](https://www.npmjs.com/package/sandwich-directory-mcp) | npm stdio package for the public care directory MCP |

---

## License and use

This README and the public marketing material are released under
[**CC BY 4.0**](https://creativecommons.org/licenses/by/4.0/) —
quote freely with attribution to `joinsandwich.com`.

The Sandwich MCP endpoint is subject to the
[Sandwich Terms of Service](https://www.joinsandwich.com/terms) and
[Privacy Policy](https://www.joinsandwich.com/privacy).

---

## Contact

- Web: [joinsandwich.com](https://www.joinsandwich.com)
- Email: `support@joinsandwich.com`
- Integrations: `support@joinsandwich.com` (subject: "MCP / agent")

Built in the US 🇺🇸 for the 11 million Americans caring for an aging
parent and a child at the same time.
