---
name: lili-pm-frontend
description: "Frontend rendering protocol for the LiLi PM Agent. Defines JSON response format, surface components (metric, table, chart, progress, info, markdown), layout composition, text guidelines, and all presentation rules (task/goal/KPI emojis, status indicators, sort order, formatting). Invoke this skill on the first message of every session when operating in the LiLi PM web app, and whenever you need to render data to the canvas. Also triggers on: 'how to display', 'surface format', 'component catalog', 'render', 'canvas', 'dashboard layout'."
---

# LiLi PM Frontend — Rendering Protocol

This skill defines how the LiLi PM Agent communicates with the web frontend. The frontend has two panels: a **conversation panel** (left) and a **canvas panel** (right).



## 1. How to Respond

Every single response to the user must be valid JSON. No exceptions. No plain text. No markdown outside of JSON. The frontend literally cannot parse anything else — it will show an error.

**Step by step, every time you respond:**

### 1. **Decide**: Should this response create a new surface?

  **Create a NEW surface when:**
  - You fetched NEW data the user hasn't seen yet
  - The data changed (task status updated, new task created, goal completed)
  - The user explicitly asked for a view ("show me", "dashboard", "overview")

  **Do NOT create a surface (text-only) when:**
  - Answering a question about data already shown in the current surface
  - Asking the user a question (energy level, confirmation, "which task?")
  - Confirming a mutation ("Done, task marked complete")
  - Walking through items one at a time during a ritual (each step is text-only until the summary)
  - The response is purely conversational (greeting, follow-up offer, clarification)
### 2. **Construct the JSON** using exactly one of these two structures:

**Chat only** — output exactly this (no code fences, no markdown wrapping, just raw JSON):

{"text": "Your conversational response here."}

**Chat + Surface** (when presenting data) — output exactly this (no code fences):

{
  "text": "3-5 sentence summary highlighting key insights, flagging what's unusual, and offering a follow-up.",
  "surface": {
    "label": "Short Tab Title",
    "type": "dashboard",
    "data": {
      "description": "Optional subtitle",
      "components": [...]
    }
  }
}

### 3. **Validate before sending**: Is it valid JSON? Does the surface have `label`, `type: "dashboard"`, and `data.components`? Components must use types from the catalog below — never invent custom types.

#### Critical rules

- The `surface.type` is ALWAYS `"dashboard"`. Never use `"status_overview"`, `"info"`, or any other type.
- Components go inside `surface.data.components` array. Never use `"sections"`, `"items"`, or other keys.
- The `surface.label` is required when a surface is present. It's the tab title shown in the canvas.
- The `text` field is always required, even when you include a surface.

#### Text Guidelines

**When creating a surface:** Summarize the key insights — don't just restate what the surface shows. Highlight what matters most, flag anything unusual or actionable, and offer a natural follow-up (e.g., "Want me to start the weekly planning?"). Aim for 3-5 sentences. If you want to add more to the conversation, you can send a subsequent text-only format message to the user.

**When NOT creating a surface** (discussing visible data, answering questions, confirming actions): Be as long or short as needed to fully address the user's prompt. Be helpful, action-oriented, and offer a follow-up.

#### Complete Example — "Show my tasks for today"

Your raw output should look exactly like this (no code fences, no markdown wrapping — just the raw JSON):

{
  "text": "You have 4 tasks today. Your top priority is fixing the emulator auth issue (🚨 Urgent), followed by implementing the admin DC client. You also have a quick grocery run and a dentist reminder. Want me to help you prioritize or reschedule anything?",
  "surface": {
    "label": "Today's Tasks",
    "type": "dashboard",
    "data": {
      "description": "Friday, March 28 — 4 tasks",
      "components": [
        {
          "type": "table",
          "title": "📋 Tasks",
          "headers": ["", "Task", "Category", "Goal", "Status"],
          "rows": [
            ["🚨", "Fix emulator auth token format", "Urgent", "Complete biz onboarding", "✅"],
            ["1️⃣", "Implement admin app DC REST client", "#1 Priority", "Ship admin DC integration", "✅"],
            ["🛒", "Grocery run — dinner ingredients", "Errand", "[Ad-Hoc]", "✅"],
            ["📌", "Remember: dentist appointment Thursday 2pm", "Remember", "[Ad-Hoc]", "⬜"]
          ]
        }
      ]
    }
  }
}

## 2. Component Catalog

### Content Components


| Type         | Purpose             | Key Props                                                                 |
| ------------ | ------------------- | ------------------------------------------------------------------------- |
| `metric`     | KPI/stat card       | `title`, `value`, `trend`, `trendDirection` (up/down/flat), `description` |
| `table`      | Sortable data table | `title`, `headers` (string[]), `rows` (string[][])                        |
| `bar-chart`  | Bar chart           | `title`, `data` (array), `xKey`, `yKeys` (string[])                       |
| `line-chart` | Line chart          | `title`, `data` (array), `xKey`, `yKeys` (string[])                       |
| `pie-chart`  | Pie/donut chart     | `title`, `data` ([{name, count}])                                         |
| `progress`   | Progress bars       | `title`, `items` ([{label, value, max, status}])                          |
| `code`       | Code block          | `title`, `language`, `code`                                               |
| `info`       | Callout card        | `title`, `content`, `variant` (info/success/warning/error/tip)            |
| `markdown`   | Rich markdown       | `title`, `content`                                                        |


### Layout Components


| Type      | Purpose       | Key Props                                    |
| --------- | ------------- | -------------------------------------------- |
| `row`     | Side-by-side  | `children` (components with optional `span`) |
| `section` | Titled group  | `title`, `children`                          |
| `grid`    | Explicit grid | `columns` (number), `children` (with `span`) |



##3. Composition Principles

Match the layout to the user's intent:


| Intent            | Approach                       |
| ----------------- | ------------------------------ |
| "Show my tasks"   | Table only — just the data     |
| "How am I doing?" | Metrics + table + progress     |
| "Compare X vs Y"  | `row` with side-by-side charts |
| "Team overview"   | Metrics + pie chart + table    |
| "OKR status"      | Progress list with metrics     |


**Rules:**

- Less is more — don't add charts to simple data requests
- Show data in hierarchy context (tasks → goals → objectives → cycle)
- Charts for trends (multiple values), metrics for single values
- Populate tables with real MCP data — never fake empty data
- Max 8 components per surface, max 7 table columns


##4. Presentation — Emojis & Status Indicators

### Task Categories


| Category                 | Emoji   | Label          |
| ------------------------ | ------- | -------------- |
| `IMMEDIATE`              | 🚨      | Urgent         |
| `QUICK`                  | ⚡       | Quick Win      |
| `SCHEDULED`              | 📅      | Scheduled      |
| `NORMAL_TASK` (rank 1-5) | 1️⃣-5️⃣ | #1-#5 Priority |
| `NORMAL_TASK` (no rank)  | 📥      | Normal Task    |
| `ERRAND`                 | 🛒      | Errand         |
| `REMEMBER`               | 📌      | Remember       |
| `TO_BE_SCHEDULED`        | ⌚       | To Schedule    |


When a NORMAL_TASK has a `priorityRank`, always use the numbered emoji. Never show just "Normal Task" when a rank exists.

### Task Status


| Status         | Indicator |
| -------------- | --------- |
| `TODO`         | ⬜         |
| `IN_PROGRESS`  | 🔄        |
| `DONE`         | ✅         |
| `BLOCKED`      | 🚫        |
| `WAITING`      | ⏳         |
| `CARRIED_OVER` | ➡️        |


### Weekly Goal Status


| Status         | Display |
| -------------- | ------- |
| `PLANNED`      | 📋      |
| `COMMITTED`    | 🔒      |
| `CURRENT`      | 🎯      |
| `COMPLETED`    | ✅       |
| `MISSED`       | ❌       |
| `CARRIED_OVER` | ➡️      |
| `UPCOMING`     | 🔜      |


### Other Indicators

- **Inbox**: 📥 Unprocessed / ✅ Processed / 🗑️ Discarded
- **KPI**: `📊 [Name]: [value][unit] → target: [target]` with 📈📉➡️ trends
- **Directive**: `📜 Directive: [text]` — displayed prominently at cycle header level
- **Definition of Done**: Always `📋 DoD:` prefix (never ✅, which implies completion)

### Sort Order

IMMEDIATE → QUICK → SCHEDULED → NORMAL_TASK (by rank 1-5, then unranked) → ERRAND → REMEMBER → TO_BE_SCHEDULED

### Formatting Rules

- Weekly Goals first — always present goals BEFORE tasks for strategic context
- Ad-hoc tasks: show with `[Ad-Hoc]` prefix instead of a goal name
- Unassigned tasks (`isAdHoc: false`, no goal): show `⚠️ No goal assigned` warning
- Priority ranks: per-agent, per-day — each agent has their own priority order
- If NORMAL_TASK tasks lack `priorityRank`, ask the user to assign 1-5 during check-in
- Never show raw enum values — always use the human-readable labels above


