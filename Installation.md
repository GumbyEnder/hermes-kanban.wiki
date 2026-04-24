# Installation

Two components: the Obsidian plugin and (optionally) the Hermes skills.

## Plugin Installation

### Option A: Manual Install

1. Download the latest release from [GitHub Releases](https://github.com/GumbyEnder/hermes-kanban/releases)
2. Extract into your vault: `.obsidian/plugins/hermes-kanban-bridge/`
3. The folder should contain: `main.js`, `manifest.json`, `styles.css`
4. Open Obsidian → Settings → Community Plugins → Enable "Hermes Kanban Bridge"
5. Confirm the server starts: `curl http://localhost:27124/health`

### Option B: Install Script

\`\`\`bash
bash scripts/install.sh
\`\`\`

This copies the plugin to your vault, installs the 3 Hermes skills, and verifies the health endpoint.

### Option C: BRAT (Coming Soon)

Once BRAT auto-update support is complete, the plugin will be installable via BRAT directly from the GitHub repo.

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Port | 27124 | HTTP server port |
| Board folder | Kanban | Vault folder for Kanban boards |
| Trust mode | Confirm | Confirm = show approval modal; Auto = no prompts |
| Enable server | On | Start REST API on Obsidian launch |
| Enable MCP | Off | Expose Kanban tools via MCP on port+1 |
| Notification interval | 15 min | How often the due-date scheduler runs |

## Verifying the Install

\`\`\`bash
curl http://localhost:27124/health
# Expected: {"ok":true,"status":"running","port":27124,"version":"1.3.0"}

curl http://localhost:27124/boards
# Expected: {"ok":true,"boards":[...]}
\`\`\`

## Hermes Skills

Three skills are included. Copy them to your Hermes profile skills directory:

1. **kanban-orchestrator** — break down goals, manage projects, run standups
2. **kanban-rituals** — daily standup, weekly review, velocity reports
3. **project-breakdown-to-kanban** — convert any goal into a Kanban board

Skills auto-detect whether the plugin is running and fall back to direct Markdown writes if it isn't.
