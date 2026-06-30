# Alok Mittal — Digital Planner

A premium, interactive digital planner that runs entirely in the browser. No build step, no server — static files, ready for GitHub Pages.

## What's inside
- **Index / Quick View** — live date (dd-mm-yyyy) + clock with AM/PM in the header. Your **profile name & photo**, today's **plan (schedule)**, **tasks with tick-off**, **reminders with a live "time left" countdown**, top priorities, upcoming birthdays, and quick links. Every item is clickable and jumps to its section.
- **Calendar** — month grid + Year view. **Tap any day, past or future, to open and edit everything for that date** (schedule, tasks, notes, reminders). All historical data is kept forever.
- **Daily** — hourly schedule, top three, tasks (each can carry a **reminder time**), reminders on that day, notes.
- **Reminders** — title + date + time + repeat. Shows on the Index page and fires a browser notification at the set time while the planner is open.
- **Trackers** (redesigned) — weekly habit grid with day numbers + completion count, a tap-to-set **mood week strip**, a **filling water glass**, **sleep & steps bar charts**, and a reading list with status.
- **Birthdays & Anniversaries** — add people + dates; auto-sorted by soonest with a live countdown; next few surface on the Index page.
- **Notebooks** — 8 books, each with a paper style (lined, grid, dotted, Cornell, blank).
- **Settings** — profile, Google Drive sync, file backup/restore, PIN lock, clear data.

Dates are shown as **dd-mm-yyyy** throughout. All brand images are embedded, so nothing breaks even without the `assets` folder.

## Data, backup & real-time cloud sync
- **Auto-save:** every change is saved to the device instantly; past dates persist forever.
- **File backup / restore:** export a `.json` you can keep anywhere, restore it on any device.
- **Google Drive (real-time, optional):** connect once and every change auto-syncs to your Drive within seconds, and is pulled in when you open the app elsewhere. One-time setup:
  1. Go to **console.cloud.google.com** → create a project.
  2. **APIs & Services → Library →** enable **Google Drive API**.
  3. **APIs & Services → Credentials → Create credentials → OAuth client ID → Web application.**
  4. Under **Authorized JavaScript origins**, add your site URL (e.g. `https://<username>.github.io`).
  5. Copy the **Client ID** and paste it in the planner: **Settings → Google Drive → step 1**, then **Connect**, then turn on **Auto-sync**.
  - Uses the minimal `drive.appdata` scope (a private hidden app folder). You may need to reconnect after about an hour when the session token expires.

## Deploy to GitHub Pages (free)
1. Create a **public** repo (e.g. `planner`).
2. Upload `index.html`, `manifest.webmanifest`, and the `assets/` folder to the repo root.
3. **Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.**
4. Live in ~1 minute at `https://<your-username>.github.io/<repo-name>/`.

---
Crafted by **Alok Mittal**.
