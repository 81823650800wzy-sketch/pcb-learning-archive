# CLAUDE.md

User workspace for Claude Code. Windows 11 + bash shell environment.

## Environment

- **OS**: Windows 11 Home China (10.0.26200)
- **Shell**: bash (Unix syntax, forward slashes)
- **API**: DeepSeek via Anthropic-compatible endpoint (model: deepseek-v4-pro)

## Installed Skills

| Skill | Path | Purpose |
|-------|------|---------|
| `create-project` | `~/.claude/skills/create-project/` | Scaffold projects with GitHub repo + Cloudflare Pages deploy |
| `find-skills` | `~/.claude/skills/find-skills/` | Discover and install skills from skills.sh ecosystem |
| `kicad` | `~/.claude/skills/kicad/` | Unified KiCad IPC API — connect, PCB layout, export, project settings |
| `pcb-designer` | `/d/pcb-designer/` (symlinked) | AI-driven PCB design pipeline (Planner → Schematic → Review → Layout → Manufacture) |

## Key Paths

- Workspace project skills: `~/.claude/skills/`
- pcb-designer: `/d/pcb-designer/` (separate drive, symlinked from `~/.claude/skills/pcb-designer`)
- Project workspace: `~/projects/` (default for create-project)
- Settings: `~/.claude/settings.json` (global), `~/.claude/settings.local.json` (local permissions)

## Memory

Project memory stored at `.claude/projects/C--Users-37682/memory/` — see MEMORY.md for index.

## Common Workflows

### Create a new project
Use the `create-project` skill. Defaults: public repo, auto-deploy static sites to Cloudflare Pages.

### PCB Design
Use `pcb-designer` skill for the full pipeline. For individual KiCad operations, use `kicad` skill directly.

### Find new capabilities
Use `find-skills` skill to search the skills.sh ecosystem before building custom solutions.

## Design Preferences

- Code in Chinese comments where the domain is Chinese-facing
- Prefer minimal, consolidated configurations over sprawling ones
- Use MCP tools over legacy scripts when available (KiCad workflow)
