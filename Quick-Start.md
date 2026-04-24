# Quick Start

Get your Kanban boards controllable via API in under a minute.

## Prerequisites

- Obsidian with the [Kanban plugin](https://github.com/mgmeyers/obsidian-kanban) (community plugin)
- Hermes Kanban Bridge plugin installed ([[Installation]])

## Step 1: Verify the Plugin is Running

\`\`\`bash
curl http://localhost:27124/health
# {"ok":true,"status":"running","port":27124,"version":"1.3.0"}
\`\`\`

## Step 2: List Your Boards

\`\`\`bash
curl http://localhost:27124/boards
# {"ok":true,"boards":[{"id":"Kanban/MyBoard.md","title":"MyBoard","cardCount":12,...}]}
\`\`\`

## Step 3: Create a New Board

\`\`\`bash
curl -X POST http://localhost:27124/boards \
  -H "Content-Type: application/json" \
  -d '{"title": "Q2 Launch", "columns": ["Backlog", "To Do", "In Progress", "Review", "Done"]}'
# {"ok":true,"path":"Kanban/Q2-Launch.md"}
\`\`\`

## Step 4: Add Cards

\`\`\`bash
curl -X POST http://localhost:27124/cards \
  -H "Content-Type: application/json" \
  -d '{"boardPath": "Kanban/Q2-Launch.md", "column": "Backlog", "title": "Design mockups", "priority": "high", "dueDate": "2026-05-01", "tags": ["design"]}'
# {"ok":true,"card":{"id":"Kanban/Q2-Launch.md::Backlog::Design mockups",...}}
\`\`\`

## Step 5: Run a Standup

\`\`\`bash
curl -X POST http://localhost:27124/ritual/standup
# {"ok":true,"standup":{"inProgress":[],"blocked":[],"dueSoon":[],"summary":"0 in progress, 0 blocked, 0 due today/overdue"}}
\`\`\`

## Board Format

The plugin is compatible with [mgmeyers/obsidian-kanban](https://github.com/mgmeyers/obsidian-kanban) boards. Every created board includes the required frontmatter:

\`\`\`markdown
---
kanban-plugin: board
---

## Backlog
- [ ] Design mockups | #high | due:2026-05-01 | @design

## To Do
- [ ] Set up CI | #medium | due:2026-04-30 | @eng
\`\`\`

Card metadata format:
- `#priority` — `#high`, `#medium`, `#low`
- `due:YYYY-MM-DD` — due date
- `@tag` — tags for filtering
- `blocked:reason` — blocker flag with reason

## Next Steps

- See [[API-Reference]] for all 13 endpoints
- See [[Hermes-Skills]] for autonomous project management
- Check the [[Development-Guide]] for build and testing instructions
