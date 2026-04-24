# Hermes Kanban Bridge

An Obsidian plugin that exposes a REST API so Hermes (and any HTTP client) can programmatically manage Kanban boards.

## Features

- **13 REST endpoints** — boards, cards, queries, rituals, notifications, velocity
- **mgmeyers/obsidian-kanban compatible** — reads and writes the standard board format
- **MCP adapter** — expose Kanban tools to Claude Desktop, Cursor, Zed
- **Multi-board project linking** — cards can reference cards across boards via wikilinks
- **Recurring card support** — auto-generate cards on daily/weekly/monthly schedules
- **Due date notifications** — background scheduler for upcoming and overdue cards
- **Velocity reports** — weekly throughput analytics written to your vault
- **100% local** — no cloud dependencies, works over Tailscale

## Quick Links

- [[Installation]] — install the plugin and skills
- [[Quick-Start]] — first API call in 60 seconds
- [[API-Reference]] — all 13 endpoints documented
- [[Hermes-Skills]] — integrate with Hermes Agent
- [[Development-Guide]] — build, test, and contribute

## Architecture

\`\`\`
Hermes Agent / Any HTTP Client
         |
         | HTTP (localhost:27124, configurable)
         v
┌─────────────────────────────────┐
│  Hermes Kanban Bridge Plugin     │
│  (runs inside Obsidian)           │
│  ┌─────────┐  ┌────────────────┐ │
│  │ HTTP      │  │ Kanban Parser  │ │
│  │ Server    │  │ (mgmeyers fmt) │ │
│  └─────────┘  └────────────────┘ │
│  ┌─────────┐  ┌────────────────┐ │
│  │ MCP Adpt │  │ Notifications  │ │
│  └─────────┘  └────────────────┘ │
└─────────────────────────────────┘
         |
         | obsidian.app.vault API
         v
Obsidian Vault / Kanban Boards (.md)
\`\`\`

## Current Version: 1.3.0

See [[API-Reference]] for the full endpoint list, [[Development-Guide]] for build instructions, and [GitHub Releases](https://github.com/GumbyEnder/hermes-kanban/releases) for the changelog.
