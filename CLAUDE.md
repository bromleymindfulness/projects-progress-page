# Project Progress Dashboard

Mobile-first dashboard that shows the latest updates across all business projects. Fetches data from the Project Progress Tracker Google Sheet.

## Live URL

**https://rm-project-progress.netlify.app**

Added to iPhone home screen as a standalone web app (no Safari chrome).

## How It Works

- Single HTML file (`index.html`) fetches a published CSV from the Google Sheet
- No authentication needed — uses the sheet's public "Publish to the web" CSV URL
- Groups projects into **Software Projects** (source: `claude-code`) and **Claude Projects** (source: `claude`, `desktop`, `web`, `cowork`)
- Shows last 3 updates per project, with older entries as a compact timeline
- Filters out `tasks-lite` and `tasks-lite-memo` entries
- Caches data in localStorage for offline access on phone

## Files

| File | Purpose |
|------|---------|
| `index.html` | The deployed dashboard (copy of project-progress.html) |
| `project-progress.html` | Working copy / original |
| `icon-180.png` | iOS home screen icon (180x180 PNG) |
| `deploy/` | Clean folder for Netlify deploy (index.html + icon only) |
| `read-projects-progress-skill.md` | Claude Desktop skill for reading the sheet |

## Data Source

- **Spreadsheet ID:** `10oNdV0MPUVnmY21DtfaX7te4amWMXmqSOR6N3K4Xu40`
- **Sheet:** `Updates`
- **Published CSV URL:** already hardcoded in the HTML
- **Columns:** Timestamp, Source, Project, Status, Summary

## Deploying Changes

After editing `project-progress.html`:

```bash
# 1. Copy changes to the deploy folder
cp project-progress.html deploy/index.html

# 2. Deploy to Netlify
npx netlify deploy --dir deploy --prod --site rm-project-progress
```

The icon only needs recopying if changed: `cp icon-180.png deploy/`

## Netlify Site

- **Site name:** rm-project-progress
- **Team:** Taskslite (Robert's Netlify account)
- **No build step** — static files only
