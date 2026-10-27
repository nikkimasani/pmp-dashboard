# PMP Dashboard

A personal, all-in-one study companion for the PMP exam, built for a small study group. It replaces scattered notes, spreadsheets and video bookmarks with one page.

**Live:** https://pmp-dashboard-one.vercel.app
**Cloudflare version:** [pmp-dashboard-cloudflare](https://github.com/nikkimasani/pmp-dashboard-cloudflare)

## Features

- **Start Here** — daily training hub with greeting, coach briefing and days-to-exam countdown
- **Practice quizzes** — scored attempts, history and weak-area tracking
- **Study plan** — progress mapped to the PMP exam domains
- **Flashcards** and **notes**
- **Video library** — browses PMP study videos from a OneDrive folder (see *Known issues*)
- **XP and streaks** — progress gamified around quizzes and plan tasks
- **Admin panel** — study-group leaderboard (streak, XP, score, plan %, last active), visible to admins only

## How it works

- Single `index.html` (~9,000 lines) holding all CSS, HTML and JS — no build step, no npm, no framework
- **Supabase Auth** (email/password) gates the app; a profile setup modal runs on first login
- Progress lives in `localStorage` (keys prefixed `pmp_`) and syncs to Supabase every 5 minutes and on page focus
- `api/supabase-proxy.js` — Vercel function that proxies Supabase requests
- `msal-browser.min.js` — bundled locally for the OneDrive sign-in

### Supabase tables

```sql
pmp_profiles   (id uuid → auth.users, name, role, exam_date, created_at)
pmp_user_stats (user_id uuid → pmp_profiles, streak, xp, overall_score, questions_done, plan_pct, last_synced)
```

Row-level security: signed-in users can read all rows and write only their own. Admin access comes from the `role` column.

## Run locally

Open `index.html` in Chrome or Edge and sign in with a registered account. No server needed.

## Deploy

Push to `main` — Vercel deploys automatically in about 30 seconds.

## Docs in this repo

- `PRD.md` — product requirements
- `CLAUDE.md` — code map for AI-assisted editing
- `SESSION_NOTES.md` — working notes, including the OneDrive/MSAL plan
- `docs/superpowers/` — UX redesign spec and plan (April 2026)

## Known issues

- OneDrive's newer `1drv.ms/f/c/...` share links need OAuth, so in-app streaming doesn't work yet; videos open in a new tab instead.
