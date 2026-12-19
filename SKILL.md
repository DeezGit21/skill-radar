---
name: skill-radar
description: "Auto-discovers relevant skills, plugins, MCP servers, agents and tools from the broader ecosystem — GitHub, the official Hermes Marketplace, npm, and web marketplace registries (Smithery, PulseMCP, Glama, mcp.so). Presents for approval; never auto-installs."
version: 1.3.0
tags: ["discovery", "recommendation", "skills", "mcp", "tools", "marketplace"]
risk: safe
---

# Skill Radar 🔍

**Discover skills, plugins, MCP servers, agents, and tools relevant to any task — from the whole ecosystem, not just your installed library.**

## When to Use

Use this skill when:
- You want relevant skills/tools suggested for a task without knowing what exists
- You need to discover MCP servers or agent skills from the broader ecosystem
- You want a periodic scan for new/updated skills
- You want recommendations presented for approval (never auto-installed)

## How to Invoke

- `@skill-radar discover <task description>` — search for skills relevant to a task
- `@skill-radar cron-scan` — find new/updated skills not seen before
- `@skill-radar reset-history` — clear recommendation history and start fresh

## Sources (v1.3)

| Source | Type | Star gate |
|--------|------|-----------|
| GitHub: top agent skills / Claude skills / MCP servers / Hermes skills | github | ★100+ |
| **Hermes Marketplace** (official community skills & plugins, with per-item descriptions) | hermes_marketplace | curated — exempt |
| **npm registry** (MCP servers & agent tooling packages) | npm | curated — exempt |
| **Web marketplaces** (Smithery, PulseMCP, Glama, mcp.so, skill marketplaces — via DuckDuckGo restricted to known marketplace domains) | web_search | curated — exempt |
| awesome-mcp-servers + Hermes docs/sitemap | mcp/url | curated — exempt |

GitHub repos keep the ★100+ quality gate; curated marketplaces and registries bypass it (human-vetted listings).

## How It Works

1. Extracts keywords from your task description
2. Searches across all enabled sources (GitHub, Hermes Marketplace, npm, web marketplaces, MCP lists)
3. Scores results by keyword relevance, GitHub stars (community popularity), and recency
4. Groups results by category (Hermes Plugin, MCP Server, Agent Skill, Claude Skill, Tool, Plugin, Marketplace)
5. Presents them for your approval

**Skill Radar NEVER auto-installs.** Every recommendation includes the exact command to install, but you run it yourself.

## Example

```
@skill-radar discover "Build a real-time chat app with WebSockets"

→ Searches GitHub + Hermes Marketplace + npm + web marketplaces
→ Groups them: MCP Servers (4), Hermes Plugins (6), Agent Skills (1), ...
→ Shows each with description, stars, and install instructions
→ You pick what to install
```

## CLI Tool

```bash
skill-radar discover "Build a Next.js app"
skill-radar cron-scan          # broad sweep incl. marketplace/npm/web sweeps
skill-radar reset-history      # clear history.json, known_skills.json, cache.json
skill-radar list-sources
skill-radar add-source my-source https://example.com/registry
```

Install from: https://github.com/DeezGit21/skill-radar
