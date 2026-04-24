# Hermes Skills

Three skills ship with the Hermes Kanban Bridge project. They teach Hermes how to manage your Obsidian Kanban boards autonomously.

## Skill 1: kanban-orchestrator

**What it does:** Turn Hermes into an autonomous project executor that lives inside your Kanban boards.

**Triggers:** "break down", "plan", "manage", "execute", "what's blocked", "run my standup", "update the board"

**Capabilities:**
- Check plugin health
- Break a goal into a board with columns and cards
- Run daily standups (POST /ritual/standup)
- Move cards between columns (POST /cards/move)
- Query blocked, overdue, or in-progress cards (GET /query)
- Weekly review (POST /ritual/review)
- Markdown fallback when the plugin is offline

**Fallback format:**
\`\`\`markdown
## Backlog
- [ ] Card title | #high | due:2026-05-01 | @tag

## To Do
- [ ] Another card | #medium
\`\`\`

## Skill 2: kanban-rituals

**What it does:** Run planning rituals — standups, reviews, velocity reports.

**Triggers:** "run standup", "weekly review", "what's our velocity", "planning ritual"

**Rituals:**
- **Daily Standup** — summarizes in-progress, blocked, due-soon cards
- **Weekly Review** — completed items, carry-overs, blockers, velocity
- **Velocity Report** — weekly throughput with trend indicators

## Skill 3: project-breakdown-to-kanban

**What it does:** Convert any goal, project, or initiative into a Kanban board.

**Triggers:** "plan X", "break down Y", "create a board for Z"

**Process:**
1. Clarify goal, scope, success criteria
2. Choose columns (Backlog → To Do → In Progress → Review → Done)
3. Decompose into cards with priority, due dates, tags, blockers
4. Create board via API or direct markdown write
5. Populate cards with metadata

## Installing Skills

Copy the `.md` files from `skills/` to your Hermes profile:
\`\`\`
~/.hermes/profiles/<name>/skills/productivity/
\`\`\`

Or run the install script:
\`\`\`bash
bash scripts/install.sh
\`\`\`
