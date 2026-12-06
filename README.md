# DISCIPLINE OS — Personal Growth System

A local-first personal habit tracker built with React, Tailwind CSS, Recharts, Express and SQLite. It runs on your computer; your records are stored in `data/discipline-os.sqlite` and are not sent to a cloud service.

## Requirements
- Node.js 20 or newer (LTS recommended)
- npm

## Install and run
```bash
cd discipline-os
npm install
npm run dev
```
Open **http://localhost:5173**. The Express API runs locally at **http://localhost:3001**. The SQLite database is created automatically on first launch.

For a production build:
```bash
npm run build
npm start
```
Then open **http://localhost:3001**.

## Included
- Ten habit inputs with live 0–10 scoring and a 0–100 daily total
- Date-based records, editable historical days, notes and reflections
- Monthly score graph with unrecorded dates left blank, average reference line, extrema and tooltip
- Calendar heatmap, habit analytics, income analytics, weekly/monthly report views
- Configurable targets; each saved day retains its target snapshot
- JSON backup/restore and CSV export
- Light/dark theme, responsive layout, Asia/Kolkata date handling
- SQLite unique date key, automatic upsert saving and delete confirmation

## Notes
- A day is only included in analytics after you press **Save day**. An unsaved day is a live preview, not a recorded zero.
- Habit completion percentage is earned points divided by maximum points across recorded days.
- Daily income is stored as actual rupees even when its habit score is capped at 10.
- Weekly reports group records by ISO-like calendar week label; monthly reports group by calendar month.
- Back up regularly using **Backup & Export**. The database file is stored locally in `data/`.
- The app uses no paid API, external AI API, authentication or cloud database. Google Fonts is an optional remote font; the app falls back to system fonts offline.

## Scoring
- No Porn, Gym, Podcast: binary 0 or 10
- Water, sleep, income, learning and reading: linear target-based scoring capped at 10
- Talk Less: selected self-assessment value (10/8/5/2/0)
- Avoid Sugar: tea deductions plus 2 points per other sugary serving, floored at zero

All scores are calculated from raw inputs at the time of entry and stored with the day. Updating targets does not recalculate historical records.
