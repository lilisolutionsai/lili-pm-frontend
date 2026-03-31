# LiLi PM Frontend Skill

Claude Code skill for the LiLi PM Agent's frontend rendering protocol. Defines how the agent communicates with the LiLi PM web app — JSON response format, canvas components, layout composition, and presentation rules.

## When to Use

This skill is loaded by the LiLi PM app's bridge (via CLAUDE.md) on the first message of every session. It should ONLY be loaded when the agent is talking to the LiLi PM web frontend. When the agent runs standalone (Claude Code CLI, other agents), the lili-pm skill handles presentation in markdown mode.

## What It Defines

### Response Format
Every response must be valid JSON — either text-only or text + canvas surface:

```
{"text": "Your response here."}

{"text": "Summary with insights.", "surface": {"label": "Tab Title", "type": "dashboard", "data": {"components": [...]}}}
```

### Component Catalog (12 types)

**Content:** metric, table, bar-chart, line-chart, pie-chart, progress, code, info, markdown

**Layout:** row, section, grid

### Surface Decision Heuristic
- New data fetched → create surface
- Answering about visible data → text only
- Asking user a question → text only
- Confirming a mutation → text only

### Presentation Rules
- Task category emojis (🚨 Urgent, ⚡ Quick, 📅 Scheduled, 1️⃣-5️⃣ Priority, etc.)
- Task/goal status indicators
- Sort order: IMMEDIATE → QUICK → SCHEDULED → NORMAL_TASK → ERRAND → REMEMBER → TO_BE_SCHEDULED
- Weekly goals before tasks for strategic context

## Installation

### Claude Code (project-level)
```bash
cp -r lili-pm-frontend/ .claude/skills/lili-pm-frontend/
```

### Nanoclaw
```bash
cp -r lili-pm-frontend/ ~/dev/nanoclaw/container/skills/lili-pm-frontend/
```

## Related Repos

- [lili-pm-skill](https://github.com/lilisolutionsai/lili-pm-skill) — PM orchestration skill (standalone, works without this frontend skill)
- [lili-pm-mcp](https://github.com/lilisolutionsai/lili-pm-mcp) — MCP server (13 data tools)
- [lili-pm-app](https://github.com/lilisolutionsai/lili-pm-app) — Frontend + Data Connect schema
