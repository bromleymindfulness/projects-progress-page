---
name: read-project-progress
description: Read project progress from the central Google Sheet tracker and present a summary. Use when user asks "what am I working on", "project status", "show progress", "update me", "where are we", or any request to see current project state across all work streams.
---

# Read Project Progress

Reads progress updates from the Project Progress Tracker Google Sheet and presents a summary.

## Configuration

- **Spreadsheet ID:** `10oNdV0MPUVnmY21DtfaX7te4amWMXmqSOR6N3K4Xu40`
- **Sheet name:** `Updates`
- **Google account:** `robert@bromleymindfulness.com`

## Schema

| Column | Description |
|--------|-------------|
| Timestamp | ISO 8601 format |
| Source | claude-code, desktop, cowork, web, tasks |
| Project | Project name |
| Status | in-progress, paused, complete, blocked, pinned |
| Summary | Description of work |

## Workflow

1. Read entries from the sheet:

```
read_sheet_values(
    user_google_email="robert@bromleymindfulness.com",
    spreadsheet_id="10oNdV0MPUVnmY21DtfaX7te4amWMXmqSOR6N3K4Xu40",
    range_name="Updates!A:E"
)
```

2. Parse the data (columns: Timestamp, Source, Project, Status, Summary)

3. Present summary grouped by project showing:
   - Current status of each project
   - Most recent activity
   - Last update timestamp

## Output format

Present as a concise summary:

```
## Project Status

**remotion-animations** — in-progress
Last: Added fade transitions (claude-code, 2 hours ago)

**bromley-website** — paused  
Last: Waiting for copy review (desktop, yesterday)

**task-app** — complete
Last: Deployed v2.1 (claude-code, 3 days ago)
```

## Optional filters

If user specifies:
- **Project name** → Show only that project's history
- **Time range** → Filter to recent entries (e.g., "today", "this week")
- **Source** → Filter by claude-code/desktop/cowork/tasks