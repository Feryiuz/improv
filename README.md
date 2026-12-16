# 30-Day Self Improvement Tracker

A standalone, responsive static website. No framework, build command, database, or API token is required.

## Included features
- 30-day daily habit checklist
- Custom daily tasks for each selected day (add, complete, delete)
- Automatic Day 1–30 counter based on a configurable start date
- Progress percentage, completed-day count, active-day streak, and room-reset count
- Room cleaning reminder every three days (Day 1, 4, 7, ...)
- Weekly review checklist and daily reflection notes
- Automatic local browser saving
- Export/import backup
- Basic offline support through a service worker

## Deploy to Vercel
1. Sign in to Vercel.
2. Open Vercel Drop or your Vercel dashboard.
3. Upload this complete folder (or a ZIP containing its contents).
4. For a static site, no build command is needed. Set the output directory to the folder containing `index.html` if prompted.
5. Deploy and open the generated `*.vercel.app` address.

## Data and privacy
All progress is saved in localStorage in the browser on the device. It is not sent to a server and does not sync between devices. Export a backup before switching browsers/devices or clearing site data. Keep using the same deployed domain to access the same browser-stored data.
